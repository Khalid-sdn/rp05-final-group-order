# Test plan

Test cases for the group order rules in rules.py. Run them with `python -m pytest -q`.

| ID | Function | Inputs | Expected result | Why |
|---|---|---|---|---|
| TC1 | can_create | people 2, total 100 SAR | True | Edge value: exactly the 100 SAR minimum |
| TC2 | can_create | people 2, total 99 SAR | False | Just past the edge: 1 SAR below the minimum |
| TC3 | order_status | total 99 SAR | "on_hold" | Special rule: just before 100 SAR |
| TC4 | order_status | total 100 SAR | "ready" | Special rule: exactly at 100 SAR |

## Result before the fix

TC3 fails: order_status(99) gives "ready" instead of "on_hold". Reported in the bug issue.
