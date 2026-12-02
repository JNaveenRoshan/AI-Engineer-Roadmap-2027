<img src="../../assets/banners/m10.png" alt="Module 10: Evals and safety" width="100%">

# Module 10 · Evals and safety

> **Prove your AI app works and keep it safe.** An eval is a repeatable test for an AI app: fixed questions, a way to score answers, and a number you can compare after every change. You write your own judge first, then use RAGAS and DeepEval, then add guardrails against unsafe answers and prompt injection.

📄 **Cheat sheet:** [cheatsheet.pdf](cheatsheet.pdf) — phone-friendly, free to share

## Episodes
| # | Episode | Notes |
|---|---------|-------|
| 54 | Why AI apps need evals | [open](ep54/) |
| 55 | Test sets and LLM-as-a-judge: write your own judge first | [open](ep55/) |
| 56 | Measure your RAG with RAGAS and DeepEval | [open](ep56/) |
| 57 | Guardrails and prompt injection | [open](ep57/) |
| 58 | Capstone #5: an eval and safety suite for the course project (RAGAS + DeepEval + guardrails) | [open](ep58/) |

## Key ideas
- **Why evals: vibes vs numbers** (Ep 54) — Trying 3 questions by hand is not a test. A fixed test set catches what breaks.
- **Test sets (golden sets)** (Ep 55) — A saved list of questions with expected answers, including hard and tricky ones.
- **Write your own judge first** (Ep 55) — An LLM-as-a-judge grades answers with a rubric you wrote. Build it by hand first.
- **RAGAS: score your RAG** (Ep 56) — Four metrics that tell you if retrieval or the answer is the weak part.
- **DeepEval: evals as tests** (Ep 56) — Write the same checks as pytest-style tests that run on every change.
- **Guardrails and prompt injection** (Ep 57) — Check what goes in and what comes out. Treat documents as data, never as orders.

## Tools you’ll use
| Tool | What for | Layer |
|---|---|---|
| Your own judge prompt | A rubric and a loop in Python: learn what "good" means first | by hand |
| RAGAS | RAG metrics: faithfulness, relevancy, context precision and recall | open source |
| DeepEval | LLM evals written as pytest-style tests for local runs and CI | open source |
| pytest + CI | Run the eval tests automatically on every change | open source |
| Vertex AI evaluation | Google Cloud's managed Gen AI evaluation service | cloud |

## Words you’ll know
**Eval** · **Test set** · **Regression** · **LLM-as-a-judge** · **Rubric** · **Faithfulness** · **Context recall** · **Guardrail** · **Prompt injection** · **CI** — see the [glossary](../../glossary.md).

## Learn more (free)
- [Your AI Product Needs Evals (Hamel Husain)](https://hamel.dev/blog/posts/evals/) — Why and how to build evals, in practical steps
- [RAGAS docs](https://docs.ragas.io) — What each RAG metric means and how to run it
- [DeepEval docs](https://deepeval.com) — Write LLM tests and run them in CI
- [OWASP GenAI Security Project](https://genai.owasp.org) — Top 10 LLM risks, starting with prompt injection
- [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) — Free short courses on evaluating LLM apps

## Before you move on
- [ ] I can build a test set of 30 questions, including tricky ones
- [ ] I can write a judge prompt and rubric by hand and check it
- [ ] I can explain the four RAGAS metrics in plain words
- [ ] I can turn a weak metric into a DeepEval test that runs on change
- [ ] I can show a prompt injection and block it with a guardrail
- [ ] My app says "refer" instead of guessing when unsure

---
[← Roadmap](../../README.md) · [Next: Module 11 →](../11-fine-tuning/)
