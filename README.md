# Kaminuhr

**Im Browser ausprobieren:** https://mu198.github.io/kaminuhr/ (Szene, Uhrzeit, Wetter und Ausgabe frei wählbar, jedes Tier lässt sich vorführen; wird bei jeder Änderung an `assets/schoner.html` automatisch neu gebaut)

Eine ruhige, animierte Uhr für Android-Tablets, Fernseher und Bildschirmschoner. Die Szene wechselt mit dem Jahr: zu Advent und Weihnachten ein Kamin mit Adventskranz und Strümpfen, sonst jeden Monat eine eigene Landschaft draußen, dazu besondere Bilder an den Feiertagen.

## Was die Uhr zeigt

- Uhrzeit, Tageszeit in Worten („Es ist Sonntagvormittag“), Datum mit Jahr und Jahreszeit
- Countdown bis zum nächsten Feiertag, am Feiertag ein Gruß
- Das Fenster folgt dem Tag: Morgendämmerung, heller Tag mit Sonne oder Wolken, Abendrot, nachts Mond und Sterne. Sonnenauf- und -untergang werden für Datum und Wetter-Ort berechnet.
- Aktuelle Temperatur und echtes Wetter, das sich auch im Bild zeigt (Schnee, Regen, Nebel, Wolken, Wind). Im Fenster schneit oder regnet es nur, wenn es draußen wirklich so ist.
- Monatliche Landschaften: verschneites Dorf, Eissee, Störche, Regenbogen, Rapsfeld, Mohnwiese, Badesee, Ernte, Kraniche, Drachen, Novembernebel
- Feiertage (u. a. Brandenburg): Silvester, Ostern, 1. Mai, Christi Himmelfahrt, Pfingsten, Tag der Deutschen Einheit, Reformationstag, Advent und Weihnachten
- Bauernregel des Monats und ein Tagestext aus dem 100-jährigen Kalender
- Eingebautes Radio mit großen Senderkacheln: Antenne Brandenburg, Radio Paradiso, rbb 88.8, Fritz, RADIO BOB!, Schlager Radio, Radio Paloma, Paloma Kultschlager, MDR Schlagerwelt, in der Weihnachtszeit zusätzlich Weihnachtsschlager und Weihnachts-Hits (offizielle Live-Streams der Sender)
- Tiere und kleine Geschichten: Alle paar Minuten kommt ganz ruhig ein Tier vorbei, und unter der Uhr stehen ein paar Sätze wie aus einem Bilderbuch. Egon, der Mops, schnarcht am Kamin, Kater Carlo kuschelt sich an ihn, Minka spielt mit dem Wollknäuel oder jagt Pieps bis ins Mauseloch, Bello und Waldi, der Dackel, schauen vorbei, hinter dem Baum lugt jemand hervor, dazu Rotkehlchen, Igel und Osterhase je nach Jahreszeit. Nachts schläft höchstens jemand am Kamin.
- Kleine Überraschungen: Tiere antippen, den Baum antippen, aufs Mauseloch tippen, dreimal schnell auf die Uhrzeit tippen; an Weihnachten tragen die Tiere Mützen, an Silvester Partyhüte
- „Jetzt läuft“: Titel, Sender und Cover der Musik, die gerade auf dem Gerät spielt, mit Tasten für Zurück, Pause und Weiter
- Knopf „Sperren“: Bildschirm aus, das Radio läuft weiter und lässt sich auf dem Sperrbildschirm steuern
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
6. Updates: Die App sucht alle 12 Stunden nach einer neuen Version und zeigt dann unten rechts einen gelben Knopf. Ein Tipp lädt und installiert sie, die Installation einmal bestätigen. Von Hand: auf die Temperatur tippen > „Nach Update suchen“.

Mindestens Android 7.1 (API 25), auch Fire TV.

## Berechtigungen

