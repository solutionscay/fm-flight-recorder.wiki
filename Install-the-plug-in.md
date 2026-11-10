These steps install the FM Flight Recorder plug-in on a new Mac.
In FileMaker Pro, the name of the plug-in is **FlightRecorder**.
To try the plug-in after the install, see [[Try it in FileMaker]].

## What you need

- A Mac with macOS 11 or later. An Apple silicon Mac or an Intel Mac is satisfactory.
- FileMaker Pro 26.0.3.
- The Xcode command line tools.
- Rust 1.90 or later, with the `aarch64-apple-darwin` and `x86_64-apple-darwin` targets.
- The Claris FileMaker Plug-in SDK 26.0.3.

## Install the tools

Do these steps one time on each Mac.

1. Open Terminal.
2. Install the Xcode command line tools:

   ```sh
   xcode-select --install
   ```

3. Install Rust. Go to <https://rustup.rs> and obey the instructions on that page.
4. Close Terminal, then open it again.
5. Add the two macOS targets:

   ```sh
   rustup target add aarch64-apple-darwin x86_64-apple-darwin
   ```

The build script always builds `aarch64-apple-darwin`.
If `x86_64-apple-darwin` is installed, the plug-in also runs on Intel Macs.

## Get the code

```sh
git clone git@github.com:solutionscay/fm-flight-recorder.git
cd fm-flight-recorder
```

## Get the Claris SDK

The Claris FileMaker Plug-in SDK is not in the repository.
The Claris license lets you use the SDK only to compile plug-ins.
Claris gives the SDK as a public download. You do not need a login.

1. Go to the repository folder in Terminal.
2. Download the SDK 26.0.3 and unzip it in the `sdk` folder:

   ```sh
   mkdir -p sdk
   curl -L -o sdk/fm_plugin_sdk_26.0.3.307.zip https://downloads.claris.com/DEVREL/sdk/fm_plugin_sdk_26.0.3.307.zip
   unzip -q sdk/fm_plugin_sdk_26.0.3.307.zip -d sdk
   ```

3. Make sure that the `sdk` folder has this layout:

   ```text
   sdk/
     PlugInSDK/
       Headers/FMWrapper/
       Libraries/Mac/FMWrapper.framework
   ```

Git ignores the `sdk` folder.
You can delete the zip file after you unzip it.

If the `sdk` folder has no SDK, the build uses the FMWrapper framework in FileMaker Pro.
The ABI check (`scripts/check-abi.sh`) needs the SDK headers.

## Build and test

Do these steps in the repository folder.

1. Run the tests of the plug-in and the server. You do not need FileMaker Pro for the tests.

   ```sh
   cargo test --workspace
   ```

2. Compare the plug-in ABI with the SDK headers:

   ```sh
   scripts/check-abi.sh
   ```

   The result is `ABI ok (arm64)` and `ABI ok (x86_64)`.

3. Build the plug-in:

   ```sh
   scripts/build-plugin.sh
   ```

The build puts the plug-in in `dist/FlightRecorder.fmplugin`.
The plug-in has an ad-hoc signature. This signature is satisfactory on your own Mac.

More build notes:

- Without `sdk/`, the build links against the `FMWrapper.framework` in `/Applications/FileMaker Pro.app`.
  `FMWRAPPER_FRAMEWORK_DIR` selects a different folder.
- Without the `x86_64-apple-darwin` target, the plug-in is for arm64 only.
- `SIGN_IDENTITY="Developer ID Application: …" scripts/build-plugin.sh` signs with a real identity. You do not need one on your own Mac.

## Install the plug-in

1. Quit FileMaker Pro.
2. Run the install script:

   ```sh
   scripts/install-plugin.sh
   ```

The install script copies the plug-in to this folder:

`~/Library/Application Support/FileMaker/Extensions/`

If FileMaker Pro is open, the script stops and tells you to quit FileMaker Pro.
If an earlier version of the plug-in is in the folder, the script replaces it.

## Load the plug-in the first time

1. Start FileMaker Pro.
2. FileMaker Pro cannot verify the ad-hoc signature. Thus it shows a dialog one time:
   1. Select **Always load this plug-in**.
   2. Click **Load Plug-in**.
3. Open **FileMaker Pro > Settings** (Preferences in earlier versions).
4. Click **Plug-Ins**.
5. Make sure that **FlightRecorder** is in the list and that its checkbox is selected.
6. Close the Settings window.

The plug-in starts to record when FileMaker Pro starts.
Now do the checks in [[Try it in FileMaker]].

If FileMaker Pro does not show the plug-in, see [[Troubleshooting]].

## Remove the plug-in

1. Quit FileMaker Pro.
2. Delete the plug-in:

   ```sh
   rm -rf ~/Library/Application\ Support/FileMaker/Extensions/FlightRecorder.fmplugin
   ```

3. Optional: delete the logs and the spool of the plug-in:

   ```sh
   rm -rf ~/Library/Logs/FlightRecorder
   ```

4. Optional: delete the install id:

   ```sh
   rm -rf ~/Library/Application\ Support/FlightRecorder
   ```

5. Optional: remove the "Always load" permission:
   1. Start FileMaker Pro.
   2. Open **FileMaker Pro > Settings**, then click **Permitted**.
   3. Select the FlightRecorder entry.
   4. Push the Delete key.
