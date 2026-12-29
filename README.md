# Maksim Lyara

**Machine Learning Engineer** in Moscow. I build LLM agents, search systems and ML models for business decisions. I'm open to remote roles and hybrid work in Moscow.

[English CV](https://github.com/maxlyara1/CV/blob/main/Lyara_MLE_CV_EN.pdf) · [Резюме](https://github.com/maxlyara1/CV/blob/main/Lyara_MLE_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/maksim-lyara-4b6441319/) · [Email](mailto:maks.lyara@gmail.com) · [Telegram](https://t.me/maxlyara1)

## Projects

### Multimodal Video-RAG

Find a scene by what someone said, what appeared on screen or what was happening in the frame. The search returns timestamps.

On **50 queries across 31 videos**, the right video ranked first 66% of the time with speech alone and **76%** with all three channels. Selecting channels in advance for each query raised Hit@1 to 90%.

[Source code](https://github.com/maxlyara1/multimodal-video-search) · [Benchmark and evaluation protocol](https://github.com/maxlyara1/multimodal-video-search/blob/main/benchmark_results.md)

### LLM inference

I trained a 60M MTP head for Qwen3.8-Flash-Next using KL distillation. Across 290 runs on Russian agentic sessions with ~60k context, draft acceptance rose from 61% to **73.6%** and throughput by **21%**.

I also contributed a fix for Mistral 5 Nano to an open-source MTP inference project for Apple Silicon. It corrects the draft KV-cache position when speculative drafts are discarded and shipped in stable release v3.2.1.

[Release notes and credits](https://github.com/youssofal/MTPLX/releases/tag/v3.2.1) · [Commit](https://github.com/youssofal/MTPLX/commit/c427279f2a48cf291dc2bd1d199e4963f312218e)

### Agent-based media market model

Research at ITMO University on how regulation affects media production and audience opinion.

[Interactive diagram](https://maxlyara1.github.io/motion-picture-abm/) · [Source code](https://github.com/maxlyara1/motion-picture-abm)

## At work

At **Akrikhin**, I shipped **13 AI agents** for sales, manufacturing and analytics. For the quality team, I combined search across investigation reports with Text-to-SQL. The system answered 64 of 65 test questions correctly.

I also automated monthly safety stock planning. In a one-year backtest across 2,081 decisions, the model produced **15% lower inventory value and 24% fewer projected stockouts** than expert targets. [Read the Global CIO case study](https://globalcio.ru/projectoftheyear/list/62050/)
