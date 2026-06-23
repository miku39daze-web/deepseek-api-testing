# DeepSeek API 测试用例

> 被测接口：`POST https://api.deepseek.com/v1/chat/completions`
> 测试工具：Postman
> 用例总数：20 条

---

## 第一类：基础功能测试（TC-001 ~ TC-005）

---

### TC-001：正常发送中文消息

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-001 |
| **测试分类** | 基础功能测试 |
| **测试场景** | 发送中文消息，验证接口能否正常识别中文并返回中文回复 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "你好，请介绍一下人工智能的主要应用领域。"\n    }\n  ],\n  "max_tokens": 512,\n  "temperature": 1.0,\n  "stream": false\n}\n``` |
| **预期结果** | HTTP 状态码 200；返回 JSON 包含 `choices[0].message.content` 字段，内容为中文回复，语义理解正确；`usage` 字段包含 token 消耗统计 |

---

### TC-002：正常发送英文消息

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-002 |
| **测试分类** | 基础功能测试 |
| **测试场景** | 发送英文消息，验证接口对英文输入的处理能力 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "Explain the concept of machine learning in simple terms."\n    }\n  ],\n  "max_tokens": 512,\n  "temperature": 1.0,\n  "stream": false\n}\n``` |
| **预期结果** | HTTP 状态码 200；返回英文回复，语法正确，逻辑清晰；`finish_reason` 为 `stop`；`usage` 字段正常返回 |

---

### TC-003：发送中英混合内容

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-003 |
| **测试分类** | 基础功能测试 |
| **测试场景** | 发送中英文混合文本，验证接口能否正确处理混合语言场景 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "请用 Python 写一个 hello world 程序，并用中文解释每一行代码的作用。"\n    }\n  ],\n  "max_tokens": 1024,\n  "temperature": 1.0,\n  "stream": false\n}\n``` |
| **预期结果** | HTTP 状态码 200；回复内容同时包含中文解释和 `Python` 代码块；代码可执行，中文注释清晰 |

---

### TC-004：发送代码片段

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-004 |
| **测试分类** | 基础功能测试 |
| **测试场景** | 发送一段代码，要求模型进行代码审查，验证对代码输入的处理能力 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "Review the following code and suggest improvements:\\n\\n```python\\ndef fib(n):\\n    if n <= 1:\\n        return n\\n    return fib(n-1) + fib(n-2)\\n```"\n    }\n  ],\n  "max_tokens": 1024,\n  "temperature": 1.0,\n  "stream": false\n}\n``` |
| **预期结果** | HTTP 状态码 200；回复内容正确识别代码块并进行审查，给出有意义的改进建议（如性能优化、边界处理等） |

---

### TC-005：发送多轮对话

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-005 |
| **测试分类** | 基础功能测试 |
| **测试场景** | 发送包含多条记录的 messages 数组，模拟多轮对话上下文 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "我叫小明，今年 25 岁。"\n    },\n    {\n      "role": "assistant",\n      "content": "你好小明！很高兴认识你。有什么我可以帮助你的吗？"\n    },\n    {\n      "role": "user",\n      "content": "请根据我的名字和年龄，给我推荐一份生日礼物。"\n    }\n  ],\n  "max_tokens": 512,\n  "temperature": 1.0,\n  "stream": false\n}\n``` |
| **预期结果** | HTTP 状态码 200；模型能结合前文上下文（名字、年龄）给出个性化推荐；回复与上下文关联性强 |

---

## 第二类：边界值测试（TC-006 ~ TC-010）

---

### TC-006：输入 1 个字符

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-006 |
| **测试分类** | 边界值测试 |
| **测试场景** | content 仅输入 1 个字符，验证接口对极小输入的处理 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "Hi"\n    }\n  ],\n  "max_tokens": 100,\n  "temperature": 1.0,\n  "stream": false\n}\n``` |
| **预期结果** | HTTP 状态码 200；接口正常返回回复，不因输入过短而报错；`usage.prompt_tokens` 应当很小 |

---

