---
name: agent-convergence-scorer
description: Use when repeated runs of the same task produce short canonical answers and you need a lexical output-stability score, or when you need to find verbatim duplicates in a fan-out. Reports pairwise exact-match rate, Jaccard token overlap, divergence point, and a composite 0-1 score. Not semantic. Zero dependencies, no MCP.
license: MIT
compatibility: Requires Python 3.9+; runs with uvx or installs via pip. Zero runtime dependencies (stdlib only).
---

# agent-convergence-scorer

agent-convergence-scorer is a CLI and Python library that scores how
lexically similar N agent or LLM outputs are: exact-match rate, Jaccard token
overlap, divergence point, and a composite convergence score over any list of
runs. Comparison is whitespace-lexical, not semantic.

## Use it for

- Scoring whether repeated short answers to the same task are lexically stable
- A CI gate that fails a job when reproducibility across same-task reruns
  drops below a threshold (`--min-convergence`)
- A post-run receipt for structured parallel-agent results with `agent_id`
  and `output` fields (`receipt` subcommand)
- Measuring the effect of a temperature, prompt, or framing change on output
  stability

## Do not use it for

- Semantic similarity — tokenization is whitespace-only, so "Paris, France"
  and "paris, france," are different token sets
- High convergence as a success signal for ideation/diversity work, where
  convergence can instead indicate collapse
- Detecting paraphrased ideas or judging whether identical answers are correct
- Ranking quality (nDCG, MRR) or subword/BPE tokenization studies

## Quickstart

These commands need [uv](https://docs.astral.sh/uv/) and work in any folder.
Keep the version, because uv can otherwise reuse an older copy.

```bash
echo '{"runs": ["The capital is Paris.", "The capital is Paris.", "The capital is Lyon."]}' \
  | uvx agent-convergence-scorer@0.3.0 -
```

Exit `0` means the input was scored. It does not mean the runs agree.

Without uv, run `python -m pip install agent-convergence-scorer==0.3.0` in a
virtual environment and use `agent-convergence-scorer` in place of
`uvx agent-convergence-scorer@0.3.0`.

CI threshold gate:

```bash
printf '%s\n' '{"runs": ["same output", "same output"]}' \
  | uvx agent-convergence-scorer@0.3.0 --min-convergence 1.0 -
```

This passes because the two outputs are identical. Do not use `1.0` as a strict
check on large sets: scores are rounded to three decimals, so in 0.3.0 one
different run among 1,334 or more can still pass. To require identical text in
a `{"runs": [...]}` file named `runs.json`, use this. It exits `0` only when
every run is the same, and `1` otherwise:

```bash
python3 -c 'import json, sys; sys.exit(len(set(json.load(open("runs.json"))["runs"])) != 1)'
```

Post-run receipt for parallel-agent results. The first line downloads an
example file. Expect exit `3` and `"decision": "investigate"`, because the
example scores 0.435:

```bash
curl -fsSLO https://raw.githubusercontent.com/roli-lpci/agent-convergence-scorer/v0.3.0/examples/hermes_parallel_results.json
uvx agent-convergence-scorer@0.3.0 receipt --min-convergence 0.6 hermes_parallel_results.json
```

## Output shape

- Default: JSON with `num_runs`, `exact_match_rate`, `token_metrics`
  (`avg_overlap`, `jaccard`), `convergence_score`, and `divergence_point`
- With `--min-convergence`: adds `minimum_convergence: {threshold, passed}`;
  exits `0` when the score meets the threshold, `3` when it does not
- `receipt`: emits `decision` of `review` or `investigate`; always
  `acceptance_authority: false`

## Common gotchas

- All scoring functions reject an empty runs list with `ValueError` — no
  runs is not evidence of convergence.
- Invalid `--min-convergence` values (NaN, infinity, outside `[0, 1]`) are
  argparse usage errors with exit code `2`, distinct from the threshold-fail
  exit `3`.
- `receipt` requires at least two results with unique, non-empty `agent_id`
  values and string `output` fields.
- The composite weights (50% exact-match, 30% avg overlap, 20% divergence
  distance) are heuristic; call the individual functions directly to use
  your own weighting.
- Exact-match rate is the fraction of all run pairs with byte-identical
  outputs. The composite score and threshold result do not depend on run order.

## More

Full docs and CLI reference:
https://github.com/hermes-labs-ai/agent-convergence-scorer
