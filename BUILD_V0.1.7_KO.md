# OBS Multi-RTMP custom v0.1.7 — Windows x64 build

## What this branch contains
- Builds from the existing, repository-tracked v0.1.5 full-source archive.
- Applies the exact source delta from custom v0.1.5 to v0.1.7.
- Keeps the v0.1.6 OBS Settings hotkey and adds the v0.1.7 local backup stream-key write API.
- Leaves the default master branch unchanged.

## v0.1.7 additions
- GET http://127.0.0.1:8766/multi-rtmp.json advertises writeApiVersion: 1.
- POST http://127.0.0.1:8766/multi-rtmp/key accepts targetId and streamKey.
- The write API accepts the local OBS dock opaque Origin "null" only and binds to 127.0.0.1.
- A backup target must be stopped before its key can be changed.
- The supplied key is not echoed in the response or written to logs.

## Build
A push to build-v0.1.7 automatically starts the Windows x64 GitHub Actions workflow. The workflow applies the checked-in patch to the verified v0.1.5 archive, builds and packages the plugin, then uploads a ZIP and Installer EXE as the workflow artifact.

## Important
The source changes are committed, but the binary plugin is not considered built until the GitHub Actions run succeeds. Install only the artifact from a successful run. Back up the existing plugin and OBS Multi-RTMP settings file before replacing an installed plugin. Do not expose port 8766 outside localhost.
