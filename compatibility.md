---
title: Kompatibilität
description: Getestete Umgebung und Grenzen der Kompatibilitätsangaben.
lead: Die Matrix beschreibt den bekannten Teststand, keine Garantie für andere Versionen oder Umgebungen.
---

## Getestete Matrix

| Bereich | Bekannter Stand |
|---|---|
| Minecraft-Server | Paper 26.2, Build 112 getestet |
| Simple Voice Chat | 2.6.21 verifiziert; neuere Versionen sind nicht garantiert |
| ProtocolLib | Compile-API 5.4.0; Laufzeittest 5.5.0-SNAPSHOT-583353e; andere Builds nicht garantiert |
| Java | Java 21 zum Bauen; JDK 25 zur Laufzeit |
| Front und TURN | Mit derselben Toolchain wie Core bauen |
| CI | Dual-JDK-Prüfung für Build und Laufzeit |
| WebRTC native | Pro Ziel-Betriebssystem und Architektur separat bauen |

## Browser und Geräte

Nutze einen aktuellen Desktop-Browser mit WebRTC-Unterstützung. Mikrofonzugriff benötigt einen Secure Context (HTTPS oder localhost) und eine explizite Berechtigung. Funktion hängt zusätzlich von Browser, Audiogerät, Firewall und NAT ab. Mobile Browser können bei Hintergrundbetrieb, Energiesparmodus, Audiogerätewechsel und Berechtigungen eingeschränkt sein; mobile Nutzung ist keine zugesicherte Kompatibilität.

## Zielplattformen

Native WebRTC-Bibliotheken sind betriebssystem- und architekturabhängig. Stelle für jedes Zielsystem das passende Artefakt bereit und teste es dort. Aus einem erfolgreichen Build auf einer Plattform folgt keine Unterstützung für andere Plattformen.
