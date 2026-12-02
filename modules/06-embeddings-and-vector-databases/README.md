<img src="../../assets/banners/m06.png" alt="Module 6: Embeddings and vector databases" width="100%">

# Module 6 · Embeddings and vector databases

> **Search by meaning instead of keywords.** An embedding turns text into a list of numbers that captures its meaning. Similar meanings get similar numbers, so you can search by meaning. You build a tiny vector database by hand, then compare Chroma, pgvector, Pinecone and Google Cloud.

📄 **Cheat sheet:** [cheatsheet.pdf](cheatsheet.pdf) — phone-friendly, free to share

## Episodes
| # | Episode | Notes |
|---|---------|-------|
| 30 | What is an embedding? | [open](ep30/) |
| 31 | Similarity search: how AI finds "close" meanings | [open](ep31/) |
| 32 | Build a tiny vector database yourself (50 lines of Python) | [open](ep32/) |
| 33 | Vector databases compared: Chroma, pgvector, Pinecone and Google Cloud, what to use when | [open](ep33/) |
| 34 | Demo: semantic search over a health guideline PDF | [open](ep34/) |

## Key ideas
- **What is an embedding?** (Ep 30) — A list of numbers that stands for the meaning of a piece of text.
- **Cosine similarity** (Ep 31) — Scores how close two vectors point: near 1 = same meaning, near 0 = unrelated.
- **Top-k search** (Ep 31) — Return the k closest chunks, usually 3 to 5, not just the single best one.
- **A tiny vector DB by hand** (Ep 32) — A plain list of vectors, a cosine score for each, and the top 3. About 50 lines.
- **Vector databases compared** (Ep 33) — Same job, different trade-offs: setup effort, speed, cost and lock-in.
- **Semantic search over a PDF** (Ep 34) — Load, chunk, embed, store, query: find the right section even with different words.

## Tools you’ll use
| Tool | What for | Layer |
|---|---|---|
| NumPy + a list | Your own 50-line vector database, to see how it works | by hand |
| sentence-transformers | Free embedding models that run on your laptop | open source |
| Chroma | Simple local vector database, great to start with | open source |
| pgvector | Adds vector search to Postgres | open source |
| Pinecone | Hosted vector database with a free tier | cloud |
| Vector Search (Vertex) | Google Cloud's managed vector search for large scale | cloud |
| Vertex AI embeddings | Google Cloud text embedding models via API | cloud |

## Words you’ll know
**Embedding** · **Vector** · **Dimensions** · **Cosine similarity** · **Top-k** · **Vector database** · **HNSW** · **Chunk** · **Semantic search** — see the [glossary](../../glossary.md).

## Learn more (free)
- [Chroma docs](https://docs.trychroma.com) — Start a local vector database in a few lines
- [pgvector on GitHub](https://github.com/pgvector/pgvector) — Vector search inside Postgres, with clear examples
- [Pinecone Learn](https://www.pinecone.io/learn/) — Plain guides on embeddings, indexes and HNSW
- [Hugging Face Learn](https://huggingface.co/learn) — Free courses on models, including embeddings
- [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) — Short free courses on embeddings and vector search

## Before you move on
- [ ] I can explain an embedding as a list of numbers that holds meaning
- [ ] I can compute cosine similarity and return the top 3 matches
- [ ] I can build a tiny vector database by hand and say why it gets slow
- [ ] I can choose between Chroma, pgvector, Pinecone and Vertex AI
- [ ] I can search a PDF by meaning and get the right page back

---
[← Roadmap](../../README.md) · [Next: Module 7 →](../07-rag/)
