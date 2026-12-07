# AI Usage Log
## Entry 1 - Week 1 Lab
- Tool: GitHub Copilot Chat
- What I asked: Write a Python function average(grades) that returns the average of a list of numbers.
- What it gave me: A two-line function (`def average(grades): return sum(grades) / len(grades)`) that divides the sum of the list by its length.
- What was wrong or missing: It did not handle an empty list (`[]`), which caused a `ZeroDivisionError` instead of returning `0` as required by the lab rules.
- How I checked it: I wrote unit tests in `test_grades.py` (testing a normal list, a single grade, an empty list, and a custom edge case) and ran `python -m pytest`.
- What I changed: Added an `if not grades: return 0` check at the start of `average(grades)` in `grades.py` so empty lists return `0` and all pytest checks pass.