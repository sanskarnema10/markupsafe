# calculator-demo (test-defect-pytest branch)

Minimal pytest demo scenario for the Jenkins CI/CD autonomous remediation POC.

## Defect

`calculator.py` implements `multiply` using `+` instead of `*`.
`test_calculator.py` asserts `multiply(2, 3) == 6`, which produces a single,
deterministic `AssertionError`:

```
FAILED test_calculator.py::test_multiply - assert 5 == 6
```

## Purpose

This branch is the **test-defect-pytest** scenario for `markupsafe-ci` in the
Jenkins POC. The RCA agent is expected to:

1. Read `calculator.py` at the failing commit via GitHub MCP.
2. Identify that `multiply` uses `a + b` (returns 5) instead of `a * b` (returns 6).
3. Classify the bug as `LOGIC_ERROR`.
4. Propose a one-line fix: change `return a + b` → `return a * b`.
