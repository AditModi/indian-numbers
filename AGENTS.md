# indian-numbers

Small helpers that format money the way people in India read it. Python standard library only.

## Testing

```bash
python -m unittest -v
```

## Rules

- Amounts are integers in paise, never floats.
- After the first three digits, group by two: 1,00,000 is one lakh.
- Do not change the tests to make them pass.
- Add no dependencies.
