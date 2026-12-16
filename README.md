# mutante-demo

Tiny Python pricing library used as the demo repository for Mutante.

It has happy-path tests only, so a mutation testing run finds obvious gaps:

- `pricing.py`: 10% loyalty discount when `days > 30`, free shipping when
  `price >= 50`.
- `tests/test_pricing.py`: three happy-path tests.

Run the tests with:

```bash
python3 -m pytest -q
```

Try it in Mutante by pasting this URL into the live app:

- Live app: <https://mutante.apulab.info>
- Repository URL: <https://github.com/alfonsodg/mutante-demo>

Mutante runs the baseline suite, injects bugs with AST and LLM mutation
operators, reports surviving mutants with diffs and explanations, and proves
killing tests. This repository intentionally keeps only happy-path tests so
the run always shows actionable gaps.
