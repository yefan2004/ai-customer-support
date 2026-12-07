# AI Customer Support System

面向欧美中小型电商企业的 AI 客服系统项目资料库。

> 本仓库只包含项目管理文档。Dify 源码、运行数据、数据库、模型密钥均不在本仓库中。

## 项目目标

六个月内争取获得第一个付费客户；先通过 AI 软件产品获得收入，长期发展为 AI + 机器人系统开发者。当前唯一主线为 **AI Customer Support System**。

## 第一版范围（摘要）

- 企业知识库与基础资料管理
- RAG 智能问答
- 可靠拒答与依据追溯
- 人工接管
- 基础对话记录（支撑功能）
- 基础使用界面
- 客户独立部署能力

明确不包含：自动知识治理/审计报告、自动退款/改单、多 Agent/复杂全渠道、SaaS 多租户与计费。

完整范围见 [PRD.md](PRD.md) 与 [DECISIONS.md](DECISIONS.md) 的 D-011。

## 架构方向

**FastAPI + Dify 混合架构**（D-013）。方向已确认；模块边界、接口定义与技术版本仍待技术预研验证。

## 文档导航

| 文档 | 内容 |
| --- | --- |
| [PROJECT_MASTER.md](PROJECT_MASTER.md) | 项目总纲、目标、商业设定与协作规则 |
| [ROADMAP.md](ROADMAP.md) | 六个月路线与阶段交付物 |
| [PRD.md](PRD.md) | 第一版产品需求与验收指标 |
| [DECISIONS.md](DECISIONS.md) | 已确认决策（D-001～D-014） |
| [PROGRESS.md](PROGRESS.md) | 进度看板、历史记录与唯一下一步 |
| [TECHNICAL_NOTES.md](TECHNICAL_NOTES.md) | 技术学习与实现笔记 |
| [TEST_REPORTS/README.md](TEST_REPORTS/README.md) | 测试报告规范 |
| [DAILY_LOG/README.md](DAILY_LOG/README.md) | 每日工作记录规范 |

## 当前状态（2026-12-07）

- 本机 Dify 1.20.0 已部署并运行。
- 现有知识库 `Ecommerce_Customer_Support_KB` 为 economy 关键词索引（1 个文档、91 个分段），未配置 embedding 模型。
- 现有 Chatflow 仅有 draft 版本；未配置 Dify API Token。
- 本项目尚无自有的 FastAPI 后端代码。

> 以上为 2026-12-07 的只读盘点结果，环境状态可能随后续操作变化；以 `PROGRESS.md` 的最新记录为准。

## 安全说明

本仓库不包含 `.env`、API Key、Token、密码、数据库或 Dify volumes。请勿向本仓库提交任何密钥、凭据或客户数据。

## 下一步

FastAPI ↔ Dify 最小集成验证（见 [PROGRESS.md](PROGRESS.md) 与 [ROADMAP.md](ROADMAP.md)）。
