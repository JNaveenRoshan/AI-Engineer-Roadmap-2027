# Glossary

Every AI word in the course, A–Z, with the module where it’s taught.


### A
- **Adapter** — The small set of trained weights you load on top of the base model. <sub>[M11](modules/11-fine-tuning/)</sub>
- **Agent** — An LLM that can call tools in a loop to finish a task, not just reply once. <sub>[M0](modules/00-start-here/)</sub>
- **Agent loop** — Think, act, observe, repeat, until a final answer or a stopping rule. <sub>[M8](modules/08-ai-agents/)</sub>
- **AI engineer** — Builds AI features and products on top of existing models: prompts, RAG, agents, evals, deployment. <sub>[M0](modules/00-start-here/)</sub>
- **API** — A way for one program to ask another for something over the internet. <sub>[M5](modules/05-python-and-apis-for-ai/)</sub>
- **API key** — A secret string that lets your code use a provider's API and bills your account. <sub>[M2](modules/02-large-language-models/)</sub>
- **Architecture diagram** — A picture of the parts of your system and how data flows between them. <sub>[M13](modules/13-finale-and-portfolio/)</sub>
- **Artifact** — A document, code or small app Claude creates in a panel beside the chat. <sub>[M3](modules/03-ai-tools-and-models-you-use-every-day/)</sub>
- **Async** — Code that can wait for slow calls without blocking other work. <sub>[M5](modules/05-python-and-apis-for-ai/)</sub>
- **Attention** — The step where each token weighs how much every other token matters to it. <sub>[M1](modules/01-how-ai-works/)</sub>

### B
- **Base model** — The model before fine-tuning, as downloaded. <sub>[M11](modules/11-fine-tuning/)</sub>
- **BM25** — A classic keyword search score. Good at exact words and codes. <sub>[M7](modules/07-rag/)</sub>
- **Building in public** — Sharing your progress online as you build, so people see your work over time. <sub>[M15](modules/15-where-to-grow-from-here/)</sub>

### C
- **Capstone** — The build at the end of a module that combines everything from it. <sub>[M13](modules/13-finale-and-portfolio/)</sub>
- **Certification** — A paid or free exam that proves you studied a topic, often a cloud provider's. <sub>[M15](modules/15-where-to-grow-from-here/)</sub>
- **Chain of thought** — Asking the model to reason step by step before the final answer. <sub>[M4](modules/04-prompting/)</sub>
- **Chunk** — A small piece of a document, such as one paragraph or section. <sub>[M6](modules/06-embeddings-and-vector-databases/)</sub>
- **Chunk overlap** — Text shared between neighbouring chunks so a rule is not cut in half. <sub>[M7](modules/07-rag/)</sub>
- **CI** — Continuous integration: tests that run automatically on every change. <sub>[M10](modules/10-evals-and-safety/)</sub>
- **CI/CD** — Automatic checks on every change (CI) and automatic release when they pass (CD). <sub>[M12](modules/12-deployment-and-llmops/)</sub>
- **Citation** — The document and page an answer came from, taken from chunk metadata. <sub>[M7](modules/07-rag/)</sub>
- **Client** — The connection inside the host that talks to one MCP server. <sub>[M9](modules/09-mcp/)</sub>
- **Cloud Run** — Google Cloud service that runs your container and scales it with traffic, even down to zero. <sub>[M12](modules/12-deployment-and-llmops/)</sub>
- **Cold start** — The slow first request when a new container has to start up before it can answer. <sub>[M12](modules/12-deployment-and-llmops/)</sub>
- **Concept round** — Questions that check you understand the basics, like tokens, RAG and embeddings. <sub>[M14](modules/14-interview-simulations-role-play/)</sub>
- **Connector** — A link from the assistant to another app like Drive or GitHub, often built on MCP. <sub>[M3](modules/03-ai-tools-and-models-you-use-every-day/)</sub>
- **Container** — A running copy of an image. You can start many from the same image. <sub>[M12](modules/12-deployment-and-llmops/)</sub>
- **Context** — The retrieved chunks you paste into the prompt for the model to use. <sub>[M7](modules/07-rag/)</sub>
- **Context recall** — Did retrieval fetch all the information needed to answer? <sub>[M10](modules/10-evals-and-safety/)</sub>
- **Context window** — The most tokens a model can read at once: prompt, documents and reply together. <sub>[M2](modules/02-large-language-models/)</sub>
- **Cosine similarity** — A score of how close two vectors point. Near 1 = similar meaning. <sub>[M6](modules/06-embeddings-and-vector-databases/)</sub>

### D
- **Deep learning** — Machine learning with neural networks that have many layers. <sub>[M1](modules/01-how-ai-works/)</sub>
- **Demo video** — A short screen recording showing the app solving a real problem. <sub>[M13](modules/13-finale-and-portfolio/)</sub>
- **Dimensions** — How many numbers are in each vector, for example 384 or 768. <sub>[M6](modules/06-embeddings-and-vector-databases/)</sub>

