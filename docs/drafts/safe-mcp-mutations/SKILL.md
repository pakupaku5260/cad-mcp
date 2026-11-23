---
name: safe-mcp-mutations
description: Stop conditions, verification, and recovery rules for agents calling state-mutating MCP tools (files, CAD, APIs, databases).
---

# Safe MCP mutations

Use this skill whenever an agent is about to call any tool that changes state —
creating or editing files, modeling geometry, writing to APIs or databases, or
triggering external actions.

## Core invariant

A successful tool response is not the same as a correct result. `ok: true` means
the call did not error; it does not mean the intended change happened. Verify the
resulting state before declaring done.

## Check first

1. Establish ground truth: read current state (active document, file, record, list
   of entities or rows) before editing.
2. Confirm preconditions: correct target type, correct environment or profile,
   required resources available.
3. Prefer descriptive references (names, kinds, coordinates, freshly read IDs) over
   remembered indexes or handles.
4. For destructive or ambiguous operations, check whether confirmation or overwrite
   flags are needed — set them only when intentional.

## After every mutation

- Re-read state. Cached handles, indexes, and offsets go stale after any change.
- Verify the specific expected outcome (count, value, size, position), not just the
  absence of an error.
- If a mutation reports that side effects were applied, continue from current state;
  never replay the original sequence.

## When to stop

- Stop when the expected, verified state is reached and the artifact is saved or committed.
- Stop after two identical failures with the same arguments — change the plan.
- Stop if the system reports a blocked, stuck, or modal state; escalate to the user
  instead of forcing more mutations.
- Stop stacking new changes on a result whose validation already failed. Fix or
  remove the bad step first.
- Stop and ask when a retry would risk duplicate side effects (payments, emails,
  irreversible writes).

## Recovery

- Diagnose before retrying: read the error envelope (status, code, hint, side_effect)
  if available.
- Retry only when the error clearly indicates that no side effect occurred.
- On partial batch failure, resume from current verified state, not from step zero.
- Refresh all references after any applied change; pass coordinates or IDs freshly read.
- Never mark work "verified" if checks were skipped — say explicitly what was and
  was not validated.

## Common failure patterns

| Symptom | Next action |
|---|---|
| Call returned ok but nothing changed | Re-read state; check target or precondition; fix input, do not retry identically |
| Same error twice with same args | Stop, change plan or ask |
| Blocked / modal / needs confirmation | Inspect the state; respond only with an explicit whitelist, or ask the user |
| Reference not found / ambiguous | Re-query references with fresh data |
| Partial failure in batch | Continue from current state |
| Validation failed on a prior step | Fix or remove it before adding more |

## Forbidden

- Blind retries with identical arguments.
- Assuming `ok` means correct, or that untested work is verified.
- Reusing stale indexes or handles across mutations.
- Forcing past safety guards (`overwrite` / `force`) without explicit intent.
- Killing processes or using raw escape hatches to work around a blocked tool.
- Writing tool names into plans without checking that they exist.
