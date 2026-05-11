# Evals (stub)

Token-compression measurement against a terse-control baseline, mirroring the methodology used by [hpbyte/rocky/evals/](https://github.com/hpbyte/rocky/tree/main/evals).

Three arms per prompt:

| Arm | System prompt |
| --- | --- |
| Baseline | (none) |
| Terse control | `Answer concisely.` |
| rocky-prime | full `skills/rocky/SKILL.md` |

Reported metric is `1 - skill_tokens / terse_tokens` per prompt, median + mean + min/max.

To run (once implemented):

```bash
uv run python evals/llm_run.py
uv run --with tiktoken python evals/measure.py
```

Not yet shipped. Track [#1](https://github.com/zolty-mat/rocky-prime/issues/1) for when this lands.
