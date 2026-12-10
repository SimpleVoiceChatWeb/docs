---
title: Deployment
description: Produktionsreifes Deployment von SimpleVoiceChatWeb - Plugin, Webend und Dokumentation.
lead: Plugin bauen, Server starten, Ports freigeben - Schritt für Schritt für den eigenen Server.
---

## Self-Hosting

Diese Seite beschreibt, wie du SimpleVoiceChatWeb auf deinem eigenen Server betreibst: Plugin bauen, Ports freigeben, Web-Client ausliefern. Der Web-Client ist eine statische Seite und läuft hinter jedem beliebigen Webserver.

Die öffentliche Instanz des Projekts läuft auf GitHub Pages: Landing unter `/`, Web-Client unter `/app/` und diese Doku unter `/docs/`.

Der Web-Client und diese Doku setzen voraus, dass sie im **Wurzelpfad** der Domain liegen (`/`, `/app/`, `/docs/`, `/tools/`). Ein Betrieb unter einem Unterpfad wie `/voice/` wird nicht unterstützt.

Für das Front-Modul gibt es ein Site-Bundle, das Landing, App, Doku und Tools in einem Verzeichnis bündelt; ohne gesetzte Site-URL entfallen Canonical- und OG-Tags.

## Front-Modul

`SimpleVoiceChatWebFront` ist ein optionales Paper-Plugin, das das Site-Bundle selbst ausliefert und TLS beendet. Es ist ein eigenes Jar, damit der Core klein bleibt und ohne das Modul läuft.

### Installation

1. `SimpleVoiceChatWebFront-<version>.jar` nach `plugins/` kopieren.
2. In `plugins/SimpleVoiceChatWeb/config.yml` den Namen `front` zu `modules.enabled` hinzufügen:

```yaml
modules {
  enabled = ["front"]
}
```

Baue das Jar aus dem Repo `plugin-webserver` (oder nutze ein eigenes Release) und lege es manuell nach `plugins/`. `modules.autoDownload` und `/svcweb modules download` beziehen nur GitHub-Releases: Bei privaten Repositories ist dafür `SVCWEB_MODULES_DOWNLOAD_TOKEN` nötig; ohne öffentliches Release ist die manuelle Installation der normale Weg. Ein aktiviertes Modul wird für den nächsten Neustart bereitgestellt.

3. Server neu starten. Beim ersten Start legt das Modul `plugins/SimpleVoiceChatWebFront/config.yml` mit Defaults an.

Zum Deaktivieren `front` aus `modules.enabled` entfernen und neu starten. Das Jar darf in `plugins/` bleiben: Das Plugin wird geladen, bindet aber keine Ports. Erst das Löschen des Jars entfernt es vollständig.

### Site-Bundle

Das Modul liefert das Site-Bundle aus dem Jar: Landing unter `/`, Web-Client unter `/app/`, Doku unter `/docs/`, Tools unter `/tools/`. Das Jar wird aus dem Repo `plugin-webserver` gebaut, das das Core-Repo als Geschwister-Checkout erwartet (`../plugin`, ein Composite Build liefert die SPI). Das Bundle wird beim Build mit `SVCWEB_WEB_ASSETS_ZIP=<Pfad>` (oder `-PwebAssetsZip=<Pfad>`) eingebettet. Ohne eingebettete Assets antwortet das Modul mit `503`; alternativ ein entpacktes Bundle nach `plugins/SimpleVoiceChatWebFront/web/` legen und `static.bundle` auf dieses Verzeichnis setzen.

Das Bundle setzt den Wurzelpfad der Domain voraus (`/`, `/app/`, `/docs/`, `/tools/`). Ein Unterpfad wie `/voice/` wird nicht unterstützt.

### TLS

Browser geben das Mikrofon nur in einem Secure Context frei; selbstsignierte Zertifikate reichen nicht. Verwende ein Zertifikat einer öffentlichen CA, zum Beispiel von deinem Hosting-Anbieter.

