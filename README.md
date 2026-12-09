# Maksim Lyara

**ML / AI Systems Engineer** - 3 years of full-time production experience across multi-agent LLM platforms, hybrid RAG, and mathematical optimization systems (JSC Akrikhin, ex-Mars).
M.Sc. in Artificial Intelligence & Behavioral Economics at **ITMO University** (Merit Portfolio Competition Winner).

**Contacts:** Moscow, Russia | [LinkedIn](https://www.linkedin.com/in/maksim-lyara-4b6441319/) | [maks.lyara@gmail.com](mailto:maks.lyara@gmail.com) | [Telegram (@maxlyara1)](https://t.me/maxlyara1)
**CV (PDF):** [English CV (PDF)](https://github.com/maxlyara1/CV/blob/main/Lyara_MLE_CV_EN.pdf) | [Russian CV (PDF)](https://github.com/maxlyara1/CV/blob/main/Lyara_MLE_CV.pdf)

## Selected Production & R&D Impact

| System | Architecture | Verified Outcome |
| :--- | :--- | :--- |
| **Multimodal Decks & Embedded CRM Assistant** *(JSC Akrikhin)* | FastAPI, LangGraph, MCP, ClickHouse live commercial marts, LibreOffice + VLM slide self-audit, nightly Qdrant RAG over 366 official drug instructions | **13 domain AI agents** in production, VLM-audited PPTX/PDF/HTML decks used **unedited at company-wide webinars** and training, embedded CRM assistant (**0.92 recall@8**) |
| **Manufacturing & Quality AI Suite (4 Agents)** *(JSC Akrikhin)* | Qdrant (payload indexing), Qwen3-Embedding, BM25, Cross-Encoder, Docling, EasyOCR, AST-validated Text-to-SQL (sqlglot) across ~2,600 SOP versions (225k chunks), 625 scanned policies, and 6 quality marts | **98.5% QA accuracy** (64/65 benchmark), filtered hybrid search cut from 40-60s timeouts to **0.12s (>300x, 0 timeouts)** |
| **Real-Time AI Platform Impact Telemetry & Benchmarks** *(JSC Akrikhin)* | Kafka CDC (Debezium) -> ClickHouse real-time adoption and time-savings telemetry, automated weekly LLM executive insights, LLM-as-a-Judge QA, reproducible multi-model evaluation harness | Real-time employee time-savings tracking across the agent suite, plus reproducible benchmarks of **5 enterprise LLMs** on the 2.6k-doc SOP corpus and **9 ASR models** |
| **Safety Stock Optimization & Retail Price Intelligence** *(JSC Akrikhin)* | Airflow 3, python-mip/CBC, calibrated CatBoost, SHAP across 195 SKUs (10 monthly cycles), plus daily price ingestion across 75 cities and 58 pharmacy chains (direct APIs, Playwright, 200+ normalized dosages, 20-source daily digests) | CFO-defended methodology for 2027 planning: **-24% stockout incidents** (5.9% vs. 7.7%) at **-15% inventory value** across 2,081 decisions ([Global CIO Project of the Year 2026](https://globalcio.ru/projectoftheyear/list/62050/)), **97.8%** price completeness |
| **[Multimodal Video-RAG](https://github.com/maxlyara1/multimodal-video-search)** *(Open-Source)* | FastAPI, Qdrant, Whisper Turbo (ASR), EasyOCR (screen text), BLIP (visual captions), Qwen3-Embedding, active modality routing, Max-per-Modality late fusion | **Hit@1: 66% -> 90%** (+24 pp vs. ASR-only baseline), **Hit@3: 96%**, **0.42s** mean local latency (50-query / 31-video benchmark) |
| **Surgical 4-Model LLM Assembly (Qwen4-35B-A3B)** *(Apple Silicon / MLX R&D)* | Tensor-level merge of 4 open-weights models (byte-identical stock Vision & lm_head, transplanted attention/expert layers, BF16 LoRA merge without double quantization, on-policy MTP draft head) + MLX engine patches (GPU logit mask, reasoning-only loop breaker) | A/B gated across **10+ candidates** (code, tool use, Vision): preserved Vision and code quality, **0 CJK leaks**, and **+15-31% faster decode** (up to **145 tok/s**) |

## Earlier Production ML (Mars L.L.C., Dec 2023 - Dec 2024)

- **Commercial KPI Forecasting & B2B Retention:** Built a time-series forecasting and monthly target-setting web service (CatBoost, Streamlit) across **6 commercial KPIs** for field sales teams, and deployed a geospatial and transactional B2B churn model (SHAP) that **reduced active outlet churn by 7%**.
- **Shelf Compliance Vision & Catalog NLP:** Fine-tuned a shelf-display compliance and spoofed photo-report detector (PyTorch, EfficientNet-B3, Albumentations: **F1 = 0.92**, **+20% display compliance**) and deployed a fine-tuned BERT model for structured attribute extraction from raw catalog strings.

## Featured Repositories

- [`multimodal-video-search`](https://github.com/maxlyara1/multimodal-video-search) - Open-source timestamped semantic video search across speech, on-screen OCR, and visual frames (reproducible benchmark, Docker, MIT).
- [`CV`](https://github.com/maxlyara1/CV) - Single-page LaTeX/PDF resumes (EN & RU, ATS-verified).
- [`motion-picture-abm`](https://github.com/maxlyara1/motion-picture-abm) ([interactive schema](https://maxlyara1.github.io/motion-picture-abm/)) - ITMO M.Sc. research: Agent-Based Modeling of Media Production Structure with Consumer Public Opinion Dynamics under Regulatory Interventions.

## Core Stack & Education

- **LLM & AI Systems:** Python, PyTorch, FastAPI, LangGraph, MCP, Qdrant, Qwen3-Embedding, BM25, Cross-Encoder, VLM, Docling, EasyOCR, sqlglot, MLX
- **Production ML, Optimization & CV:** CatBoost, LightGBM, Scikit-learn, Optuna, SHAP, python-mip (CBC), YOLOv8 / YOLOv12, DINOv2, EfficientNet-B3, Label Studio
- **Data & Infrastructure:** ClickHouse, PostgreSQL, Apache Airflow 3, Apache Kafka (Debezium CDC), Docker, Playwright, MinIO (S3), Linux, Git
- **M.Sc. in AI & Behavioral Economics, ITMO University** (2026 - 2028, Merit Portfolio Competition Winner) - Research: "Agent-Based Modeling of Media Production Structure with Consumer Public Opinion Dynamics under Regulatory Interventions" ([repo](https://github.com/maxlyara1/motion-picture-abm), [interactive schema](https://maxlyara1.github.io/motion-picture-abm/)).
- **B.Sc. in Digital Economics, RANEPA** (2022 - 2026, 3rd Place RedLab Industrial Time-Series Anomaly Detection Hackathon, [certificate](https://drive.google.com/file/d/1aoDwQMpTtRCQLA630KmNaOZqvKnuw1dM/view?usp=sharing)) | **Languages:** English (B2), Russian (Native)
