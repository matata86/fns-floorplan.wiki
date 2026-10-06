# FNS Floorplan

FNS Floorplan verwandelt dein Home-Assistant-Dashboard in einen lebendigen Grundriss deines Zuhauses. Lichter leuchten in ihrer echten Farbe, Türen und Fenster schwingen auf, Bewegungsmelder senden Wellen aus, ein Saugroboter fährt durch den Raum, den er meldet, und eine Waschmaschine zeigt, wie lange sie noch läuft. Den Grundriss zeichnest du in einem integrierten Editor, ganz ohne YAML und ohne Bildbearbeitung.

> **Inspiriert von NeonPlan 3D:**
> FNS Floorplan wurde von [NeonPlan 3D](https://github.com/Mastershort/neonplan3d) inspiriert, einer 3D-Grundrisskarte für Home Assistant. Die Idee wird hier in einen animierten 2D-Plan mit eigenem Editor übertragen. [Du kommst von NeonPlan 3D?](DE-Quick-Start#coming-from-neonplan-3d)

![Eine animierte Grundriss-Karte mit einer Wohnung, eingeschalteten Lichtern, einer offenen Tür und einem Saugroboter](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/de/card-overview.png)

| Dunkles Design | Helles Design |
|---|---|
| ![Die Karte im dunklen Design](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/de/card-dark.png) | ![Die Karte im hellen Design](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/de/card-light.png) |

Er besteht aus zwei Teilen, die zusammen als eine HACS-Integration installiert werden:

- **die Karte** `custom:fns-floorplan-card`, die du auf jedes Dashboard legst,
- **der Editor**, ein Seitenleisten-Panel namens **Grundriss** (URL `/fns-floorplan`, nur für Administratoren), in dem du Räume zeichnest, Elemente platzierst und Regeln festlegst.

[Live-Demo ausprobieren ](https://matata86.github.io/fns-floorplan/demo/)
[Installation](DE-Installation)

## Was er kann


- **Den Grundriss selbst zeichnen**

    Zieh Raumecken und ganze Wände, lass sie an Nachbarn einrasten und füge Türen und Fenster hinzu. Siehe [Räume](DE-Editor-Rooms) und [Türen und Fenster](DE-Editor-Openings).

- **Live-Lichter und -Geräte**

    Lichter, LED-Streifen, Geräte, Sensoren und Möbel folgen dem Zustand ihrer Entitäten. Siehe [Elemente](DE-Editor-Items).

- **Regeln**

    Bedingte Farben, Symbole, Texte, Ringe und Countdowns nach Entitätszuständen oder Jinja-Vorlagen. Siehe [Regeln](DE-Editor-Rules).

- **Saugroboter**

    Der Roboter fährt durch den Raum, den er meldet, und durch die Türen. Siehe [Saugroboter](DE-Robot-Vacuum).

- **Raum-Panel**

    Tippe auf einen Raum und ein Panel mit Thermostat, Lichtern, Kameras und Geräten fährt aus. Siehe [Raum-Panel](DE-Room-Panel).

- **Verlauf und Wiedergabe**

    Stelle einen der letzten 20 gespeicherten Pläne wieder her oder spiel die letzten 24 Stunden deines Zuhauses ab. Siehe [Verlauf und Prüfung](DE-History) und [Karte](DE-Card).


## Wie es weitergeht

- Neu hier? Folge der [Installation](DE-Installation) und danach dem [Schnellstart](DE-Quick-Start), nach etwa zehn Schritten hast du einen funktionierenden Grundriss.
- Willst du es erst sehen? Öffne die [Live-Demo](https://matata86.github.io/fns-floorplan/demo/), sie führt die echte Karte mit erfundenen Zuständen aus.
- Suchst du eine YAML-Option? Schau in [Karte](DE-Card) und ins [Planformat](DE-Reference-Plan-Format).
- Etwas funktioniert nicht? Wirf einen Blick in die [häufigen Fragen](DE-FAQ).
