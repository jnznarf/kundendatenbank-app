# Kundendatenbank – App für iPhone, iPad und Mac

Eigene App zur Web-App [kundendatenbank-schulungen](https://github.com/jnznarf/kundendatenbank-schulungen),
gebaut mit Capacitor. Die App lädt die Web-App von
https://jnznarf.github.io/kundendatenbank-schulungen/ und ergänzt:

- **Face ID** – Sperre beim Start und nach mehr als 1 Minute im Hintergrund
- **Kalender** – Termine automatisch in einen gewählten Apple-Kalender eintragen und aktuell halten
- **Mitteilungen** – Hotel buchen (6 Wochen vorher), Termin am Vortag, offene Punkte nach dem Termin
- **Teilen** – CSV- und Kalenderdateien über das Teilen-Menü

## Aufbau

| Datei/Ordner | Inhalt |
|---|---|
| `nativ.js` | App-Funktionen (Face ID, Kalender, Mitteilungen, Teilen) |
| `vendor/capacitor/` | Capacitor-Bibliotheken für den Browser (`npm run vendor` erneuert sie) |
| `ios/` | Xcode-Projekt (Swift Package Manager) |
| `capacitor.config.json` | App-ID `de.gefahrgutfranz.kundendatenbank`, Adresse der Web-App |
| `offline.html` | Anzeige ohne Internetverbindung |
| `Anleitung_Kundendatenbank_App.pdf` | Schritt für Schritt: Xcode, TestFlight, App Store |

`nativ.js` und `vendor/capacitor/` werden über **GitHub Pages** dieses Projekts ausgeliefert
(https://jnznarf.github.io/kundendatenbank-app/). Die Web-App lädt sie nur, wenn sie in der App läuft.
Änderungen daran gelten nach einem Push auf `main` sofort, ohne neuen App-Build.
Ein neuer App-Build ist nur nötig bei Änderungen an `ios/`, `capacitor.config.json` oder den Plugins.

## Auf dem Mac bauen

```
npm install
npm run ios
```
