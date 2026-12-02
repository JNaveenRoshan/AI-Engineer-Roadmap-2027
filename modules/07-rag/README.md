<img src="../../assets/banners/m07.png" alt="Module 7: RAG" width="100%">

# Module 7 · RAG

> **Make an LLM answer from your own documents, with sources.** RAG means: first find the right pages in your documents, then let the LLM answer using only those pages, and cite them. You build it three ways: by hand in plain Python, with open-source tools, and on Google Cloud.

📄 **Cheat sheet:** [cheatsheet.pdf](cheatsheet.pdf) — phone-friendly, free to share

## Episodes
| # | Episode | Notes |
|---|---------|-------|
| 35 | What is RAG, and why does every company want it? | [open](ep35/) |
| 36 | Chunking: how to split documents | [open](ep36/) |
| 37 | RAG from scratch in 100 lines of Python, no frameworks | [open](ep37/) |
| 38 | Better retrieval: hybrid search and reranking | [open](ep38/) |
| 39 | RAG architectures explained: simple, hybrid, rerank, query rewriting, agentic and graph RAG | [open](ep39/) |
| 40 | How a RAG system fits together: by hand, with open-source tools, or on Google Cloud | [open](ep40/) |
| 41 | Build the RAG pipeline with open-source tools, no cloud (Chroma or Pinecone) | [open](ep41/) |
| 42 | Capstone #2: the same RAG on Google Cloud (Cloud Storage + Vertex AI) | [open](ep42/) |

## Key ideas
- **What is RAG?** (Ep 35) — Retrieval-augmented generation: fetch the right text first, then answer from it.
- **Chunking** (Ep 36) — Split documents into pieces small enough to find, big enough to make sense.
- **RAG by hand in 100 lines** (Ep 37) — Read, chunk, embed, search, build the prompt, answer and cite: six blocks, no framework.
- **Hybrid search + reranking** (Ep 38) — Keywords catch exact terms, vectors catch meaning, a reranker fixes the order.
- **RAG architectures** (Ep 39) — Simple, hybrid + rerank, query rewriting, small-to-big, agentic and graph RAG.
- **Three layers, same pipeline** (Ep 40) — Build the same RAG by hand, with open-source tools, then on Google Cloud.

## Tools you’ll use
| Tool | What for | Layer |
|---|---|---|
| pypdf + a Python list | Read PDFs and run RAG by hand, every step visible | by hand |
| unstructured | Reads messy PDFs, including tables and headings | open source |
| Chroma | Local vector store; runs with Wi-Fi off | open source |
| Pinecone | Hosted vector database with a free tier | cloud |
| Cross-encoder reranker | Open model that re-sorts chunks by true relevance | open source |
| Cloud Storage | Google Cloud bucket that holds your PDFs | cloud |
| Vertex AI RAG Engine | Managed RAG on Google Cloud: ingest, index, retrieve | cloud |
| Gemini on Vertex AI | Google's LLM that writes the final answer | cloud |

## Words you’ll know
**RAG** · **Retrieval** · **Chunk overlap** · **Context** · **Citation** · **BM25** · **Hybrid search** · **Reranker** · **Query rewriting** · **Metadata** — see the [glossary](../../glossary.md).

## Learn more (free)
- [Pinecone Learn](https://www.pinecone.io/learn/) — Clear guides on RAG, chunking, hybrid search and rerankers
- [Chroma docs](https://docs.trychroma.com) — The vector store used in the open-source build
- [Hugging Face Learn](https://huggingface.co/learn) — Free courses, including RAG with open models
- [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) — Free short courses on RAG and advanced retrieval
- [Vertex AI documentation](https://cloud.google.com/vertex-ai/docs) — RAG Engine, Vector Search and Gemini on Google Cloud
- [Anthropic docs](https://docs.anthropic.com) — Prompting with long documents and citations

## Before you move on
- [ ] I can explain RAG as: find the right pages, then answer from them
- [ ] I can chunk a PDF by size, with overlap, and by section
- [ ] I can write RAG by hand in plain Python and cite the page
- [ ] I can add hybrid search and a reranker when exact terms fail
- [ ] I can build the same RAG with open-source tools and on Google Cloud
- [ ] When RAG is wrong, I first check: did it fetch the right page?

---
[← Roadmap](../../README.md) · [Next: Module 8 →](../08-ai-agents/)
