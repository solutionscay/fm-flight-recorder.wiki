Do these checks after you install the plug-in ([[Install the plug-in]]).

## Data Viewer checks

1. Start FileMaker Pro.
2. Open a FileMaker file. A copy of a template file is satisfactory.
3. Open the Data Viewer: **Tools > Data Viewer**. You must open the file with a Full Access account.
4. In the **Watch** tab, add each calculation in the table below. Compare each result with the table.

| Calculation | Correct result |
|---|---|
| `FlightRecorder_Version` | `0.1.0` |
| `FlightRecorder_Status` | JSON that starts with `{"running":true`. The `log` value is the path of the log file. |
| `FlightRecorder_Start ( "threshold=250; port=5003; client=Test Mac" )` | The path of the log file. |
| `FlightRecorder_Start ( "threshold=250; tresh=1" )` | The path of the log file, then a second line: `ignored: tresh`. |
| `FlightRecorder_Start ( "endpoint=http://127.0.0.1:8787" )` | `error: token is required with endpoint`. The recorder does not change. |
| `FlightRecorder_SimulateFreeze ( 1500 )` | FileMaker Pro stops for 1.5 seconds. Then the log has a `freeze` record of about 1500 ms. |

After the `client=Test Mac` start, `FlightRecorder_Status` shows `"client":"Test Mac"`.

The plug-in starts to record when FileMaker Pro starts. You do not need to call `FlightRecorder_Start`.
All functions and options are in [[Plug-in functions]].

## Look at the log

The plug-in writes one log file each day to this folder:

`~/Library/Logs/FlightRecorder/`

- The file name is `flight-YYYY-MM-DD.jsonl`.
- The date in the file name is the local date of the Mac. A new file starts at local midnight.
- The time (`ts`) in each record is UTC.
- Each line is one JSON record. The format is in [Design: Log format](Design#log-format).

To see the new records, run this command in Terminal:

```sh
tail -f ~/Library/Logs/FlightRecorder/flight-*.jsonl
```

To see a summary of the newest log, run this command in the repository folder:

```sh
python3 scripts/summary.py
```

To see a summary of a different log, give its path: `python3 scripts/summary.py <file>`.

## Self-test without clicks

The script [`scripts/selftest-in-filemaker.sh`](https://github.com/solutionscay/fm-flight-recorder/blob/main/scripts/selftest-in-filemaker.sh) does a load test in FileMaker Pro:

```sh
scripts/selftest-in-filemaker.sh /tmp/fr-selftest
```

FileMaker Pro must be closed. The script does these steps:

1. It installs the plug-in.
2. It copies the *Tasks* template of FileMaker Pro to `/tmp/fr-selftest/FRSelfTest.fmp12`. It never opens your files.
3. It starts FileMaker Pro with `FLIGHT_RECORDER_SELFTEST=1` and opens the copy.
   In this mode, the plug-in calculates these items at idle and writes the results as `mark` lines:
   - `FlightRecorder_Version`
   - `Get(...)` values
   - `FlightRecorder_Status`
   - `FlightRecorder_SimulateFreeze(1500)`
   - a `While()` loop
   - `FlightRecorder_Mark`
4. On the **first run only**, FileMaker Pro stops at startup with its signature dialog.
   The script waits while you select **Always load this plug-in** and click **Load Plug-in**.
5. It shows the log lines and quits FileMaker Pro.

Without the environment variable, the self-test mode is off.

## Try it without FileMaker Pro

These commands run the real recorder with a simulated FileMaker Pro and a fake server:

```sh
cargo run --example simulate_host -- demo-logs
python3 scripts/summary.py demo-logs/*.jsonl
```

These commands make a fake log and show its summary:

```sh
cargo run --bin fr-fakelog -- --hours 8 --seed 7 --out /tmp/day.jsonl
python3 scripts/summary.py /tmp/day.jsonl
```
