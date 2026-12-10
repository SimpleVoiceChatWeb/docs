---
title: Deployment
description: Production-grade SimpleVoiceChatWeb deployment - plugin, webend and documentation.
lead: Build the plugin, start the server, open the ports - step by step for your own server.
---

## Self-hosting

This page describes how to run SimpleVoiceChatWeb on your own server: build the plugin, open the ports, serve the web client. The web client is a static site and works behind any web server.

The public instance of the project runs on GitHub Pages: the landing page at `/`, the web client at `/app/`, and these docs at `/docs/`.

The web client and these docs assume they live in the **root path** of the domain (`/`, `/app/`, `/docs/`, `/tools/`). Running under a subpath such as `/voice/` is not supported.

For the front-end module there is a site bundle that ships the landing page, app, docs and tools in one directory; without a configured site URL, canonical and OG tags are omitted.

## Front module

`SimpleVoiceChatWebFront` is an optional Paper plugin that serves the site bundle itself and terminates TLS. It ships as a separate jar so the core stays small and works without it.

### Install

1. Put `SimpleVoiceChatWebFront-<version>.jar` into `plugins/`.
2. Add `front` to `modules.enabled` in `plugins/SimpleVoiceChatWeb/config.yml`:

```yaml
modules {
  enabled = ["front"]
}
```

Build the jar from the `plugin-webserver` repository (or take it from your own release) and put it into `plugins/` manually. `modules.autoDownload` and `/svcweb modules download` only fetch from GitHub releases: with private repositories that needs `SVCWEB_MODULES_DOWNLOAD_TOKEN`; without a public release, manual installation is the normal path. An enabled module is staged for the next restart.

3. Restart the server. On first start the module writes `plugins/SimpleVoiceChatWebFront/config.yml` with defaults.

To stop it, remove `front` from `modules.enabled` and restart. The jar may stay in `plugins/`: the plugin is loaded but binds no ports. Delete the jar to remove it completely.

### Site bundle

The module serves the site bundle from the jar: landing page at `/`, web client at `/app/`, docs at `/docs/`, tools at `/tools/`. The jar is built from the `plugin-webserver` repository, which expects the core repository as a sibling checkout (`../plugin`, a composite build supplies the SPI). The bundle is embedded at build time with `SVCWEB_WEB_ASSETS_ZIP=<path>` (or `-PwebAssetsZip=<path>`). Without bundled assets the module answers `503`; alternatively put an unpacked bundle into `plugins/SimpleVoiceChatWebFront/web/` and point `static.bundle` at that directory.

The bundle expects the domain root (`/`, `/app/`, `/docs/`, `/tools/`). A subpath such as `/voice/` is not supported.

### TLS

Browsers only grant microphone access in a secure context; self-signed certificates are not enough. Use a certificate from a public CA, for example from your hosting provider.

- Keystore: PKCS12 at `plugins/SimpleVoiceChatWebFront/tls/keystore.p12` (or `https.keystore`, relative to the module data directory).
- Password: `SVCWEB_FRONT_KEYSTORE_PASSWORD` wins over `https.keystorePassword`.
- Renewal: replace the keystore file. The module reloads it on the next handshake, without a restart.
- Ports: `https.port` (default `443`) and, with `https.redirectHttp`, `acme.httpPort` (default `80`) for the HTTP→HTTPS redirect.

With `https.enabled=false` the module serves plain HTTP on `https.port`, for example behind an external TLS terminator on a private network.

`GET /healthz` returns JSON with `status`, `static`, `https`, `core`, `cert` (certificate expiry) and `bundle` (bundle commit, when known). `core` is `up` when the proxy target accepts TCP connections.

### Signaling proxy

The module proxies `proxy.websocketPath` (default `/signaling`) to the core at `proxy.target` (default `http://127.0.0.1:24454`), including the WebSocket upgrade. Static serving and the proxy are independent: you can disable `static.enabled` and use the module only as a TLS-terminating proxy in front of the core.

- `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host` and `X-Forwarded-Port` are always overwritten, so the core sees the real client address instead of a spoofed header.
- WebSocket upgrades on the plain HTTP redirect listener are answered with `426` instead of a redirect, because clients cannot follow a redirect during an upgrade.
- `limits.trustForwardedFor` (default `false`) should only be enabled when another trusted proxy runs on the same host: then the first `X-Forwarded-For` entry is used as the client address, and only for loopback peers.
- `proxy.connectTimeoutSeconds` and `proxy.idleTimeoutSeconds` are read from the file but currently have no effect; Undertow offers no per-target timeout for this setup.

### ACME (Let's Encrypt)

With `acme.enabled=true` the module obtains and renews the certificate itself, using the `http-01` challenge. Requirements: the domain points at this server and `acme.httpPort` (default `80`) is publicly reachable.

