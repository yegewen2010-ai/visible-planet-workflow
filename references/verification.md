# Acceptance checks

Record the environment, configuration, action, expected outcome, observed evidence and verdict for each relevant check. Use pass, fail, blocked or out of scope. A mock proves only the tested contract.

## Before connecting

1. Record baseline application behavior using existing local tests. Identify requests, outputs, billing boundaries and failure paths. Avoid chargeable calls.
2. Confirm the evidence inventory, mode labels and user permissions. Validate that unknown nodes cannot silently become active.
3. Use isolated local test fixtures for automated checks only. Keep fixtures out of the delivered viewer and its normal runtime. Adding a user-facing simulation or replay needs explicit permission.

## Event checks

| Test | Expected observation |
| --- | --- |
| Single successful operation | One dispatch and one observed return, opposite directions, log links and measured interval |
| Two overlapping operations | Responses arriving in reverse order still match the correct attempts |
| Retry and duplicate delivery | Each actual attempt appears once. Duplicate signals produce no extra pulse |
| Local rejection before dispatch | Local error only, no external beam |
| Provider error and timeout | Observed failure response travels back. Timeout leaves remote outcome unknown |
| Missing source or lost connection | Explicit gap or disconnected label, no invented traffic |
| Out-of-order signals | Late start does not reopen completed operation |
| Sensitive or malformed fields | Unknown fields excluded before transport. No secret appears in the log, DOM, storage, screenshots or observer messages |
| Replay or simulation declined | No synthetic activity, fallback button that auto-plays, or unlabeled sample data |

## Integration and rendering

- Compare the observer closed, active, slow and deliberately unavailable. Verify original results, errors, request counts, retry behavior and caller cancellation stay intact.
- Check that closing, reopening and switching sessions clear stale state and do not multiply listeners. Test an event burst, memory bounds, hidden-tab throttling and disposal.
- Inspect desktop and narrow layouts with the log open. Check movement, focus, zoom, reset, keyboard navigation, touch alternatives, reduced motion, filtering, clearing and the no-graphics fallback.
- Test both served and standalone entry points if supplied. Check local assets with the network disabled. Only call an artifact self-contained after verifying it has no external file or network requirement for its advertised offline features.

## Handoff format

Provide a short table of deliverables and launch steps. Summarize verified live paths, known gaps, approved non-live modes, privacy choices, tests and limitations. Identify any changes needed to remove the observer. Include genuine screenshots only when captured. Label test-only images.
