# FreeTierWatch

**The free tier, before and after the fine print.**

FreeTierWatch tracks the free tiers of 35 cloud and developer platforms — hosting, serverless, databases, auth, storage, email, CI/CD, monitoring, CDNs, and dev tools — what you get today, and how it has changed over time.

**Live site: https://sebsgooey.github.io/freetierwatch/**

## Methodology

- **Every claim is sourced.** Each entry links to the vendor page (pricing or docs) that states the free tier.
- **Every claim is dated.** Each entry records the date its facts were last verified against that source.
- **Changes are kept, not overwritten.** When a vendor cuts, withdraws, or launches a free tier, the entry gets a dated change record with its own source — Heroku's 2022 free-plan shutdown, PlanetScale's Hobby retirement, Oracle's quiet 2026 Arm allowance halving, and more.
- **Facts only.** No affiliate links, no pay-to-play placement. Every entry carries exactly one status tag: `free-tier-active`, `free-tier-restricted`, or `no-free-tier`.

## The dataset

The `data/` directory holds the full dataset: one JSON file per service in `data/entries/`, plus the JSON Schema (`data/schema.json`) every entry validates against.

You are welcome to reuse the dataset **with attribution** — link back to this repository or to the live site.

## Reporting a correction

Spotted a limit that changed, or an entry gone stale? [Open an issue](https://github.com/SebsGooey/freetierwatch/issues) with a link to the vendor page that states the current terms. Corrections ship as dated change records, so the history stays intact.

## Built with

FreeTierWatch runs on **ZeroDirectory**, a zero-database directory boilerplate: every entry is a flat file, the whole site builds to static HTML, and it deploys anywhere — this instance publishes the built site (`dist/`) to GitHub Pages straight from this repository.
