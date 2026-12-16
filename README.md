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

Try it in Mutante by pasting this URL:

<https://github.com/alfonsodg/mutante-demo>
