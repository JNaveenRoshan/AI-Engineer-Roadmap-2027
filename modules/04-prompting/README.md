<img src="../../assets/banners/m04.png" alt="Module 4: Prompting" width="100%">

# Module 4 · Prompting

> **Write prompts that give reliable, structured answers.** A prompt is the instruction you give an LLM. A clear prompt with a role, context, examples and an output format turns random answers into steady, structured ones. By the end you sort questions into topics using only a prompt.

📄 **Cheat sheet:** [cheatsheet.pdf](cheatsheet.pdf) — phone-friendly, free to share

## Episodes
| # | Episode | Notes |
|---|---------|-------|
| 24 | Anatomy of a good prompt | [open](ep24/) |
| 25 | Few-shot examples and step-by-step reasoning | [open](ep25/) |
| 26 | Getting structured JSON out of an LLM | [open](ep26/) |
| 27 | Demo: sort health-worker questions by topic with just a prompt | [open](ep27/) |

## Key ideas
- **Anatomy of a prompt** (Ep 24) — Role, task, context, format, examples and constraints: say who, what, with what, and how.
- **System prompt** (Ep 24) — Standing instructions that apply to every message in the chat.
- **Zero-shot vs few-shot** (Ep 25) — Zero-shot gives no examples. Few-shot shows 2 to 5 worked examples first.
- **Step-by-step reasoning** (Ep 25) — Ask the model to work it out before giving the final answer.
- **Structured JSON output** (Ep 26) — Ask for JSON with fixed fields so your code can read the answer.
- **Classify with only a prompt** (Ep 27) — Fixed labels + a few examples + JSON output = a working classifier, no training.

## Tools you’ll use
| Tool | What for | Layer |
|---|---|---|
| Claude / Gemini apps | Try prompts quickly in a chat window before writing code | app |
| Anthropic Console | Test prompts, system prompts and settings against the API | app |
| Google AI Studio | Try Gemini prompts and get a free API key | cloud |
| Pydantic | Check that the JSON reply has the right fields and types | open source |
| A spreadsheet | Keep 20 test questions and compare prompt versions by hand | by hand |

## Words you’ll know
**Prompt** · **System prompt** · **Zero-shot** · **Few-shot** · **Chain of thought** · **Structured output** · **JSON schema** · **Temperature** · **Hallucination** — see the [glossary](../../glossary.md).

## Learn more (free)
- [Prompt Engineering Roadmap](https://roadmap.sh/prompt-engineering) — Every prompting topic on one page, in order
- [Anthropic docs: prompt engineering](https://docs.anthropic.com) — Clear guides on roles, examples, XML tags and JSON
- [Google AI for developers (Gemini API)](https://ai.google.dev) — Prompting and structured output guides for Gemini
- [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) — Free 1-hour courses, including prompting for developers
- [Prompt Engineering Guide](https://www.promptingguide.ai) — Few-shot, chain of thought and more, with examples

## Before you move on
- [ ] I can rewrite a vague prompt using role, task, context and format
- [ ] I can explain when few-shot examples help and add 3 good ones
- [ ] I know when to ask for step-by-step reasoning and when to skip it
- [ ] I can get JSON out of an LLM and validate it in Python
- [ ] I can build a topic + urgency classifier with only a prompt

---
[← Roadmap](../../README.md) · [Next: Module 5 →](../05-python-and-apis-for-ai/)
