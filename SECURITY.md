# Security policy

## Reporting a vulnerability

Please report security problems privately, not in a public issue. Use GitHub's
private reporting: on the repository's **Security** tab, choose **Report a
vulnerability**. Omadjinn is a one-person project, so reports are read and
answered as time allows. Credit goes in the release notes unless you would
rather not be named.

## Supported versions

Only the latest release gets security fixes.

## What Omadjinn does to stay safe

- Omadjinn makes no network connections and never asks for root.
- It reads and writes only its own files (layouts, a small state file) and the
  window rules and key binds it sets through Hyprland.
- The layout name fields are read-only to Qt and handle typing themselves, so
  Omadjinn never reads the clipboard.
- No text input stays alive in the shell while the settings panel is closed.
- It runs the helper scripts in `bin/` and `xdg-open` with argument lists, not
  shell strings.

## How releases are checked

Every release passes a security gate first: automatic checks
(`node scripts/precheck.mjs`: secrets in code and history, known-vulnerable
dependencies, static analysis of the shell, Python, Lua and QML code, tests),
a manual review of the diff with a threat model, and a test install on a clean
virtual machine. The gate is built on NIST SSDF, OWASP ASVS and the OpenSSF
Baseline. Passing it means the checks were done and recorded, not that
Omadjinn is certified safe.
