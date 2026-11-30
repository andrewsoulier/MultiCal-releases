# MultiCal releases

This public repository only hosts signed macOS builds of MultiCal and the Sparkle auto-update feed (`appcast.xml`).

- **Download:** grab the latest `MultiCal-<version>.zip` from [Releases](https://github.com/andrewsoulier/MultiCal-releases/releases/latest), unzip it, and move `MultiCal.app` to `/Applications`.
- **Updates:** installed copies check `appcast.xml` daily (and via MultiCal > Check for Updates…) and update themselves. Every update is EdDSA-signed and verified by Sparkle before it installs.

The source code lives in a separate private repository. Nothing here is source code.
