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

## Create a release

Release workflows run for pushed `v*` tags; pushing to `main` does not create a release. Start from a clean, up-to-date `main` in all repositories and make sure their tests pass. Use one version value throughout, for example:

```bash
VERSION=v1.0.0-alpha.1
```

`CORE_REPO_TOKEN` must be configured with read access to the `plugin-webserver` repository so the Core release can download the Front jar. Without this token, the Core release is still created, but its `modules.lock.json` is empty and no module is downloaded.

Tag and publish `plugin-webserver` first, then wait for its release workflow to finish and confirm the release asset exists. These commands create annotated tags; run them from the parent directory where `VERSION` is set:

```bash
cd plugin-webserver
git switch main
git pull --ff-only
git tag -a "$VERSION" -m "Release $VERSION"
git push origin "$VERSION"
```

Check the workflow and release asset before continuing:

```bash
gh run list --repo SimpleVoiceChatWeb/plugin-webserver --limit 10
gh release view "$VERSION" --repo SimpleVoiceChatWeb/plugin-webserver
```

Optionally publish `plugin-turn` next, using the same `VERSION`, and wait for its release to finish:

```bash
cd ../plugin-turn
git switch main
git pull --ff-only
git tag -a "$VERSION" -m "Release $VERSION"
git push origin "$VERSION"
gh run list --repo SimpleVoiceChatWeb/plugin-turn --limit 10
gh release view "$VERSION" --repo SimpleVoiceChatWeb/plugin-turn
```

Tag Core last. The Prepare release module lock step needs the already published Front jar to download:

```bash
cd ../plugin
git switch main
git pull --ff-only
git tag -a "$VERSION" -m "Release $VERSION"
git push origin "$VERSION"
gh run list --repo SimpleVoiceChatWeb/plugin --limit 10
gh release view "$VERSION" --repo SimpleVoiceChatWeb/plugin
```

After the Core workflow completes, verify the lock embedded in the fat jar (adjust the jar path or version if needed):

```bash
unzip -p build/libs/*-fat.jar modules.lock.json
```

The current workflow sets `prerelease: false`, so a tag such as `v1.0.0-alpha.1` initially creates a non-prerelease GitHub release. To mark that release as an actual alpha/prerelease after it exists, run:

```bash
gh release edit "$VERSION" --repo SimpleVoiceChatWeb/plugin --prerelease
```

Alternatively, change the workflow setting before tagging.