### E
- **Embedding** — A list of numbers that captures the meaning of a piece of text. <sub>[M6](modules/06-embeddings-and-vector-databases/)</sub>
- **Endpoint** — One URL plus method your API answers, like POST /ask. <sub>[M5](modules/05-python-and-apis-for-ai/)</sub>
- **Epoch** — One full pass of training over all your examples. <sub>[M11](modules/11-fine-tuning/)</sub>
- **Eval** — A repeatable test of AI output quality, like a test set of 50 questions with expected answers. <sub>[M0](modules/00-start-here/)</sub>

### F
- **Faithfulness** — Does the answer stick to the retrieved text, with nothing made up? <sub>[M10](modules/10-evals-and-safety/)</sub>
- **FDE** — Forward Deployed Engineer: works with one customer to make the product fit their problem. <sub>[M0](modules/00-start-here/)</sub>
- **Few-shot** — Showing a few worked examples in the prompt before the real task. <sub>[M4](modules/04-prompting/)</sub>
- **Fine-tuning** — Training an existing model more on your own examples to change how it answers. <sub>[M11](modules/11-fine-tuning/)</sub>
- **Function calling** — The model replies with a tool name and JSON arguments instead of plain text. <sub>[M8](modules/08-ai-agents/)</sub>

### G
- **Generative AI** — Models that create new content: text, images, audio, video. <sub>[M1](modules/01-how-ai-works/)</sub>
- **Good first issue** — A GitHub label for tasks that are friendly for new contributors. <sub>[M15](modules/15-where-to-grow-from-here/)</sub>
- **Grounding** — Making the model answer from given sources or search results, ideally with citations. <sub>[M3](modules/03-ai-tools-and-models-you-use-every-day/)</sub>
- **Guardrail** — A check on input or output that blocks or fixes unsafe text. <sub>[M10](modules/10-evals-and-safety/)</sub>

### H
- **Hackathon** — A short event, often 1–2 days, where teams build a working project. <sub>[M15](modules/15-where-to-grow-from-here/)</sub>
- **Hallucination** — A confident answer that is made up or wrong. <sub>[M2](modules/02-large-language-models/)</sub>
- **HNSW** — A popular index that finds near vectors fast by skipping most of them. <sub>[M6](modules/06-embeddings-and-vector-databases/)</sub>
- **Hold-out set** — Examples kept out of training, used only to test the model. <sub>[M11](modules/11-fine-tuning/)</sub>
- **Host** — The AI app the user talks to, like Claude Desktop or an IDE. <sub>[M9](modules/09-mcp/)</sub>
- **Human in the loop** — A person approves important actions before the agent does them. <sub>[M8](modules/08-ai-agents/)</sub>
- **Hybrid search** — Keyword search and vector search together, results merged. <sub>[M7](modules/07-rag/)</sub>

### I
- **Image** — A frozen package of your app and everything it needs. Built once from a Dockerfile. <sub>[M12](modules/12-deployment-and-llmops/)</sub>
- **Impact line** — A CV bullet with what you built, the tools, and a number that shows the result. <sub>[M13](modules/13-finale-and-portfolio/)</sub>
- **Instruct model** — A base model tuned to follow instructions and chat, not just continue text. <sub>[M3](modules/03-ai-tools-and-models-you-use-every-day/)</sub>

### J
- **Job-hunt funnel** — Applications, replies, interviews, offers. Shows which step you need to fix. <sub>[M15](modules/15-where-to-grow-from-here/)</sub>
- **JSON** — A text format for data with keys and values, used by almost every API. <sub>[M5](modules/05-python-and-apis-for-ai/)</sub>
- **JSON schema** — A description of the fields and types a JSON object must have. <sub>[M4](modules/04-prompting/)</sub>
- **JSONL** — A text file with one JSON object per line; the usual training data format. <sub>[M11](modules/11-fine-tuning/)</sub>

### K
- **Knowledge cutoff** — The date the training data ends. The model knows nothing newer unless you give it. <sub>[M2](modules/02-large-language-models/)</sub>

### L
- **Least privilege** — Give each tool only the access it needs, read-only where possible. <sub>[M9](modules/09-mcp/)</sub>
- **Live demo** — A public URL where anyone can try your app right now. <sub>[M13](modules/13-finale-and-portfolio/)</sub>
- **Live problem** — You write or fix code while the interviewer watches. <sub>[M14](modules/14-interview-simulations-role-play/)</sub>
- **LLM** — Large language model: a model trained on lots of text to predict the next word (token). <sub>[M0](modules/00-start-here/)</sub>
- **LLM-as-a-judge** — Using a model with a written rubric to grade another model's answers. <sub>[M10](modules/10-evals-and-safety/)</sub>
- **LLMOps** — Running LLM apps in production: deploy, monitor, control cost and keep quality up. <sub>[M12](modules/12-deployment-and-llmops/)</sub>
- **LoRA** — Low-Rank Adaptation: train a small adapter instead of the whole model. <sub>[M11](modules/11-fine-tuning/)</sub>
- **Loss** — A number for how wrong the model's guesses are. Training tries to make it smaller. <sub>[M1](modules/01-how-ai-works/)</sub>

