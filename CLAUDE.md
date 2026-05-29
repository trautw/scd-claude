# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository nature

This is **not a software project** — there is no source code, build system, or tests. The repository contains a single research/strategy brief: [master-prompt.md](master-prompt.md).

## Purpose

`master-prompt.md` is a German-language master prompt instructing Claude to act as an analyst/product researcher for **Scottish Country Dance (SCD) software**. The expected output is a written analysis covering:

1. An inventory of existing SCD software (server, PC, mobile, web), what it does, what problems it solves.
2. At least 5 target-audience segments with the structured fields listed in the prompt (situation, motives, objections, search terms, potential rating 1–10, etc.).
3. A gap analysis surfacing missing/underserved software categories.
4. A final structured summary: executive summary, best audience, best positioning, top 5 existing products, top 5 missing products, risks, open questions, and items the user must verify manually.

The prompt explicitly names two recommended primary sources for active research: **Strathspey Server** and **SCD Dictionary**.

## How to work in this repo

- The deliverable is analytical writing, not code. Don't propose tooling, scaffolding, or refactors.
- Respond in **German**, matching the language of the prompt and the user's audience.
- The prompt explicitly distinguishes two modes — follow whichever applies:
  - **With web access**: research first (Strathspey Server, SCD Dictionary, app stores, reviews, pricing, trends), then derive segments and strategy from findings.
  - **Without web access**: state this upfront, work from explicit hypotheses, mark every assumption, and produce a manual research checklist with concrete search queries and store categories for the user to check.
- Follow the output structure from the prompt (tables where sensible, the closing summary block). The section numbering in `master-prompt.md` is intentionally non-contiguous (jumps to §17, §19, §20) — preserve the user's structure rather than "fixing" it.
- The scope is research, positioning, funnel, and content strategy. Do **not** start building software.
