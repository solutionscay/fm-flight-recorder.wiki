The plug-in adds these functions to FileMaker Pro.

## Functions

| Function | Result |
|---|---|
| `FlightRecorder_Version` | Gives the version of the plug-in. |
| `FlightRecorder_Start ( { options } )` | Starts the recorder again. Gives the path of the log. The options are below. |
| `FlightRecorder_Stop` | Stops the recorder. Gives a summary: `stopped: N freezes, …`. |
| `FlightRecorder_Mark ( label )` | Writes a mark with the label and the context of the script to the log. A mark in the 1 s before a freeze is attached to that freeze. A mark is not a heartbeat. |
| `FlightRecorder_Status` | Gives the status of the recorder as JSON. The fields are below. |
| `FlightRecorder_SimulateFreeze ( milliseconds )` | Stops FileMaker Pro for the given time. The maximum is 10000 ms. Use it only for tests. |

The recorder starts when FileMaker Pro starts, with the default options.
To stop the automatic start, run `launchctl setenv FLIGHT_RECORDER_NO_AUTOSTART 1` in Terminal, then start FileMaker Pro again.

## Options of FlightRecorder_Start

Put the options in one text value. Put a semicolon between two options.

| Option | Default | Meaning |
|---|---|---|
| `threshold` | `250` | The shortest freeze to record, in ms. The range is 20 to 600000. |
| `port` | `5003` | The FileMaker Server port for the round-trip counter. `0` turns the counter off. Use `443` if HTTPS tunneling is on. |
| `sample_ms` | `2` | The interval to read the network counters, in ms. |
| `context_ms` | `250` | The interval to read the context (file, layout, script, account), in ms. |
| `scripts` | `0` | `1` lets the plug-in read the context while a script runs. |
| `dir` | `~/Library/Logs/FlightRecorder` | The log folder. |
| `endpoint` | none | The companion server URL. It must start with `http://`. |
| `token` | none | The Event token of the companion server. You must give it with `endpoint`. |
| `client` | the macOS computer name | The client name in the events. |

If the plug-in does not know an option, the second line of the result shows it, for example `ignored: tresh, port=abc`.
If the value of `endpoint` is not correct, or `token` is missing, the result starts with `error:`. Then the recorder does not change.

Example with the companion server ([[Companion server]]):

```
FlightRecorder_Start ( "endpoint=http://192.168.1.10:8787; token=<event token>; threshold=250; port=5003" )
```

## Fields of FlightRecorder_Status

To get one field, use `JSONGetElement`, for example `JSONGetElement ( FlightRecorder_Status ; "last_send_error" )`.

| Group | Fields |
|---|---|
| Recorder | `running`, `heartbeats`, `idle_messages`, `freezes`, `threshold_ms`, `in_freeze_ms` (the length of the current freeze), `last_context`, `log` (the log path) |
| Identity | `client`, `endpoint` (never the token), `session_id`, `last_seq` |
| Errors | `write_errors` and `last_write_error` (failed writes of the log or the install id), `events_lost` (the writer did not keep up) |
| Sending | `queued`, `sent`, `dropped`, `spooled`, `duplicates`, `send_failures`, `last_send`, `auth_failed`, `pings`, `last_ping`, `last_send_error` |

Without an endpoint, the sending fields are 0 or empty.

To see if the plug-in can send to the companion server, look at these fields:

- `sent`: the number of events that the server received.
- `spooled`: the number of events in the spool. The plug-in keeps them on disk while it cannot connect to the server.
- `last_send_error`: the last error of the connection to the server.
- `write_errors` and `last_write_error`: errors of the log file.
