# 深度学习 · 三角色 Agent Skill 项目

> 项目总管文档入口。代码与 Skill 文件由工程师 Agent 编写，本目录维护规划与进度。

## 项目目标

创建一套 **Agent 初始化 Skill**（三个角色、三个 Skill），用于协作完成深度学习学习项目：

| 角色 | Skill | 职责 |
|------|-------|------|
| 项目总管 | **ZGskill** | 规划、进度文档、给工程师写提示词 |
| 工程师 | **GCSskill** | 写代码、建项目、实现功能 |
| 导师 | **DSskill** | 导航、答疑、知识补充 |

架构详情见 [ARCHITECTURE.md](./ARCHITECTURE.md)。

## 角色分工（运行时）

| 参与者 | 职责 |
|--------|------|
| **总管 Agent** | 维护 docs/，派活，不写项目代码 |
| **工程师 Agent** | 按总管提示词编码 |
| **导师 Agent** | 回答学习问题 |
| **你（学生）** | 定需求、验收、最终决策 |

## 文档索引

| 文件 | 用途 |
|------|------|
| [TRIGGERS.md](./TRIGGERS.md) | 触发话术速查 |
| [DESIGN.md](./DESIGN.md) | 三 Skill 设计稿 |
| [COORDINATOR_SPEC.md](./COORDINATOR_SPEC.md) | 总管 · ZGskill |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | 三 Skill 架构与协作流程 |
| [REQUIREMENTS.md](./REQUIREMENTS.md) | 需求收集（待你补充） |
| [PROGRESS.md](./PROGRESS.md) | 阶段进度、阻塞项 |
| [VALIDATION.md](./VALIDATION.md) | Skill 验证用例与预期行为 |
| [EXPORT.md](./EXPORT.md) | 全局导出与多机同步 |
| [AGENT_PROMPTS.md](./AGENT_PROMPTS.md) | 给工程师 Agent 的提示词 |

## 当前状态

**阶段 5 — 导出** · 本机全局 Skill 已就绪

- [x] 阶段 1–4
- [x] 本机导出至 `C:\Users\zjy\.cursor\skills\`
- [ ] 其它电脑同步（见 [EXPORT.md](./EXPORT.md)）

## 快速开始

1. 向总管说明各角色具体需求
2. 总管更新 REQUIREMENTS / ARCHITECTURE / PROGRESS
3. 需求确认后，从 AGENT_PROMPTS.md 复制提示词交给工程师 Agent