- Keystore: PKCS12 unter `plugins/SimpleVoiceChatWebFront/tls/keystore.p12` (oder `https.keystore`, relativ zum Datenordner des Moduls).
- Passwort: `SVCWEB_FRONT_KEYSTORE_PASSWORD` hat Vorrang vor `https.keystorePassword`.
- Erneuerung: Keystore-Datei ersetzen. Das Modul lädt sie beim nächsten Handshake neu, ohne Neustart.
- Ports: `https.port` (Default `443`) und, mit `https.redirectHttp`, `acme.httpPort` (Default `80`) für die HTTP→HTTPS-Weiterleitung.

Mit `https.enabled=false` liefert das Modul normales HTTP auf `https.port`, etwa hinter einem externen TLS-Terminator in einem privaten Netz.

`GET /healthz` liefert JSON mit `status`, `static`, `https`, `core`, `cert` (Ablauf des Zertifikats) und `bundle` (Bundle-Commit, wenn bekannt). `core` ist `up`, wenn das Proxy-Ziel TCP-Verbindungen annimmt.

### Signaling-Proxy

Das Modul proxyt `proxy.websocketPath` (Default `/signaling`) an den Core unter `proxy.target` (Default `http://127.0.0.1:24454`), inklusive WebSocket-Upgrade. Static und Proxy sind unabhängig: Du kannst `static.enabled` deaktivieren und das Modul nur als TLS-terminierenden Proxy vor dem Core betreiben.

- `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host` und `X-Forwarded-Port` werden immer überschrieben, damit der Core die echte Client-Adresse sieht statt eines gefälschten Headers.
- WebSocket-Upgrades auf dem HTTP-Redirect-Listener werden mit `426` beantwortet statt mit einer Weiterleitung, weil Clients während eines Upgrades keinem Redirect folgen können.
- `limits.trustForwardedFor` (Default `false`) nur aktivieren, wenn ein weiterer vertrauenswürdiger Proxy auf demselben Host läuft: Dann gilt der erste `X-Forwarded-For`-Eintrag als Client-Adresse, und nur bei Loopback-Peers.
- `proxy.connectTimeoutSeconds` und `proxy.idleTimeoutSeconds` werden aus der Datei gelesen, haben derzeit aber keine Wirkung; Undertow bietet für diesen Aufbau keinen Timeout pro Ziel.

### ACME (Let's Encrypt)

Mit `acme.enabled=true` besorgt und erneuert das Modul das Zertifikat selbst, über die `http-01`-Challenge. Voraussetzung: Die Domain zeigt auf diesen Server und `acme.httpPort` (Default `80`) ist öffentlich erreichbar.

