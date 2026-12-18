---
title: Compatibility
description: Tested environment and limits of compatibility claims.
lead: This matrix describes the known test baseline, not a guarantee for other versions or environments.
---

## Tested matrix

| Area | Known baseline |
|---|---|
| Minecraft server | Paper 26.2, build 112 tested |
| Simple Voice Chat | 2.6.21 verified; newer versions are not guaranteed |
| ProtocolLib | Compile API 5.4.0; runtime test 5.5.0-SNAPSHOT-583353e; other builds not guaranteed |
| Java | Java 21 to build; JDK 25 at runtime |
| Front and TURN | Build with the same toolchain as Core |
| CI | Dual-JDK checks for build and runtime |
| WebRTC native | Build separately for each target OS and architecture |

## Browsers and devices

Use a current desktop browser with WebRTC support. Microphone access requires a secure context (HTTPS or localhost) and explicit permission. Behavior also depends on browser, audio device, firewall and NAT. Mobile browsers may be limited by background operation, power saving, audio-device changes and permissions; mobile use is not a compatibility guarantee.

## Target platforms

Native WebRTC libraries depend on operating system and architecture. Supply and test the matching artifact on each target. A successful build on one platform does not imply support for others.
