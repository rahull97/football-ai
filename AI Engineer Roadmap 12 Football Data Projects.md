# AI Engineer Roadmap: 12 Football Data Projects

Dec 5, 2026 · @Rahul

## Overview

Twelve projects, all on free football data and free tools, take a Python data engineer to job-ready AI Engineer in about 7–9 months at 10 hours a week. Each project reuses the previous one, so the end result is one football AI platform, not twelve separate demos.

A data engineering background already covers pipelines, storage and data quality. The gaps are building models, building on top of LLMs, and running AI systems reliably. The five phases close those gaps in that order.

| Phase | Projects | Focus | Duration |
| --- | --- | --- | --- |
| 1 | 1–3 | Machine learning foundations | 6–8 weeks |
| 2 | 4–5 | Deep learning | about 6 weeks |
| 3 | 6–8 | LLM applications (core of the job) | about 8 weeks |
| 4 | 9–10 | Agents | about 6 weeks |
| 5 | 11–12 | Production and LLMOps | 4–6 weeks |

Projects 1–7 already make a strong portfolio, so job applications can start once Project 7 is done.

## Working brief for Claude

Claude: when a chat starts with "I'm starting Project N" or shares this doc, read this brief and the project's section, then work this way.

**Who I am.** A Python data engineer (AWS Glue, S3, Lambda, Lake Formation at work) moving into AI Engineering. Strong at data pipelines and SQL; new to ML, deep learning and LLM engineering. I learn best by seeing code run and inspecting what it produces.

**Constraints.** Zero spend: no AWS, no paid APIs. LLMs through the Gemini free tier, Groq or Ollama, behind one OpenAI-compatible client. Data from StatsBomb Open Data. Tools from the Free stack and Learning toolkit sections of this doc.

**How to teach while we build.**

1. Start each project by explaining its core concept in plain terms with a football example, before any code.
2. Build in small steps: one function or cell at a time. I run each step before we move on.
3. After every step, add a "look" step: display the DataFrame, print tensor shapes, plot the output, or open the trace. Name the visual tool from the Learning toolkit that fits.
4. Explain new code line by line the first time a library or pattern appears; after that, only what's new.
5. Wrap key functions in `ipywidgets.interact` so I can change inputs and watch outputs.
6. Show me where to set a debugger breakpoint when logic is non-obvious.
7. Set up the evaluation (test set, baseline number) before tuning anything.
8. End each session with a 3–5 question quiz on what we covered and an update to the project's checkbox in the Progress tracker.

**Don't.** Don't write a whole project in one go. Don't skip explanations for brevity. Don't introduce paid services or AWS.

## Free stack

Everything runs locally or on free tiers. No AWS and no paid APIs.

