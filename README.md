# AJ Helper — releases

Only signed update files (`AJHelper-<version>.ajup`) are published here, one per GitHub release.
AJ Helper (Administration > Mise à jour > *Chercher en ligne*) downloads the newest one and installs it
**only if** it is signed by the publisher's key, intact, and newer than the installed version.

## Publish a version (ItsAj)
1. Download `AJHelper-Setup-<version>.exe` (artifact **AJHelper-Setup** of the `installer` workflow in the code repo).
2. AJ Helper Studio > **Mise à jour**: choose it, type your password → `AJHelper-<version>.ajup`.
3. Here: **Releases > Draft a new release**, tag `v<version>`, attach the `.ajup`, **Publish release**.

This repository must be **public** for AJ Helper to download without any token (it is private until the
code-hardening step is done, by decision of 18/12/2026).
