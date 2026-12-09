# Maksim Lyara

**ML / AI Systems Engineer** - 3 years of full-time production experience across multi-agent LLM platforms, hybrid RAG, and mathematical optimization systems (JSC Akrikhin, ex-Mars).
M.Sc. in Artificial Intelligence & Behavioral Economics at **ITMO University** (Merit Portfolio Competition Winner).

**Contacts:** Moscow, Russia | [LinkedIn](https://www.linkedin.com/in/maksim-lyara-4b6441319/) | [maks.lyara@gmail.com](mailto:maks.lyara@gmail.com) | [Telegram (@maxlyara1)](https://t.me/maxlyara1)
**CV (PDF):** [EN 1-Page (AI/LLM)](https://github.com/maxlyara1/CV/blob/main/Lyara_MLE_CV_EN.pdf) | [EN 2-Page (EU/UK)](https://github.com/maxlyara1/CV/blob/main/Lyara_MLE_CV_EU_2p.pdf) | [RU (AI/LLM)](https://github.com/maxlyara1/CV/blob/main/Lyara_MLE_CV.pdf) | [RU (DS/Optimization)](https://github.com/maxlyara1/CV/blob/main/Lyara_DS_CV.pdf) | [EN (DS/Optimization)](https://github.com/maxlyara1/CV/blob/main/Lyara_DS_CV_EN.pdf)

## Selected Production & R&D Impact

| System | Architecture | Verified Outcome |
| :--- | :--- | :--- |
| **Enterprise Multi-Agent LLM Platform** *(JSC Akrikhin)* | FastAPI, LangGraph, MCP, pre-first-token cloud LLM failover, prefix caching, regulated PII redaction, 7 isolated read-only ClickHouse domains, LLM-as-a-Judge, Kafka CDC | **13 domain AI agents** in production (visually audited PPTX/PDF generation, two-step action-verified dispatch, CRM copilot), **10-15s** fallback degradation (vs. 5-6 min hangs) |
| **Hybrid GxP RAG & Validated Text-to-SQL** *(JSC Akrikhin)* | Qdrant (payload indexing), Qwen3-Embedding, BM25, Cross-Encoder, Docling, EasyOCR, AST-validated sqlglot across ~2,600 SOP versions (225k chunks), 625 policies, and 6 quality marts | **98.5% QA accuracy** (64/65 benchmark), filtered hybrid search cut from 40-60s timeouts to **0.12s (>300x, 0 timeouts)** |
| **Safety Stock Optimization & Retail Intelligence** *(JSC Akrikhin)* | Mixed-integer programming (python-mip/CBC), calibrated CatBoost, SHAP/Waterfall across 195 SKUs (10 monthly cycles), plus daily price ingestion across 75 cities and 58 chains (Playwright, ClickHouse, selector-break LLM fallback) | **-24% stockout incidents** (5.9% vs. 7.7%) at **-15% inventory value** across 2,081 backtest decisions ([Global CIO Project of the Year 2026](https://globalcio.ru/projectoftheyear/list/62050/)), **97.8%** time-series completeness |
| **[Multimodal Video-RAG](https://github.com/maxlyara1/multimodal-video-search)** *(Open-Source)* | FastAPI, Qdrant, Whisper Turbo (ASR), EasyOCR (screen text), BLIP (visual captions), Qwen3-Embedding, active modality routing, Max-per-Modality late fusion | **Hit@1: 66% -> 90%** (+24 pp vs. ASR-only baseline), **Hit@3: 96%**, **0.42s** mean local latency (50-query / 31-video benchmark) |
| **Qwen4-35B-A3B Surgical Model Assembly & MLX Runtime** *(Apple Silicon / MLX R&D)* | Zero-double-quantization BF16 weight surgery (342 modified tensors), 160-module fp32 style-calibration LoRA merge, single-pass 6/8-bit requantization (45.4 GB, 0 tensors <6-bit), on-policy MTP (K=3) head grafting, GPU logit mask (98.5k IDs), reasoning-only O(1) DRY loop breaker | **100% byte-exact greedy parity**, **+19% tok/s** at 35k tool-use context (up to **145 tok/s**, +15% overall vs. stock MTP), **0** CJK leaks, **0/802** silent tool-turn aborts |
| **MTP Speculative-Decoding Self-Distillation & Prefix Cache** *(512-Expert MoE / MLX R&D)* | 3-phase offline self-distillation (Top-64 KL) of a 60M MTP (K=3) draft head with 512 frozen MoE experts, mixed 4/8-bit quantization, holdout validation gate, hybrid linear-attention (GDN) prefix-cache fixes, SSD embedding offload | **+21% end-to-end tok/s** (30.5 -> 36.9) at ~60k context (D1 acceptance 60.5% -> 73.6%), **97-99%** prefix-cache hit rate, **-31 GB RAM** |

## Earlier Production ML (Mars L.L.C., Dec 2023 - Dec 2024)

- **Commercial KPI Forecasting & B2B Retention:** Built a time-series forecasting and monthly target-setting web service (CatBoost, Streamlit) across **6 commercial KPIs** for field sales teams, and deployed a geospatial and transactional B2B churn model (SHAP) that **reduced active outlet churn by 7%**.
- **Shelf Compliance Vision & Catalog NLP:** Fine-tuned a shelf-display compliance and spoofed photo-report detector (PyTorch, EfficientNet-B3, Albumentations: **F1 = 0.92**, **+20% display compliance**) and deployed a fine-tuned BERT model for structured attribute extraction from raw catalog strings.

## Featured Repositories

- [`multimodal-video-search`](https://github.com/maxlyara1/multimodal-video-search) - Open-source timestamped semantic video search across speech, on-screen OCR, and visual frames (reproducible benchmark, Docker, MIT).
- [`CV`](https://github.com/maxlyara1/CV) - Single-page and 2-page LaTeX/PDF resumes (EN & RU, ATS-verified).
- [`motion-picture-abm`](https://github.com/maxlyara1/motion-picture-abm) ([interactive schema](https://maxlyara1.github.io/motion-picture-abm/)) - ITMO M.Sc. research: Agent-Based Modeling of Media Production Structure with Consumer Public Opinion Dynamics under Regulatory Interventions.

## Core Stack & Education

- **LLM & AI Systems:** Python, PyTorch, FastAPI, LangGraph, MCP, Qdrant, Qwen3-Embedding, BM25, Cross-Encoder, Docling, EasyOCR, sqlglot, MLX
- **Production ML, Optimization & CV:** CatBoost, LightGBM, Scikit-learn, Optuna, SHAP, python-mip (CBC), YOLOv8 / YOLOv12, DINOv2, EfficientNet-B3, Label Studio
- **Data & Infrastructure:** ClickHouse, PostgreSQL, Apache Airflow 3, Apache Kafka (Debezium CDC), Docker, Playwright, MinIO (S3), Linux, Git
- **M.Sc. in AI & Behavioral Economics, ITMO University** (2026 - 2028, Merit Portfolio Competition Winner) - Research: "Agent-Based Modeling of Media Production Structure with Consumer Public Opinion Dynamics under Regulatory Interventions" ([repo](https://github.com/maxlyara1/motion-picture-abm), [interactive schema](https://maxlyara1.github.io/motion-picture-abm/)).
- **B.Sc. in Digital Economics, RANEPA** (2022 - 2026, 3rd Place RedLab Industrial Time-Series Anomaly Detection Hackathon) | **Languages:** English (B2), Russian (Native)
