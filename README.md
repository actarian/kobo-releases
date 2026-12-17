# Kobo releases

The Windows installers of the Kobo desktop app, one release per version (`vX.Y.Z`).

Download `Kobo_X.Y.Z_x64-setup.exe` from the [latest release](https://github.com/actarian/kobo-releases/releases/latest) and run it. It installs for the current user, with no administrator rights.

An installed Kobo updates itself from here: it reads `latest.json` of the latest release, and installs only an installer whose signature matches the key it was built with.

This repo holds no code. The release workflow of the Kobo repo publishes each release here. Do not upload files by hand.
