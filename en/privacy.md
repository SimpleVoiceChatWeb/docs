---
title: Privacy and data flows
description: Connection and session data processed by SimpleVoiceChatWeb.
lead: A practical overview for server operators and players; not a legal assurance.
---

## Player and connection data

The server associates a session with the player UUID and name. The client IP is processed for connections, rate limits and diagnostics. Behind a trusted local proxy, forwarded headers such as `X-Forwarded-For` can affect the resolved address; trust these headers only from controlled proxies. Connection, error and rate-limit events may appear in server and proxy logs.

## Invites and sessions

`/voice link` creates a single-use invite code valid for five minutes. After redemption, the server holds the code-bound session binding only in Minecraft-server memory, for both direct code-bound sessions and PeerJS invites. Depending on the login option, the browser may store the JWT in `sessionStorage` for the session or persist it in `localStorage` on the device. Session binding is deliberately not persisted across a server restart: players using either connection path must run `/voice link` again and reconnect. A fixed JWT secret preserves signature validity, but does not restore the discarded code-session binding.

## Signaling, STUN and TURN

In direct mode, the browser signals through the configured WebSocket server. In PeerJS mode, signaling uses `0.peerjs.com` by default; that service may see connection metadata such as IP addresses and peer IDs, not the encrypted WebRTC audio stream. STUN may see client IP and network metadata during ICE discovery. TURN is optional: when a relay is needed and configured, the TURN operator can see participant addresses, timing and transferred data volumes. WebRTC media is encrypted in transit; choose signaling and relay providers for your deployment.

## Hosting and operator responsibility

The web app and documentation can be served as static GitHub Pages files; they require no user accounts. The web app has no analytics. Documentation pages load Google Fonts from `fonts.googleapis.com` and `fonts.gstatic.com`; Google may receive ordinary request metadata such as IP address and referrer for those font requests. This third-party resource loading is separate from analytics tracking. Browser tools process inputs locally and do not send them to a project server. Hosting providers may still process ordinary access metadata.

Protect local secret and credential files with restrictive file permissions. Operators are responsible for access to, retention and deletion of server/proxy logs, and for secure backups.