### TC-007：输入 5000 字以上的超长文本

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-007 |
| **测试分类** | 边界值测试 |
| **测试场景** | content 传入超过 5000 字的长文本，验证接口对超长输入的处理能力和最大上下文限制 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "<一段超过 5000 字的英文文章或中文文档，内容为科技类综述>"\n    }\n  ],\n  "max_tokens": 256,\n  "temperature": 1.0,\n  "stream": false\n}\n``` |
| **预期结果** | 若输入在上下文窗口内，返回 HTTP 200 并给出有效总结；若超出限制，返回 `context_length_exceeded` 错误，HTTP 400；`usage.prompt_tokens` 反映实际消耗 |

---

### TC-008：max_tokens 设为 1

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-008 |
| **测试分类** | 边界值测试 |
| **测试场景** | 将 max_tokens 设为最小值 1，验证接口生成的 token 数是否受控 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "Write a detailed essay about the history of artificial intelligence."\n    }\n  ],\n  "max_tokens": 1,\n  "temperature": 1.0,\n  "stream": false\n}\n``` |
| **预期结果** | HTTP 状态码 200；返回的 `choices[0].message.content` 极短（1-2 个 token 左右）；`usage.completion_tokens` 约为 1；`finish_reason` 为 `length`（因达到 max_tokens 限制而截断） |

---

### TC-009：max_tokens 设为 4096

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-009 |
| **测试分类** | 边界值测试 |
| **测试场景** | 将 max_tokens 设为一个较大值 4096，验证接口能否正常生成较长回复 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "Write a comprehensive guide to Python programming, covering variables, data types, control flow, functions, and classes."\n    }\n  ],\n  "max_tokens": 4096,\n  "temperature": 1.0,\n  "stream": false\n}\n``` |
| **预期结果** | HTTP 状态码 200；返回较长的回复内容；`usage.completion_tokens` 在合理范围内（不超过 4096）；若生成自然结束则 `finish_reason` 为 `stop` |

---

### TC-010：temperature 设为边界值 0 和 2

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-010 |
| **测试分类** | 边界值测试 |
| **测试场景** | 分别测试 temperature=0（确定性强）和 temperature=2（随机性最大），验证接口行为差异 |
| **请求参数** | **场景 A - temperature=0：**\n```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "Write a short poem about spring."\n    }\n  ],\n  "max_tokens": 200,\n  "temperature": 0,\n  "stream": false\n}\n```\n\n**场景 B - temperature=2：**\n```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "Write a short poem about spring."\n    }\n  ],\n  "max_tokens": 200,\n  "temperature": 2,\n  "stream": false\n}\n``` |
| **预期结果** | 两种场景均返回 HTTP 200；temperature=0 时回复更加确定、一致性高；temperature=2 时回复更加随机、创造性更强；两次相同请求在 temperature=0 时结果相似，temperature=2 时结果差异较大 |

---

## 第三类：异常场景测试（TC-011 ~ TC-015）

---

### TC-011：缺少 model 字段

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-011 |
| **测试分类** | 异常场景测试 |
| **测试场景** | 请求体中不传 model 字段，验证接口的必填参数校验 |
| **请求参数** | ```json\n{\n  "messages": [\n    {\n      "role": "user",\n      "content": "Hello, how are you?"\n    }\n  ],\n  "max_tokens": 100\n}\n``` |
| **预期结果** | HTTP 状态码 400；返回错误 JSON，`error.type` 为 `invalid_request_error`，错误信息提示 `model` 为必填字段 |

---

### TC-012：缺少 messages 字段

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-012 |
| **测试分类** | 异常场景测试 |
| **测试场景** | 请求体中不传 messages 字段，验证接口的必填参数校验 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "max_tokens": 100\n}\n``` |
| **预期结果** | HTTP 状态码 400；返回错误 JSON，错误信息提示 `messages` 为必填字段；`error.type` 为 `invalid_request_error` |

---

### TC-013：API Key 填写错误

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-013 |
| **测试分类** | 异常场景测试 |
| **测试场景** | 使用无效的 API Key，验证鉴权机制是否生效 |
| **请求参数** | **Header：**\n```\nAuthorization: Bearer sk-invalid-key-123456\nContent-Type: application/json\n```\n\n**Body：**\n```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "Hello"\n    }\n  ],\n  "max_tokens": 100\n}\n``` |
| **预期结果** | HTTP 状态码 401；返回认证错误 JSON，`error.type` 为 `authentication_error`，错误信息提示 API Key 无效 |

