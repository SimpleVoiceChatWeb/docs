---
title: Konfiguration
description: Vollständige Referenz aller Konfigurationsoptionen für Plugin und Webend.
lead: Alle Schalter an einem Ort - mit echten Defaults aus dem Code, nicht geraten.
---

## Plugin-Config (`config.yml`)

Datei: `plugins/SimpleVoiceChatWeb/config.yml` (HOCON). Fehlt sie, wird sie mit Defaults angelegt. Umgebungsvariablen mit Präfix `SVCWEB_` überschreiben Dateiwerte, z. B. `SVCWEB_WEB_PORT=24455` → `web.port`. Nach Änderungen neu starten - kein Hot-Reload.

Hier stehen nur Optionen, die das Plugin tatsächlich liest. Alles andere in einer älteren Datei wird ignoriert.

### Allgemein

| Option | Default | Beschreibung |
|--------|---------|--------------|
| `debug` | `false` | Ausführliches WebRTC-Logging |
| `configDir` | `"."` | Basisverzeichnis für die Keystore-Suche |
| `development` | `true` | Selbstsigniertes Zertifikat erlauben, wenn kein Keystore existiert |

### Web und TLS

| Option | Default | Beschreibung |
|--------|---------|--------------|
| `web.host` | `"0.0.0.0"` | Bind-Adresse des Signaling-Servers |
| `web.port` | `24454` | TCP-Signaling (Browser); der UDP-Sprachport gehört SVC |
| `web.tlsTerminatedExternally` | `false` | `true` = Reverse Proxy beendet TLS |
| `web.clientUrl` | `"https://SimpleVCWeb.github.io/app/"` | Basis-URL des Web-Clients für Einladungslinks und QR-Codes; ohne Query und Fragment |
| `web.signalingUrl` | `""` | Vollständige WebSocket-URL für den Direktmodus (z. B. `wss://voice.example.com/signaling`); leer = Einladungen ohne `ws`-Parameter |
| `tls.keystorePassword` | `""` | Keystore-Passwort - besser `SVCWEB_TLS_KEYSTORE_PASSWORD` |

Einladungslinks haben die Form `<web.clientUrl>?code=<10 Zeichen>`; ist `web.signalingUrl` gesetzt, hängt das Plugin `&ws=<URL-kodierte WebSocket-URL>` an.

### Auth

| Option | Default | Beschreibung |
|--------|---------|--------------|
| `auth.codeTtlSeconds` | `300` | Gültigkeit des Einladungscodes (Sekunden) |
| `auth.jwtTtlSeconds` | `86400` | Gültigkeit des JWT (Sekunden) |
| `auth.jwtSecret` | `""` | HS256-Secret - fester Wert erhält die Signaturgültigkeit; code-gebundene Sitzungen müssen nach Neustart neu verknüpft werden |

### Module

| Option | Default | Beschreibung |
|--------|---------|--------------|
| `modules.enabled` | `[]` | Module, die aktiviert werden dürfen; derzeit nur front. Ein unbekannter Name wird nur geloggt. |
| `modules.autoDownload` | `false` | Opt-in: Modul-Jars nach dem Serverstart herunterladen. Sonst `/svcweb modules download` verwenden. |

Ohne aktiviertes `modules.autoDownload` wird beim Start nichts heruntergeladen. `/svcweb modules download` (Berechtigung `simplevoicechatweb.admin`, Default op) startet denselben geprüften Download auf Wunsch, meldet das Ergebnis pro Modul und stellt das Jar für den nächsten Neustart bereit. Downloads laufen in einem Hintergrundthread und landen unter `plugins/SimpleVoiceChatWeb/modules/`. SHA-256-Hashes aus `modules.lock.json` im Core-Jar sichern die Downloads ab. Entwickler-Builds enthalten eine leere Lock-Datei (`{"modules": []}`) und laden daher nichts herunter. Für Releases müssen Core und `plugin-webserver` dasselbe `v*`-Tag verwenden, damit der Hash zum Front-Fat-Jar dieses Tags passt. Ist ein Modul in `modules.enabled` aktiviert, wird das verifizierte Jar nach `plugins/` kopiert und beim nächsten Neustart geladen; das Log meldet `staged for next start; restart required`. Zum Deaktivieren den Namen aus `modules.enabled` entfernen und neu starten; Dateien bleiben erhalten. Für private Releases kann `SVCWEB_MODULES_DOWNLOAD_TOKEN` als Bearer-Token gesetzt werden; fehlt es, wird nur eine Warnung geloggt und der Server startet normal. `/svcweb modules` zeigt `installed`, `enabled`, `loaded` und `restartRequired`.

### PeerJS

