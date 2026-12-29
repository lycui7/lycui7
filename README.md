# Bote · AI Application Engineer

I build **AI agents** and **identity verification services** in Python and Go. I design the logic that decides when to call a tool, retry an operation, or return a result.

## Selected work

### [TraceBrief](https://github.com/lycui7/tracebrief) · Python, LangGraph, MCP, Ollama

Did a webhook run twice, or did the sender just miss an acknowledgement? I built TraceBrief to show what a delivery log can actually prove.

It matches attempts to a runbook and cites the relevant events. Two optional local agents draft and review a summary. If the citations don’t match, the tool falls back to the original evidence. It also runs offline as a read-only MCP server.

[Try the demo](https://github.com/lycui7/tracebrief#try-it) · [Agent workflow](https://github.com/lycui7/tracebrief/blob/main/src/tracebrief/workflow.py) · [MCP integration test](https://github.com/lycui7/tracebrief/blob/main/tests/test_mcp.py)

### [Agent-Py](https://github.com/lycui7/agent-py) · Python, LangGraph, Chroma

Agent-Py is a command-line project I built to explore tool calling, document Q&A with retrieval-augmented generation (RAG), multi-agent coordination, and route planning through MCP.

In the multi-agent workflow, a supervisor decides whether to send a task to a research agent, ask a coding agent to run a calculation, or return the result. I also wrote tests for tool timeouts, file access boundaries, and conversation memory.

[Agent routing](https://github.com/lycui7/agent-py/blob/main/src/agents/multi_agent.py) · [Retrieval pipeline](https://github.com/lycui7/agent-py/blob/main/src/rag/chain.py) · [Tests](https://github.com/lycui7/agent-py/tree/main/tests)

### Identity verification · Go, Python, Kotlin

I’ve worked on document fraud detection and facial liveness checks across backend APIs, Android, and the web.

- **Document verification.** I integrated vision models into document checks and added country validation so each request follows the appropriate verification flow.
- **Facial liveness.** I separated technical errors from failed liveness checks. A user can retry after a technical interruption, and the web client records a failed check before notifying the calling application.

<details>
<summary>中文简介与项目经历</summary>

### Bote · AI 应用工程师

我主要用 Python 和 Go 开发 AI 智能体与身份核验服务。我的工作包括设计任务调度和异常处理逻辑，让系统能判断何时调用工具、重试操作或返回结果。

**[TraceBrief](https://github.com/lycui7/tracebrief)**

一次回调超时，重试后收到成功响应，对方究竟处理了几次？我做了一个排障助手，用日志和排障手册区分已知事实与待确认的问题。两个本地智能体分别起草和复核摘要，引用与日志不符时只返回原始证据和排查建议。它也可以作为只读 MCP 服务离线运行。

**[Agent-Py](https://github.com/lycui7/agent-py)**

我用 LangGraph 做了一个命令行实验项目，把工具调用、文档检索问答、多智能体协作和基于 MCP 的路线规划放在同一个入口。多智能体模式下，调度器根据任务进度决定继续检索、执行计算或返回结果。我为工具超时、文件访问边界和对话记忆编写了测试。

**身份核验与活体检测**

我参与了证件防伪和人脸活体检测的服务端、Android 与 Web 开发。在证件核验流程中，我接入视觉模型，并增加证件所属国家校验。在 Web 活体流程中，我把技术异常与核验失败分开处理。遇到技术异常，用户可以重试。核验失败时，客户端先记录结果，再通知接入方。

</details>
