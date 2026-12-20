# Kaminuhr

Eine ruhige, animierte Uhr für Android-Tablets, Fernseher und Bildschirmschoner. Die Szene wechselt mit dem Jahr: zu Advent und Weihnachten ein Kamin mit Adventskranz und Strümpfen, sonst jeden Monat eine eigene Landschaft draußen, dazu besondere Bilder an den Feiertagen.

## Was die Uhr zeigt

- Uhrzeit, Tageszeit in Worten („Es ist Sonntagvormittag“), Datum mit Jahr und Jahreszeit
- Countdown bis zum nächsten Feiertag, am Feiertag ein Gruß
- Aktuelle Temperatur und echtes Wetter, das sich auch im Bild zeigt (Schnee, Regen, Nebel, Wolken, Wind)
- Monatliche Landschaften: verschneites Dorf, Eissee, Störche, Regenbogen, Rapsfeld, Mohnwiese, Badesee, Ernte, Kraniche, Drachen, Novembernebel
- Feiertage (u. a. Brandenburg): Silvester, Ostern, 1. Mai, Christi Himmelfahrt, Pfingsten, Tag der Deutschen Einheit, Reformationstag, Advent und Weihnachten
- Bauernregel des Monats und ein Tagestext aus dem 100-jährigen Kalender
- „Jetzt läuft“: Titel, Sender und Cover der Musik, die gerade auf dem Gerät spielt, mit Tasten für Zurück, Pause und Weiter
- Läuft als App, als Android-Bildschirmschoner und als Live-Hintergrund

## Zwei Ausgaben

| APK | Für | Unterschied |
|---|---|---|
| `kaminuhr-heim-*.apk` („Kaminuhr Heim“) | Senioreneinrichtungen | Große Schrift, ruhige Szenen, keine Blitze, Herbstfest statt Halloween |
| `kaminuhr-*.apk` („Kaminuhr“) | Zuhause | Zusätzlich Halloween mit Hexe und Kürbisgesichtern, Gewitterblitze, mehr Feuerwerk |

Beide lassen sich nebeneinander installieren.

## Installation

1. APK aus den [Releases](../../releases) herunterladen und installieren.
2. Blockiert Google Play Protect die Installation (wegen des Zugriffs auf Benachrichtigungen für die Musik-Anzeige), die App über einen App-Store wie F-Droid installieren oder Play Protect für die Installation kurz ausschalten.
3. Ort für das Wetter: in der App auf die Temperatur tippen und den Ort suchen.
4. Musik-Anzeige: „Musik anzeigen: Zugriff erlauben“ antippen und die App freigeben. Lässt sich der Schalter nicht umlegen: Einstellungen > Apps > Kaminuhr > ⋮ > „Eingeschränkte Einstellungen zulassen“.
5. Live-Hintergrund: auf die Temperatur tippen > „Als Live-Hintergrund verwenden“.

Mindestens Android 7.1 (API 25), auch Fire TV.

## Berechtigungen

- **Internet**: nur für das Wetter und die Ortssuche
- **Zugriff auf Benachrichtigungen** (optional): nur um zu lesen, welche Musik gerade läuft. Es werden keine Benachrichtigungen gespeichert oder verschickt.

Keine Werbung, kein Tracking, keine Konten.

## Datenquellen

- Wetter: [Bright Sky](https://brightsky.dev/) mit offenen Daten des [Deutschen Wetterdienstes](https://www.dwd.de/). Die Zuhause-Ausgabe nutzt [Open-Meteo](https://open-meteo.com/) als Ersatz, falls Bright Sky nicht antwortet.
- Ortssuche: [Open-Meteo Geocoding](https://open-meteo.com/en/docs/geocoding-api)
- 100-jähriger Kalender: nach Abt Mauritius Knauer (1652), Tagestexte sinngemäß und gekürzt nach [runen.net](https://runen.net/hundertjaehriger-kalender/). Unterhaltung, keine Wettervorhersage.
- Bauernregeln: überlieferter Volksmund

Alle Bilder und Animationen werden im Programm gezeichnet. Es sind keine fremden Bilder, Schriften oder Töne enthalten.
