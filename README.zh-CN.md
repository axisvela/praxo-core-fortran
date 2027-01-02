# PRAXO-CORE Fortran 框架实现（中文）

[English README](README.md)

PRAXO-CORE（praxo-core、praxocore）是一个可嵌入、MIT 许可的 Agent 执行框架，提供工具调用、Policy、人工审批、checkpoint、事件与流式等能力。本仓库是 `Fortran` 框架实现的镜像/分发仓库，规范源码位于 [axisvela/praxo-core](https://github.com/axisvela/praxo-core)。

## 概览

| 项目 | 值 |
| --- | --- |
| 包名 | `praxo-core-fortran` |
| 注册表 | Source / CMake |
| 构建 | Source build (see README) |
| 当前源码版本 | `0.25.0` |
| 注册表发布 | 未发布 |
| 发布状态 | source-only; source tag fortran/v0.25.0 pushed; Source Release published |
| 规范源码标签 | [`fortran/v0.25.0`](https://github.com/axisvela/praxo-core/tree/fortran/v0.25.0) |
| 层级 | Core |
| 契约 | `SPEC_VERSION` `0.5.0` |
| 文档 | [中文文档](https://axisvela.github.io/praxo-core/zh-CN/languages/fortran/) / [English](https://axisvela.github.io/praxo-core/languages/fortran/) |
| 许可证 | MIT |

## 快速开始

当前没有可用的注册表安装包。请参考[规范源码中的构建说明](https://github.com/axisvela/praxo-core/blob/main/language/fortran/README.md)。

更多安装、构建和验证命令见[中文语言文档](https://axisvela.github.io/praxo-core/zh-CN/languages/fortran/)与英文 [`language/fortran/README.md`](https://github.com/axisvela/praxo-core/blob/main/language/fortran/README.md)。

## 能力范围

| 能力 | 状态 | 说明 |
| --- | --- | --- |
| OpenAI-compatible model | native (transport seam) | `openai_compatible`; caller supplies HTTP transport; `generate_stream` reassembles SSE content, tool calls, usage, and finish reason; `chunk_transport` with `openai_chunk_transport` adds interruptible chunked delivery and incremental delta callbacks |
| Anthropic model | native (transport seam) | `anthropic_compatible`; caller supplies HTTP transport; `generate_stream` reassembles Anthropic SSE |
| Gemini model | native (transport seam) | `gemini_compatible`; caller supplies HTTP transport; `generate_stream` reassembles Gemini SSE |
| MCP client | native (transport seam) | `mcp_client`; caller supplies transport |
| Harmovela sink | native (transport seam) | `harmovela`; caller supplies HTTP transport |
| OpenTelemetry sink | native (transport seam) | `otel_sink` and `otel_metrics`; caller supplies transport |
| Subagent delegation | native (governed) | `praxo_contract04_delegation` and `praxo_contract04_delegation_agent` (serial admission/task execution) |
| Retriever | native | `document`, `retriever`, `retrieve_documents` |

## 示例与教程

- [示例目录](language/fortran/examples)
- [场景教程](language/fortran/Tutorial)
- [参考应用](language/fortran/application)
- [教程计划（中文）](https://axisvela.github.io/praxo-core/zh-CN/getting-started/tutorial-plan/)
- [100 个候选 Agent 场景（中文）](https://axisvela.github.io/praxo-core/zh-CN/getting-started/agent-scenarios/)
- [教程目录（中文）](https://axisvela.github.io/praxo-core/zh-CN/getting-started/tutorial-catalog/)

## 边界与限制

参考应用源码不等于端到端应用组合验收；请按各 README 声明的范围和证据理解。PRAXO-CORE 不是托管模型、工作流引擎、身份提供商或安全控制器，不能据此推断 exactly-once 执行、完整沙箱隔离、生产安全认证、真实 Provider 行为或物理安全。

## 社区与链接

- X: <https://x.com/axisvela>
- 微博: <https://weibo.com/u/1936025761>
- LinkedIn: <https://www.linkedin.com/company/axisvela/>
- Facebook: <https://www.facebook.com/profile.php?id=61596905732406>
- YouTube: <https://www.youtube.com/@axisvela>
- Discord: <https://discord.com/channels/1575163993767809064/1575164343148875977>
- GitHub Discussions: <https://github.com/axisvela/praxo-core/discussions>
- GitHub Issues: <https://github.com/axisvela/praxo-core/issues>
- 文档: <https://axisvela.github.io/praxo-core/>
- 中文文档: <https://axisvela.github.io/praxo-core/zh-CN/>
- Architect: <https://axisvela.architect.pub>

## 仓库布局

- `language/fortran/`：实现源码、测试、API 快照和示例
- `spec/`：共享契约、向量和 parity 清单
- `LICENSE`：MIT 许可证

## 规范源码与镜像说明

- 规范源码：https://github.com/axisvela/praxo-core/tree/main/language/fortran
- 镜像仓库：https://github.com/axisvela/praxo-core-fortran
- 发布索引：https://axisvela.github.io/praxo-core/languages/registry-status/

本仓库是规范 Fortran 源码的发现镜像。monorepo 仍是真源和发布工作流来源；本仓库 `main` 跟踪当前源码而非发布快照，源码标签指向规范 monorepo，同步分支不会发布镜像标签或注册表包。

MIT 许可证。