---

### TC-014：model 填写不存在的名称

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-014 |
| **测试分类** | 异常场景测试 |
| **测试场景** | model 字段填写一个不存在的模型名称，验证接口的模型校验 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat-v999-nonexistent",\n  "messages": [\n    {\n      "role": "user",\n      "content": "Hello, what can you do?"\n    }\n  ],\n  "max_tokens": 100\n}\n``` |
| **预期结果** | HTTP 状态码 400 或 404；返回错误 JSON，错误信息提示模型不存在或不可用；`error.type` 为 `invalid_request_error` |

---

### TC-015：messages 内容为空数组

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-015 |
| **测试分类** | 异常场景测试 |
| **测试场景** | messages 数组为空 `[]`，验证接口对空消息列表的校验 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [],\n  "max_tokens": 100\n}\n``` |
| **预期结果** | HTTP 状态码 400；返回错误 JSON，提示 `messages` 数组不能为空或至少需要一条消息；`error.type` 为 `invalid_request_error` |

---

## 第四类：流式传输测试（TC-016 ~ TC-020）

---

### TC-016：stream 设为 true，验证返回格式

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-016 |
| **测试分类** | 流式传输测试 |
| **测试场景** | 设置 stream=true，验证返回数据符合 SSE 格式规范 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "请简单介绍一下深度学习。"\n    }\n  ],\n  "max_tokens": 200,\n  "stream": true\n}\n``` |
| **预期结果** | HTTP 状态码 200；Content-Type 为 `text/event-stream`；返回多条以 `data:` 开头的 SSE 事件；每个 chunk 包含 `choices[0].delta.content` 字段；最后一条为 `data: [DONE]` |

---

### TC-017：stream 设为 false，对比返回格式差异

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-017 |
| **测试分类** | 流式传输测试 |
| **测试场景** | 设置 stream=false，验证返回为标准 JSON 格式，与流式格式对比 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "请简单介绍一下深度学习。"\n    }\n  ],\n  "max_tokens": 200,\n  "stream": false\n}\n``` |
| **预期结果** | HTTP 状态码 200；Content-Type 为 `application/json`；返回完整的 JSON 对象，包含 `id`、`choices[0].message.content`、`usage` 等字段；与 TC-016 相比，数据为一次性返回而非分块流式 |

---

### TC-018：stream 填写非布尔值

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-018 |
| **测试分类** | 流式传输测试 |
| **测试场景** | stream 字段传入字符串 `"yes"` 而非布尔值，验证接口的参数类型校验 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "Hello"\n    }\n  ],\n  "max_tokens": 100,\n  "stream": "yes"\n}\n``` |
| **预期结果** | HTTP 状态码 400；返回错误 JSON，提示 `stream` 字段类型错误（应为 boolean）；`error.type` 为 `invalid_request_error` |

---

### TC-019：正常流式请求同时设置 max_tokens 为 1

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-019 |
| **测试分类** | 流式传输测试 |
| **测试场景** | 在 stream=true 时将 max_tokens 设为 1，验证流式模式下生成内容长度受控且只返回极少 chunk |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "messages": [\n    {\n      "role": "user",\n      "content": "Write a detailed history of China."\n    }\n  ],\n  "max_tokens": 1,\n  "stream": true\n}\n``` |
| **预期结果** | HTTP 状态码 200；返回极少量 SSE chunk（可能仅 1-2 条数据事件 + 1 条 finish_reason=length + `data: [DONE]`）；`finish_reason` 为 `length` 而非 `stop` |

---

### TC-020：流式请求缺少 messages 字段

| 项目 | 内容 |
|------|------|
| **用例编号** | TC-020 |
| **测试分类** | 流式传输测试 |
| **测试场景** | 在 stream=true 时故意不传 messages 字段，验证流式模式下的参数校验是否与非流式一致 |
| **请求参数** | ```json\n{\n  "model": "deepseek-chat",\n  "stream": true\n}\n``` |
| **预期结果** | HTTP 状态码 400；返回错误 JSON（非流式 SSE 格式），提示 `messages` 为必填字段；错误校验在流式传输建立之前已完成 |
