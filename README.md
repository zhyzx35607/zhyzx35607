# zhyzx35607

让工具更简单，让系统更可验证。

Local-first developer tools & AI engineering infrastructure.

---

## Local-First Developer Tools

关注本地运行、清晰的工作流，以及开发者对自身数据的控制。

| Project | Language | Focus |
| :--- | :---: | :--- |
| [**`mockdock`**](https://github.com/zhyzx35607/mockdock) | `Python` | 从 OpenAPI 定义启动可交互的模拟 API，检查请求、模拟异常并快速验证客户端集成。 |
| [**`branchdock`**](https://github.com/zhyzx35607/branchdock) | `Go` | 本地优先的 Git 多工作区管理台：快速创建分支工作区、查看改动与合并状态，让并行开发不再反复切换分支。 |
| [**`spacehound`**](https://github.com/zhyzx35607/spacehound) | `Rust` | 本地优先的磁盘空间分析与重复文件清理工具，安全找出大文件、重复内容和可回收空间 |

## AI Engineering Infrastructure

关注模型接入、运行时行为与可验证的工程实践。

| Project | Language | Focus |
| :--- | :---: | :--- |
| [**`llm-router-gateway`**](https://github.com/zhyzx35607/llm-router-gateway) | `Go` | 轻量多模型 API 路由网关：兼容 OpenAI/Anthropic/Gemini、多 Key 池、SSE 无限重试与用量成本监控 |
| [**`OmniAgent-OS`**](https://github.com/zhyzx35607/OmniAgent-OS) | `Python` | 开源多智能体编排与回放平台：支持有向图工作流、断点续跑、参数编辑重跑与结果对比评审 |

## In Development

正在完善核心工作流、边界测试与交付体验的项目：

- [**`sqlite-scout`**](https://github.com/zhyzx35607/sqlite-scout) — 本地优先的 SQLite 数据探索工作台：支持表结构浏览、安全 SQL 查询、执行计划查看与 CSV/JSON 一键导出
- [**`logloom`**](https://github.com/zhyzx35607/logloom) — 本地优先的日志搜索与排查工作台，一条命令打开大日志、JSONL 和实时输出并快速定位异常。

## Systems & Experiments

- [**`ManiaForge-Engine`**](https://github.com/zhyzx35607/ManiaForge-Engine) — 开源 Rust+Python+WASM osu!mania 谱面引擎：支持谱面解析、难度/PP 计算、节奏量化与本地曲库管理

---

## Engineering Notes

- Prefer local execution when practical.
- Design for failure and recovery.
- Make behavior reproducible.
- Keep the default path simple.

[Explore all public repositories →](https://github.com/zhyzx35607?tab=repositories)
