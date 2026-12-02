<img src="../../assets/banners/m12.png" alt="Module 12: Deployment and LLMOps" width="100%">

# Module 12 · Deployment and LLMOps

> **Run an AI app in the cloud, cheaply, observably and safely.** A project on your laptop helps nobody. This module packs the app into a Docker container, runs it on Google Cloud Run or your own server, and adds tracing, cost limits and a CI pipeline so bad changes never reach users.

📄 **Cheat sheet:** [cheatsheet.pdf](cheatsheet.pdf) — phone-friendly, free to share

## Episodes
| # | Episode | Notes |
|---|---------|-------|
| 62 | Docker for AI apps: run it anywhere, with or without a cloud | [open](ep62/) |
| 63 | Deploy two ways: Google Cloud Run vs your own server | [open](ep63/) |
| 64 | Cost and latency: making AI apps cheap and fast | [open](ep64/) |
| 65 | Observability: tracing what your LLM is doing | [open](ep65/) |
| 66 | CI/CD for AI apps | [open](ep66/) |
| 67 | Capstone #6: The course project live in the cloud | [open](ep67/) |

## Key ideas
- **Docker: one box, runs anywhere** (Ep 62) — Pack your code, Python version and libraries into one image that runs the same on any machine.
- **Deploy two ways** (Ep 63) — Same container, two homes: Google Cloud Run (managed) or a small Linux server you run yourself.
- **Cost and latency** (Ep 64) — Measure time and money per request first, then cut both with model choice, caching and streaming.
- **Observability and tracing** (Ep 65) — A trace shows every step of one request and how long each step took.
- **CI/CD with evals** (Ep 66) — On every push, a robot runs tests and evals and blocks the change if the score drops.
- **Everything live together** (Ep 67) — The course project running on a phone, on Google Cloud and on your own server, with traces and a cost view.

## Tools you’ll use
| Tool | What for | Layer |
|---|---|---|
| Docker | Builds and runs your app as a container | open source |
| FastAPI + Uvicorn | The web API inside the container | open source |
| Langfuse | Self-hostable tracing, prompt logs and cost tracking for LLM apps | open source |
| GitHub Actions | Runs tests and evals on every push | app |
| Cloud Run | Runs your container on Google Cloud, scales automatically | cloud |
| Artifact Registry | Stores your Docker images on Google Cloud | cloud |
| Secret Manager | Keeps API keys safe and hands them to your app | cloud |
| Cloud Logging + Trace | Logs and request timelines on Google Cloud | cloud |

## Words you’ll know
**Image** · **Container** · **Cloud Run** · **Secret** · **Cold start** · **Trace / span** · **LLMOps** · **CI/CD** · **Rollback** — see the [glossary](../../glossary.md).

## Learn more (free)
- [Docker: Get started](https://docs.docker.com/get-started/) — Official hands-on intro to images and containers
- [Cloud Run documentation](https://cloud.google.com/run/docs) — Deploy a container to Google Cloud in minutes
- [Langfuse docs](https://langfuse.com/docs) — Tracing and cost tracking you can self-host
- [GitHub Actions docs](https://docs.github.com/actions) — Write your first CI workflow
- [MLOps roadmap](https://roadmap.sh/mlops) — See where deployment and monitoring fit
- [Docker roadmap](https://roadmap.sh/docker) — A step-by-step path to learn Docker well

## Before you move on
- [ ] I can write a Dockerfile and run my app with one command
- [ ] I can deploy the same container to Cloud Run and to my own server
- [ ] I keep API keys out of my code and my image
- [ ] I can measure time and cost per request and make both smaller
- [ ] I can trace one request and find the slow step
- [ ] I have a CI check that blocks a change when the eval score drops

---
[← Roadmap](../../README.md) · [Next: Module 13 →](../13-finale-and-portfolio/)
