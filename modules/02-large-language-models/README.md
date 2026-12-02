<img src="../../assets/banners/m02.png" alt="Module 2: Large language models" width="100%">

# Module 2 · Large language models

> **Know what an LLM is, its settings and limits, and call one from your own machine.** What an LLM is, how tokens and context windows work, why answers change with temperature, how to pick a model, and how to call one from Python or run one on your own laptop.

📄 **Cheat sheet:** [cheatsheet.pdf](cheatsheet.pdf) — phone-friendly, free to share

## Episodes
| # | Episode | Notes |
|---|---------|-------|
| 10 | What is an LLM? | [open](ep10/) |
| 11 | Tokens and context windows | [open](ep11/) |
| 12 | Temperature and sampling: why answers change | [open](ep12/) |
| 13 | The model landscape: open vs closed models, and how to choose | [open](ep13/) |
| 14 | Set up your machine: Python, VS Code, Git, an API key, Ollama | [open](ep14/) |
| 15 | Your first LLM API call in Python | [open](ep15/) |
| 16 | Run an LLM on your own laptop with Ollama | [open](ep16/) |

## Key ideas
- **What an LLM is** (Ep 10) — A huge autocomplete trained on lots of text to predict the next token.
- **Tokens and context window** (Ep 11) — Models read tokens (word pieces). The context window is how many fit at once.
- **Temperature and sampling** (Ep 12) — Temperature controls how random the next-token pick is.
- **Open vs closed models** (Ep 13) — Closed: use via someone's API. Open weights: download and run anywhere.
- **Your first API call** (Ep 15) — Install the SDK, put the key in .env, send messages, read the reply and usage.
- **Local models with Ollama** (Ep 16) — Run an open model on your laptop, even with Wi-Fi off.

## Tools you’ll use
| Tool | What for | Layer |
|---|---|---|
| Python + VS Code | Language and editor for every build in the course | by hand |
| Git | Save versions of your code and push to GitHub | by hand |
| Anthropic SDK | Call Claude models from Python | cloud |
| Google AI Studio | Free Gemini API key and a playground to test prompts | cloud |
| Ollama | Download and run open models on your laptop | open source |
| python-dotenv | Load API keys from a .env file | open source |
| Tokenizer page | Paste text and see how it splits into tokens | app |

## Words you’ll know
**Token** · **Context window** · **Knowledge cutoff** · **Temperature** · **Top-p** · **Open weights** · **API key** · **SDK** · **Hallucination** — see the [glossary](../../glossary.md).

## Learn more (free)
- [Anthropic docs](https://docs.anthropic.com) — Messages API, models, tokens and pricing
- [Google AI for developers](https://ai.google.dev) — Gemini API quickstart and AI Studio
- [Ollama](https://ollama.com) — Install and model library for local LLMs
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer) — See tokens and counts for any sentence
- [Hugging Face LLM Course](https://huggingface.co/learn) — Free course on how LLMs and tokenizers work
- [Karpathy: Neural Networks Zero to Hero](https://karpathy.ai/zero-to-hero.html) — Build a GPT from scratch to see tokens inside

## Before you move on
- [ ] I can explain an LLM as next-token prediction at scale
- [ ] I can estimate tokens and cost for a prompt
- [ ] I know when to use low vs high temperature
- [ ] I can compare an open and a closed model on cost, speed and privacy
- [ ] I made an API call from Python with my key safe in .env
- [ ] I ran a model offline with Ollama

---
[← Roadmap](../../README.md) · [Next: Module 3 →](../03-ai-tools-and-models-you-use-every-day/)