- `acme.domain` (required) and `acme.altNames` are the names on the certificate. Wildcards are not supported with `http-01`.
- **First start:** without a usable certificate the module only listens on `acme.httpPort`, serves the challenge and answers everything else with `503 certificate is being issued`. After issuance it binds HTTPS and the normal redirect applies.
- **Renewal:** checked every 12 hours with jitter; the certificate is replaced when fewer than `acme.renewDaysBefore` days remain (default `30`). The new keystore is picked up without a restart, running sessions stay connected.
- **Failures** keep the current certificate. Check the log and `/healthz` (`certState`: `ok`, `expiring`, `expired`, `missing`).
- Set `acme.staging=true` while testing to use the Let's Encrypt staging environment (untrusted certificates, higher rate limits). `acme.directoryUrl` overrides the directory, for example for another CA.
- The account key lives in `acme/account.p12` next to the keystore. Both files are written with `0600` permissions.

### DNS-01 hook

With `acme.challengeType = "dns-01"` the module proves the domain over DNS instead of HTTP. That also allows wildcard certificates and needs no public port 80.

For every challenge the module runs `acme.dns.hookScript` (relative to the data directory or absolute) and writes three lines to its stdin: the record name (`_acme-challenge.<domain>`), the TXT value and the action (`present` or `cleanup`). The hook must create or remove the TXT record and exit with code 0. After `acme.dns.propagationSeconds` (default `30`) the module lets the CA validate and always calls the hook again with `cleanup`.

Wildcard names (`*.example.com`) are only accepted with `dns-01`.

### TLS-ALPN-01

With `acme.challengeType = "tls-alpn-01"` the module proves the domain over TLS instead of HTTP or DNS (RFC 8737). It needs **port 443** publicly reachable; port 80 is not required.

- During a cold start the HTTPS listener answers **every** handshake with the self-signed challenge certificate (including the `acmeIdentifier` extension the CA expects). After issuance the normal certificate takes over.
- `acme.altNames` works the same as with `http-01`; wildcards are **not** supported with `tls-alpn-01`.
- The challenge certificate is only for the CA and is not trusted by browsers.

### Configuration

File: `plugins/SimpleVoiceChatWebFront/config.yml` (HOCON). Only options that the module reads are listed.

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `true` | Start the module at all |
| `https.enabled` | `true` | Terminate TLS in the module |
| `https.host` | `"0.0.0.0"` | Bind address |
| `https.port` | `443` | HTTPS port (plain HTTP port when TLS is off) |
| `https.keystore` | `"tls/keystore.p12"` | PKCS12 keystore, relative to the data directory |
| `https.keystorePassword` | `""` | Keystore password - prefer the environment variable |
| `https.redirectHttp` | `true` | Redirect HTTP to HTTPS on the second listener |
| `https.hsts` | `true` | Send `Strict-Transport-Security` |
| `acme.httpPort` | `80` | HTTP listener for the redirect and `http-01` challenges |
| `acme.enabled` | `false` | Obtain and renew the certificate via ACME |
| `acme.domain` | `""` | Primary name on the certificate (required when enabled) |
| `acme.altNames` | `[]` | Additional names on the certificate |
| `acme.staging` | `false` | Use the Let's Encrypt staging environment |
| `acme.renewDaysBefore` | `30` | Renew when fewer days of validity remain |
| `acme.directoryUrl` | `""` | ACME directory; empty = Let's Encrypt (staging when `acme.staging`) |
| `acme.challengeType` | `"http-01"` | `http-01`, `dns-01` or `tls-alpn-01` |
| `acme.dns.hookScript` | `""` | Script for TXT records (required with `dns-01`) |
| `acme.dns.propagationSeconds` | `30` | Wait time before the CA validates |
| `static.enabled` | `true` | Serve the site bundle |
| `static.bundle` | `"classpath"` | `classpath` or a directory containing the bundle |
| `static.root` | `"web"` | Subdirectory inside the bundle (classpath prefix or path below `static.bundle`) |
| `static.landingRedirect` | `"/app/"` | Redirect for `/`; empty serves `index.html` |
| `static.spaFallback` | `true` | `/app/*` and `/tools/*` fall back to their `index.html` |
| `proxy.target` | `"http://127.0.0.1:24454"` | Core signaling target |
| `proxy.websocketPath` | `"/signaling"` | Path proxied to the core |
| `limits.maxRequestBytes` | `65536` | Request size limit on the proxy path (`413`) |
| `limits.upgradesPerMinutePerIp` | `30` | WebSocket upgrades per client IP and minute (`429` with `Retry-After: 60`; `0` = off) |
| `limits.trustForwardedFor` | `false` | Accept `X-Forwarded-For` only from a loopback peer |

## TURN relay

Direct WebRTC works without any relay in most cases, especially when the server has a public IP. You only need **TURN** when players sit behind restrictive NATs (CGNAT, symmetric NAT) or their network blocks UDP.

