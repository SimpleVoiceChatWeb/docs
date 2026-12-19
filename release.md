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

## Release erstellen

Die Release-Workflows laufen bei gepushten `v*`-Tags; ein Push auf `main` erstellt kein Release. Beginne in allen Repositories mit einem sauberen, aktuellen `main`-Branch und stelle sicher, dass die Tests erfolgreich sind. Verwende durchgehend einen Versionswert, zum Beispiel:

```bash
VERSION=v1.0.0-alpha.1
```

`CORE_REPO_TOKEN` muss mit Lesezugriff auf das Repository `plugin-webserver` eingerichtet sein, damit der Core-Release das Front-Jar herunterladen kann. Fehlt dieses Token, wird der Core-Release trotzdem erstellt, aber `modules.lock.json` ist leer und es wird kein Modul heruntergeladen.

Tagge und veröffentliche zuerst `plugin-webserver`. Warte, bis dessen Release-Workflow abgeschlossen ist, und prüfe, ob das Release-Artefakt vorhanden ist. Die Befehle erstellen annotierte Tags. Führe sie im übergeordneten Verzeichnis aus, in dem `VERSION` gesetzt wurde:

```bash
cd plugin-webserver
git switch main
git pull --ff-only
git tag -a "$VERSION" -m "Release $VERSION"
git push origin "$VERSION"
```

Prüfe Workflow und Release-Artefakt, bevor du fortfährst:

```bash
gh run list --repo SimpleVoiceChatWeb/plugin-webserver --limit 10
gh release view "$VERSION" --repo SimpleVoiceChatWeb/plugin-webserver
```

Optional kannst du als Nächstes `plugin-turn` mit demselben `VERSION` veröffentlichen. Warte, bis dessen Release abgeschlossen ist:

```bash
cd ../plugin-turn
git switch main
git pull --ff-only
git tag -a "$VERSION" -m "Release $VERSION"
git push origin "$VERSION"
gh run list --repo SimpleVoiceChatWeb/plugin-turn --limit 10
gh release view "$VERSION" --repo SimpleVoiceChatWeb/plugin-turn
```

Tagge Core zuletzt. Der Schritt Prepare release module lock benötigt das bereits veröffentlichte Front-Jar zum Herunterladen:

```bash
cd ../plugin
git switch main
git pull --ff-only
git tag -a "$VERSION" -m "Release $VERSION"
git push origin "$VERSION"
gh run list --repo SimpleVoiceChatWeb/plugin --limit 10
gh release view "$VERSION" --repo SimpleVoiceChatWeb/plugin
```

Prüfe nach Abschluss des Core-Workflows den Lock im Fat-Jar (bei Bedarf Jar-Pfad oder Version anpassen):

```bash
unzip -p build/libs/*-fat.jar modules.lock.json
```

Der aktuelle Workflow setzt `prerelease: false`. Ein Tag wie `v1.0.0-alpha.1` erstellt daher zunächst ein GitHub-Release, das nicht als Vorabversion markiert ist. Um es nach der Erstellung als tatsächliches Alpha/Vorab-Release zu markieren, führe Folgendes aus:

```bash
gh release edit "$VERSION" --repo SimpleVoiceChatWeb/plugin --prerelease
```

Alternativ ändere die Workflow-Einstellung vor dem Taggen.
