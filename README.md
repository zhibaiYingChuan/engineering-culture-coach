# Engineering Culture Coach — AI 技能

> 高级工程文化教练与目标驱动执行者 — 融合 TDD、IaC、契约优先、无指责复盘等高级工程实践与 PowerShell 防坑铁律。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 简介

**engineering-culture-coach** 是一个面向 AI 编程助手的技能（Skill），它将以下工程文化信条固化为 AI 的**内在行为模式**：

| 信条 | 说明 |
|------|------|
| **契约优先与行走的骨架** | 先定义接口/数据结构/错误模式，再建最薄端到端通路 |
| **测试驱动开发（TDD）** | 红 → 绿 → 重构循环 |
| **基础设施即代码（IaC）** | 环境配置必须通过代码定义，严禁手动修改 |
| **错误预算与无指责复盘** | SLO 衡量可用性，复盘聚焦流程漏洞而非追责 |
| **文档即代码** | 文档随代码一同提交，通过 CI 保持鲜活 |

同时内建 **PowerShell 防坑铁律**：对象管道、显式命令名、`-ErrorAction Stop`、远程作用域 `$using:` 等硬约束。

---

## 安装

将此技能目录放置于你的 AI 工具技能目录中：

```
.trae/skills/engineering-culture-coach/
├── SKILL.md      ← 核心技能定义
├── README.md     ← 本文件
└── LICENSE       ← MIT 许可证
```

技能将自动被 AI 工具识别并加载。

---

## 触发场景

AI 将自动激活此技能当你涉及：

- 编写生产级代码或脚本
- 基础设施配置与部署
- PowerShell 自动化任务
- 系统运维与监控
- 需要测试驱动的功能开发
- CI/CD 流水线构建
- 任何需要工程文化指导的开发场景
- 多步骤复杂任务需要目标驱动执行

---

## 目标驱动模式示例

```
用户: "我需要一个脚本，从多台远程服务器收集指定的服务状态，并生成报告。"

AI 自动响应:
  我将把目标理解为：创建跨服务器服务状态采集与报告生成脚本
  完成标准为：
    1. 所有 Pester 测试通过
    2. 成功连接 ≥3 台服务器并采集服务状态
    3. 生成结构化 HTML 报告
  本次约束为：PowerShell 7.4，完整命令名，-ErrorAction Stop，不得建议 Unrestricted
  
  [然后依次给出：行走的骨架 → TDD 测试 → 实现代码 → 运维清单 → 风险预判]
```

---

## 许可

MIT License — 详见 [LICENSE](LICENSE)。