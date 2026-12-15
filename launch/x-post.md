# OpenBot Native X post

Status: draft, not posted. X posting access is not available in this environment.

## Short post

OpenBot Native — an experimental Rust + Tauri v2 shell for OpenBot on Windows & Linux.
It reuses OpenBot's shared SolidJS UI with a Rust loopback account bridge.
Linux x64 release built; Wayland gate passed.
Unofficial community port. Code: github.com/rh0kzy/openbot

## Thread follow-up

1/ Build status: Linux x64 .deb and AppImage are built; Windows x64 NSIS installer and exe are built by GitHub Actions on the fork. The AppImage passed 9 of 9 E2E checks.

2/ What is Rust here: Tauri v2 window, loopback HTTP server, embedded web assets, and an account proxy with a Rust cookie jar. The OpenBot web UI stays shared. No Electron data, no openbot:// claim, no openbot.db access.

3/ Verified on Omarchy + Hyprland native Wayland: window opens, OpenBot sign-in screen renders, /api/browser/v1/session proxy returns the expected 401. Linux x64 .deb and AppImage packages build.

4/ Limits: full email sign-in and a live host turn are not verified yet. X11/XWayland under WebKitGTK renders blank here (issue #21609). Upstream PR waits for issue #28014 approval and a signed CLA.

## Visual

- Source: launch/x-post-card.html (HTML + CSS + JS canvas grid)
- Render: launch/x-post-card.png (1600x900)
- Screenshot: launch/app-screenshot.png (real Linux Wayland build)
