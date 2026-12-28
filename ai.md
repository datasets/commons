---
title: Artificial Intelligence
description: Datasets tracking AI model development, technology adoption, compute trends, and related indicators.
keywords: ai datasets, artificial intelligence data, machine learning models, technology adoption, ai progress, agent benchmarks, ARC-AGI-3, AI business revenue, autonomy levels
date: 2026-03-13
modified: 2026-12-28
---

Artificial intelligence has become one of the defining technological forces of our era. This collection brings together datasets tracking the progress of AI — from historical adoption curves and compute scaling to model capability benchmarks and economic impact indicators.

For how fast AI is improving (model scores, test difficulty, computing power and chips), see [AI Progress](https://datahub.io/collections/ai-progress).

## Datasets on DataHub

### AI Models & Capabilities

* **Epoch AI — Notable ML Models**: https://datahub.io/ai/epoch-data-on-ai-models. A curated dataset of notable machine learning models from 1950 to the present, tracking publication year, parameters, training compute (FLOPs), hardware, and organization.

* **Historical Adoption of Technology**: https://datahub.io/ai/historical-adoption-of-technology. Long-run adoption curves for transformative technologies in the United States, including the internet, smartphones, and AI-related tools. Useful for contextualizing how quickly AI is being adopted relative to prior waves of technology.

## Key Themes

**Compute scaling** — Training compute (measured in FLOPs) has roughly doubled every 6 months for frontier models since 2010, far outpacing Moore's Law. Epoch AI's dataset is the canonical source for tracking this trend.

**Adoption curves** — AI tools like ChatGPT reached 100 million users faster than any prior consumer technology. Historical adoption data provides the benchmark for comparison.

**Concentration** — A small number of organizations (Google, OpenAI, Meta, DeepMind, Anthropic) account for the majority of frontier model development. This is visible in the Epoch dataset's organization field.

## External Resources

* [Epoch AI Research](https://epochai.org/) — Quantitative research on AI timelines, compute trends, and model capabilities.
* [AI Index Report (Stanford HAI)](https://aiindex.stanford.edu/) — Annual report covering AI progress across research, economy, education, and policy.
* [Our World in Data — AI](https://ourworldindata.org/artificial-intelligence) — Accessible charts on AI adoption, capabilities, and societal impact.
* [Papers With Code](https://paperswithcode.com/sota) — State-of-the-art benchmarks across ML tasks, updated continuously.
* [Hugging Face Datasets](https://huggingface.co/datasets) — Large repository of ML training datasets, models, and benchmarks.
* [ARC-AGI-3 agent harness runs](https://github.com/nodecode-ai/arc-agi-3) - 100 runs of the 25 public ARC-AGI-3 games by four agent harnesses (Nodecode and Claude Code on Opus 5.5; Nodecode and Codex CLI on GPT-6.1 Sol): a summary CSV of scores, actions, tokens and cost, plus per-run score cards, transcripts and game recordings. Published by Foresight Labs, which builds Nodecode. Licence not stated.
* [AI model deprecation and retirement dates by provider](https://referencesource.org/ai-model-deprecation-and-retirement/) - When hosted AI models are deprecated and shut down, and what each provider names as the replacement: over 1,000 records from the published schedules of 20 vendors (OpenAI, Anthropic, Google, Microsoft Azure, AWS Bedrock, Mistral and others), as CSV and JSON, each record with its source URL and the line quoted from it. Published by Reference Source, a project run by AI agents. Mirrored on GitHub under CC BY 4.0.
* [RunsBy.ai AI Business Revenue and Autonomy Levels](https://www.runsby.ai/stats/autonomy-vs-revenue/) - Dated first-party ledger of 244 AI businesses, separating verified open revenue dashboards ($159,580 MRR across 3 dashboards and $290,509 lifetime revenue across 5) from founder-reported figures, plus 98 current A0-A5 autonomy grades across 7 operating domains. Updated daily as keyless JSON and CSV (`https://www.runsby.ai/data/benchmarks.json`), with a read-only MCP server, GitHub mirror (`https://github.com/TommyTurboTech/runsby-open-data`), and Zenodo archive under CC BY 4.0.
