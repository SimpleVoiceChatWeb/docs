---
title: Release & Installation
description: Alpha-Status, manuelle Installation und Updates für Core, Front und TURN.
lead: Betriebshinweise für den aktuellen Alpha-Stand. Artefakte werden derzeit manuell installiert.
---

## Status und Artefakte

SimpleVoiceChatWeb ist Alpha-Software. Es gibt derzeit keinen stabilen öffentlichen Source-Release. Modul-Downloads sind optional; standardmäßig gibt es keinen automatischen Download (`modules.autoDownload=false`). Installiere Core, Front und TURN nur aus den Artefakten, die du selbst gebaut oder aus einer ausdrücklich bereitgestellten Quelle bezogen hast. Prüfe Version und Herkunft vor dem Einsatz auf einem produktiven Server.

## Manuelle Installation und Updates

1. Stoppe den Paper-Server und sichere Welt, Plugin-Konfigurationen, Datenverzeichnisse und benötigte Credentials.
2. Lege das Core-Jar in `plugins/`. Optionale Front- und TURN-Jars kommen ebenfalls in `plugins/`; aktiviere die Modulnamen in der Core-Konfiguration.
3. Starte den Server und prüfe das Log sowie die Modul- und Verbindungsfunktionen.
4. Für Updates Server stoppen, erneut sichern, Jars ersetzen und neu starten. Änderungen werden nicht hot-reloaded.

`modules.autoDownload` ist standardmäßig `false`. Beim Start wird deshalb nichts heruntergeladen. Auch der manuelle Modul-Download ist kein allgemeiner öffentlicher Release-Kanal. Für zukünftige Release-Modul-Locks müssen Core und Modul-Repositories exakt passende `v*`-Tags verwenden. Das ist eine Build-/Lock-Regel, keine Zusage, dass solche öffentlichen Releases existieren.

## Build-Umgebung

Der Plugin-Build benötigt Java 21. Der aktuelle Serverbetrieb erfolgt mit JDK 25; Build-JDK und Laufzeit-JDK sind getrennte Anforderungen. Front und TURN müssen mit derselben Toolchain wie der Core gebaut werden. Native WebRTC-Artefakte sind je Betriebssystem und Architektur separat zu bauen und passend zum Zielsystem bereitzustellen.
