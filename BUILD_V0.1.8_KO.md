# OBS Multi-RTMP custom v0.1.8 — storage availability API

## What's new
- Keeps the v0.1.7 backup stream-key API.
- Adds a local API that reads available storage capacity for OBS's current recording directory.
- The browser dock obtains the path from OBS WebSocket \`GetRecordDirectory\`; the plugin checks the volume containing that directory.
- The response includes \`availableBytes\`, \`freeBytes\`, \`totalBytes\`, and \`rootPath\` (drive root only). It does not return the full recording directory.
- \`/multi-rtmp.json\` advertises \`storageApiVersion: 1\`.

## API
- Method: \`POST\`
- URL: \`http://127.0.0.1:8766/multi-rtmp/storage\`
- JSON request: \`{"directory":"D:/Recordings"}\`
- Expected response: \`{"ok":true,"apiVersion":1,"availableBytes":...,"freeBytes":...,"totalBytes":...,"rootPath":"D:/"}\`
- The endpoint accepts only the local OBS browser dock's opaque \`Origin: null\` and the server listens only on \`127.0.0.1\`.

## Build
A push to \`build-v0.1.7\` starts the Windows x64 GitHub Actions build. It applies the checked-in v0.1.7 source patch followed by the v0.1.8 storage API patch, builds the plugin, packages ZIP and Installer EXE, and uploads both as an Actions artifact.

## Notes
- The estimated time in the v3.1.3 dock uses the last 8–30 seconds of actual recorded file growth, divided into the volume's currently available bytes.
- The estimate is not a guarantee: scene complexity, recording pauses, other files written to the same drive, and simultaneous recordings can change the remaining time.
- Back up the existing plugin and OBS Multi-RTMP settings before replacing an installed plugin. Do not expose port 8766 outside localhost.
