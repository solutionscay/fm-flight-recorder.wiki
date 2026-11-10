## FileMaker Pro does not show the plug-in

1. Make sure that the signature of the installed plug-in is correct:

   ```sh
   codesign -v --strict ~/Library/Application\ Support/FileMaker/Extensions/FlightRecorder.fmplugin
   ```

2. Look for a second copy of the plug-in in `~/Library/Application Support/FileMaker/FileMaker Pro/26.0/Extensions/`. An old copy in that folder can load in place of the new copy. Delete the old copy.
3. In the Data Viewer, look at `Get ( InstalledFMPlugIns )`.
4. Open **FileMaker Pro > Settings > Plug-Ins**. Make sure that the checkbox of **FlightRecorder** is selected.

## The plug-in does not load after a copy from a different Mac

A plug-in that you build on the same Mac has no quarantine attribute. Gatekeeper does not stop it.
If you copy the plug-in from a different Mac or from a zip file, remove the quarantine attribute before you start FileMaker Pro:

```sh
xattr -dr com.apple.quarantine ~/Library/Application\ Support/FileMaker/Extensions/FlightRecorder.fmplugin
```

## The "Load Plug-in" dialog does not come back

FileMaker Pro keeps the "Always load this plug-in" decision under **FileMaker Pro > Settings > Permitted**.
To remove the decision, select the FlightRecorder entry and push the Delete key.

## The recorder must not start with FileMaker Pro

The recorder starts when FileMaker Pro starts. To stop the automatic start:

1. Run this command in Terminal:

   ```sh
   launchctl setenv FLIGHT_RECORDER_NO_AUTOSTART 1
   ```

2. Start FileMaker Pro again.

## `net.connected` is `false`, or `round_trips` is always 0

The plug-in counts round trips on port 5003. FileMaker Pro can use port 443 when HTTPS tunneling is on.

1. Find the port that FileMaker Pro uses:

   ```sh
   lsof -nP -p $(pgrep -x "FileMaker Pro") -iTCP
   ```

2. If the port is 443, give `port=443` to `FlightRecorder_Start` ([[Plug-in functions]]).

A file that is not hosted on FileMaker Server makes no round trips.

## The plug-in does not send to the server

Look at `FlightRecorder_Status` in the Data Viewer:

- `last_send_error` shows the last connection error.
- `auth_failed` is `true` after a `401`. The token is not correct, or the server has a new token. Copy the startup script step from **Setup** again ([[Companion server]]).
- `spooled` shows the events that wait on disk. The plug-in sends them when it can connect to the server again.

If the macOS firewall is on, the server Mac must let `fr-server` accept incoming connections. Open **System Settings > Network > Firewall > Options**, and add `fr-server`.

## The build cannot find FMWrapper.framework

The error is `ld: framework 'FMWrapper' not found`.

1. Make sure that `sdk/PlugInSDK/Libraries/Mac/FMWrapper.framework` exists ([Get the Claris SDK](Install-the-plug-in#get-the-claris-sdk)), or that FileMaker Pro is in `/Applications`.
2. To use a different folder, set `FMWRAPPER_FRAMEWORK_DIR` to the folder that holds `FMWrapper.framework`.
3. If the error continues, remove the old build files of the plug-in:

   ```sh
   cargo clean -p fm_flight_recorder
   ```

## `scripts/check-abi.sh` says "SDK headers not found"

The ABI check needs the SDK headers in `sdk/PlugInSDK/Headers`. Download the SDK ([Get the Claris SDK](Install-the-plug-in#get-the-claris-sdk)).
To use a different folder, set `FM_SDK_HEADERS` to the folder that holds `FMWrapper/`.
