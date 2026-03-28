# MusikMacher macOS Port Plan

## Ziel
Eine erste macOS-taugliche Version von MusikMacher vorbereiten, ohne die bestehende Windows/WPF-App kaputt zu machen.

## Ausgangslage
Die aktuelle App ist eine Windows-WPF-Anwendung.

Technische Merkmale der bestehenden App:
- `TargetFramework`: `net8.0-windows`
- `UseWPF`: `true`
- `OutputType`: `WinExe`
- WPF-spezifische Abhängigkeiten vorhanden
- Audio-/UI-Teile sind aktuell stark Windows-orientiert

## Strategie
Wir gehen nicht direkt an die bestehende WPF-Oberfläche.

Stattdessen arbeiten wir in 3 Ebenen:
1. Bestehende Windows-App zunächst unverändert lassen
2. Gemeinsame Kernlogik identifizieren und später auslagern
3. Neue plattformfähige Oberfläche separat vorbereiten

## Phase 1
### Nur vorbereiten
- Branch `macos-prototype` verwenden
- Portierungsplan dokumentieren
- Noch keine riskanten Änderungen an der Windows-App

## Phase 2
### Neues UI-Projekt hinzufügen
Geplant:
- neues Avalonia-Projekt für macOS / Cross-Platform
- zunächst nur Startfenster / Testfenster
- später Songliste, Suche, Tags, Preview

## Phase 3
### Logik trennen
Später auslagern:
- Models
- Datenbankzugriff
- Tag-/Bibliothekslogik
- Audio-Vorschau prüfen und ggf. ersetzen

## Was vorerst NICHT angefasst wird
- bestehende WPF-XAML-Dateien
- Premiere-spezifische Drag-and-drop-Implementierung
- Windows-only Audio-/Shell-Sonderlogik

## Nächster praktischer Schritt
Ein neues Avalonia-Projekt zusätzlich zur bestehenden App anlegen.

Empfohlener Name:
- `MusikMacher.Avalonia`

## Erstes Minimalziel
Eine App, die startet und einfach nur anzeigt:
- MusikMacher Mac Prototype
- später dann Navigation, Bibliothek, Tags, Audio-Preview
