# Scorch Scout

This repository distributes updates for the Windows version of Scorch Scout. The launcher and source code are distributed separately.

## Stable channel

`stable.scout` contains the signed, encrypted application update. The launcher checks this file at startup and every ten minutes while open. It verifies each package before installing it. A download that finishes during a session takes effect on the next launch.

If GitHub is unavailable, the launcher uses a verified local copy or its bundled version. No GitHub account is needed. The update check sends no gameplay screenshots or ore maps.

Use only where automation is permitted.
