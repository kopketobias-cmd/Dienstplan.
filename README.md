# Dienstplan – Android-Projekt

Eine einfache native Android-Dienstplan-App für 10 Mitarbeiter und 5 frei konfigurierbare Schichtarten.

## Funktionen
- Monatsansicht mit Vor-/Zurück-Navigation
- 10 editierbare Mitarbeiter
- 5 editierbare Schichtnamen und Uhrzeitbereiche
- Pro Mitarbeiter und Kalendertag eine Schicht zuweisen oder den Eintrag löschen
- Lokale Speicherung auf dem Gerät (SharedPreferences); keine Anmeldung und kein Server

## APK erstellen
1. ZIP entpacken.
2. Projektordner in **Android Studio** öffnen.
3. Gradle-Synchronisierung abwarten.
4. Über **Build → Build Bundle(s) / APK(s) → Build APK(s)** die APK erstellen.
5. Die APK liegt anschließend normalerweise unter `app/build/outputs/apk/debug/app-debug.apk`.

Voraussetzungen: Android Studio mit Android SDK 35 und JDK 17. Mindestversion der App: Android 8.0 (API 26).

## Hinweise
Die fünf Schichten sind mit Beispielzeiten vorbelegt und können in „Einstellungen“ angepasst werden. Die Daten bleiben lokal auf dem jeweiligen Gerät. Es gibt derzeit keine Benutzerkonten, Cloud-Synchronisierung, Urlaubsverwaltung oder automatische Konflikt-/Ruhezeitprüfung.