- **Internet**: für das Wetter, die Ortssuche und die Update-Suche auf GitHub
- **Apps installieren**: nur für die eigenen Updates aus den GitHub-Releases
- **Vordergrunddienst / Wakelock**: damit das Radio bei gesperrtem Bildschirm weiterspielt
- **Geräteadministrator** (optional): nur die Richtlinie „Bildschirm sperren“ für den Knopf „Sperren“. Vor dem Deinstallieren unter Einstellungen > Sicherheit > Geräteadministratoren wieder abschalten.
- **Zugriff auf Benachrichtigungen** (optional): nur um zu lesen, welche Musik gerade läuft. Es werden keine Benachrichtigungen gespeichert oder verschickt.

Keine Werbung, kein Tracking, keine Konten.

## Datenquellen

- Wetter: [Bright Sky](https://brightsky.dev/) mit offenen Daten des [Deutschen Wetterdienstes](https://www.dwd.de/). Die Zuhause-Ausgabe nutzt [Open-Meteo](https://open-meteo.com/) als Ersatz, falls Bright Sky nicht antwortet.
- Ortssuche: [Open-Meteo Geocoding](https://open-meteo.com/en/docs/geocoding-api)
- 100-jähriger Kalender: nach Abt Mauritius Knauer (1652), Tagestexte sinngemäß und gekürzt nach [runen.net](https://runen.net/hundertjaehriger-kalender/). Unterhaltung, keine Wettervorhersage.
- Bauernregeln: überlieferter Volksmund

Alle Bilder und Animationen werden im Programm gezeichnet. Es sind keine fremden Bilder, Schriften oder Töne enthalten.

## Selbst bauen

Die ganze Szene steckt in einer einzigen Datei: [`assets/schoner.html`](assets/schoner.html) (HTML, CSS und JavaScript, ohne Bibliotheken). Die Android-Hülle in [`src/`](src/de/mu1989/kaminuhr) zeigt sie in einer WebView an und liefert Bildschirmschoner, Live-Hintergrund und Musik-Anzeige.

**Im Browser ausprobieren:** `assets/schoner.html` direkt öffnen. Nützliche Parameter:

| Parameter | Wirkung |
|---|---|
| `?vorschau=1` | Auswahlleiste für Szene, Uhrzeit (auch Sonnenaufgang und Abendrot), Wetter, Ausgabe, Musik-Beispiel und Tiere zum Vorführen |
| `?datum=2027-07-15` | so tun, als wäre dieses Datum |
| `?stunde=21` | so tun, als wäre es diese Uhrzeit |
| `?wetter=regen` | Testwetter: klar, wolkig, bedeckt, nebel, regen, schnee, gewitter |
| `?ausgabe=zuhause` | Ausgabe `heim` oder `zuhause` |
| `?flieger=1` | Vorbeiflieger sofort und dauernd |
| `?hintergrund=1` | Ansicht wie im Live-Hintergrund (ohne Uhr und Text) |
| `?tier=mops` | ein Tier sofort vorbeischicken: `mops`, `carlo`, `kuscheln`, `jagd`, `baum`, `dackel`, `katze`, `hund`, `wolle`, `maus`, `vogel`, `igel`, `hase` |

**APK bauen** (ohne Gradle, nur mit den Android-Build-Tools):

```sh
export ANDROID_SDK=~/Android/Sdk          # build-tools 36.0.0, platforms;android-36, cmdline-tools
./build.sh heim                           # -> out-heim/kaminuhr-heim-<version>.apk
./build.sh zuhause                        # -> out-zuhause/kaminuhr-<version>.apk
```

Ohne eigenen Schlüssel (`KEYSTORE`, `KEYSTORE_PASS_FILE`, `KEY_ALIAS`) signiert das Skript mit einem Debug-Schlüssel. Solche APKs lassen sich nicht als Update über die offiziellen Releases installieren.

## Lizenz

[MIT](LICENSE). Forks und Mitbauen sind willkommen.
