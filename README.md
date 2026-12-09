# Maksim Lyara

**ML / AI Systems Engineer** - Production AI Agents, Hybrid & Multimodal RAG, and Applied ML (JSC Akrikhin, Top-15 Pharma Manufacturer, ex-Mars).
M.Sc. in Artificial Intelligence & Behavioral Economics at **ITMO University** (Full-Tuition Merit Track Winner).

**Contacts:** Remote (Worldwide) / Moscow | [LinkedIn](https://www.linkedin.com/in/maksim-lyara-4b6441319/) | [maks.lyara@gmail.com](mailto:maks.lyara@gmail.com) | [Telegram (@maxlyara1)](https://t.me/maxlyara1)
**CV (PDF):** [English CV (PDF)](https://github.com/maxlyara1/CV/blob/main/Lyara_MLE_CV_EN.pdf) | [Russian CV (PDF)](https://github.com/maxlyara1/CV/blob/main/Lyara_MLE_CV.pdf)

## Selected Production & R&D Impact

| System | Architecture | Verified Outcome |
| :--- | :--- | :--- |
| **Enterprise AI Agents** *(JSC Akrikhin)* | FastAPI, LangGraph, MCP, ClickHouse live sales marts, deterministic layout + VLM slide self-audit, Qdrant RAG over 366 drug instructions | **13 domain AI agents** (including the manufacturing and price-intelligence suites below): commercial PPTX/PDF/HTML deck generator/editor and an in-CRM field assistant over drug instructions, visit analytics, and automated reports |
| **Manufacturing & Quality AI Suite (4 Agents)** *(JSC Akrikhin)* | Qdrant (zero-downtime Blue-Green indexing), BM25, Cross-Encoder, Docling, EasyOCR, AST-validated Text-to-SQL (sqlglot) across ~2,600 SOP versions (225k chunks), 625 internal policies, and 6 quality-incident marts | **98.5% (64/65)** on the QA regression suite with zero-downtime hybrid retrieval and auto scan-detection / OCR |
| **AI Platform Observability, QA & Security** *(JSC Akrikhin)* | Debezium, Kafka CDC -> ClickHouse streaming telemetry, streaming PII redaction (DLP), Airflow E2E LLM-as-a-Judge regression | End-to-end platform tracking for usage, token spend, and failure modes, streaming PII protection, and automated agent QA regression |
| **Safety Stock Optimization & Retail Price Intelligence** *(JSC Akrikhin)* | Airflow 3, hindsight MIP labeling (python-mip/CBC), Temperature-calibrated CatBoost (118 point-in-time features), expected-cost Policy Layer, SHAP across 195 SKUs, plus direct APIs & aggregators and self-healing LLM fallback on layout drift across 75 cities / 58 pharmacy chains | **-13% planned stock norms** across 10 monthly cycles (CFO-defended for 2027). 12-month rolling backtest (2,081 decisions, [Global CIO Project of the Year 2026](https://globalcio.ru/projectoftheyear/list/62050/)): **-24% stockouts** (5.9% vs. 7.7%) at **-15% inventory value**, plus **~98%** SKU price completeness at **3x** lower token cost and 20-source digests |
| **[Multimodal Video-RAG](https://github.com/maxlyara1/multimodal-video-search)** *(Open-Source)* | FastAPI, Qdrant, Whisper Turbo (ASR), EasyOCR (screen text), BLIP (frame captions), Qwen3-Embedding, cross-modal Max-per-Modality late score fusion | Video-level **Hit@1: 66% -> 90%** (+24 pp vs. ASR baseline), **Hit@3: 96%**, **0.42s** mean local latency (50-query / 31-video benchmark) |
| **Custom LLM Assembly & MLX Inference (Qwen4-35B-A3B)** *(Apple Silicon R&D)* | Single-pass mixed-precision 6/8-bit + BF16 multimodal MoE assembly from 4 open-weights checkpoints (BF16 layer transplant, fp32 LoRA, speculative decoding MTP head) + MLX runtime patches (GPU logit mask, tool-parser fixes) | Byte-identical Vision encoder and **100%** greedy parity, benchmarked **10+ builds**: **15-31% faster decode** (35k context, up to **145 tok/s**), zero CJK token leaks and dropped tool calls |

## Earlier Production ML (Mars L.L.C., Dec 2023 - Dec 2024)

- **KPI Forecasting & B2B Retention:** Built a forecasting and monthly target-setting web service (CatBoost, Streamlit) from scratch across **6 commercial KPIs** for field sales teams. Contributed to a geospatial and transactional B2B churn model (SHAP) that **cut active outlet churn by 7%**.
- **Shelf Vision & Catalog NLP:** Fine-tuned an **EfficientNet-B3 image classifier** (PyTorch, Albumentations, **F1 = 0.92**) to audit shelf compliance and flag invalid or re-photographed field reports, raising compliant store displays by **20%**. Deployed a fine-tuned BERT model to extract structured attributes from raw catalog titles.

## Featured Repositories

- [`multimodal-video-search`](https://github.com/maxlyara1/multimodal-video-search) - Open-source semantic video and scene search across speech, on-screen OCR, and visual frames (reproducible benchmark, Docker, MIT).
- [`CV`](https://github.com/maxlyara1/CV) - Single-page LaTeX/PDF resumes (EN & RU, ATS-verified).
- [`motion-picture-abm`](https://github.com/maxlyara1/motion-picture-abm) ([interactive schema](https://maxlyara1.github.io/motion-picture-abm/)) - ITMO M.Sc. research: Agent-Based Modeling of Media Production Structure with Consumer Public Opinion Dynamics under Regulatory Interventions.

## Core Stack & Education

- **LLM & AI Agents:** LLM, VLM, RAG, AI Agents, LangGraph, Model Context Protocol (MCP), Vector Search, Qdrant, BM25, Reranking (Cross-Encoder), Text-to-SQL (sqlglot), LLM-as-a-Judge, Speculative Decoding, Quantization, PII Redaction (DLP), Docling, EasyOCR, Whisper, MLX
- **Machine Learning & Optimization:** Python, PyTorch, CatBoost, scikit-learn, pandas, NumPy, Time Series Forecasting, Mathematical Optimization (python-mip / CBC), Probability Calibration, SHAP, NLP (BERT), Computer Vision (EfficientNet)
- **Data & Infrastructure:** SQL, FastAPI, MLOps, ETL, Apache Airflow 3, ClickHouse, PostgreSQL, Debezium, Apache Kafka (CDC), Docker, Linux, Git
- **M.Sc. in AI & Behavioral Economics, ITMO University** (2026 - 2028, Full-Tuition Merit Track Winner) - Research: "Agent-Based Modeling of Media Production Structure with Consumer Public Opinion Dynamics under Regulatory Interventions" ([repo](https://github.com/maxlyara1/motion-picture-abm), [interactive schema](https://maxlyara1.github.io/motion-picture-abm/)).
- **B.Sc. in Digital Economics, RANEPA** (2022 - 2026, 3rd Place RedLab Industrial Time-Series Anomaly Detection Hackathon, [certificate](https://drive.google.com/file/d/1aoDwQMpTtRCQLA630KmNaOZqvKnuw1dM/view?usp=sharing)) | **Languages:** English (Professional Working Proficiency), Russian (Native)
