<img src="../../assets/banners/m11.png" alt="Module 11: Fine-tuning" width="100%">

# Module 11 · Fine-tuning

> **Know when fine-tuning is worth it and how it works.** Fine-tuning trains a model further on your own examples so it changes how it behaves. It is great for style and format, poor for adding facts. You learn when to use it, how LoRA keeps it cheap, and fine-tune a small model in a free notebook.

📄 **Cheat sheet:** [cheatsheet.pdf](cheatsheet.pdf) — phone-friendly, free to share

## Episodes
| # | Episode | Notes |
|---|---------|-------|
| 59 | Prompting vs RAG vs fine-tuning: which one when | [open](ep59/) |
| 60 | How fine-tuning works (LoRA, simply) | [open](ep60/) |
| 61 | Demo: fine-tune a small model | [open](ep61/) |

## Key ideas
- **Prompt vs RAG vs fine-tune** (Ep 59) — Facts go in RAG. Behaviour, style and format go in fine-tuning. Start with the prompt.
- **Training data format** (Ep 60) — Examples of input and the exact output you want, one per line in a JSONL file.
- **LoRA, simply** (Ep 60) — Freeze the big model and train a small add-on called an adapter.
- **Overfitting** (Ep 60) — The model memorises your examples and gets worse on new questions.
- **Fine-tune a small model** (Ep 61) — 200 clean examples, a free Colab GPU, a small open model, then compare before and after.

## Tools you’ll use
| Tool | What for | Layer |
|---|---|---|
| Hand-made JSONL | Write and review your first 200 examples yourself | by hand |
| Hugging Face PEFT | LoRA and other adapter methods for open models | open source |
| Unsloth | Faster, lower-memory fine-tuning; free Colab notebooks | open source |
| Google Colab | Free notebook with a GPU for small training runs | app |
| Vertex AI tuning | Google Cloud's managed tuning for Gemini and open models | cloud |

## Words you’ll know
**Fine-tuning** · **Base model** · **LoRA** · **Adapter** · **JSONL** · **Epoch** · **Overfitting** · **Hold-out set** · **PEFT** — see the [glossary](../../glossary.md).

## Learn more (free)
- [Unsloth docs](https://docs.unsloth.ai) — Beginner guides and free notebooks for LoRA fine-tuning
- [Hugging Face PEFT docs](https://huggingface.co/docs/peft) — How LoRA adapters work and how to use them
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course) — Free course, includes fine-tuning chapters
- [LoRA paper](https://arxiv.org/abs/2106.09685) — The original LoRA idea, for when you want depth
- [Google Colab](https://colab.research.google.com) — Free GPU notebooks to run the demo

## Before you move on
- [ ] I can pick prompting, RAG or fine-tuning for a given problem
- [ ] I can write clean training examples in JSONL
- [ ] I can explain LoRA and why the adapter is so small
- [ ] I can spot overfitting with a hold-out test set
- [ ] I can fine-tune a small model in Colab and compare before and after

---
[← Roadmap](../../README.md) · [Next: Module 12 →](../12-deployment-and-llmops/)
