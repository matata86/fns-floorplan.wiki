# Karta

## Přidání karty

Uprav dashboard, **Přidat kartu** a vyhledej **FNS Floorplan**; nebo v YAML:

```yaml
type: custom:fns-floorplan-card
```

Karta zobrazuje půdorys uložený v editoru a po každém uložení se sama překreslí (odebírá půdorys přes websocket a po restartu Home Assistantu se přihlásí znovu).

![Editor karty na dashboardu s volbami a tlačítkem Upravit půdorys](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-editor.png)

## Volby

| Volba | Hodnoty | Výchozí | Popis |
|-------|---------|---------|-------|
| `mode` | `auto`, `ha`, `day`, `night` | `auto` | Vzhled karty |
| `rotate` | `auto`, `true`, `false` | `auto` | Otočení půdorysu o 90 stupňů |
| `level` | id patra | první patro | Výchozí patro; ukládá se jen, když to není první |
| `tools` | `true`, `false` | `true` | `false` skryje tlačítka vrstev a přehrávání |

```yaml
type: custom:fns-floorplan-card
mode: ha
rotate: auto
level: upstairs
tools: false
```

Vizuální editor karty má stejná pole (Vzhled, Otočení plánu, Výchozí patro, Tlačítka vrstev a přehrávání) a tlačítko **Upravit půdorys**, které otevře editor.

### mode

- `auto`: den, když je `sun.sun` nad obzorem, jinak noc,
- `ha`: řídí se světlým nebo tmavým motivem Home Assistantu,
- `day`, `night`: vždy jeden vzhled.

### rotate

- `auto`: karta užší než 600 px otočí široký půdorys o 90 stupňů, ale jen když je půdorys víc než 1,25krát širší než vysoký,
- `true`: otáčí vždy, `false`: nikdy.

## Světlý a tmavý vzhled

Karta vypadá dobře v obou motivech. S `mode: ha` následuje světlý nebo tmavý motiv Home Assistantu, s `auto` rozhoduje slunce a `day` nebo `night` zafixuje jeden vzhled (viz [mode](#mode)).

| Tmavý motiv | Světlý motiv |
|---|---|
| ![Karta v tmavém motivu](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-dark.png) | ![Karta ve světlém motivu](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-light.png) |

Vzhled samotné karty lze nastavit i nezávisle na motivu:

| Režim `day` | Režim `night` |
|---|---|
| ![Karta s režimem day](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-mode-day.png) | ![Karta s režimem night](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-mode-night.png) |

![Karta přepínající z tmavého vzhledu na světlý a zpět.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/day-night.gif)

*Karta přepínající z tmavého vzhledu na světlý a zpět.*

## Vzhled

- Zdi a záře přebírají `--primary-color` tvého motivu; pozadí karty má stejnou barvu s 5% neprůhledností. Zapnuté světlo, otevřené dveře nebo okno a spuštěný alarm přebírají barvy stavů tvého motivu (`--state-light-active-color`, `--state-binary_sensor-active-color`, `--state-alarm_control_panel-triggered-color`), ostatní zařízení své vlastní barvy stavů. Kteroukoli z nich můžeš nahradit vlastní barvou v záložce [Vzhled](CS-Editor-Look) editoru.
- Jmenovky a ikony mají na obrazovce zhruba stejnou velikost (text asi 11 px): na malé kartě rostou (jmenovky až 2,2krát, ikony 1,5krát) a na obří se zmenšují (0,5krát).
- Půdorys má nejvýše 85 % výšky okna; na velmi široké kartě zůstává uprostřed.
- Při více patrech jsou vlevo nahoře záložky pater.

## Vrstvy: teplota, vlhkost a přehrávání

Pokud není `tools: false`, nabízí řada odznaků nad půdorysem:

- **teplota** (stupně C): místnosti se obarví podle teploty (17 až 25 stupňů C),
- **vlhkost** (%): místnosti se obarví podle vlhkosti (30 až 70 %),
- **přehrávání** (ikona hodin): **lišta přehrání dne**.

Při zapnuté teplotě nebo vlhkosti se pod půdorysem objeví barevná legenda. Volba se pamatuje v prohlížeči. Jmenovka místnosti normálně ukazuje teplotu, vlhkost a další hodnoty v noci bíle a ve dne černě; nízká nebo vysoká teplota je modrá nebo červená. Čip s venkovní teplotou pochází z místnosti nastavené jako `outdoor`.

![Místnosti obarvené podle teploty s legendou pod nimi](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-temperature.png)

![Místnosti obarvené podle vlhkosti s legendou pod nimi](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-humidity.png)

![Zapnutí a vypnutí vrstvy teploty.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/temperature-layer.gif)

*Zapnutí a vypnutí vrstvy teploty.*

## Přehrání dne

Tlačítko s hodinami otevře lištu **pod půdorysem**, která ho nezakrývá. Přehraje **posledních 24 hodin** z historie Home Assistantu: světla, dveře a zařízení se vrací v čase. Šablony v pravidlech zůstávají během přehrávání živé.

![Lišta přehrávání pod půdorysem](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-replay.png)

## Chování při klepnutí

| Položka | Klepnutí | Podržení |
|---------|----------|----------|
| Světlo | přepnout | detail |
| Spotřebič, vysavač, dveře, okno | detail | detail |
| Scéna, tlačítko, skript | aktivovat | |
| Místnost | otevře [panel místnosti](CS-Room-Panel) | |

Vše lze měnit u jednotlivých položek pomocí [akcí](CS-Editor-Items#actions). Tooltipy uvádějí, co dělá klepnutí, dvojklik a podržení.

## Animace

Co karta ukazuje, když se mění entity:

![Vchodové dveře se otevřou a zavřou, křídlo se otáčí.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/door-opening.gif)

*Vchodové dveře se otevřou a zavřou, křídlo se otáčí.*

![Okno se otevře a zavře.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/window-opening.gif)

*Okno se otevře a zavře.*

![Roleta se zatahuje podél okna.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/blind-closing.gif)

*Roleta se zatahuje podél okna.*

![Světla se zapínají jedno po druhém, každá místnost září barvou svého světla.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/lights-on.gif)

*Světla se zapínají jedno po druhém, každá místnost září barvou svého světla.*

![Světlo mění barvu.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/light-colour.gif)

*Světlo mění barvu.*

![Pohybový senzor vyšle vlnku a pak se uklidní.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/motion-ripple.gif)

*Pohybový senzor vyšle vlnku a pak se uklidní.*

![Běžící pračka má kolem ikony kroužek.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/washing-machine.gif)

*Běžící pračka má kolem ikony kroužek.*

![Odpočítávací kroužek kolem myčky, dokud běží její časovač.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/dishwasher-countdown.gif)

*Odpočítávací kroužek kolem myčky, dokud běží její časovač.*

![Spuštěný alarm obarví celý byt, dokud ho nevypneš.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/alarm-triggered.gif)

*Spuštěný alarm obarví celý byt, dokud ho nevypneš.*

![Plamen krbu plápolá, dokud je jeho spínač zapnutý.](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/gif/fireplace.gif)

*Plamen krbu plápolá, dokud je jeho spínač zapnutý.*

## Výkon

Animace běží jen, když se něco hýbe a když je karta na obrazovce. Karty, které nejsou vidět, se neanimují a `prefers-reduced-motion` potlačí animace ikon.

Dál: [Panel místnosti](CS-Room-Panel).
