# Bug 报告

**项目名称：** DeepSeek API 接口测试
**测试人员：** 谢裕杰
**测试日期：** 2026-06-23
**测试工具：** Postman

---

| Bug编号 | 所属接口 | 问题描述 | 复现步骤 | 预期结果 | 实际结果 | 严重程度 | 状态 |
|--------|---------|---------|---------|---------|---------|---------|-----|
| BUG-001 | POST /v1/chat/completions | max_tokens不足时content字段返回空字符串，内容仅存在于reasoning_content字段 | 1.发送正常对话请求 2.max_tokens设为100以内 3.查看content字段 | content字段包含模型回复内容 | content为空字符串，内容出现在reasoning_content字段 | 一般 | 待修复 |
| BUG-002 | POST /v1/chat/completions | max_tokens不足导致回复被截断时finish_reason仅返回length，无其他警告提示 | 1.发送任意对话请求 2.max_tokens设为较小值 3.查看finish_reason字段 | 返回明确截断警告或在响应中标注提示 | 仅返回finish_reason:length，content可能为空，无其他提示 | 轻微 | 待修复 |
| BUG-003 | POST /v1/chat/completions | 传入不存在的model名称时，错误信息直接返回平台所有支持的模型名称列表，存在信息泄露风险 | 1.发送请求 2.model填写不存在的名称如deepseek-v999 3.查看错误信息 | 返回model不存在的错误提示，不暴露其他模型信息 | 错误信息中直接列出所有支持的模型名称 | 一般 | 待修复 |
