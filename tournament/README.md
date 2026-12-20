# King of the Token results

See the [tournament summary and workflow](../README.md#results).

Each `roundN/` directory contains:

- `contestants.txt`: the ordered roster used to determine that round's pairings;
- numbered `.txt` files: battle transcripts;
- matching numbered `.yml` files: judge votes and closing statements.

The last directory contains the one-model champion roster and no battle. Runtime logs and Snakemake metadata are not published.

## Validate locally

After [installing the dependencies](../README.md#reproducibility), run this from the repository root:

```bash
OPENROUTER_API_KEY=offline python check.py
```

The validator makes no network requests. It checks roster uniqueness, exact pairings, transcript structure, judge vote totals, and ordered promotion between every round.

Before the repositories merged, round directories lived at the root of the results repository. To follow a file across the move, use `git log --follow -- tournament/round0/contestants.txt` from the project root.
