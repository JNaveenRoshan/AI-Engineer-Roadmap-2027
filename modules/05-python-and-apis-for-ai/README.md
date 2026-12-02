<img src="../../assets/banners/m05.png" alt="Module 5: Python and APIs for AI" width="100%">

# Module 5 · Python and APIs for AI

> **Write the Python an AI engineer needs and serve AI as an API.** You need far less Python than you think: lists, dicts, functions, files, JSON and packages. Then FastAPI turns your AI code into an API any app can call. You also see why an LLM alone makes things up.

📄 **Cheat sheet:** [cheatsheet.pdf](cheatsheet.pdf) — phone-friendly, free to share

## Episodes
| # | Episode | Notes |
|---|---------|-------|
| 28 | The Python you actually need as an AI engineer | [open](ep28/) |
| 29 | FastAPI: turn your AI code into an API + Capstone #1 | [open](ep29/) |

## Key ideas
- **Only the Python you need** (Ep 28) — Lists, dicts, functions, files and JSON cover most AI engineering work.
- **Virtual environments** (Ep 28) — A private folder of packages for each project, so versions never clash.
- **Calling an LLM in a loop** (Ep 28) — Read a CSV, call the model for each row, save the labels to a new CSV.
- **FastAPI endpoints** (Ep 29) — A Python function that answers web requests at a URL like /ask.
- **Async calls** (Ep 29) — While one request waits for the LLM, the server handles others.
- **Why v1 needs RAG** (Ep 29) — With no documents, the model answers from memory and can confidently make things up.

## Tools you’ll use
| Tool | What for | Layer |
|---|---|---|
| Python 3 + venv | The language and a private package folder per project | by hand |
| FastAPI | Turns Python functions into a fast, typed web API | open source |
| Pydantic | Checks request and response data shapes | open source |
| Uvicorn | The server that runs your FastAPI app | open source |
| Anthropic / Gemini SDK | Python libraries to call Claude or Gemini | cloud |
| python-dotenv | Loads API keys from a .env file | open source |

## Words you’ll know
**API** · **Endpoint** · **JSON** · **Virtual environment** · **Package** · **Pydantic model** · **Async** · **API key** · **Rate limit** — see the [glossary](../../glossary.md).

## Learn more (free)
- [Python Roadmap](https://roadmap.sh/python) — What to learn in Python, in a sensible order
- [FastAPI tutorial](https://fastapi.tiangolo.com) — One of the friendliest docs around; build an API in minutes
- [The Python Tutorial](https://docs.python.org/3/tutorial/) — Official basics: lists, dicts, functions, files
- [Anthropic API docs](https://docs.anthropic.com) — How to call Claude from Python, with examples
- [Kaggle Learn: Python](https://www.kaggle.com/learn) — Free short Python lessons that run in your browser

## Before you move on
- [ ] I can read a CSV, call an LLM for each row and save the results
- [ ] I can make a venv and keep packages in requirements.txt
- [ ] I keep API keys in .env and out of GitHub
- [ ] I can build a FastAPI /ask endpoint and test it at /docs
- [ ] I can explain why an LLM with no documents makes things up

---
[← Roadmap](../../README.md) · [Next: Module 6 →](../06-embeddings-and-vector-databases/)
