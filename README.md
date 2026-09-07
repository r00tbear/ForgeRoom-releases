# ForgeRoom — releases

Built macOS packages for [ForgeRoom](https://github.com/r00tbear/ForgeRoom), a
local-first desktop app for running a team of agents on your own machine.

This repository holds **only the binaries and the update feed**. The source
lives in the private ForgeRoom repository; nothing here is built from code in
this repository.

Every release carries:

| File | What it is |
|---|---|
| `ForgeRoom-<version>-Apple-Silicon.dmg` | installer for M-series Macs |
| `ForgeRoom-<version>-Intel.dmg` | installer for Intel Macs |
| `ForgeRoom-<version>-*.zip` | the same builds, as the in-app updater fetches them |
| `latest-mac.yml` | the update feed the app reads to find a newer version |
| `SHA256SUMS-<version>.txt` | checksums for the two installers |

The app checks this repository for updates on its own. To install by hand, take
the `.dmg` that matches your Mac and verify it against `SHA256SUMS`.