| Option | Default | Beschreibung |
|--------|---------|--------------|
| `peerjs.enabled` | `true` | Standardmäßig aktiv; `false` schaltet den PeerJS-Invite-Pfad ab |
| `peerjs.scheme` | `"wss"` | `wss` oder `ws` |
| `peerjs.host` | `"0.peerjs.com"` | PeerServer-Host |
| `peerjs.port` | `443` | PeerServer-Port |
| `peerjs.path` | `"/"` | PeerServer-Pfad |
| `peerjs.key` | `"peerjs"` | PeerServer-Key |
| `peerjs.token` | `""` | Leer = zufälliges Signaling-Token |

Mit `peerjs.enabled=true` werden Einladungscodes über den konfigurierten PeerServer vermittelt (Default `0.peerjs.com`); wer das nicht will, setzt `peerjs.enabled=false` und nutzt den Direktmodus über `web.signalingUrl`.

### TURN

| Option | Default | Beschreibung |
|--------|---------|--------------|
| `turn.enabled` | `false` | TURN-Relay für restriktive Netze |
| `turn.urls` | leer | TURN-Server-URLs, z. B. `turn:turn.example.org:3478` |
| `turn.username` | `""` | TURN-Benutzername |
| `turn.credential` | `""` | TURN-Passwort |

Ältere Versionen schrieben Optionen wie `web.corsAllowedOrigins`, `webrtc.port`, `svc.*`, `audio.*`, `mode`, `webhooks.*`, `logging.*` und `resourcePack*`. Das Plugin ignoriert sie heute; der [Config-Editor](tools.html) entfernt sie beim Laden.

Secrets gehören in die Umgebung, nicht in die Datei. Für `tls.keystorePassword` die Env-Variante nutzen; `auth.jwtSecret` darf leer bleiben und wird beim Start erzeugt.

## Resource Pack

Das Vanilla-Voice-Menü (`/voicechat menu`) verwendet die **originalen Simple Voice Chat Icons** (MIT-Lizenz, Max Henkel). Es wird öffentlich über GitHub Pages ausgeliefert:

```
https://simplevoicechatweb.github.io/assets/resource-packs/voice-menu/latest/resourcepack.zip
```

Um es Spielern beim Join anzubieten, in `plugins/SimpleVoiceChatWeb/config.yml` setzen:

| Option | Default | Beschreibung |
|--------|---------|--------------|
| `resourcePack.url` | `""` | URL des Resource Packs; leer = kein Angebot |
| `resourcePack.sha1` | `""` | SHA-1 der Zip (optional, aus `pack.json`) |
| `resourcePack.required` | `false` | `true` = Spieler müssen das Pack akzeptieren |

```yaml
resourcePack {
  url = "https://simplevoicechatweb.github.io/assets/resource-packs/voice-menu/latest/resourcepack.zip"
  sha1 = "<sha1 aus pack.json>"
  required = false
}
```

Das Pack ist standardmäßig optional: Spieler können es ablehnen und sehen trotzdem ein textbasiertes Menü mit Vanilla-Items. Das Menü zeigt Gruppen mit Spielerköpfen, Mikrofon- und Lautsprecher-Schalter (Browser-Mute/Deafen), Lautstärke und Einstellungen. Jede veröffentlichte Version bleibt unter `resource-packs/voice-menu/<version>/` erhalten, mit `latest/` als stabilem Alias.

## Webend Build-Variablen

Datei: `webend/.env` (nicht committen!). Öffentliche PeerServer-Werte für den
Pages-Build, siehe [Deployment](deployment.html):

```bash
VITE_PEERJS_HOST=0.peerjs.com
VITE_PEERJS_PORT=443
VITE_PEERJS_PATH=/
VITE_PEERJS_SECURE=true
VITE_PEERJS_KEY=peerjs
```

Ohne diese Variablen gelten die PeerJS-Cloud-Defaults. Es wird kein festes
Token in den Build geschrieben - die Ziel-Peer-ID steckt im Invite-Code.

## Browser-Einstellungen (Ehrlichkeit)

Die Einstellungsseite speichert alles. Wirklich verdrahtet sind
Echo-Unterdrückung, Rauschunterdrückung und automatische Verstärkung
(browser-nativ, ab dem **nächsten Verbinden**), die Ausgabe-Lautstärke am
Mixer und **Push-to-Talk**: Taste gedrückt halten, dann ist das Mikrofon
offen (Standard **V**, im Feld umstellbar; gespeichert wird die
Tastenposition). Der Mikrofon-Knopf schaltet zusätzlich stumm und gewinnt
immer. Nicht verdrahtet und deshalb als "Bald verfügbar" markiert sind
Mikrofon-Lautstärke, Rauschstärke, 3D-Audio und die
Sprachaktivierungs-Schwelle.
