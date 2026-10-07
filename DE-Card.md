# Karte

## Die Karte hinzufügen

Bearbeite ein Dashboard, **Karte hinzufügen**, und suche nach **FNS Floorplan**; oder in YAML:

```yaml
type: custom:fns-floorplan-card
```

Die Karte zeigt den im Editor gespeicherten Plan und zeichnet sich nach jedem Speichern von selbst neu (sie abonniert den Plan über den Websocket und abonniert ihn nach einem Neustart von Home Assistant erneut).

![Der Karteneditor im Dashboard mit den Optionen und der Schaltfläche „Grundriss bearbeiten“](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/de/card-editor.png)

## Optionen

| Option | Werte | Standard | Beschreibung |
|--------|-------|----------|--------------|
| `mode` | `auto`, `ha`, `day`, `night` | `auto` | Aussehen der Karte |
| `rotate` | `auto`, `true`, `false` | `auto` | Drehung des Plans um 90 Grad |
| `level` | Etagen-ID | erste Etage | Standardetage; wird nur gespeichert, wenn es nicht die erste ist |
| `tools` | `true`, `false` | `true` | `false` blendet die Schaltflächen für Ebenen und Wiedergabe aus |

```yaml
type: custom:fns-floorplan-card
mode: ha
rotate: auto
level: upstairs
tools: false
```

Der visuelle Karteneditor hat dieselben Felder (Darstellung, Drehung des Plans, Standardetage, Schaltflächen für Ebenen und Wiedergabe) und eine Schaltfläche **Grundriss bearbeiten**, die den Editor öffnet.

### mode

- `auto`: Tag, wenn `sun.sun` über dem Horizont steht, sonst Nacht,
- `ha`: folgt dem hellen oder dunklen Design von Home Assistant,
- `day`, `night`: immer ein Aussehen.

### rotate

- `auto`: Eine Karte, die schmaler als 600 px ist, dreht einen breiten Plan um 90 Grad, aber nur, wenn der Plan mehr als 1,25-mal so breit wie hoch ist,
- `true`: immer drehen, `false`: nie.

## Hell und dunkel

