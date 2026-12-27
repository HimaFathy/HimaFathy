# Hi, I'm Ebrahim Fathy

AI engineering student in Egypt. I build open-source data engineering, GenAI and MLOps tools, all with free and open-source software.

## Featured projects

### [nile-tashkeel](https://github.com/HimaFathy/nile-tashkeel)
Arabic diacritization from scratch: a CPU backoff tagger that restores the short
vowels and case endings Arabic leaves out. 17.78% diacritic error rate on Tashkeela
against a 56.51% baseline, with the ablation, the context attribution and all 33,268
wrong marks classified in the repo. The README puts the gap to published neural work
in the same table as its own number.

### [nile-drift-agent](https://github.com/HimaFathy/nile-drift-agent)
A repair agent for drifted CSV loads that refuses to guess. It profiles a file
against a table contract, repairs only what it can verify, and escalates the rest.
Across 34 injected drift scenarios it repairs every recoverable case exactly and
escalates every unrecoverable one, with **zero** tables reported as repaired that
were wrong - the number the harness exists to keep at zero.

### [nile-llm-gateway](https://github.com/HimaFathy/nile-llm-gateway)
Provider-fronting gateway for OpenAI-compatible chat completions: exact-match cache,
request coalescing, retries that respect the provider's backpressure, circuit breaker,
per-client rate limiting, load shedding and graceful drain. Adds 2.7 ms at p95 over a
direct call, 0.95 cache hit rate on repeat traffic, and loses no request in a scripted
429 storm.

### [nile-lakehouse](https://github.com/HimaFathy/nile-lakehouse)
End-to-end medallion lakehouse (bronze / silver / gold) over NYC taxi data.
Python, Polars, DuckDB, dbt Core with data tests, Streamlit dashboard, GitHub Actions CI.

### [arabic-rag-platform](https://github.com/HimaFathy/arabic-rag-platform)
Production-shaped RAG platform for Arabic documents: Arabic-aware chunking,
multilingual embeddings, Qdrant vector store, pluggable free LLMs (Groq / Ollama),
offline evaluation harness, FastAPI.

### [mlops-arabic-nlp](https://github.com/HimaFathy/mlops-arabic-nlp)
MLOps pipeline for an Egyptian Arabic dialect classifier: MLflow-tracked training,
FastAPI serving, PSI drift monitoring, CI/CD with GitHub Actions.

### [nileflow](https://github.com/HimaFathy/nileflow)
Durable local DAG job engine on one SQLite file: fenced worker leases, retries,
crash recovery proven with real killed processes, HTTP API and Prometheus metrics.

### [nile-cdc](https://github.com/HimaFathy/nile-cdc)
Transactional outbox replication with atomic checkpoints, crash recovery,
tombstones and reconciliation. Synthetic data, not a production CDC claim.

### [nile-features](https://github.com/HimaFathy/nile-features)
Point-in-time feature retrieval: late corrections, availability clocks, TTL,
frozen snapshots and leakage diagnostics.

### [nile-eval](https://github.com/HimaFathy/nile-eval)
Paired binary-model release diagnostics: split validation, abstention coverage,
declared slices and approximate bootstrap intervals.
## Toolbox

`Python` `SQL` `dbt` `DuckDB` `Polars` `FastAPI` `Qdrant` `MLflow` `scikit-learn` `Docker` `GitHub Actions`

Everything I ship is real, tested code. Feedback and contributions are welcome.
