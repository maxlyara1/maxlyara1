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

At **Mars**, I built a forecasting tool for field sales teams in two months. It predicts six commercial KPIs and sets monthly targets.

## Local inference

I experiment with multimodal language models on Apple Silicon. For a custom Qwen4-35B-A3B build in MLX, I compared two multi-token prediction heads. Replacing the default head raised mean decode speed from 111.6 to 128.4 tokens/s in a 21-turn test.
