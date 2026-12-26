# Event handling

## Map the evidence

Work from an authorized operation trace or documented event hook. Record the smallest supported claim at each boundary.

| Evidence | Safe display | Unsupported conclusion |
| --- | --- | --- |
| Code or configuration only | Dashed potential route with evidence label | Any packet in flight |
| Browser submits a job to the app | Client to app request | App called a provider |
| Server starts an outbound request | Dispatch to the named service | Delivery or successful processing |
| Response headers arrive | Inbound response and observed status | Response body validated |
| Application validation completes | Local completion or rejection | Additional provider reply |
| Timeout or missing signal | Local error or unknown outcome | Invented return transmission |

A failed response with an observed status can travel back in the error color. A local rejection, cache hit or missing credential stays at the originating node. Show recorded facts as delayed if they arrive only after completion.

## Design an adapter

Prefer an existing, scoped subscription. Keep rendering outside the application transaction. If authorized instrumentation is necessary, observe the narrowest boundary with read-only event copies. Guard the observer independently so it cannot mask errors, change return values, consume a stream or delay the business operation. Keep queues bounded and report dropped events. Avoid global request interception.

Build new records from an allowlist. Example normalized shape for a documented transport event, for reference only.

```json
{
  "eventId": "e-17",
  "operationId": "op-5",
  "attempt": 1,
  "phase": "dispatch",
  "source": "coordinator",
  "target": "index",
  "step": "lookup",
  "timeMs": 1735689600000,
  "mode": "live"
}
```

Use opaque, session-local IDs. Map names and steps to a known registry. Admit only approved numeric counts, bounded status codes and measured durations as optional fields. Omit unknowns. Never derive IDs from private text. Exclude raw URLs, query parameters, headers, account IDs, filenames, prompt or document text, stack traces and provider messages. Validate types, lengths, ranges, sender, session and membership before rendering. Render text literally.

## Reduce the stream

- Deduplicate within a bounded window by event ID and session. Pair start and end by operation, edge and attempt. Track overlapping operations independently.
- Order by source sequence when available. Distinguish event time from receipt time. A late start must not reopen a completed attempt. Preserve orphan responses with an unknown start. Do not create a missing event.
- Measure elapsed time within one clock domain, preferably monotonic. Label units and the measured interval. For incompatible clocks, show unavailable.
- Keep pending counts per node. An event on one edge must not clear another active edge. Count retries as separate attempts. Never trigger a retry.
- On disconnection, flag stale state, expire pending entries as unknown and stop new pulses. Reconnect only the approved observer, with backoff and cancellation. Resume from a supported cursor or show a gap.
- On close or session change, detach listeners, stop timers and clear in-memory records. Default to no persistent storage.

## Keep modes separate

For approved replay, load only sanitized historical records with provenance. For approved simulation, use an isolated synthetic source. Never contact production endpoints from either mode. Show a persistent mode label on the scene, log and screenshots. Stop the prior source and clear its state before switching. Keep the user in control of playback. A recorded trace is never live.
