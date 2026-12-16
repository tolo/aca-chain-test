# Multiply Function

**Plan**: docs/specs/multiply/plan.json
**Story-ID**: S01

## Feature Overview and Goal

**Intent**: Callers of the calculator can multiply two numbers, alongside the existing add and subtract.

**Expected Outcomes**:

- [OC01] `calc.multiply(a, b)` returns the product of its two numbers.
- [OC02] The behavior is covered by a unit test in the project's suite.


## Acceptance Scenarios

- **S01 [OC01,OC02] Multiplying two positive numbers**
  - **Given** the numbers 4 and 3
  - **When** `multiply(4, 3)` is called
  - **Then** the result is 12
  - **Proof**: `test_calc#CalcTest.test_multiply` – red at spec time

- **S02 [OC01,OC02] Multiplying by zero and by a negative number**
  - **Given** the numbers 5 and 0, and the numbers -2 and 3
  - **When** `multiply(5, 0)` and `multiply(-2, 3)` are called
  - **Then** the results are 0 and -6
  - **Proof**: `test_calc#CalcTest.test_multiply_zero_and_negative` – red at spec time


## Scope & Boundaries

### Work Areas
- `calc.py` – new `multiply` function
- `test_calc.py` – tests for `multiply`

### What We're NOT Doing
- A `divide` function or any other operation – not requested.
- Input validation or type coercion – `add` and `subtract` have none.


## Architecture Decision

**Approach**: Add `multiply(a: float, b: float) -> float` to `calc.py`, returning `a * b`, in the style of `add` and `subtract`.


## Implementation Plan

### Implementation Tasks

- **TI01** `calc.multiply` exists and returns the product of its arguments
  - Follow `calc.py#subtract` for signature and typing.
  - **Verify**: `test_calc#CalcTest.test_multiply` – returns 12 for (4, 3)
  - **SATISFIES**: S01

- **TI02** `test_calc.py` covers multiply, including zero and negative operands
  - Follow `test_calc.py#CalcTest.test_subtract`; import `multiply` alongside `add`, `subtract`.
  - **Verify**: `cmd: python3 -m unittest -v` – exit 0, both new tests listed as passing
  - **SATISFIES**: S01, S02


## Implementation Observations

- Reviewed: no subagent review spawned; own diff pass against the FIS found nothing. Tests were written first and failed (ImportError) before `multiply` was added.
