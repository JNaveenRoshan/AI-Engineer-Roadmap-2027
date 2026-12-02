<img src="../../assets/banners/m08.png" alt="Module 8: AI agents" width="100%">

# Module 8 · AI agents

> **Build AI that takes actions with tools, not just answers.** An agent is an LLM in a loop: it picks a tool, your code runs it, and the result goes back to the model until the job is done. You build one from scratch, add memory, try a framework, and give the course project real tools.

📄 **Cheat sheet:** [cheatsheet.pdf](cheatsheet.pdf) — phone-friendly, free to share

## Episodes
| # | Episode | Notes |
|---|---------|-------|
| 43 | What is an AI agent, really? | [open](ep43/) |
| 44 | Function calling and tool use | [open](ep44/) |
| 45 | The agent loop: think, act, observe | [open](ep45/) |
| 46 | Giving agents memory | [open](ep46/) |
| 47 | Agent frameworks compared | [open](ep47/) |
| 48 | Multi-agent systems: when one agent isn't enough | [open](ep48/) |
| 49 | Capstone #3: The course project gets tools (due dates, visit log, referral flag) | [open](ep49/) |

## Key ideas
- **Chatbot vs workflow vs agent** (Ep 43) — A chatbot answers. A workflow follows fixed steps. An agent decides its own next step.
- **Function calling (tool use)** (Ep 44) — You describe tools; the model replies with a tool name and arguments; your code runs it.
- **The loop: think, act, observe** (Ep 45) — Keep calling the model and running its tools until it gives a final answer.
- **Memory** (Ep 46) — Short-term memory is the chat so far. Long-term memory is saved outside and loaded next time.
- **Frameworks vs plain code** (Ep 47) — Write the loop by hand first. Then a framework adds state, retries and tracing for you.
- **Multi-agent systems** (Ep 48) — An orchestrator splits the job and hands parts to worker agents.

## Tools you’ll use
| Tool | What for | Layer |
|---|---|---|
| Plain Python loop | Your own 40-line agent: best way to learn how agents work | by hand |
| LangGraph | Agents as graphs with saved state, retries and human approval | open source |
| Google ADK | Google's Agent Development Kit for building agents in Python | open source |
| smolagents | Small Hugging Face library for simple tool-using agents | open source |
| Vertex AI Agent Engine | Google Cloud service to deploy and run agents for you | cloud |

## Words you’ll know
**Agent** · **Tool** · **Function calling** · **Tool schema** · **Agent loop** · **Max steps** · **Memory** · **Orchestrator** · **Human in the loop** — see the [glossary](../../glossary.md).

## Learn more (free)
- [Building effective agents (Anthropic)](https://www.anthropic.com/research/building-effective-agents) — Workflows vs agents, and when simple is better
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course) — Free course: agent loop, tools and frameworks
- [LangGraph docs](https://langchain-ai.github.io/langgraph/) — Stateful agents with memory and human approval
- [Agent Development Kit (Google)](https://google.github.io/adk-docs/) — Google's open-source agent framework
- [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) — Free short courses on agents and tool use

## Before you move on
- [ ] I can say when a chatbot or workflow is enough and when I need an agent
- [ ] I can define a tool and read the tool-call JSON the model sends
- [ ] I can write an agent loop with a max-steps limit
- [ ] I can add simple long-term memory with a file
- [ ] I can explain what a framework adds over plain code
- [ ] I make a human confirm any action that writes or sends

---
[← Roadmap](../../README.md) · [Next: Module 9 →](../09-mcp/)
