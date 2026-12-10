# Multiply function

**Plan**: docs/specs/multiply/plan.json
**Story-ID**: S01

## Feature Overview and Goal

**Intent**: Callers of the calculator can multiply two numbers, alongside the existing add and subtract.

**Expected Outcomes**:

- [OC01] `calc.multiply(a, b)` returns the product of its two arguments.
- [OC02] The behavior is covered by a unit test that runs in the project's suite.


## Acceptance Scenarios

- **S01 [OC01,OC02] Multiplying two numbers**
  - **Given** the calculator module
  - **When** `multiply(4, 3)` is called
  - **Then** the result is `12`

- **S02 [OC01,OC02] Multiplying by zero and negatives**
  - **Given** the calculator module
  - **When** `multiply(-2, 3)` and `multiply(5, 0)` are called
  - **Then** the results are `-6` and `0`


## Scope & Boundaries

### Work Areas
- `calc.py` – new `multiply`
- `test_calc.py` – new `test_multiply`

### What We're NOT Doing
- Adding divide or other operations – not requested.


## Architecture Decision

**Approach**: Add `multiply(a: float, b: float) -> float` returning `a * b`, matching `add`/`subtract` in `calc.py` (signature and style).


## Implementation Plan

### Implementation Tasks

- **TI01** `calc.py` exposes `multiply(a, b)` returning their product, typed like `calc.py#add`.
  - **Verify**: `cmd: python3 -m unittest test_calc.CalcTest.test_multiply` – product of positives, a negative, and zero are all correct.
  - **SATISFIES**: S01, S02

- **TI02** `test_calc.py` imports `multiply` and has `CalcTest.test_multiply` asserting the S01 and S02 values, following `test_calc.py#CalcTest.test_add`.
  - **Verify**: `cmd: python3 -m unittest -v` – the full suite passes, including `test_multiply`.
  - **SATISFIES**: S01, S02
