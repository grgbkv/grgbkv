# Georgy Bykov

Data & business analyst in Prague. I build data products end-to-end: sourcing, verification,
analysis, delivery — and I care most about numbers that survive checking. Most recently I built
and operated a 12-country startup intelligence pipeline during an internship with Microsoft's
Enterprise Partner Solutions team in Central and Eastern Europe and Central Asia.

## Projects

**[SUDigger — signal-driven startup intelligence](https://github.com/grgbkv/sudigger-showcase)** — [interactive walkthrough](https://grgbkv.github.io/sudigger-showcase/)
A production pipeline that discovers, verifies and scores partnership-ready startups across
12 countries — 5,400+ geo-verified companies tracked. Born as a Microsoft-internship tool, now a
universal partnership-intelligence product serving cloud-provider partnership teams, VCs and
startup-ecosystem programs, with a live dashboard (top targets, signals, daily digests, country
briefs).
When a round is announced in the region, the company is often already on the list: **98 of the
203 rounds** it picked up between September and November 2026. It does not predict who raises
next, and the repo publishes the test that shows it, next to the examples and the candidates it
did *not* claim. It runs at roughly 5% of the LLM calls a naive full-refresh design would make,
as an Azure Container Apps job with a Static Web App dashboard.

**[Financial inclusion 2011–2024 — Global Findex 2025](https://github.com/grgbkv/financial-inclusion-findex-2025)**
A balanced-panel analysis of the World Bank's newest Global Findex, validated series-by-series
against the official aggregates embedded in the data, plus a working paper on four easy mistakes
with this dataset. Alone, they shift a number by anything from one point to eleven; combined, they
can reverse a trend. Grew out of my bachelor's thesis; auditing my own earlier version supplied
the error catalogue. On top of it ran an autonomous, pre-registered research loop: **282
experiments** over five survey waves and 144,000 individual responses, each kept or discarded by a
rule fixed before it ran — more than half discarded. Its sharpest lesson was about precision: a
population-weighted cross-country correlation carries the information of about seven countries.
The loop is now closed; its successor asks *causal* questions (difference-in-differences on dated
legal reforms, negative controls, discontinuities) — to be continued.

**[Smartwatch price analysis](https://github.com/grgbkv/smartwatch-price-analysis)**
An end-to-end pricing analysis whose headline lesson is honesty: removing duplicate-row leakage
turned an impressive-looking R² ≈ 0.8 into a defensible 0.42, and the write-up explains why the
smaller number is the better result.

## What I'm aiming for

Roles where data quality is a feature, not an afterthought — data analytics, analytics
engineering, and applied-AI work, with a deliberate push toward **cloud systems architecture
and solutions**. The systems I build increasingly live in the cloud: SUDigger runs on Azure
(Container Apps jobs, Static Web Apps, blob-backed storage), and the architecture questions
behind that migration — what belongs in a managed runtime, what stays a scheduled job, where
state lives, and when to retire a managed service that isn't earning its line on the bill — are
exactly the work I want more of. On top of that foundation I'm
deepening agentic-systems engineering: harness design, verification gates, and cost-aware
LLM pipelines.

📫 georgybkv@gmail.com — @grgbkv on Discord, Telegram and Instagram — Prague, Czech Republic
