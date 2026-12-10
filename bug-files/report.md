# Run report

What `create_issues.py --report` printed, joined for the three runs of this demo.

## Run 1: `regression-2.3.0.md`

| # | Issue | Result |
|---|---|---|
| 1 | App crashes after tapping "Place order" with a saved card | [#1](https://github.com/dsprogramming/qa-bug-reports-demo/issues/1) |
| 2 | Catalog price filter ignores the upper limit | [#2](https://github.com/dsprogramming/qa-bug-reports-demo/issues/2) |
| 3 | Promo code field has no hint on the checkout screen | [#3](https://github.com/dsprogramming/qa-bug-reports-demo/issues/3) |
| 4 | Cart is empty after returning to the app from the background | [#4](https://github.com/dsprogramming/qa-bug-reports-demo/issues/4) |

Attach these files by hand (drag them into a comment or into the issue text in the browser):

- [#3](https://github.com/dsprogramming/qa-bug-reports-demo/issues/3): `screens/promo-field.png`

## Run 2: the same file again

| # | Issue | Result |
|---|---|---|
| 1 | App crashes after tapping "Place order" with a saved card | skipped, exists as #1 |
| 2 | Catalog price filter ignores the upper limit | skipped, exists as #2 |
| 3 | Promo code field has no hint on the checkout screen | skipped, exists as #3 |
| 4 | Cart is empty after returning to the app from the background | skipped, exists as #4 |

## Run 3: `feature.md`, then `sub-issue-bug.md`

| # | Issue | Result |
|---|---|---|
| 1 | Pay with a saved card at checkout | [#5](https://github.com/dsprogramming/qa-bug-reports-demo/issues/5) |
| 1 | Saved card is not preselected at checkout | [#6](https://github.com/dsprogramming/qa-bug-reports-demo/issues/6) |
