# Hi, I'm Soubhik 👋

**AI Engineer building production voice AI, RAG and agentic systems.**

Getting a model to answer is the easy part. I work on what happens next: when 200 people call at once, when someone tries to talk the agent into something it shouldn't do, and when a customer needs it working on their own data.

Most recently at Hexaware, I built the safety, state and data layers behind a voice AI assistant for 20K+ enterprise users.

[LinkedIn](https://www.linkedin.com/in/sinhasoubhik/) · [Email](mailto:work.soubhiksinha@gmail.com) · Dallas-Fort Worth, TX

## One phone call, and where I spent my time

```mermaid
flowchart LR
    A([Caller]) --> B[Speech to text]
    B --> C[Agent LLM]
    C -->|low risk| F[Text to speech]
    C -->|high-risk action| D{Allow-list +<br/>second LLM}
    D -->|approved| E[Run the tool]
    D -->|anything else| X[Blocked]
    E --> F
    X --> F
    F --> G([Reply])
    C <--> S[(Redis · Postgres · Kafka<br/>call state)]
    B -.-> P[PII redaction]
    P -.-> R[(Stored recording)]

    classDef mine fill:#1f6feb,stroke:#1f6feb,color:#ffffff
    class D,X,S,P mine
```

<sub>Simplified. Blue is what I built.</sub>

| The problem | What I did | What changed |
|---|---|---|
| Callers waited too long for a reply | Moved retrieval off the critical path and rebuilt how call state is stored | p95 latency **3.6s → 1.3s** at 200 concurrent calls (load test) |
| A prompt injection could trigger a real action | An independent LLM checks every high-risk action, and the default answer is no | Every high-risk action is verified before it runs, at **~150 ms** added overhead across 10K+ calls a month |
| Recordings held personal data | Presidio plus custom patterns, run right after transcription | **98% recall** on ~700 recordings |
| Every customer migration was a risk | Runbooks, scripts and row-count checks | **50+ migrations**, zero data loss |

## Things I've built that you can read

**[VidAudit](https://github.com/SoubhikSinha/VidAudit)** · Give it a YouTube ad, get a pass/fail compliance verdict with the exact violations.<br>
Load-testing it on 30 real ads taught me the most: 5 came back `HTTP 200` with no transcript to audit. Now every response reports its own status and per-stage timings, which also showed that about 85% of the wait was one Azure service.<br>
`LangGraph` `Azure OpenAI` `Azure AI Search` `Video Indexer` `OpenTelemetry`

**[Multi-Source GTM Engine](https://github.com/SoubhikSinha/Multi-Source-GTM-Search-Engine)** · Five agents research a company, score their own confidence, and search again when the evidence is weak.<br>
Cuts research from 15 minutes to 2 per company. In a 200-company batch, the first result streams back in about 12 seconds instead of after 20 minutes.<br>
`asyncio` `FastAPI` `SSE` `OpenAI`

**[Hybrid RAG on Elasticsearch](https://github.com/SoubhikSinha/RAG-ElasticSearch-OpenLLM)** · Compare BM25, ELSER, dense and hybrid retrieval side by side on the same question.<br>
40% fewer hallucinated answers than the same setup without retrieval, and it says "I don't know" when the evidence isn't there.<br>
`Elasticsearch` `ELSER` `RRF` `Ollama` `Streamlit`

**Going down to the metal:** a [GPT written from scratch in PyTorch](https://github.com/SoubhikSinha/LLM-from-scratch-using-Python), trained on a single 4 GB GTX 1050, and a [DenseNet + ViT hybrid](https://github.com/SoubhikSinha/Chest-Disease-Detection-Using-Custom-DenseNet-ViT-Architecture) that reads chest X-rays and CT scans ([demo](https://huggingface.co/spaces/AlooBonda/ChestDiseaseDetection)).

## What I've learned shipping this stuff

- **Fail closed.** If the safety check can't say yes, the action doesn't run.
- **`200 OK` is not success.** Measure the answer, not the status code.
- **Find the slow step before fixing anything.** It is often not the model.
- **Ask what the customer is trying to do.** One "it's still processing" request turned out to need a cheaper retrieval path, so I demoed that instead.

## Tools I reach for

**Agents and voice:** LangGraph, LangChain, LiveKit, Deepgram, MCP<br>
**Retrieval and data:** Azure AI Search, Elasticsearch, PostgreSQL, Redis, Kafka<br>
**Shipping:** Python, FastAPI, Docker, Kubernetes (AKS), GitHub Actions, OpenTelemetry, LangSmith<br>
**Models:** PyTorch, Hugging Face, Azure OpenAI, Ollama

---

Open to **AI Engineer** and **Forward Deployed Engineer** roles. If you have an AI demo that has to survive real users, [let's talk](mailto:work.soubhiksinha@gmail.com).
