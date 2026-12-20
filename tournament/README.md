# Rapbench results

This repository contains generated tournament artifacts from [rapbench](https://github.com/vadim0x60/rapbench). The workflow and source code live there; this repository is intentionally data-only.

## Latest tournament

The August 2026 tournament started with 301 models and completed 300 battles. **[openai/gpt-5.6-sol](https://openrouter.ai/openai/gpt-5.6-sol) won**, defeating [openai/gpt-5.2-pro](https://openrouter.ai/openai/gpt-5.2-pro) in the [final battle](round8/0.txt) by a [5–0 judge vote](round8/0.yml).

Each `roundN/` directory contains:

- `contestants.txt`: the ordered roster used to determine that round's pairings;
- numbered `.txt` files: battle transcripts;
- matching numbered `.yml` files: judge votes and closing statements.

The last directory contains the one-model champion roster and no battle. Runtime logs and Snakemake metadata are not published.

## Validate locally

Clone this repository as `tournament/` inside a rapbench checkout, install rapbench's dependencies, and run:

```bash
python check.py
```

The validator makes no network requests. It checks roster uniqueness, exact pairings, transcript structure, judge vote totals, and ordered promotion between every round.

Earlier tournaments remain available in Git history. One earlier tournament was withdrawn after validation found that its promoted roster had been reordered before round 2.
