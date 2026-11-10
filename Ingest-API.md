The ingest API is the contract between the plug-in (the client) and the companion server.

**The full contract is in the repository:** [`docs/ingest-api.md`](https://github.com/solutionscay/fm-flight-recorder/blob/main/docs/ingest-api.md).
It stays in the repository because the tests of the plug-in and the server read its JSON examples. If the document and the code do not agree, the tests fail.

## Summary

| Method and path | Token | Use |
|---|---|---|
| `POST /api/v1/events` | yes | A batch of events from one client and one session |
| `POST /api/v1/ping` | yes | The client is alive, with its counters |
| `GET /api/v1/health` | no | The server is up |
| `GET /api/v1/status` | no | Listen address, clients, last event, time zone, versions |
| `GET /api/v1/token`, `POST /api/v1/token` | no | Show the Event token, or make a new token |
| `GET /api/v1/flags`, `GET /api/v1/freezes` | no | Flags and freezes for the dashboard and for scripts |

- Transport: plain HTTP on the LAN. HTTPS is not built ([#55](https://github.com/solutionscay/fm-flight-recorder/issues/55)).
- Authentication: `Authorization: Bearer <event token>` on `/api/v1/events` and `/api/v1/ping`.
- Body: JSON, UTF-8. Times: UTC, ISO-8601 with milliseconds and `Z`.
- Event id: (`session_id`, `seq`). The server keeps one copy of each id, so a retry is safe.
- The items of `events[]` are the lines of the JSONL log ([Design: Log format](Design#log-format)).

## What the plug-in does

- It sends a batch at 200 events, or 5 s after the first event that waits.
- It sends a ping about every 60 s.
- If the server cannot be reached, it keeps the batches in a spool on disk and tries again later.
- After `401`, it stops to send until the next `FlightRecorder_Start`.

The details are in [Design: How it works](Design#how-it-works).
