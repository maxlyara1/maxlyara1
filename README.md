# Maksim Lyara

**Machine Learning Engineer** in Moscow. I build AI agents, search systems and forecasting tools. I'm open to remote roles and hybrid work in Moscow.

[English CV](https://github.com/maxlyara1/CV/blob/main/Lyara_MLE_CV_EN.pdf) · [Резюме](https://github.com/maxlyara1/CV/blob/main/Lyara_MLE_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/maksim-lyara-4b6441319/) · [Email](mailto:maks.lyara@gmail.com) · [Telegram](https://t.me/maxlyara1)

## Projects you can explore

### Multimodal Video-RAG

Find a scene by what someone said, what appeared on screen or what was happening in the frame. The search returns timestamps.

On **50 queries across 31 videos**, the right video ranked first 66% of the time with speech alone and 76% with all three channels. Selecting channels in advance for each query raised Hit@1 to 90%.

[Source code](https://github.com/maxlyara1/multimodal-video-search) · [Benchmark and evaluation protocol](https://github.com/maxlyara1/multimodal-video-search/blob/main/benchmark_results.md)

### Agent-based modeling at ITMO University

My research explores how regulation affects media production and how audience opinion changes over time. The interactive diagram shows how the actors in the model interact.

[Explore the diagram](https://maxlyara1.github.io/motion-picture-abm/) · [Source code](https://github.com/maxlyara1/motion-picture-abm)

## Applied ML

At **Akrikhin**, I shipped **13 AI agents** for sales, manufacturing and analytics. For the quality team, I combined search across investigation reports with Text-to-SQL. The system answered 64 of 65 questions correctly on the team's incident analysis test set.

I also automated monthly safety stock planning. In a one-year backtest across 2,081 decisions, the model produced **15% lower inventory value and 24% fewer projected stockouts** than expert targets. [Read the Global CIO case study](https://globalcio.ru/projectoftheyear/list/62050/)

At **Mars** (Data Scientist, Nov 2023 - Dec 2024), I built an internal Python and Streamlit web service from scratch to calculate monthly targets across six commercial KPIs for field sales teams, and developed linear models estimating execution effort per KPI gain and the sales impact of KPI shifts.

## Local inference

I research local LLM inference and speculative decoding on Apple Silicon (MLX). I trained a 60M MTP head (Top-64 KL self-distillation on a frozen Qwen3.8-Flash-Next MoE) for Russian agentic sessions: across 290 runs (~60k context), draft acceptance rose from 61% to **73.6%**, throughput grew by **21%**, a GPU logit mask removed CJK leaks, and prefix-cache reuse reached **97-99%**. Separately, I assembled Qwen4-35B-A3B from 4 checkpoints in a single quantization pass (fewer false refusals, LoRA to cut AI cliches, intact Vision, and an on-policy MTP head): decode rose from **111.6 to 128.4 tok/s**.

### Open-source contribution

I contributed a fix for Mistral 5 Nano to an open-source MTP inference project for Apple Silicon. When speculative drafts were discarded, the draft KV-cache position could become incorrect. The fix keeps the speculative state correct. It does not target speed. It shipped in stable release v3.2.1.

In my check with four fixed seeds, runs with non-finite logits went from 3 of 4 to 0 of 4. This is a small regression check, not an overall failure rate.

[Release notes and credits](https://github.com/youssofal/MTPLX/releases/tag/v3.2.1) · [Commit](https://github.com/youssofal/MTPLX/commit/c427279f2a48cf291dc2bd1d199e4963f312218e)
