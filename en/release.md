---
title: Release & installation
description: Alpha status, manual installation and updates for Core, Front and TURN.
lead: Operating notes for the current alpha. Artifacts are installed manually at present.
---

## Status and artifacts

SimpleVoiceChatWeb is alpha software. There is currently no stable public source release. Module downloads are opt-in; there is no automatic download by default (`modules.autoDownload=false`). Install Core, Front and TURN only from artifacts you built or obtained from an explicitly provided source. Check versions and origin before using them on a production server.

## Manual installation and updates

1. Stop the Paper server and back up the world, plugin configuration, data directories and required credentials.
2. Put the Core jar in `plugins/`. Optional Front and TURN jars also go in `plugins/`; enable their module names in the Core configuration.
3. Start the server and check logs, module state and connectivity.
4. To update, stop the server, make another backup, replace jars and restart. Changes are not hot-reloaded.

`modules.autoDownload` defaults to `false`, so startup downloads nothing. The manual module download is not a general public release channel either. Future release module locks require Core and module repositories to use matching `v*` tags. This is a build/lock rule, not a promise that public releases exist.

## Build environment

The plugin build requires Java 21. Current server runtime uses JDK 25; build JDK and runtime JDK are separate requirements. Build Front and TURN with the same toolchain as Core. Native WebRTC artifacts must be built separately for each operating system and architecture and supplied for the target system.
