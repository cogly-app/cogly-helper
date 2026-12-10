# cogly-helper

The Windows sandbox helper for Cogly, built by CI so no user machine has to compile it.

Cogly runs commands inside a Windows AppContainer. The small C# program that creates that container
is `cogly-sandbox-host.exe`. It is compiled from the app's own source tree and published here so the
app can fetch it without a token.

This repository is public on purpose: the app has to download the exe from a URL that works without
authentication. The app's source is not here.

## Files

- `manifest.json` - what the app reads: version, file name, SHA-256, size and the download URL.
- `cogly-sandbox-host.exe` - the helper itself, a .NET Framework 4 executable.
- `cogly-sandbox-host.json` - the same sidecar the app already understands: `file`, `version`, `sha256`.

## How the app uses it

1. Read `manifest.json`.
2. If the manifest's `version` is not the helper source version the app was built against, stop.
   Nothing is downloaded and nothing is written.
3. Download the exe and check its size and SHA-256 against the manifest.
4. Place it in the app's data folder and run it once as a handshake. If the handshake fails the exe
   is deleted, and the app compiles the helper from its own bundled source instead.

A stale or tampered file is ignored, never run.

## Rebuilding

The helper is built by the `cogly-build` workflow in the private build repository. Publishing a new
version means replacing all three files here in one commit.
