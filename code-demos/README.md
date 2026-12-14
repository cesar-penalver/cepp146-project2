
# AI Coding Agent Demonstration

## Purpose

This demonstration illustrates how AI coding agents can
assist with debugging and testing while developers remain
responsible for validating software behavior.

The example uses a Python function that calculates the
average of a list of numbers.

## Team Contribution

- **Contributor:** Prashanti
- **Language:** Python
- **Focus:** Debugging, edge-case testing, code review
  and human validation.

## Original Problem

The original function produced a ZeroDivisionError when
an empty list was provided.

The initial AI-generated correction returned zero for
an empty list. Although this prevented the error, it
introduced misleading behavior because zero could also
represent a valid numerical average.

## Final Human-Reviewed Solution

The corrected implementation explicitly raises a
ValueError when the input list is empty.

```python
def calculate_average(numbers):
    if not numbers:
        raise ValueError("Cannot average an empty list")
    return sum(numbers) / len(numbers)
```

## Demonstration Files

| File | Description |
|---|---|
| [demo.py](demo.py) | Final Python implementation |
| [test_demo.py](test_demo.py) | Test cases for normal and exceptional inputs |
| [demo-results.md](demo-results.md) | Original prompt, AI-generated correction and reported test results |

## How to Run the Tests

Python 3 and pytest are required.

From the project root directory, run:

```bash
python3 -m pytest code-demos/test_demo.py -v
```

If pytest is not installed, install it in a Python
virtual environment before running the tests.

## Documented Test Results

| Test | Input | Expected Result | Reported Status |
|---|---|---|---|
| Normal input | `[10, 20, 30]` | `20` | Passed |
| Empty list | `[]` | `ValueError` | Passed |
| Single number | `[50]` | `50` | Passed |

The reported results are documented in demo-results.md.

## Coding-Agent Workflow

1. Specify the intended software behavior.
2. Request an AI-generated correction.
3. Execute the relevant tests.
4. Inspect the generated code changes.
5. Correct inappropriate behavior.
6. Approve the final implementation through human review.

## Key Learning Outcome

Passing tests does not automatically establish that
software meets its intended requirements.

AI coding agents can accelerate debugging and code
generation, but human developers must understand the
requirements, validate the results and remain accountable
for the final implementation.

## Related Project Documentation

- [Project Overview](../README.md)
- [Research Verification Log](../research-notes/claim-verification.md)
- [Group Reflection](../reflection.md)
- [Presentation Script](../presentation-materials/video-script.md)
- [Video Verification](../presentation-materials/video-verification.md)
- [Collaboration Evidence](../COLLABORATION.md)
