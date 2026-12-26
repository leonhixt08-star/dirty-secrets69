# DIRTY SECRETS

Ein privates, freches Kartenspiel für zwei Erwachsene — als mobile Web-App, ohne Konto und ohne externe Abhängigkeiten.

## Spielen

Öffne `index.html` in einem Browser, trage eure Namen ein und wähle Spielmodus und Intensität. Karten werden pro Runde nicht wiederholt. Jede Person erhält einen Joker; passen ist jederzeit ohne Erklärung erlaubt. Getränke sind optional.

Eigene Fragen und Challenges lassen sich in der App ergänzen. Sie werden ausschließlich im lokalen Browserspeicher des Geräts gespeichert.

## Auf dem iPhone installieren und offline spielen

Die App-Dateien müssen über HTTPS ausgeliefert werden, damit der Service Worker Offline-Unterstützung bereitstellen kann. Nach dem ersten Laden in Safari kann die App über **Teilen → Zum Home-Bildschirm** hinzugefügt werden. Sobald der App-Shell-Cache eingerichtet ist, sind die Spieloberfläche und Karten auch ohne Verbindung verfügbar.

## Dateien

- `index.html` — App, Karten und Gestaltung
- `manifest.json` — Metadaten für die Installation
- `sw.js` — Offline-Cache
- `icon.svg` — App-Symbol
