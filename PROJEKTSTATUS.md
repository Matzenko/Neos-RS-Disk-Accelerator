# Neos RS Disk Accelerator – Projektstatus

Stand **07.12.2026** · **Aktiv**

Beschleunigt den originalen RS-Disk-Manipulator pro Arbeitsschritt.

## Repository und Entwicklungszweige

- [Matzenko/Neos-RS-Disk-Accelerator](https://github.com/Matzenko/Neos-RS-Disk-Accelerator/tree/main) · `main` · Quell-/Dokumentationsstand `c9f34cbe634d` · sichtbare Tags v1.0.0

## Versionsstand

- Aktuell geprüft oder dokumentiert · 1.0.0, öffentlicher Tag v1.0.0
- Rückfall · Keine zweite geprüfte Version belegt.
- Produktiv · Einzelspieler geprüft; dedizierter Produktiveinsatz nicht bestätigt.

## Funktionsumfang und Architektur

Versionsgebundene Mixins für den originalen Manipulator. Keine eigene Maschine, kein neues Festplattenformat und keine eigenen Netzwerkpakete. Privates Quellprojekt und öffentliches Distributionsrepository gehören zu demselben Projekt.

## Entscheidungen und relevante Fehler

RS exakt 2.0.9. Serverlogik benötigt die Mod beim integrierten oder dedizierten Server; asymmetrischer Verbindungsversuch nicht nachgewiesen. Extra Storage und Extra Disks sind optionale geprüfte Kombinationen.

## Hardware und Umgebung

Die Anforderungen stehen bei den Build- und Laufzeitverfahren. Weitere standortspezifische Voraussetzungen sind bisher nicht belegt.

## Build, Test, Installation und Rückfall

Java 21 und den Projekt-Gradle-Wrapper verwenden. Unter Windows `./gradlew.bat build` ausführen und die Projekt-JAR aus `build/libs` verwenden. Tests in einer isolierten Installation durchführen. Passende Mod-Abhängigkeiten anhand von Builddatei und Mod-Metadaten prüfen. Vor einem Update Client/Server-Zuordnung, Weltsicherung und Rückfallversion bestätigen. Minecraft 1.21.1 und NeoForge 21.1.251 bis kleiner 21.2. Eine JAR im zuständigen Serverprofil installieren und `/neosdisk accelerator status` als OP prüfen.

## Bestätigter Teststand

Version 1.0.0 ist veröffentlicht und wurde im Einzelspieler gegen die passenden RS-Versionen eingesetzt.

## Schutz und Veröffentlichungen

Vollständigen Quellcode, Git-Historie, Ressourcen und unintegrierte Änderungen erhalten. Nur erfolgreich geprüfte Pakete gemäß Projektfreigabe bereitstellen. Produktive Welten und Original-JARs bleiben geschützt. Änderungen an Original-Festplattenformaten vermeiden.

## Offene Arbeiten

Asymmetrischen Client/Server-Start vor entsprechender Empfehlung prüfen.

## Maßgebliche Quellen

`README.md`, `CHANGELOG.md`, `build.gradle`, `src`.