| Need | Tool | Notes |
| --- | --- | --- |
| Football data | [StatsBomb Open Data](https://github.com/statsbomb/open-data) via `pip install statsbombpy` | Event data for World Cups, Euros, women's leagues and more; about 3,400 events per match |
| Text data | IFAB Laws of the Game PDF, Wikipedia match reports | For RAG and LLM projects |
| Storage and query | Parquet files + DuckDB (optionally dbt-duckdb) | Local lakehouse |
| Public dataset copy | Hugging Face Datasets | Free hosting |
| LLMs | Google Gemini free tier (AI Studio), Groq, Ollama locally | Call all through one OpenAI-compatible client so you can swap providers |
| GPU | Google Colab, Kaggle notebooks | Training and fine-tuning |
| Embeddings and vector DB | sentence-transformers, Chroma or LanceDB | Runs locally |
| Experiment tracking | MLflow | Local server |
| Orchestration | Prefect or Dagster; GitHub Actions cron for schedules | Replaces Lambda and Step Functions |
| Serving and UI | FastAPI, Docker, Streamlit |  |
| Hosting | Hugging Face Spaces, Streamlit Community Cloud | Public demos |
| Observability | Langfuse (self-hosted) or Arize Phoenix | Traces, evals, cost |

OpenAI and Anthropic have no free API tier, and GitHub Models was retired in July 2026, so avoid building around them. Free-tier rate limits change often; check the provider's page before relying on a number.

## Phase 1: Machine learning foundations (6–8 weeks)

### Project 1: Football lakehouse

Turn StatsBomb JSON into partitioned Parquet, add a catalog, and query it with DuckDB. Every later project reads from this.

- **Build:** ingest script, cleaned event/match/player tables, data quality checks, a shot-level feature table.
- **Learn:** event data modelling, partitioning, data quality, feature tables.
- **Done when:** one command rebuilds the lakehouse and 10 sample SQL queries return correct answers.

### Project 2: Expected Goals (xG) model

Predict the probability that a shot becomes a goal from distance, angle, body part and assist type.

- **Build:** logistic regression baseline, then XGBoost; runs tracked in MLflow; a shot map with your xG values.
- **Learn:** classification, class imbalance, ROC-AUC vs. log loss, probability calibration, experiment tracking.
- **Done when:** your model is calibrated and its log loss is compared against StatsBomb's own xG.

### Project 3: Match outcome predictor as a deployed API

Predict win/draw/loss from Elo ratings, rolling xG form and home advantage, and serve it.

- **Build:** time-based train/test split, SHAP explanations, FastAPI service in Docker, tests and CI in GitHub Actions.
- **Learn:** data leakage, feature engineering, explainability, first MLOps loop.
- **Done when:** `docker run` serves predictions with explanations and CI passes on every push.

## Phase 2: Deep learning (about 6 weeks)

### Project 4: Next-event transformer

Treat each match as a sequence of events (pass → carry → shot) and train a small transformer in PyTorch to predict the next action. This is the project that makes LLMs click conceptually.

- **Build:** event tokenizer, attention written from scratch, then the same model with `nn.Transformer`; train on a free Colab or Kaggle GPU.
- **Learn:** embeddings, attention, training loops, overfitting, GPU use.
- **Done when:** the model beats a "most common next event" baseline on held-out matches.

### Project 5: Player and ball detection (optional)

Fine-tune YOLO on a football dataset from Roboflow Universe, add tracking, and draw player positions on a 2D pitch.

- **Build:** fine-tuned detector, tracker, pitch-view video output.
- **Learn:** computer vision, transfer learning, video processing.
- **Done when:** a 30-second clip produces a tracked top-down view of players.

## Phase 3: LLM applications (about 8 weeks)

This phase is the core of the AI Engineer job. Build an evaluation set before tuning anything.

### Project 6: "Ask the data" text-to-SQL analyst

A user asks "Who had the most progressive passes at Euro 2024?" The LLM writes SQL against the lakehouse, runs it, and explains the result.

- **Build:** schema-aware prompt, JSON-schema structured output, SQL validation and read-only guardrails, a 50+ question eval set with known answers.
- **Learn:** prompt engineering, structured outputs, guardrails, evaluation-driven development.
- **Done when:** accuracy on the eval set is measured and improves with each prompt change you keep.

### Project 7: RAG referee bot

Answer questions about the Laws of the Game and real refereeing incidents, citing the rule each answer comes from.

- **Build:** chunking pipeline, local sentence-transformers embeddings, Chroma or LanceDB store, hybrid search (BM25 + vectors), reranking.
- **Learn:** chunking strategies, embeddings, retrieval quality (recall@k), answer faithfulness.
- **Done when:** retrieval recall@5 and answer faithfulness are reported for at least two chunking strategies.

### Project 8: Scouting report generator + fine-tuning

Combine a player's stats with an LLM to write a grounded scouting report, then fine-tune a small open model to write in a house style.

- **Build:** stats-to-report pipeline with hallucination checks against the source numbers; LoRA fine-tune on Colab (Unsloth); side-by-side comparison with prompting alone.
- **Learn:** grounding, fine-tuning datasets, LoRA/QLoRA, when fine-tuning beats prompting.
- **Done when:** every number in a report traces back to the data, and the fine-tuned vs. prompted comparison is written up.

## Phase 4: Agents (about 6 weeks)

### Project 9: Agentic match analyst

One agent answers questions like "Why did Spain beat England in the Euro 2024 final?" by choosing which tools to call.

- **Build:** tools wrapping the SQL analyst (Project 6), xG model (Project 2), RAG bot (Project 7) and a plotting function; the agent loop written by hand first, then rebuilt in LangGraph; football data exposed as an MCP server.
- **Learn:** tool calling, planning, memory, error recovery, MCP.
- **Done when:** the agent completes 20 test questions and you can explain every tool call in its trace.

### Project 10: Multi-agent transfer committee

A scout agent, an analyst agent and a finance agent debate a signing; a human approves the final decision.

- **Build:** role-specific agents, an orchestrator, a human approval step, a cost and latency log per run.
- **Learn:** orchestration patterns, human-in-the-loop design, cost and latency trade-offs.
- **Done when:** a full debate runs end to end and you can show when multiple agents beat a single agent and when they don't.

## Phase 5: Production and LLMOps (4–6 weeks)

### Project 11: Observability and evaluation pipeline

Add the reliability layer that separates AI Engineers from prompt writers to Projects 6–10.

- **Build:** tracing with self-hosted Langfuse or Arize Phoenix; automated evals including LLM-as-judge in GitHub Actions; prompt versioning; response caching; cost and latency dashboards.
- **Learn:** LLM observability, regression testing for prompts, cost control.
- **Done when:** a prompt change that lowers eval accuracy fails the CI build.

### Project 12: Capstone — the full football AI platform

Put everything together as one product with a public demo.

- **Build:** a Prefect or Dagster pipeline, triggered by a GitHub Actions cron, that takes new StatsBomb matches through ingest → DuckDB features → embeddings and updates the Hugging Face dataset and vector index; one FastAPI backend serving the xG model, SQL analyst, RAG bot and agents; a Streamlit UI deployed to Hugging Face Spaces.
- **Learn:** system design, orchestration, incremental loads, deployment.
- **Done when:** the public demo is live, with an architecture diagram, a blog post and a 3-minute video walkthrough.

## Learning toolkit

These free tools make code visible while you build. Set up the core tools once, then add each phase's tools when you reach it.

### Core setup for every project

- **VS Code + Jupyter notebooks:** run one cell at a time and inspect results immediately.
- **Data Wrangler extension (Microsoft, free):** opens any DataFrame as an interactive grid with column stats; clicking to filter or clean writes the pandas code.
- **VS Code debugger:** breakpoints, step line by line, hover to see values; "Debug cell" works in notebooks.
- **`ipywidgets.interact`:** turns any function into sliders, e.g. `interact(xg, distance=(1, 40, 0.5), angle_deg=(1, 90, 1))`. Works around `model.predict_proba` too.
- **Python Tutor (pythontutor.com):** steps through a small snippet and draws every variable and reference.

### Tools by project

| Projects | Tool | What you see |
| --- | --- | --- |
| 1 | DuckDB UI (`duckdb -ui`) | Notebook-style SQL over your Parquet files in the browser |
| 1, 12 | Prefect or Dagster UI | Pipeline as a graph; each step's runs, logs and failures |
| 1 | dbt docs | Lineage graph of table dependencies |
| 2, 3 | MLflow UI | Runs side by side, metric charts, parameters changed |
| 2, 3 | SHAP plots | Which features pushed each prediction up or down |
| 2, 3 | Yellowbrick | Calibration, confusion matrix and ROC plots in one line each |
| 2 | mplsoccer | Shot maps and pass networks on a pitch |
| 4, 5 | `torchinfo.summary(model)` | Every layer with input and output tensor shapes |
| 4, 5 | torchview | Diagram of the model's computation graph |
| 4, 5 | TensorBoard | Live loss curves during training; embedding projector |
| 4, 5 | Netron (netron.app) | Architecture drawing of a saved model file |
| 6–11 | Arize Phoenix or Langfuse | Each LLM call as a tree: exact prompt, retrieved chunks, tool calls, tokens, latency |
| 7 | UMAP + Plotly | RAG chunks as a 2D scatter showing what clusters together |
| 9, 10 | LangGraph Studio | Agent graph; step through runs and edit state mid-run |
| 6–12 | Streamlit, Gradio or Chainlit | A UI to test the app with real questions |
| 3, 12 | FastAPI `/docs` | Interactive API docs to call endpoints from the browser |

### Free concept explorers

- TensorFlow Playground (playground.tensorflow.org): train a small neural net in the browser (before Project 4).
- Transformer Explainer (poloclub.github.io/transformer-explainer): step through GPT-2 token by token (Project 4).
- LLM Visualization (bbycroft.net/llm): 3D walk through every layer of an LLM (Projects 4, 6).
- Embedding Projector (projector.tensorflow.org): explore embeddings in 3D (Project 7).

### The habit

Before writing each new function, add one look step: display the DataFrame, print `tensor.shape`, plot the output, or open the trace. Most AI code bugs come from shapes and data assumed but never checked; from Project 6 on, they hide in the prompt that was actually sent.

## Progress tracker

- [ ] Project 1: Football lakehouse
- [ ] Project 2: Expected Goals (xG) model
- [ ] Project 3: Match outcome predictor API
- [ ] Project 4: Next-event transformer
- [ ] Project 5: Player and ball detection (optional)
- [ ] Project 6: Text-to-SQL analyst
- [ ] Project 7: RAG referee bot
- [ ] Project 8: Scouting report generator + fine-tuning
- [ ] Project 9: Agentic match analyst
- [ ] Project 10: Multi-agent transfer committee
- [ ] Project 11: Observability and evaluation pipeline
- [ ] Project 12: Capstone platform

## Habits for every project

- **Evaluate everything:** each project gets a test set and a baseline number to beat.
- **Write it up:** a README covering the problem, approach, results and what failed.
- **Share it:** a short blog or LinkedIn post at the end of each phase.
- **Stay provider-neutral:** keep LLM calls behind one OpenAI-compatible client so models can be swapped by config.

## Sources

- [StatsBomb Open Data on GitHub](https://github.com/statsbomb/open-data)
- [Hudl StatsBomb: free women's leagues data release](https://www.hudl.com/blog/statsbomb-free-womens-data-wsl-ligaf-bundesliga-seriea-nwsl)
- [Free LLM APIs and local models in 2026 (Masai School)](https://www.masaischool.com/resources/tools/free-llm-apis-for-developers)
- [Which LLM APIs are free in 2026 (Decode the Future)](https://decodethefuture.org/?p=4494)