### M
- **Machine learning** — Software that learns patterns from examples instead of following hand-written rules. <sub>[M1](modules/01-how-ai-works/)</sub>
- **Max steps** — A hard limit on loop turns so the agent cannot run forever. <sub>[M8](modules/08-ai-agents/)</sub>
- **MCP** — Model Context Protocol: a standard way to plug tools and data into AI apps. <sub>[M3](modules/03-ai-tools-and-models-you-use-every-day/)</sub>
- **MCP Inspector** — A test app to list and call a server's tools by hand. <sub>[M9](modules/09-mcp/)</sub>
- **Memory** — What the agent keeps: the chat so far, plus saved facts loaded next run. <sub>[M8](modules/08-ai-agents/)</sub>
- **Metadata** — Extra facts stored with each chunk: document name, page, version, date. <sub>[M7](modules/07-rag/)</sub>
- **ML engineer** — Trains, tunes and serves machine learning models. More maths and data work. <sub>[M0](modules/00-start-here/)</sub>
- **MLOps** — Pipelines, deployment and monitoring that keep models running reliably in production. <sub>[M0](modules/00-start-here/)</sub>
- **Model card** — A page describing a model: size, context window, training data, limits, intended use. <sub>[M3](modules/03-ai-tools-and-models-you-use-every-day/)</sub>
- **Multimodal** — Works with more than text: images, audio or video in or out. <sub>[M3](modules/03-ai-tools-and-models-you-use-every-day/)</sub>

### O
- **Open weights** — A model whose weights you can download and run yourself, like Llama or Qwen. <sub>[M2](modules/02-large-language-models/)</sub>
- **Open-source issue** — A bug or task posted on a public GitHub project that anyone can pick up. <sub>[M15](modules/15-where-to-grow-from-here/)</sub>
- **Orchestrator** — The agent that splits a job and hands parts to worker agents. <sub>[M8](modules/08-ai-agents/)</sub>
- **Overfitting** — Memorising the training examples and doing worse on new ones. <sub>[M11](modules/11-fine-tuning/)</sub>

### P
- **Package** — Code someone else wrote that you install with pip, like fastapi. <sub>[M5](modules/05-python-and-apis-for-ai/)</sub>
- **Parameters** — All the weights of a model. "8B" means about 8 billion of them. <sub>[M1](modules/01-how-ai-works/)</sub>
- **PEFT** — Parameter-efficient fine-tuning: methods like LoRA that train few weights. <sub>[M11](modules/11-fine-tuning/)</sub>
- **Portfolio** — A small set of projects you can show and explain, with links that work. <sub>[M13](modules/13-finale-and-portfolio/)</sub>
- **Project / Gem / GPT** — A custom assistant with saved instructions and files, in Claude, Gemini or ChatGPT. <sub>[M3](modules/03-ai-tools-and-models-you-use-every-day/)</sub>
- **Prompt** — The text you send to an LLM: instructions, context and the question. <sub>[M4](modules/04-prompting/)</sub>
- **Prompt injection** — Hidden instructions in text or documents that try to take over the model. <sub>[M10](modules/10-evals-and-safety/)</sub>
- **Pydantic model** — A class that describes and checks the shape of data. <sub>[M5](modules/05-python-and-apis-for-ai/)</sub>

### Q
- **Query rewriting** — Letting an LLM turn a vague question into a clearer search query. <sub>[M7](modules/07-rag/)</sub>

### R
- **RAG** — Retrieval-augmented generation: find the right text first, then let the model answer from it. <sub>[M0](modules/00-start-here/)</sub>
- **Rate limit** — A cap on how many calls you can make per minute. Breaking it gives a 429 error. <sub>[M5](modules/05-python-and-apis-for-ai/)</sub>
- **README** — The front page of a GitHub repo. Often the only thing a recruiter reads. <sub>[M13](modules/13-finale-and-portfolio/)</sub>
- **Reasoning model** — A model that thinks step by step before answering. Better at hard problems, slower. <sub>[M3](modules/03-ai-tools-and-models-you-use-every-day/)</sub>
- **Recruiter screen** — A short first call to check your interest, background, salary range and notice period. <sub>[M14](modules/14-interview-simulations-role-play/)</sub>
- **Referral** — Someone inside a company recommends you. Often the fastest way to an interview. <sub>[M15](modules/15-where-to-grow-from-here/)</sub>
- **Regression** — Something that used to work breaks after a change. <sub>[M10](modules/10-evals-and-safety/)</sub>
- **Reranker** — A model that reads the question with each chunk and re-sorts them. <sub>[M7](modules/07-rag/)</sub>
- **Resource** — Read-only data the server shares, like a file or a table. <sub>[M9](modules/09-mcp/)</sub>
- **Retrieval** — The search step that fetches the chunks most related to the question. <sub>[M7](modules/07-rag/)</sub>
- **Rollback** — Going back to the last version that worked when a new release causes problems. <sub>[M12](modules/12-deployment-and-llmops/)</sub>
- **Rubric** — The clear rules a judge uses to decide PASS or FAIL. <sub>[M10](modules/10-evals-and-safety/)</sub>