- `acme.domain` (Pflicht) und `acme.altNames` sind die Namen auf dem Zertifikat. Wildcards werden mit `http-01` nicht unterstützt.
- **Erster Start:** Ohne nutzbares Zertifikat lauscht das Modul nur auf `acme.httpPort`, liefert die Challenge aus und beantwortet alles andere mit `503 certificate is being issued`. Nach der Ausstellung bindet es HTTPS und die normale Weiterleitung greift.
- **Erneuerung:** Prüfung alle 12 Stunden mit Jitter; ersetzt wird, wenn weniger als `acme.renewDaysBefore` Tage Restlaufzeit bleiben (Default `30`). Der neue Keystore wird ohne Neustart übernommen, laufende Sitzungen bleiben verbunden.
- **Fehler** lassen das aktuelle Zertifikat aktiv. Prüfe das Log und `/healthz` (`certState`: `ok`, `expiring`, `expired`, `missing`).
- Zum Testen `acme.staging=true` setzen (Let's-Encrypt-Staging: nicht vertrauenswürdige Zertifikate, höhere Rate-Limits). `acme.directoryUrl` überschreibt das Verzeichnis, etwa für eine andere CA.
- Der Account-Schlüssel liegt in `acme/account.p12` neben dem Keystore. Beide Dateien werden mit `0600` geschrieben.

### DNS-01-Hook

Mit `acme.challengeType = "dns-01"` weist das Modul die Domain über DNS nach statt über HTTP. Das erlaubt auch Wildcard-Zertifikate und braucht keinen öffentlichen Port 80.

Bei jeder Challenge ruft das Modul `acme.dns.hookScript` auf (relativ zum Datenordner oder absolut) und schreibt drei Zeilen auf stdin: den Record-Namen (`_acme-challenge.<domain>`), den TXT-Wert und die Aktion (`present` oder `cleanup`). Das Hook muss den TXT-Record anlegen bzw. entfernen und mit Code 0 enden. Nach `acme.dns.propagationSeconds` (Default `30`) lässt das Modul die CA prüfen und ruft den Hook danach immer mit `cleanup` auf.

Wildcard-Namen (`*.example.com`) werden nur mit `dns-01` akzeptiert.

### TLS-ALPN-01

Mit `acme.challengeType = "tls-alpn-01"` weist das Modul die Domain über TLS nach statt über HTTP oder DNS (RFC 8737). Dafür muss **Port 443** öffentlich erreichbar sein; Port 80 ist nicht nötig.

- Beim Kaltstart beantwortet der HTTPS-Listener **jeden** Handshake mit dem selbstsignierten Challenge-Zertifikat (inklusive der `acmeIdentifier`-Extension, die die CA erwartet). Nach der Ausstellung gilt das normale Zertifikat.
- `acme.altNames` funktioniert wie bei `http-01`; Wildcards werden mit `tls-alpn-01` **nicht** unterstützt.
- Das Challenge-Zertifikat ist nur für die CA und wird von Browsern nicht akzeptiert.

### Konfiguration

Datei: `plugins/SimpleVoiceChatWebFront/config.yml` (HOCON). Aufgeführt sind nur Optionen, die das Modul liest.

| Option | Default | Beschreibung |
|--------|---------|--------------|
| `enabled` | `true` | Modul überhaupt starten |
| `https.enabled` | `true` | TLS im Modul beenden |
| `https.host` | `"0.0.0.0"` | Bind-Adresse |
| `https.port` | `443` | HTTPS-Port (normaler HTTP-Port, wenn TLS aus ist) |
| `https.keystore` | `"tls/keystore.p12"` | PKCS12-Keystore, relativ zum Datenordner |
| `https.keystorePassword` | `""` | Keystore-Passwort - besser die Umgebungsvariable |
| `https.redirectHttp` | `true` | HTTP auf dem zweiten Listener auf HTTPS umleiten |
| `https.hsts` | `true` | `Strict-Transport-Security` senden |
| `acme.httpPort` | `80` | HTTP-Listener für die Weiterleitung und `http-01`-Challenges |
| `acme.enabled` | `false` | Zertifikat über ACME ausstellen und erneuern |
| `acme.domain` | `""` | Hauptname auf dem Zertifikat (Pflicht bei Aktivierung) |
| `acme.altNames` | `[]` | Weitere Namen auf dem Zertifikat |
| `acme.staging` | `false` | Let's-Encrypt-Staging verwenden |
| `acme.renewDaysBefore` | `30` | Erneuern, wenn weniger Tage Restlaufzeit bleiben |
| `acme.directoryUrl` | `""` | ACME-Verzeichnis; leer = Let's Encrypt (Staging bei `acme.staging`) |
| `acme.challengeType` | `"http-01"` | `http-01`, `dns-01` oder `tls-alpn-01` |
| `acme.dns.hookScript` | `""` | Skript für TXT-Records (Pflicht bei `dns-01`) |
| `acme.dns.propagationSeconds` | `30` | Wartezeit vor der CA-Prüfung |
| `static.enabled` | `true` | Site-Bundle ausliefern |
| `static.bundle` | `"classpath"` | `classpath` oder ein Verzeichnis mit dem Bundle |
| `static.root` | `"web"` | Unterverzeichnis im Bundle (Classpath-Präfix oder Pfad unter `static.bundle`) |
| `static.landingRedirect` | `"/app/"` | Weiterleitung für `/`; leer liefert `index.html` |
| `static.spaFallback` | `true` | `/app/*` und `/tools/*` fallen auf ihre `index.html` zurück |
| `proxy.target` | `"http://127.0.0.1:24454"` | Signaling-Ziel des Cores |
| `proxy.websocketPath` | `"/signaling"` | Pfad, der an den Core weitergereicht wird |
| `limits.maxRequestBytes` | `65536` | Größenlimit für Requests auf dem Proxy-Pfad (`413`) |
| `limits.upgradesPerMinutePerIp` | `30` | WebSocket-Upgrades pro Client-IP und Minute (`429` mit `Retry-After: 60`; `0` = aus) |
| `limits.trustForwardedFor` | `false` | `X-Forwarded-For` nur von Loopback-Peer übernehmen |

## TURN-Relay

Direktes WebRTC funktioniert in den meisten Fällen ohne Relay, besonders wenn der Server eine öffentliche IP hat. **TURN** brauchst du nur, wenn Spieler hinter restriktiven NATs sitzen (CGNAT, symmetrisches NAT) oder ihr Netz UDP sperrt.

`SimpleVoiceChatWebTurn` ist ein optionales Paper-Plugin, das **coturn** auf dem Minecraft-Server betreibt und überwacht. Es schreibt die coturn-Konfiguration, erzeugt Zugangsdaten, startet den Prozess bei Fehlern neu und übergibt die Relay-Einstellungen über `TurnInfoProvider` an den Core, damit Browser die ICE-Server automatisch erhalten.

### Voraussetzungen

- coturn auf dem Host installiert, z. B. `apt install coturn` (das Modul verwaltet den Prozess, es enthält selbst kein Relay).
- Eine **öffentliche IP** auf dem Server (`publicIp` in der Modul-Config).
- Offene Ports: `3478` UDP/TCP für TURN, optional `5349` TCP für TLS und die **Relay-Range** `49152-65535` UDP (konfigurierbar).

### Einrichtung

1. `SimpleVoiceChatWebTurn-<version>.jar` nach `plugins/` legen.
2. `turn` zu `modules.enabled` in `plugins/SimpleVoiceChatWeb/config.yml` hinzufügen und neu starten.
3. `publicIp` in `plugins/SimpleVoiceChatWebTurn/config.yml` setzen. Ohne diesen Wert startet das Modul coturn nicht.
4. Die oben genannten Ports öffnen. Der Browser erhält dann `turn:<publicIp>:3478?transport=udp|tcp` (und `turns:` mit TLS) als ICE-Server.

Das Credential wird beim ersten Start erzeugt und in `turn-credentials.txt` (0600) gespeichert. `SVCWEB_TURN_CREDENTIAL` überschreibt es, `auth.username` ist standardmäßig `svcweb`. Das Credential wird nie geloggt.

### Konfiguration

Datei: `plugins/SimpleVoiceChatWebTurn/config.yml` (HOCON), wird beim ersten Start mit Defaults angelegt.

| Option | Default | Beschreibung |
|--------|---------|--------------|
| `enabled` | `true` | coturn überhaupt starten (zusätzlich `turn` in `modules.enabled` nötig) |
| `turnserverPath` | `"turnserver"` | coturn-Binary (PATH oder absoluter Pfad) |
| `publicIp` | `""` | Öffentliche IP in den Relay-Adressen (**Pflicht**) |
| `privateIp` | `""` | Lokale IP hinter NAT; dann `external-ip=<publicIp>/<privateIp>` und `relay-ip=<privateIp>` |
| `listenPort` | `3478` | TURN-Listener (UDP und/oder TCP) |
| `tlsListenPort` | `5349` | TLS-Listener; `0` deaktiviert ihn |
| `tlsCertFile` | `""` | Zertifikat für den TLS-Listener (Pflicht für `turns:`) |
| `tlsKeyFile` | `""` | Privater Schlüssel für den TLS-Listener (Pflicht für `turns:`) |
| `relayPortRange` | `"49152-65535"` | UDP-Relay-Portbereich (`a-b`) |
| `enableUdp` / `enableTcp` | `true` | Den jeweiligen Client-Listener aktivieren |
| `auth.username` | `"svcweb"` | TURN-Benutzername (kein `:`) |
| `auth.credential` | `""` | Credential; leer = generiert, Env gewinnt |
| `logLevel` | `"normal"` | coturn-Log-Level |

`turns:`-URLs werden nur beworben, wenn beide TLS-Dateien gesetzt sind. Der Provider wird erst nach erfolgreichem coturn-Start registriert, damit ein fehlgeschlagener Start keine unbrauchbaren Relay-Einstellungen ausgibt.

### Eigenen oder externen coturn ohne Modul

Du kannst coturn auch selbst betreiben (oder ein vorhandenes Relay nutzen) und direkt im Core konfigurieren:

| Option | Default | Beschreibung |
|--------|---------|--------------|
| `turn.enabled` | `false` | Die folgenden TURN-Einstellungen für Browser verwenden |
| `turn.urls` | `[]` | TURN-URLs, z. B. `turn:voice.example.com:3478?transport=udp` |
| `turn.username` | `""` | TURN-Benutzername |
| `turn.credential` | `""` | TURN-Credential |

Ein registrierter `TurnInfoProvider` (z. B. vom TURN-Modul) hat Vorrang vor diesen Werten. Ohne jede TURN-Konfiguration nutzt der Client nur einen öffentlichen STUN-Server.

## Ports und Firewall

| Port | Protokoll | Zweck |
|------|-----------|-------|
| 25565 | TCP | Minecraft Game |
| 24454 | TCP | WebSocket-Signaling (`wss://`) |
| 24454 | UDP | SVC Voice |
| 443 | TCP (ausgehend) | PeerJS-Signalisierung |

```bash
# UFW Beispiel
ufw allow 25565/tcp   # Minecraft
ufw allow 24454/tcp   # WebSocket-Signaling (Browser)
ufw allow 24454/udp   # SVC-Sprache (nur Mod-Spieler)
ufw enable
```

> **Tipp:** Ports immer von einem **externen Netzwerk** testen
> (Handy-Hotspot), nicht vom Server selbst! `24454/tcp` ist Pflicht, sobald
> Browser mitsprechen; die UDP-Regel nur, wenn Mod-Spieler dabei sind.

### Direktmodus hinter Reverse Proxy

Beendet ein Reverse Proxy TLS, `web.tlsTerminatedExternally=true` setzen und
im Link `wss://…` verwenden (`web.signalingUrl`), damit eine HTTPS-Seite den
Endpunkt erreicht. Der Proxy muss `X-Forwarded-For` setzen und auf derselben
Maschine laufen (Verbindung über Loopback) - sonst greift das
`verify`-Rate-Limit pro Proxy-IP statt pro Client.

## Umgebungsvariablen

Jede Option lässt sich mit Präfix `SVCWEB_` und dem Großbuchstaben-Pfad überschreiben (Punkte werden zu Unterstrichen):

| Variable | Beschreibung |
|----------|--------------|
| `SVCWEB_WEB_PORT` | Beispiel: `web.port` |
| `SVCWEB_AUTH_JWT_SECRET` | Festes JWT-Secret statt Auto-Erzeugung |
| `SVCWEB_TLS_KEYSTORE_PASSWORD` | Keystore-Passwort, hat Vorrang vor der Datei |
