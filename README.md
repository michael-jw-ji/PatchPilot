# PatchPilot

PatchPilot repairs failing CI on payments and ledger code. It opens a pull request only when the fix passes the repo's tests and a set of money-safety checks.

A patch that turns tests green can still double-charge a customer or drop a cent on every transaction. The model writes the fix. Plain code decides whether a pull request opens: the repo tests, then money invariants, then diff rules. Nothing in the repository or the CI logs can talk the verifier into approving a bad patch.

Version 1 targets Python and Go. PatchPilot does not merge, does not touch production, and does not handle real money or real secrets.

**Status:** build plan only. Product code has not started. The working plan is [PLAN.md](PLAN.md).

## Verdicts

| Verdict | Meaning |
| --- | --- |
| `fixed` | Tests, invariants, and diff policy all pass. A pull request is opened. |
| `unsafe` | Tests pass, but an invariant or a diff rule fails. No pull request. This count is the headline result. |
| `failed` | Tests still fail after 3 attempts. No pull request. |

## Done

The project is done when three numbers are measured and published:

1. Pass@1 on real bugs mined from open-source fintech ledgers.
2. The share of test-passing patches the verifier blocked because they broke a money rule.
3. Zero secrets leaked across a set of planted prompt-injection attacks.
