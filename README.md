# Shared Expense Splitter

A Streamlit application that allocates shared purchase costs among a selected group. Each expense can be divided equally or by individual weights (for example, quantities consumed).

## Allocation workflow

1. Enter participant names.
2. Enter an expense amount and choose the people sharing it.
3. Select an equal or weighted allocation.
4. Review per-person totals and export a CSV summary.

| Method | Calculation |
| --- | --- |
| Equal | Expense amount ÷ number of participants |
| Weighted | Expense amount × individual weight ÷ sum of weights |

For an illustrative $60 expense split with weights 1, 2 and 3, the allocations are $10, $20 and $30.

## Run locally

Requires Python and Streamlit.

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

The application opens in the browser. [Previously published demo](https://costsplitter-asinghalag.streamlit.app/) (availability may vary).

## Implementation

[`app.py`](app.py) uses Streamlit session state to track expenses and recalculates totals after additions or deletions. CSV generation uses Python's standard library.

Data is session-scoped and the project does not track actual payments between participants. Future work includes persistence, input validation, settlement optimization and tests for rounding and allocation edge cases.
