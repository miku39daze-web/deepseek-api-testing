# DeepSeek API 接口文档

## 接口概述

| 项目 | 说明 |
|------|------|
| **接口名称** | 对话补全（Chat Completions） |
| **请求地址** | `https://api.deepseek.com/v1/chat/completions` |
| **请求方式** | `POST` |
| **Content-Type** | `application/json` |

---

## Header 参数说明

| 参数名 | 是否必填 | 说明 |
|--------|----------|------|
| `Authorization` | 是 | API 认证令牌，格式为 `Bearer <your-api-key>` |
| `Content-Type` | 是 | 请求体类型，固定为 `application/json` |

---

## Body 参数说明

| 参数名 | 类型 | 是否必填 | 说明 |
|--------|------|----------|------|
| `model` | string | 是 | 模型名称，例如 `deepseek-chat`、`deepseek-reasoner` |
| `messages` | array | 是 | 对话消息列表，每条消息包含 `role` 和 `content` 字段 |
| `messages[].role` | string | 是 | 消息角色，可选值：`system`、`user`、`assistant` |
| `messages[].content` | string | 是 | 消息内容文本 |
| `max_tokens` | integer | 否 | 生成的最大 token 数，范围 1-8192 |
| `temperature` | number | 否 | 采样温度，范围 0-2，默认 1.0 |
| `stream` | boolean | 否 | 是否使用流式传输，默认 false |
| `top_p` | number | 否 | 核采样参数，范围 0-1 |
| `frequency_penalty` | number | 否 | 频率惩罚，范围 -2.0 到 2.0 |
| `presence_penalty` | number | 否 | 存在惩罚，范围 -2.0 到 2.0 |
| `stop` | string/array | 否 | 停止词，匹配时停止生成 |

---

## 正常返回示例

### 非流式返回（stream: false）

**请求示例：**

```json
POST https://api.deepseek.com/v1/chat/completions
Content-Type: application/json
Authorization: Bearer sk-xxxxxxxxxxxxxxxxxxxxxxxx

{
  "model": "deepseek-chat",
  "messages": [
    {
      "role": "system",
      "content": "You are a helpful assistant."
    },
    {
      "role": "user",
      "content": "Hello!"
    }
  ],
  "max_tokens": 1024,
  "temperature": 1.0,
  "stream": false
}
```

**返回示例：**

```json
{
  "id": "chatcmpl-xxxxxxxxxxxxxxxxxxxxxxxx",
  "object": "chat.completion",
  "created": 1710000000,
  "model": "deepseek-chat",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Hello! How can I assist you today?"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 15,
    "completion_tokens": 9,
    "total_tokens": 24
  }
}
```

**返回字段说明：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 对话唯一标识 |
| `object` | string | 对象类型，固定为 `chat.completion` |
| `created` | integer | 创建时间戳（Unix 秒） |
| `model` | string | 实际使用的模型名称 |
| `choices` | array | 生成的回复列表 |
| `choices[].index` | integer | 回复序号 |
| `choices[].message.role` | string | 角色，固定为 `assistant` |
| `choices[].message.content` | string | 生成的回复文本 |
| `choices[].finish_reason` | string | 停止原因：`stop`、`length`、`content_filter` |
| `usage.prompt_tokens` | integer | 输入消耗的 token 数 |
| `usage.completion_tokens` | integer | 输出消耗的 token 数 |
| `usage.total_tokens` | integer | 总 token 数 |

---

### 流式返回（stream: true）

**返回格式：** SSE（Server-Sent Events），每条数据以 `data:` 开头。

**返回示例：**

```
data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","created":1710000000,"model":"deepseek-chat","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}

data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","created":1710000000,"model":"deepseek-chat","choices":[{"index":0,"delta":{"content":"Hello"},"finish_reason":null}]}

data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","created":1710000000,"model":"deepseek-chat","choices":[{"index":0,"delta":{"content":"!"},"finish_reason":null}]}

data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","created":1710000000,"model":"deepseek-chat","choices":[{"index":0,"delta":{"content":""},"finish_reason":"stop"}]}

data: [DONE]
```

**流式 chunk 字段说明：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `choices[].delta.role` | string | 仅在第一个 chunk 返回，值为 `assistant` |
| `choices[].delta.content` | string | 增量生成的内容片段 |
| `choices[].finish_reason` | string / null | 最后一个 chunk 返回停止原因，其他为 null |

---

## 错误返回示例

### 401 - API Key 无效或缺失

```json
{
  "error": {
    "message": "Authentication Fails, Your api key: **** is invalid",
    "type": "authentication_error",
    "code": "invalid_request_error"
  }
}
```

### 400 - 缺少必填参数

```json
{
  "error": {
    "message": "Invalid request: 'messages' is a required property",
    "type": "invalid_request_error",
    "code": "invalid_request_error"
  }
}
```

### 400 - 参数值无效

```json
{
  "error": {
    "message": "Invalid parameter: max_tokens must be at least 1",
    "type": "invalid_request_error",
    "code": "invalid_request_error"
  }
}
```

### 404 - 模型不存在

```json
{
  "error": {
    "message": "The model `deepseek-chat-v999` does not exist.",
    "type": "invalid_request_error",
    "code": "invalid_request_error"
  }
}
```

### 429 - 请求频率超限

```json
{
  "error": {
    "message": "Rate limit reached for requests",
    "type": "rate_limit_error",
    "code": "invalid_request_error"
  }
}
```

### 500 - 服务器内部错误

```json
{
  "error": {
    "message": "Internal server error",
    "type": "server_error",
    "code": "invalid_request_error"
  }
}
```