`SimpleVoiceChatWebTurn` is an optional Paper plugin that runs and supervises **coturn** on the Minecraft server. It writes the coturn configuration, generates credentials, restarts the process on failure and hands the relay settings to the core through `TurnInfoProvider`, so browsers receive the ICE servers automatically.

### Requirements

- coturn installed on the host, e.g. `apt install coturn` (the module manages the process, it does not ship a relay itself).
- A **public IP** on the server (`publicIp` in the module config).
- Open ports: `3478` UDP/TCP for TURN, optionally `5349` TCP for TLS, and the **relay range** `49152-65535` UDP (configurable).

### Setup

1. Put `SimpleVoiceChatWebTurn-<version>.jar` into `plugins/`.
2. Add `turn` to `modules.enabled` in `plugins/SimpleVoiceChatWeb/config.yml` and restart.
3. Set `publicIp` in `plugins/SimpleVoiceChatWebTurn/config.yml`. Without it the module does not start coturn.
4. Open the ports listed above. The browser then gets `turn:<publicIp>:3478?transport=udp|tcp` (and `turns:` with TLS) as ICE servers.

The credential is generated on first start and stored in `turn-credentials.txt` (0600). `SVCWEB_TURN_CREDENTIAL` overrides it, `auth.username` defaults to `svcweb`. The credential is never logged.

### Configuration

File: `plugins/SimpleVoiceChatWebTurn/config.yml` (HOCON), written with defaults on first start.

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `true` | Start coturn at all (also requires `turn` in `modules.enabled`) |
| `turnserverPath` | `"turnserver"` | coturn binary (PATH or absolute path) |
| `publicIp` | `""` | Public IP advertised in relayed addresses (**required**) |
| `privateIp` | `""` | Local IP behind NAT; then `external-ip=<publicIp>/<privateIp>` and `relay-ip=<privateIp>` |
| `listenPort` | `3478` | TURN listener (UDP and/or TCP) |
| `tlsListenPort` | `5349` | TLS listener; `0` disables it |
| `tlsCertFile` | `""` | Certificate for the TLS listener (required for `turns:`) |
| `tlsKeyFile` | `""` | Private key for the TLS listener (required for `turns:`) |
| `relayPortRange` | `"49152-65535"` | UDP relay port range (`a-b`) |
| `enableUdp` / `enableTcp` | `true` | Enable the respective client listener |
| `auth.username` | `"svcweb"` | TURN username (no `:`) |
| `auth.credential` | `""` | Credential; empty = generated, env wins |
| `logLevel` | `"normal"` | coturn log level |

`turns:` URLs are only advertised when both TLS files are set. The provider is registered only after coturn started successfully, so a failed start never hands out unusable relay settings.

### Own or external coturn without the module

You can also run coturn yourself (or use an existing relay) and configure it directly in the core:

| Option | Default | Description |
|--------|---------|-------------|
| `turn.enabled` | `false` | Use the following TURN settings for browsers |
| `turn.urls` | `[]` | TURN URLs, e.g. `turn:voice.example.com:3478?transport=udp` |
| `turn.username` | `""` | TURN username |
| `turn.credential` | `""` | TURN credential |

A registered `TurnInfoProvider` (for example from the TURN module) wins over these values. Without any TURN configuration the client falls back to a public STUN server only.

## Ports and firewall

| Port | Protocol | Purpose |
|------|-----------|-------|
| 25565 | TCP | Minecraft game |
| 24454 | TCP | WebSocket signaling (`wss://`) |
| 24454 | UDP | SVC voice |
| 443 | TCP (outbound) | PeerJS signaling |

```bash
# UFW example
ufw allow 25565/tcp   # Minecraft
ufw allow 24454/tcp   # WebSocket signaling (browser)
ufw allow 24454/udp   # SVC voice (mod players only)
ufw enable
```

> **Tip:** Always test ports from an **external network**
> (phone hotspot), not from the server itself! `24454/tcp` is mandatory as
> soon as browsers join; the UDP rule only when mod players are present.

### Direct mode behind a reverse proxy

When a reverse proxy terminates TLS, set `web.tlsTerminatedExternally=true`
and use `wss://…` in the link (`web.signalingUrl`) so an HTTPS page can reach
the endpoint. The proxy must set `X-Forwarded-For` and run on the same machine
(loopback connection) - otherwise the `verify` rate limit applies per proxy IP
instead of per client.

## Environment variables

Every option can be overridden with the `SVCWEB_` prefix plus the dotted path in upper case, with dots replaced by underscores:

| Variable | Description |
|----------|--------------|
| `SVCWEB_WEB_PORT` | Example: `web.port` |
| `SVCWEB_AUTH_JWT_SECRET` | Fixed JWT secret instead of auto-generation |
| `SVCWEB_TLS_KEYSTORE_PASSWORD` | Keystore password, preferred over the file |
