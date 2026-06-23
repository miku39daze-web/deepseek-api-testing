# 大模型接口（DeepSeek API）专项测试项目

## 项目背景
针对 DeepSeek API 进行接口专项测试，覆盖基础功能、边界值、异常场景及流式传输测试，输出测试用例与缺陷分析报告。

## 测试范围
- POST /v1/chat/completions 对话补全接口

## 测试方法
- 功能测试：验证接口基本功能是否符合预期
- 边界值测试：针对输入长度、max_tokens 等临界点进行测试
- 异常场景测试：缺少参数、错误参数、无效 API Key 等
- 等价类划分：将输入数据划分为有效类和无效类，从每类中选取代表值进行测试

## 测试成果
- 设计测试用例：20 条
- 发现缺陷：3 条（BUG-001、BUG-002、BUG-003）
- 输出文档：Bug 报告、测试用例文档、接口文档

## 项目结构
```
deepseek-api-testing/
├── README.md              # 项目说明
├── test-cases/
│   └── test_cases.md      # 20 条测试用例
├── bug-reports/
│   └── bug_report.md      # Bug 报告
└── docs/
    └── api_doc.md         # 接口文档
```

## 测试环境
- 操作系统：Windows
- 测试工具：Postman
- 被测接口：DeepSeek API
- 接口地址：https://api.deepseek.com/v1/chat/completions
