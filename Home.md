![FM Flight Recorder: records each FileMaker Pro freeze, by client, and splits it into server wait and client time](https://raw.githubusercontent.com/solutionscay/fm-flight-recorder/main/docs/images/banner.png)

> **Warning:** This is a prototype. It is not ready for production. Data formats and options can change.

# FM Flight Recorder

FM Flight Recorder is a plug-in for FileMaker Pro on macOS.
It records each freeze of the FileMaker Pro client that is 250 ms or longer.

For each freeze, the plug-in records:

- The start time and the duration of the freeze.
- The file, the layout, the script, and the account before and after the freeze.
- The number of round trips to FileMaker Server during the freeze.
- The time that the client waited for FileMaker Server.

The plug-in can send the events to the companion server (`fr-server`) on your LAN.
The companion server keeps the events and shows them in a dashboard.

## Status: pre-alpha

- The plug-in loads in FileMaker Pro 26.0.3 on macOS.
- The plug-in records freezes in FileMaker Pro 26.0.3 on macOS.
- We did not test the plug-in with a file on FileMaker Server.
- We did not test the plug-in and the server together at a site.

## Pages

| Page | What it tells |
|---|---|
| [[Install the plug-in]] | Tools, the Claris SDK, build, test, install and remove the plug-in on a Mac. |
| [[Try it in FileMaker]] | The Data Viewer checks and the log. |
| [[Plug-in functions]] | The functions, the `FlightRecorder_Start` options and the `FlightRecorder_Status` fields. |
| [[Companion server]] | Build, run and remove `fr-server` on a LAN Mac, and connect FileMaker Pro. |
| [[Dashboard]] | The pages and the URLs of the dashboard. |
| [[Ingest API]] | The API between the plug-in and the server. |
| [[Design]] | How it works, the log format, the server design, the test plan and the known limits. |
| [[SDK notes]] | Notes about the Claris FileMaker Plug-in SDK. |
| [[Troubleshooting]] | Problems and their solutions. |

The source code is at <https://github.com/solutionscay/fm-flight-recorder>.