### S
- **Scenario round** — "Here is a problem, what would you do?" questions. Tests how you think. <sub>[M14](modules/14-interview-simulations-role-play/)</sub>
- **SDK** — A library that wraps an API so you call it with normal Python functions. <sub>[M2](modules/02-large-language-models/)</sub>
- **Secret** — A key or password your app needs. Store it in Secret Manager or env vars, never in code. <sub>[M12](modules/12-deployment-and-llmops/)</sub>
- **Semantic search** — Search by meaning instead of exact words. <sub>[M6](modules/06-embeddings-and-vector-databases/)</sub>
- **Server** — A small program that offers tools, resources or prompts over MCP. <sub>[M9](modules/09-mcp/)</sub>
- **STAR** — Situation, Task, Action, Result. A simple shape for telling a real story. <sub>[M14](modules/14-interview-simulations-role-play/)</sub>
- **stdio** — Talking through standard input and output: how local servers connect. <sub>[M9](modules/09-mcp/)</sub>
- **Structured output** — An API feature that forces the reply to match a JSON schema. <sub>[M4](modules/04-prompting/)</sub>
- **System design** — Designing a whole system on a whiteboard: parts, data flow, scale, cost and failures. <sub>[M14](modules/14-interview-simulations-role-play/)</sub>
- **System prompt** — Hidden instructions that set how the assistant behaves in every reply. <sub>[M3](modules/03-ai-tools-and-models-you-use-every-day/)</sub>

### T
- **T-shaped skills** — Broad knowledge across a field plus deep skill in one area. <sub>[M15](modules/15-where-to-grow-from-here/)</sub>
- **Temperature** — Setting from 0 (focused, repeatable) to about 1 (varied, creative). <sub>[M2](modules/02-large-language-models/)</sub>
- **Test set** — Saved questions with expected answers. Also called a golden set. <sub>[M10](modules/10-evals-and-safety/)</sub>
- **Token** — A piece of text the model reads: a word, part of a word or a symbol. About 4 English characters. <sub>[M2](modules/02-large-language-models/)</sub>
- **Tool** — A function your code runs for the model, like search, a calculator or a database write. <sub>[M8](modules/08-ai-agents/)</sub>
- **Tool schema** — The name, description and input types you give the model for each tool. <sub>[M8](modules/08-ai-agents/)</sub>
- **Top-k** — The k best matches a search returns, for example the top 3. <sub>[M6](modules/06-embeddings-and-vector-databases/)</sub>
- **Top-p** — Only sample from the most likely tokens whose probabilities add up to p, e.g. 0.9. <sub>[M2](modules/02-large-language-models/)</sub>
- **Trace / span** — A trace is one full request; spans are the timed steps inside it. <sub>[M12](modules/12-deployment-and-llmops/)</sub>
- **Trade-off** — What you gain and what you give up with a choice, like accuracy vs speed. <sub>[M14](modules/14-interview-simulations-role-play/)</sub>
- **Training data** — The labelled examples a model learns from, e.g. 10,000 emails marked spam or not. <sub>[M1](modules/01-how-ai-works/)</sub>
- **Transformer** — The neural network design behind modern LLMs, built around attention. <sub>[M1](modules/01-how-ai-works/)</sub>

### V
- **Vector** — A list of numbers, like [0.12, -0.40, 0.33]. An embedding is a vector. <sub>[M6](modules/06-embeddings-and-vector-databases/)</sub>
- **Vector database** — A store built to save vectors and find the closest ones fast. <sub>[M6](modules/06-embeddings-and-vector-databases/)</sub>
- **Virtual environment** — A private set of packages for one project (venv). <sub>[M5](modules/05-python-and-apis-for-ai/)</sub>

### W
- **Weight** — A learned number on a connection between neurons. A model has millions to billions. <sub>[M1](modules/01-how-ai-works/)</sub>

### Z
- **Zero-shot** — Asking the model to do a task with no examples. <sub>[M4](modules/04-prompting/)</sub>
