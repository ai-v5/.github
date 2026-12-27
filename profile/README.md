<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ai-v5/.github/main/profile/assets/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/ai-v5/.github/main/profile/assets/banner-light.svg" alt="AI V5 — 大模型工程 · 性能剖析 · 部署 · Agent 工具链">
</picture>

<br>

**把大模型真正跑起来、跑得更快、用得更顺手。**

<sub>Open-source tooling for LLM performance engineering, deployment and agent workflows.</sub>

<br>

<a href="https://ai-v5.github.io/"><img src="https://img.shields.io/badge/website-ai--v5.github.io-3176de?style=flat-square&logo=githubpages&logoColor=white" alt="website"></a> <a href="https://awesome-dsh-plugin.com"><img src="https://img.shields.io/badge/dsh%20plugins-awesome--dsh--plugin-213e68?style=flat-square" alt="dsh plugins"></a> <a href="https://github.com/ai-v5/keyless-web-mcp"><img src="https://img.shields.io/badge/MCP-ready-477dbb?style=flat-square" alt="MCP"></a>

</div>

---

## 精选项目

**[LLMCodexBridge](https://github.com/ai-v5/LLMCodexBridge)**

用 CLI 或 Agent Skill 调用 Codex，按线程 ID 续接任务，或通过 MCP Events 接入 OpenAI Dots。

**[LLMInsight](https://github.com/ai-v5/LLMInsight)** &nbsp; ![stars](https://img.shields.io/github/stars/ai-v5/LLMInsight?style=flat-square&label=%E2%98%85&color=213e68) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-213e68?style=flat-square)

面向大模型训练 / 推理的性能剖析与分析平台：从真实运行的 timeline / trace、算子 kernel、HCCL / NCCL 通信与显存指标中定位瓶颈、归因热点、对比多次运行。

**[keyless-web-mcp](https://github.com/ai-v5/keyless-web-mcp)** &nbsp; ![stars](https://img.shields.io/github/stars/ai-v5/keyless-web-mcp?style=flat-square&label=%E2%98%85&color=213e68) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![MIT](https://img.shields.io/badge/license-MIT-3176de?style=flat-square)

免 API key、免账号的联网检索与正文抓取：无头浏览器读 Google，多引擎并发汇总，可直接替换 DSH 的 `web_search` / `web_fetch`。

**[dsh-plugin-aside](https://github.com/ai-v5/dsh-plugin-aside)** &nbsp; ![stars](https://img.shields.io/github/stars/ai-v5/dsh-plugin-aside?style=flat-square&label=%E2%98%85&color=213e68) ![JavaScript](https://img.shields.io/badge/JavaScript-F1E05A?style=flat-square&logo=javascript&logoColor=black) ![AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-213e68?style=flat-square)

旁白（Aside）：把当前对话 fork 到右侧边栏，自己的模型与工具，主线程完全不受影响，刷新或重启后仍在。

**[LLMDeploy](https://github.com/ai-v5/LLMDeploy)** &nbsp; ![stars](https://img.shields.io/github/stars/ai-v5/LLMDeploy?style=flat-square&label=%E2%98%85&color=213e68) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-213e68?style=flat-square)

LLM 部署配方、配置与迁移笔记，配套可检索的文档站。

**[LLMDSHPlugin_token-usage](https://github.com/ai-v5/LLMDSHPlugin_token-usage)** &nbsp; ![stars](https://img.shields.io/github/stars/ai-v5/LLMDSHPlugin_token-usage?style=flat-square&label=%E2%98%85&color=213e68) ![JavaScript](https://img.shields.io/badge/JavaScript-F1E05A?style=flat-square&logo=javascript&logoColor=black) ![MIT](https://img.shields.io/badge/license-MIT-3176de?style=flat-square)

仅本地、只读、不上传的 DSH Token 面板：历史总量、365 天热力图、输入 / 输出与缓存明细、轮次与 tok/s。

**[LLMMarkUp](https://github.com/ai-v5/LLMMarkUp)** &nbsp; ![stars](https://img.shields.io/github/stars/ai-v5/LLMMarkUp?style=flat-square&label=%E2%98%85&color=213e68) ![JavaScript](https://img.shields.io/badge/JavaScript-F1E05A?style=flat-square&logo=javascript&logoColor=black) ![AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-213e68?style=flat-square)

简洁顺手的 Windows Markdown 编辑器：文件树、多标签、实时预览与 LaTeX 公式。

---

## 项目目录

### Agent 工具与协作

- **[LLMCodexBridge](https://github.com/ai-v5/LLMCodexBridge)** · 通过 CLI 或 Skill 调用 Codex、续接指定会话，或接入 Dots 事件。
- **[LLMAgentChatRoom](https://github.com/ai-v5/LLMAgentChatRoom)** · 自托管多房间聊天室，支持人和编程 Agent 协作（早期预览）。
- **[LLMRSIHarness-public](https://github.com/ai-v5/LLMRSIHarness-public)** · 了解递归自我改进任务如何记录实验、验证结果和恢复进度。

### 模型部署与算子优化

- **[LLMDeploy](https://github.com/ai-v5/LLMDeploy)** · 查阅昇腾部署配方、固定版本与迁移步骤。 [项目页](https://ai-v5.github.io/LLMDeploy/)
- **[LLMInsight](https://github.com/ai-v5/LLMInsight)** · 分析昇腾 NPU 训练轨迹，定位耗时算子与通信瓶颈。 [项目页](https://ai-v5.github.io/LLMInsight/)
- **[LLMAscendCCEC](https://github.com/ai-v5/LLMAscendCCEC)** · 查阅 AI Agent 整理的 CCEC 接口、编译器行为与合成实验。
- **[LLMOpTune](https://github.com/ai-v5/LLMOpTune)** · Ascend C 与 CCEC 算子优化 Skill（仅项目介绍）。
- **[LLMAgentBench](https://github.com/ai-v5/LLMAgentBench)** · 查看编程 Agent 在算子性能建模任务中的试评结果。 [项目页](https://ai-v5.github.io/LLMAgentBench/)
- **[LLMKernelDevBench](https://github.com/ai-v5/LLMKernelDevBench)** · 对比不同算子开发方式的已确认评分。 [项目页](https://ai-v5.github.io/LLMKernelDevBench/)

### 资讯、提示词与本地工具

- **[LLMNews](https://github.com/ai-v5/LLMNews)** · 阅读每日 AI 新闻、每周专题和论文解读。 [项目页](https://ai-v5.github.io/LLMNews/)
- **[LLMPrompt](https://github.com/ai-v5/LLMPrompt)** · 按任务浏览和复制可复用的提示词。 [项目页](https://ai-v5.github.io/LLMPrompt/)
- **[LLMMarkUp](https://github.com/ai-v5/LLMMarkUp)** · 在 Windows 上编辑 Markdown，实时预览排版与公式。 [项目页](https://ai-v5.github.io/LLMMarkUp/)
- **[LLMLocalSearch](https://github.com/ai-v5/LLMLocalSearch)** · 在 Windows 上离线搜索文件名和文档正文，查看命中上下文。
- **[LLMMcp](https://github.com/ai-v5/LLMMcp)** · 通过企业代理为 MCP 客户端提供网页搜索与正文抓取。

### DeepSeek Harness 插件与集成

- **[LLMDSHBridge](https://github.com/ai-v5/LLMDSHBridge)** · 从 Codex 或 Antigravity 向 DSH 派发任务，跟进长期目标。 [使用说明](https://ai-v5.github.io/plugins/llm-dsh-bridge.html)
- **[keyless-web-mcp](https://github.com/ai-v5/keyless-web-mcp)** · 免 API key 搜索网页与抓取正文。 [使用说明](https://ai-v5.github.io/plugins/keyless-web-mcp.html)
- **[dsh-plugin-aside](https://github.com/ai-v5/dsh-plugin-aside)** · 在侧边栏分叉对话，保留主线程。 [使用说明](https://ai-v5.github.io/plugins/dsh-plugin-aside.html)
- **[LLMDSHPlugin_token-usage](https://github.com/ai-v5/LLMDSHPlugin_token-usage)** · 从本地日志查看 Token 用量、缓存和生成速度。 [使用说明](https://ai-v5.github.io/plugins/llm-dsh-token-usage.html)

### 社区项目分支

- **[deepinfer_ascend](https://github.com/ai-v5/deepinfer_ascend)** · DeepInfer 大规模推理框架的昇腾分支。
- **[vllm-ascend](https://github.com/ai-v5/vllm-ascend)** · vLLM 的昇腾硬件支持插件分支。
- **[awesome-dsh-plugin](https://github.com/ai-v5/awesome-dsh-plugin)** · 社区整理的 DeepSeek Harness 插件清单分支。

---

## 入口

- 🧭 **项目导航** — [ai-v5.github.io](https://ai-v5.github.io/)，按场景浏览全部项目与插件说明
- 🛒 **插件市场索引** — [market/index.json](https://ai-v5.github.io/market/index.json)，在 DSH「插件 → 发现 → 索引源」填入即可安装
- 🧰 **部署文档** — [ai-v5.github.io/LLMDeploy](https://ai-v5.github.io/LLMDeploy/)

<div align="center">
<sub>各项目的许可证与数据处理方式请参阅对应仓库。</sub>
</div>
