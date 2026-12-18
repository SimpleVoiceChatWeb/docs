---
title: Datenschutz und Datenfluss
description: Welche Verbindungs- und Sitzungsdaten SimpleVoiceChatWeb verarbeitet.
lead: Eine praktische Übersicht für Serverbetreiber und Spieler; keine rechtliche Zusicherung.
---

## Spieler- und Verbindungsdaten

Der Server ordnet eine Sitzung der Spieler-UUID und dem Spielernamen zu. Für Verbindung, Rate-Limits und Diagnose wird die Client-IP verarbeitet. Hinter einem vertrauenswürdigen lokalen Proxy können weitergeleitete Header wie `X-Forwarded-For` die ermittelte Adresse beeinflussen; vertraue solchen Headern nur von kontrollierten Proxies. Verbindungs-, Fehler- und Rate-Limit-Ereignisse können in Server- und Proxy-Logs erscheinen.

## Einladung und Sitzung

`/voice link` erzeugt einen einmal verwendbaren Einladungscode mit fünf Minuten Laufzeit. Nach dem Einlösen hält ausschließlich der Minecraft-Server die code-gebundene Sitzungsbindung im Arbeitsspeicher – sowohl bei direkt code-gebundenen Sitzungen als auch bei PeerJS-Einladungen. Je nach Anmeldeoption speichert der Browser das JWT in `sessionStorage` nur für die Sitzung oder dauerhaft in `localStorage` auf dem Gerät. Nach einem Serverneustart ist diese Sitzungsbindung absichtlich nicht persistent: Spieler müssen bei beiden Verbindungswegen erneut `/voice link` verwenden und sich neu verbinden. Ein festes JWT-Secret bewahrt die Gültigkeit von Signaturen, stellt aber die verworfene Code-Sitzungsbindung nicht wieder her.

## Signaling, STUN und TURN

Im Direktmodus signalisiert der Browser über den konfigurierten WebSocket-Server. Im PeerJS-Modus läuft Signaling standardmäßig über `0.peerjs.com`; dieser Dienst kann Verbindungsmetadaten wie IP-Adressen und Peer-IDs sehen, nicht den verschlüsselten WebRTC-Audiostream. STUN kann Client-IP- und Netzwerkmetadaten sehen, wenn ICE-Kandidaten ermittelt werden. TURN ist optional: wenn ein Relay nötig und konfiguriert ist, sieht der TURN-Betreiber Teilnehmeradressen, Zeitpunkte und übertragene Datenmengen. WebRTC-Medien sind transportverschlüsselt; wähle Relay- und Signaling-Anbieter entsprechend deinem Einsatz.

## Hosting und Verantwortung

Web-App und Dokumentation können als statische GitHub-Pages-Dateien ausgeliefert werden; dafür sind keine Benutzerkonten erforderlich. In der Web-App gibt es keine Analytics. Dokumentationsseiten laden Google Fonts von `fonts.googleapis.com` und `fonts.gstatic.com`; Google kann dabei übliche Anfragemetadaten wie IP-Adresse und Referrer erhalten. Diese Anfragen für Drittanbieter-Ressourcen sind von Analytics-Tracking zu unterscheiden. Browser-Tools verarbeiten Eingaben lokal im Browser und senden sie nicht an einen Projektserver. Hosting-Anbieter können dennoch übliche Zugriffsmetadaten verarbeiten.

Schütze lokale Secret- und Credential-Dateien mit restriktiven Dateiberechtigungen. Als Betreiber bist du für Zugriff, Aufbewahrung und Löschung deiner Server-/Proxy-Logs sowie für sichere Backups verantwortlich.