Die Karte sieht in beiden Designs gut aus. Mit `mode: ha` folgt sie dem hellen oder dunklen Design von Home Assistant, mit `auto` entscheidet die Sonne, und `day` oder `night` legt ein Aussehen fest (siehe [mode](#mode)).

| Dunkles Design | Helles Design |
|---|---|
| ![Die Karte im dunklen Design](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/de/card-dark.png) | ![Die Karte im hellen Design](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/de/card-light.png) |

Das Aussehen der Karte selbst lässt sich auch unabhängig vom Design einstellen:

| Modus `day` | Modus `night` |
|---|---|
| ![Die Karte mit Modus day](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/de/card-mode-day.png) | ![Die Karte mit Modus night](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/de/card-mode-night.png) |

![Die Karte wechselt vom dunklen zum hellen Aussehen und zurück.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/day-night.gif)

*Die Karte wechselt vom dunklen zum hellen Aussehen und zurück.*

## Aussehen

- Wände und Leuchten übernehmen die `--primary-color` deines Designs; der Kartenhintergrund hat dieselbe Farbe mit 5 % Deckkraft. Ein eingeschaltetes Licht, eine offene Tür oder ein offenes Fenster und ein ausgelöster Alarm übernehmen die Zustandsfarben deines Designs (`--state-light-active-color`, `--state-binary_sensor-active-color`, `--state-alarm_control_panel-triggered-color`), andere Geräte ihre eigenen Zustandsfarben. Jede davon lässt sich im Reiter [Aussehen](DE-Editor-Look) des Editors durch eigene Farben ersetzen.
- Beschriftungen und Symbole behalten auf dem Bildschirm etwa dieselbe Größe (Text etwa 11 px): Auf einer kleinen Karte wachsen sie (Beschriftungen bis 2,2-fach, Symbole 1,5-fach), auf einer riesigen schrumpfen sie (0,5-fach).
- Der Plan ist höchstens 85 % der Fensterhöhe hoch; auf einer sehr breiten Karte bleibt er in der Mitte.
- Bei mehreren Etagen sitzen oben links Etagen-Tabs.

## Ebenen: Temperatur, Luftfeuchtigkeit und Wiedergabe

Sofern nicht `tools: false` gesetzt ist, bietet eine Reihe von Badges über dem Plan:

- **Temperatur** (Grad C): Räume werden nach Temperatur eingefärbt (17 bis 25 Grad C),
- **Luftfeuchtigkeit** (%): Räume werden nach Luftfeuchtigkeit eingefärbt (30 bis 70 %),
- **Wiedergabe** (Uhrsymbol): die **Tageswiedergabe-Leiste**.

Bei eingeschalteter Temperatur oder Luftfeuchtigkeit erscheint unter dem Plan eine Farblegende. Die Auswahl wird im Browser gespeichert. Die Raumbeschriftung zeigt normalerweise die Temperatur, Luftfeuchtigkeit und andere Werte nachts weiß und tagsüber schwarz; eine kalte oder warme Temperatur ist blau oder rot. Der Chip mit der Außentemperatur stammt aus dem als `outdoor` festgelegten Raum.

![Nach Temperatur eingefärbte Räume mit der Legende darunter](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/de/card-temperature.png)

![Nach Luftfeuchtigkeit eingefärbte Räume mit der Legende darunter](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/de/card-humidity.png)

![Die Temperaturebene ein- und ausschalten.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/temperature-layer.gif)

*Die Temperaturebene ein- und ausschalten.*

## Tageswiedergabe

Die Uhr-Schaltfläche öffnet eine Leiste **unter dem Plan**, die ihn nicht verdeckt. Sie spielt die **letzten 24 Stunden** aus dem Verlauf von Home Assistant ab: Lichter, Türen und Geräte gehen in der Zeit zurück. Regelvorlagen bleiben während der Wiedergabe live.

![Die Wiedergabeleiste unter dem Plan](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/de/card-replay.png)

## Verhalten beim Tippen

| Element | Tippen | Halten |
|---------|--------|--------|
| Licht | umschalten | Details |
| Gerät, Staubsauger, Tür, Fenster | Details | Details |
| Szene, Taste, Skript | aktivieren | |
| Raum | öffnet das [Raum-Panel](DE-Room-Panel) | |

Alles lässt sich pro Element mit [Aktionen](DE-Editor-Items#actions) ändern. Tooltips listen auf, was Tippen, Doppeltippen und Halten bewirken.

## Animationen

Was die Karte zeigt, wenn sich Entitäten ändern:

![Die Haustür öffnet und schließt sich, das Türblatt schwingt.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/door-opening.gif)

*Die Haustür öffnet und schließt sich, das Türblatt schwingt.*

![Ein Fenster öffnet und schließt sich.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/window-opening.gif)

*Ein Fenster öffnet und schließt sich.*

![Ein Rollo wird entlang seines Fensters zugezogen.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/blind-closing.gif)

*Ein Rollo wird entlang seines Fensters zugezogen.*

![Lichter gehen nacheinander an, jeder Raum leuchtet in der Farbe seines Lichts.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/lights-on.gif)

*Lichter gehen nacheinander an, jeder Raum leuchtet in der Farbe seines Lichts.*

![Ein Licht wechselt die Farbe.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/light-colour.gif)

*Ein Licht wechselt die Farbe.*

![Ein Bewegungsmelder sendet eine Welle aus und beruhigt sich wieder.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/motion-ripple.gif)

*Ein Bewegungsmelder sendet eine Welle aus und beruhigt sich wieder.*

![Eine laufende Waschmaschine zeigt einen Ring um ihr Symbol.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/washing-machine.gif)

*Eine laufende Waschmaschine zeigt einen Ring um ihr Symbol.*

![Ein Countdown-Ring um die Spülmaschine, solange ihr Timer läuft.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/dishwasher-countdown.gif)

*Ein Countdown-Ring um die Spülmaschine, solange ihr Timer läuft.*

![Ein ausgelöster Alarm färbt die ganze Wohnung ein, bis er ausgeschaltet wird.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/alarm-triggered.gif)

*Ein ausgelöster Alarm färbt die ganze Wohnung ein, bis er ausgeschaltet wird.*

![Die Flamme eines Kamins flackert, solange sein Schalter an ist.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/fireplace.gif)

*Die Flamme eines Kamins flackert, solange sein Schalter an ist.*

## Leistung

Animationen laufen nur, solange sich etwas bewegt und die Karte auf dem Bildschirm ist. Nicht sichtbare Karten animieren nicht, und `prefers-reduced-motion` unterdrückt Symbolanimationen.

Weiter: [Raum-Panel](DE-Room-Panel).
