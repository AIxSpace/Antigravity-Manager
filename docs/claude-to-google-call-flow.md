# Claude 模型调用 Google Endpoint 完整流程文档

## 目录
1. [概述](#概述)
2. [架构图](#架构图)
3. [详细流程](#详细流程)
4. [核心模块说明](#核心模块说明)
5. [关键数据结构](#关键数据结构)
6. [错误处理与重试机制](#错误处理与重试机制)
7. [特殊功能](#特殊功能)

---

## 概述

Antigravity Manager 实现了一个智能代理层，将 Claude 协议的请求转换为 Google Vertex AI (Gemini) API 调用。整个流程包括请求接收、路由决策、模型映射、协议转换、上游调用和响应转换等环节。

### 核心特性
- **协议转换**: Claude API ↔ Gemini v1internal API
- **智能路由**: 支持 z.ai (Anthropic 直连) 和 Google Flow 双路径
- **模型映射**: 自动将 Claude 模型名映射到对应的 Gemini 模型
- **流式支持**: 完整支持 SSE 流式响应
- **Thinking 模式**: 支持 Claude 的思维链功能
- **工具调用**: 完整支持 MCP 工具和函数调用
- **上下文压缩**: 三层渐进式上下文压缩策略
- **签名管理**: 多层签名缓存机制

---

## 架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                         客户端 (Claude)                          │
│  (Claude Desktop, VS Code Plugin, Cherry Studio, etc.)          │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         │ POST /v1/messages
                         │ Claude Protocol
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Antigravity Proxy Server                      │
│                  (handle_messages - claude.rs)                   │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         │ 路由决策
                         ▼
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
    ┌─────────────────┐    ┌─────────────────┐
    │   z.ai Flow     │    │  Google Flow    │
    │ (Anthropic 直连) │    │  (主要路径)      │
    └────────┬────────┘    └────────┬────────┘
             │                      │
             │                      │ 模型映射
             │                      ▼
             │           ┌─────────────────────┐
             │           │  Model Mapping      │
             │           │  (model_mapping.rs) │
             │           └──────────┬──────────┘
             │                      │
             │                      │ 请求转换
             │                      ▼
             │           ┌─────────────────────┐
             │           │  Request Transform  │
             │           │  (request.rs)       │
             │           └──────────┬──────────┘
             │                      │
             │                      │ 上游调用
             │                      ▼
             │           ┌─────────────────────┐
             │           │  Google Vertex AI   │
             │           │  v1internal API     │
             │           └──────────┬──────────┘
             │                      │
             │                      │ 响应转换
             │                      ▼
             │           ┌─────────────────────┐
             │           │  Response Transform │
             │           │  (response.rs)      │
             │           └──────────┬──────────┘
             │                      │
             │                      │ 流式处理
             │                      ▼
             │           ┌─────────────────────┐
             │           │  Streaming Handler  │
             │           │  (streaming.rs)     │
             │           └──────────┬──────────┘
             │                      │
             └──────────┬──────────┘
                        │
                        │ Claude Protocol
                        ▼
┌─────────────────────────────────────────────────────────────────┐
│                         客户端 (Claude)                          │
└─────────────────────────────────────────────────────────────────┘
```

---

## 详细流程

### 1. 请求接收与预处理

**入口函数**: [`handle_messages()`](src-tauri/src/proxy/handlers/claude.rs:113)

```rust
pub async fn handle_messages(
    State(state): State<AppState>,
    headers: HeaderMap,
    Json(body): Json<Value>,
) -> Response
```

**主要步骤**:

1. **生成 Trace ID**
   - 生成 6 位随机 ID 用于追踪整个请求链路
   - 用于日志记录和调试

2. **解析请求体**
   ```rust
   let mut request: ClaudeRequest = serde_json::from_value(body)?;
   ```

3. **路由决策** (第 132-201 行)
   - 检查 z.ai 配置是否启用
   - 根据 dispatch_mode 决定路由:
     - `Off`: 仅使用 Google Flow
     - `Exclusive`: 仅使用 z.ai
     - `Fallback`: Google 不可用时使用 z.ai
     - `Pooled`: 轮询分配

4. **请求预处理**
   - 清理 `cache_control` 字段 (Issue #744)
   - 合并连续的同角色消息 (Issue #813)
   - 过滤和修复 Thinking 块签名
   - 拦截 Warmup 请求 (Issue #467)

### 2. 模型映射

**核心函数**: [`resolve_model_route()`](src-tauri/src/proxy/common/model_mapping.rs:193)

**映射优先级**:
1. **精确匹配** - 用户自定义映射表
2. **通配符匹配** - 支持多级通配符 (如 `claude-*-sonnet-*`)
3. **系统默认映射** - 内置映射表

**内置映射示例**:
```rust
// Claude 模型映射
"claude-sonnet-4-5" → "claude-sonnet-4-5"
"claude-opus-4-5-thinking" → "claude-opus-4-5-thinking"

// OpenAI 模型映射
"gpt-4" → "gemini-2.5-flash"
"gpt-4o" → "gemini-2.5-flash"

// Gemini 模型映射
"gemini-2.5-flash" → "gemini-2.5-flash"
"gemini-3-pro-preview" → "gemini-3-pro-preview"
```

**特殊处理**:
- 后台任务检测: 自动识别标题生成、摘要等任务，降级到 Flash 模型
- 联网工具检测: 检测到 web_search 工具时强制使用 `gemini-2.5-flash`

### 3. 请求转换

**核心函数**: [`transform_claude_request_in()`](src-tauri/src/proxy/mappers/claude/request.rs:332)

**转换流程**:

#### 3.1 消息清理与预处理

```rust
// 1. 清理 cache_control 字段
clean_cache_control_from_messages(&mut cleaned_req.messages);

// 2. 合并连续的同角色消息
merge_consecutive_messages(&mut cleaned_req.messages);

// 3. 排序 Thinking 块到首位
sort_thinking_blocks_first(&mut cleaned_req.messages);
```

#### 3.2 Thinking 模式处理

**智能降级逻辑**:
1. 检查目标模型是否支持 Thinking
2. 检查历史消息是否与 Thinking 模式兼容
3. 验证签名有效性 (多层缓存检查)
4. 不兼容时自动降级为普通文本

**签名验证优先级**:
1. 全局存储 (已废弃)
2. Session 缓存 (v3.3.17 新增)
3. 消息历史中的签名
4. 工具特定缓存

#### 3.3 构建 Gemini 请求体

**System Instruction**:
```rust
fn build_system_instruction(
    system: &Option<SystemPrompt>,
    model_name: &str,
    has_mcp_tools: bool
) -> Option<Value>
```
- 注入 Antigravity 身份指令
- 保留用户自定义系统提示
- MCP 工具时注入 XML 调用协议

**Contents (Messages)**:
```rust
fn build_google_contents(
    messages: &[Message],
    claude_req: &ClaudeRequest,
    tool_id_to_name: &mut HashMap<String, String>,
    tool_name_to_schema: &HashMap<String, Value>,
    is_thinking_enabled: bool,
    session_id: &str,
    allow_dummy_thought: bool,
    is_retry: bool,
    mapped_model: &str,
) -> Result<Value, String>
```

**消息转换规则**:
- `user` → `user`
- `assistant` → `model`
- `Text` → `{"text": "..."}`
- `Thinking` → `{"text": "...", "thought": true, "thoughtSignature": "..."}`
- `ToolUse` → `{"functionCall": {"name": "...", "args": {...}, "id": "..."}}`
- `ToolResult` → `{"functionResponse": {"name": "...", "response": {"result": "..."}, "id": "..."}}`
- `Image` → `{"inlineData": {"mimeType": "...", "data": "..."}}`

**Tools**:
```rust
fn build_tools(tools: &Option<Vec<Tool>>, has_web_search: bool) -> Result<Option<Value>, String>
```
- 转换为 Gemini `functionDeclarations`
- 处理 Google Search 工具
- 清理 JSON Schema

**Generation Config**:
```rust
fn build_generation_config(
    claude_req: &ClaudeRequest,
    has_web_search: bool,
    is_thinking_enabled: bool
) -> Value
```
- `temperature` → `temperature`
- `max_tokens` → `maxOutputTokens`
- `thinking` → `thinkingConfig`
- `output_config.effort` → `effortLevel`

**最终请求结构**:
```json
{
  "project": "project-id",
  "requestId": "agent-uuid",
  "request": {
    "contents": [...],
    "systemInstruction": {...},
    "generationConfig": {...},
    "tools": [...],
    "toolConfig": {
      "functionCallingConfig": {
        "mode": "VALIDATED"
      }
    }
  },
  "model": "gemini-2.5-flash",
  "userAgent": "antigravity",
  "requestType": "gemini"
}
```

### 4. 上游调用

**调用函数**: [`upstream.call_v1_internal_with_headers()`](src-tauri/src/proxy/handlers/claude.rs:710)

**调用参数**:
- `method`: `"streamGenerateContent"` 或 `"generateContent"`
- `access_token`: 从 TokenManager 获取
- `gemini_body`: 转换后的请求体
- `query`: 流式请求时为 `"alt=sse"`
- `extra_headers`: Beta headers (如 `anthropic-beta`)

**自动流式转换** (第 690-697 行):
```rust
// 非 Stream 请求自动转换为 Stream 以享受更宽松的配额
let force_stream_internally = !client_wants_stream;
let actual_stream = client_wants_stream || force_stream_internally;
```

### 5. 响应转换

#### 5.1 流式响应处理

**核心函数**: [`create_claude_sse_stream()`](src-tauri/src/proxy/mappers/claude/mod.rs:24)

**处理流程**:

1. **创建流式状态机**
   ```rust
   let mut state = StreamingState::new();
   state.session_id = session_id;
   state.scaling_enabled = scaling_enabled;
   state.context_limit = context_limit;
   ```

2. **SSE 行解析**
   ```rust
   fn process_sse_line(
       line: &str,
       state: &mut StreamingState,
       trace_id: &str,
       email: &str
   ) -> Option<Vec<Bytes>>
   ```

3. **Part 处理**
   - `PartProcessor` 处理每个 Gemini Part
   - 转换为 Claude SSE 事件

**SSE 事件映射**:

| Gemini SSE | Claude SSE |
|-----------|-----------|
| `data: {...}` | `event: message_start` |
| `candidates[0].content.parts[0].text` | `event: content_block_start` + `content_block_delta` |
| `candidates[0].content.parts[0].functionCall` | `event: content_block_start` + `input_json_delta` |
| `candidates[0].finishReason` | `event: message_delta` + `message_stop` |

**签名处理**:
- Base64 解码签名
- 缓存到 Session 和 Tool 层
- 支持签名恢复和回填

**工具参数重映射**:
```rust
fn remap_function_call_args(name: &str, args: &mut Value)
```
- `paths` → `path`
- `query` → `pattern`
- `description` → `pattern`
- `path` → `file_path`

**Peek 机制** (第 769-807 行):
- 预读取流直到找到有意义的数据块
- 跳过心跳包 (`: ping`)
- 超时或空响应时触发重试

**中断恢复** (第 89-135 行):
- 检测 Thinking 后无内容的情况
- 注入恢复消息
- 发送模拟 Usage

#### 5.2 非流式响应处理

**核心函数**: [`transform_response()`](src-tauri/src/proxy/mappers/claude/response.rs:540)

**处理流程**:

1. **创建处理器**
   ```rust
   let mut processor = NonStreamingProcessor::new(session_id, model_name, message_count);
   ```

2. **处理 Parts**
   - 遍历所有 Gemini Parts
   - 转换为 Claude ContentBlocks

3. **处理 Grounding**
   - Web Search 查询
   - 来源链接
   - 转换为 Markdown 文本

4. **构建响应**
   ```rust
   ClaudeResponse {
       id: "...",
       type_: "message",
       role: "assistant",
       model: "...",
       content: [...],
       stop_reason: "end_turn" | "tool_use" | "max_tokens",
       stop_sequence: None,
       usage: {...}
   }
   ```

### 6. 错误处理与重试

**重试策略** (第 387-1106 行):

```rust
const MAX_RETRY_ATTEMPTS: usize = 3;
let max_attempts = MAX_RETRY_ATTEMPTS.min(pool_size.saturating_add(1)).max(2);
```

**重试策略类型**:
- `NoRetry`: 不重试
- `FixedDelay`: 固定延迟
- `ExponentialBackoff`: 指数退避
- `ImmediateRetry`: 立即重试

**错误分类**:

| 状态码 | 错误类型 | 处理方式 |
|-------|---------|---------|
| 400 | Thinking 签名失效 | 清理签名后重试 |
| 400 | Prompt Too Long | 返回友好提示 |
| 429 | 限流 | 标记账号限流，轮换账号 |
| 500/503 | 服务错误 | 退避重试 |
| 401 | 认证失败 | 不重试 |

**特殊处理**:

1. **Thinking 签名错误** (第 964-1067 行)
   - 检测签名相关错误
   - 清理历史 Thinking 块
   - 转换为普通文本
   - 追加修复提示词

2. **账号轮换** (第 414-437 行)
   ```rust
   let (access_token, project_id, email, _wait_ms) = token_manager.get_token(
       &config.request_type,
       force_rotate_token,
       session_id,
       &config.final_model
   ).await?;
   ```

3. **配额保护** (第 959-961 行)
   ```rust
   token_manager.mark_rate_limited_async(
       &email,
       status_code,
       retry_after.as_deref(),
       &error_text,
       Some(&request_with_mapped.model)
   ).await;
   ```

---

## 核心模块说明

### 1. handlers/claude.rs

**职责**: 请求入口和流程编排

**主要函数**:
- `handle_messages()`: 主处理函数
- `handle_list_models()`: 列出可用模型
- `handle_count_tokens()`: 计算 tokens
- `is_warmup_request()`: 检测 Warmup 请求
- `create_warmup_response()`: 创建模拟响应

**关键逻辑**:
- 路由决策 (z.ai vs Google)
- 后台任务检测与降级
- 上下文压缩 (三层策略)
- 重试循环
- Warmup 拦截

### 2. mappers/claude/request.rs

**职责**: Claude → Gemini 请求转换

**主要函数**:
- `transform_claude_request_in()`: 主转换函数
- `build_system_instruction()`: 构建系统指令
- `build_google_contents()`: 构建消息内容
- `build_tools()`: 构建工具定义
- `build_generation_config()`: 构建生成配置

**关键逻辑**:
- Thinking 模式处理
- 签名验证与回填
- 消息清理与排序
- 工具参数修正
- JSON Schema 清理

### 3. mappers/claude/response.rs

**职责**: Gemini → Claude 非流式响应转换

**主要函数**:
- `transform_response()`: 主转换函数
- `NonStreamingProcessor::process()`: 处理响应

**关键逻辑**:
- Part 解析与转换
- Grounding 处理
- MCP XML 解析
- 签名缓存

### 4. mappers/claude/streaming.rs

**职责**: Gemini SSE → Claude SSE 流式转换

**主要结构**:
- `StreamingState`: 流式状态机
- `PartProcessor`: Part 处理器
- `SignatureManager`: 签名管理器

**主要函数**:
- `create_claude_sse_stream()`: 创建转换流
- `process_sse_line()`: 处理 SSE 行
- `remap_function_call_args()`: 工具参数重映射

**关键逻辑**:
- SSE 事件映射
- 签名解码与缓存
- 工具调用处理
- 中断恢复
- Peek 机制

### 5. common/model_mapping.rs

**职责**: 模型名称映射

**主要函数**:
- `resolve_model_route()`: 核心路由解析
- `map_claude_model_to_gemini()`: 系统默认映射
- `normalize_to_standard_id()`: 标准化模型 ID
- `wildcard_match()`: 通配符匹配

**关键逻辑**:
- 三级映射优先级
- 通配符支持
- 模型族兼容性检查

---

## 关键数据结构

### ClaudeRequest

```rust
pub struct ClaudeRequest {
    pub model: String,
    pub messages: Vec<Message>,
    pub system: Option<SystemPrompt>,
    pub stream: bool,
    pub max_tokens: Option<u32>,
    pub temperature: Option<f32>,
    pub tools: Option<Vec<Tool>>,
    pub thinking: Option<ThinkingConfig>,
    pub metadata: Option<Metadata>,
    pub top_p: Option<f32>,
    pub top_k: Option<u32>,
    pub output_config: Option<OutputConfig>,
    pub size: Option<String>,
    pub quality: Option<String>,
}
```

### Message

```rust
pub struct Message {
    pub role: String,  // "user" | "assistant"
    pub content: MessageContent,
}

pub enum MessageContent {
    String(String),
    Array(Vec<ContentBlock>),
}
```

### ContentBlock

```rust
pub enum ContentBlock {
    Text { text: String },
    Thinking { 
        thinking: String, 
        signature: Option<String>,
        cache_control: Option<Value>,
    },
    RedactedThinking { data: String },
    Image { 
        source: ImageSource,
        cache_control: Option<Value>,
    },
    ToolUse { 
        id: String, 
        name: String, 
        input: Value,
        signature: Option<String>,
        cache_control: Option<Value>,
    },
    ToolResult { 
        tool_use_id: String, 
        content: Value, 
        is_error: Option<bool>,
    },
    // ...
}
```

### GeminiPart

```rust
pub struct GeminiPart {
    pub text: Option<String>,
    pub thought: Option<bool>,
    pub thought_signature: Option<String>,
    pub function_call: Option<FunctionCall>,
    pub function_response: Option<FunctionResponse>,
    pub inline_data: Option<InlineData>,
}
```

### ClaudeResponse

```rust
pub struct ClaudeResponse {
    pub id: String,
    pub type_: String,
    pub role: String,
    pub model: String,
    pub content: Vec<ContentBlock>,
    pub stop_reason: String,
    pub stop_sequence: Option<String>,
    pub usage: Usage,
}
```

---

## 错误处理与重试机制

### 重试策略

```rust
pub enum RetryStrategy {
    NoRetry,
    FixedDelay(Duration),
    ExponentialBackoff { base: Duration, max: Duration },
    ImmediateRetry,
}
```

### 策略选择逻辑

```rust
fn determine_retry_strategy(
    status_code: u16,
    error_text: &str,
    retried_without_thinking: bool
) -> RetryStrategy
```

**规则**:
- 400 + Thinking 签名错误 → `FixedDelay(200ms)` (清理后重试)
- 429 → `ExponentialBackoff` (限流)
- 500/503 → `ExponentialBackoff` (服务错误)
- 其他 → `NoRetry`

### 账号管理

**TokenManager 功能**:
- 账号选择与轮换
- 限流状态跟踪
- 配额保护
- Session 粘性调度

**关键方法**:
```rust
token_manager.get_token(
    request_type: &str,
    force_rotate: bool,
    session_id: Option<&str>,
    model: &str
) -> Result<(String, String, String, u64), String>

token_manager.mark_rate_limited_async(
    email: &str,
    status_code: u16,
    retry_after: Option<&str>,
    error_text: &str,
    model: Option<&str>
)

token_manager.mark_account_success(email: &str)
```

---

## 特殊功能

### 1. Thinking 模式

**启用条件**:
1. 请求中明确启用 `thinking.type_ = "enabled"`
2. 目标模型支持 Thinking (包含 `-thinking` 后缀)
3. 历史消息兼容
4. 有有效签名

**签名管理**:
- **Layer 1**: Tool 级缓存
- **Layer 2**: Session 级缓存
- **Layer 3**: 全局存储 (已废弃)

**签名验证**:
```rust
fn has_valid_signature_for_function_calls(
    messages: &[Message],
    global_sig: &Option<String>,
    session_id: &str
) -> bool
```

### 2. 上下文压缩

**三层渐进式压缩**:

**Layer 1: Tool Message Trimming** (60% 阈值)
- 移除历史工具结果
- 完全缓存友好
- 不破坏签名链

**Layer 2: Thinking Content Compression** (75% 阈值)
- 压缩 Thinking 文本
- 保留签名
- 破坏缓存

**Layer 3: Fork Conversation + XML Summary** (90% 阈值)
- 生成结构化摘要
- 开启新对话
- 极致压缩

### 3. 后台任务检测

**任务类型**:
- `TitleGeneration`: 标题生成
- `SimpleSummary`: 简单摘要
- `ContextCompression`: 上下文压缩
- `PromptSuggestion`: 提示建议
- `SystemMessage`: 系统消息
- `EnvironmentProbe`: 环境探测

**检测逻辑**:
```rust
fn detect_background_task_type(request: &ClaudeRequest) -> Option<BackgroundTaskType>
```

**降级策略**:
- 强制使用 Flash 模型
- 移除工具定义
- 移除 Thinking 配置
- 净化历史消息

### 4. Warmup 拦截

**检测特征**:
- 消息内容以 "Warmup" 开头
- ToolResult 内容为 "Warmup" 错误
- 消息循环模式

**拦截逻辑**:
```rust
fn is_warmup_request(request: &ClaudeRequest) -> bool
```

**模拟响应**:
```rust
fn create_warmup_response(request: &ClaudeRequest, is_stream: bool) -> Response
```

### 5. MCP XML Bridge

**目的**: 提高 MCP 工具调用的连通性和容错性

**协议**:
```
<mcp__tool_name>{"arg":"value"}</mcp__tool_name>
```

**处理流程**:
1. 检测 `<mcp__` 标签
2. 解析工具名和参数
3. 转换为 ToolUse 块
4. 发送给客户端

### 6. 签名缓存

**SignatureCache 功能**:
- Tool 级签名缓存
- Session 级签名缓存
- 模型族兼容性检查

**关键方法**:
```rust
cache_tool_signature(tool_id: &str, signature: String)
cache_session_signature(session_id: &str, signature: String, message_count: usize)
cache_thinking_family(signature: String, model: String)
get_tool_signature(tool_id: &str) -> Option<String>
get_session_signature(session_id: &str) -> Option<String>
get_signature_family(signature: &str) -> Option<String>
```

---

## 性能优化

### 1. 自动流式转换

非流式请求自动转换为流式，享受更宽松的配额限制。

### 2. 工具结果压缩

- 智能截断 (200k 字符限制)
- 图片移除
- 浏览器快照压缩

### 3. Token 估算校准

```rust
let calibrator = get_calibrator();
let estimated_usage = calibrator.calibrate(raw_estimated);
```

动态校准 token 估算准确度。

### 4. 消息去重

检测并移除重复的任务文本回显。

---

## 调试与监控

### Trace ID

每个请求生成唯一的 6 位 Trace ID，用于日志追踪。

### Debug Logging

```rust
if debug_logger::is_enabled(&debug_cfg) {
    debug_logger::write_debug_payload(
        &debug_cfg,
        Some(&trace_id),
        "original_request",
        &original_payload
    ).await;
}
```

### 日志级别

- `INFO`: 关键流程节点
- `DEBUG`: 详细调试信息
- `WARN`: 警告和降级
- `ERROR`: 错误和失败

---

## 总结

Antigravity Manager 的 Claude → Google 调用流程是一个高度优化的智能代理系统，具有以下特点:

1. **完整的协议转换**: Claude API ↔ Gemini v1internal API
2. **智能路由**: 支持多路径和自动降级
3. **强大的错误处理**: 多层重试和账号轮换
4. **高级功能**: Thinking 模式、上下文压缩、后台任务检测
5. **性能优化**: 自动流式转换、工具结果压缩、Token 校准
6. **可观测性**: Trace ID、Debug Logging、详细日志

整个流程从请求接收到响应返回，经过多个精心设计的模块，确保了稳定性、性能和用户体验。

const V1_INTERNAL_BASE_URL_PROD: &str = "https://cloudcode-pa.googleapis.com/v1internal";
const V1_INTERNAL_BASE_URL_DAILY: &str = "https://daily-cloudcode-pa.googleapis.com/v1internal";
const V1_INTERNAL_BASE_URL_SANDBOX: &str = "https://daily-cloudcode-pa.sandbox.googleapis.com/v1internal";