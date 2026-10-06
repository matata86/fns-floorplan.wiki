# FNS Floorplan

FNS Floorplan promění dashboard v Home Assistantu v živý půdorys domova. Světla září svou skutečnou barvou, dveře a okna se otevírají, pohybové senzory vysílají vlnky, robotický vysavač jezdí po místnosti, ve které zrovna uklízí, a pračka ukazuje, jak dlouho ještě poběží. Půdorys si nakreslíš ve vestavěném editoru, bez YAML a bez práce s obrázky.

> **Inspirováno NeonPlan 3D:**
> FNS Floorplan vznikl z inspirace kartou [NeonPlan 3D](https://github.com/Mastershort/neonplan3d), 3D půdorysem pro Home Assistant. Jeho myšlenku převádí do animovaného 2D plánu s vlastním editorem. [Přicházíš z NeonPlan 3D?](CS-Quick-Start#coming-from-neonplan-3d)

![Animovaná karta s půdorysem bytu se zapnutými světly, otevřenými dveřmi a robotickým vysavačem](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-overview.png)

| Tmavý motiv | Světlý motiv |
|---|---|
| ![Karta v tmavém motivu](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-dark.png) | ![Karta ve světlém motivu](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-light.png) |

Skládá se ze dvou částí, které se přes HACS instalují jako jedna integrace:

- **karta** `custom:fns-floorplan-card`, kterou vložíš na libovolný dashboard,
- **editor**, panel v postranním menu s názvem **Půdorys** (adresa `/fns-floorplan`, jen pro administrátory), kde kreslíš místnosti, rozmísťuješ prvky a nastavuješ pravidla.

[Vyzkoušej živé demo ](https://matata86.github.io/fns-floorplan/demo/)
[Instalace](CS-Installation)

## Co umí


- **Nakresli si půdorys sám**

    Tahej rohy místností i celé stěny, přichytávej je k sousedům, přidávej dveře a okna. Viz [Místnosti](CS-Editor-Rooms) a [Dveře a okna](CS-Editor-Openings).

- **Živá světla a zařízení**

    Světla, LED pásky, spotřebiče, senzory i nábytek sledují stav svých entit. Viz [Položky](CS-Editor-Items).

- **Pravidla**

    Podmíněné barvy, ikony, texty, kruhy a odpočty podle stavů entit nebo šablon Jinja. Viz [Pravidla](CS-Editor-Rules).

- **Robotický vysavač**

    Robot jezdí po místnosti, kterou hlásí, a mezi místnostmi projíždí dveřmi. Viz [Robotický vysavač](CS-Robot-Vacuum).

- **Panel místnosti**

    Klepni na místnost a vysune se panel s termostatem, světly, kamerami a zařízeními. Viz [Panel místnosti](CS-Room-Panel).

- **Historie a přehrávání**

    Obnov jeden z posledních 20 uložených plánů nebo si přehraj posledních 24 hodin ve svém domě. Viz [Historie a kontrola](CS-History) a [Karta](CS-Card).


## Kam dál

- Jsi tu poprvé? Projdi si [Instalaci](CS-Installation) a pak [Rychlý start](CS-Quick-Start), funkční půdorys budeš mít asi za deset kroků.
- Chceš to nejdřív vidět? Otevři [živé demo](https://matata86.github.io/fns-floorplan/demo/), běží v něm skutečná karta s vymyšlenými stavy.
- Hledáš konkrétní volbu v YAML? Podívej se do [Karty](CS-Card) a do [Formátu plánu](CS-Reference-Plan-Format).
- Něco nefunguje? Mrkni do [Častých otázek](CS-FAQ).
