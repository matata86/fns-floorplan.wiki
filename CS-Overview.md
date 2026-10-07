# FNS Floorplan – nápověda

FNS Floorplan promění dashboard v Home Assistantu v živý půdorys domova: světla září svou skutečnou barvou, dveře a okna se otevírají a robotický vysavač jezdí po místnosti, ve které zrovna uklízí. Půdorys si nakreslíš ve vestavěném editoru, bez YAML a bez práce s obrázky.

Najdeš tu návody ke kartě a editoru i řešení nejčastějších problémů. Když něco nejde, najdi příznak, který vidíš.

> **Inspirováno NeonPlan 3D:**
> FNS Floorplan vznikl z inspirace kartou [NeonPlan 3D](https://github.com/Mastershort/neonplan3d), 3D půdorysem pro Home Assistant. Jeho myšlenku převádí do animovaného 2D plánu s vlastním editorem. [Přicházíš z NeonPlan 3D?](CS-Quick-Start#coming-from-neonplan-3d)

> **Zeptej se na GitHubu:**
> Nenašel se tvůj problém? [Založ nové issue](https://github.com/matata86/fns-floorplan/issues) na GitHubu, nebo si nejdřív vyzkoušej [živé demo](https://matata86.github.io/fns-floorplan/demo/), běží v něm skutečná karta s vymyšlenými stavy.

> **Líbí se ti FNS Floorplan?:**
> Podpoř ho přes [Ko-fi](https://ko-fi.com/matata86), [PayPal](https://paypal.me/matata86) nebo [Bitcoinem](CS-Support).

## Začínáme
- [Instalace](CS-Installation)
- [Rychlý start: první půdorys asi za deset kroků](CS-Quick-Start)

## Karta
- [Karta: přidání a všechny volby](CS-Card)
- [Světlý a tmavý vzhled](CS-Card#light-and-dark)
- [Animace](CS-Card#animations)
- [Panel místnosti](CS-Room-Panel)

## Editor
- [Přehled editoru](CS-Editor)
- [Místnosti](CS-Editor-Rooms)
- [Dveře a okna](CS-Editor-Openings)
- [Položky](CS-Editor-Items)
- [Pravidla](CS-Editor-Rules)
- [Vzhled](CS-Editor-Look)
- [Historie a kontrola](CS-History)

## Robotický vysavač
- [Robotický vysavač: senzor místnosti, dok a jízda](CS-Robot-Vacuum)

## Když něco nejde
- [Po instalaci se karta nenajde](CS-Help-Card-Not-Found)
- [Občas se objeví „Custom element doesn't exist“ nebo chyba konfigurace](CS-Help-Custom-Element-Missing)
- [Po aktualizaci karta zobrazuje starou verzi](CS-Help-Old-Version-After-Update)
- [Karta hlásí, že čeká na integraci](CS-Help-Waiting-For-Integration)
- [Půdorys je prázdný](CS-Help-Plan-Empty)
- [V postranním menu chybí položka](CS-Help-Sidebar-Entry-Missing)
- [Chybí ikony](CS-Help-Icons-Missing)
- [Při ukládání se hlásí, že se půdorys mezitím změnil (konflikt)](CS-Help-Plan-Conflict)
- [Karta se seká nebo je pomalá](CS-Help-Performance)
- [Světlo nesvítí v barvě, kterou čekám](CS-Help-Light-Wrong-Colour)
- [Pravidlo se neuplatní](CS-Help-Rule-Not-Applied)
- [Některé texty se nepřekládají](CS-Help-Languages)
- [Něco jiného nefunguje](CS-Help-Still-Not-Working)

## Reference
- [Formát plánu](CS-Reference-Plan-Format)
- [Websocket API](CS-Reference-Websocket-Api)

## Změny
- [Co se změnilo v které verzi](CS-Changelog)

![Animovaná karta s půdorysem bytu se zapnutými světly, otevřenými dveřmi a robotickým vysavačem](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-overview.png)

| Tmavý motiv | Světlý motiv |
|---|---|
| ![Karta v tmavém motivu](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-dark.png) | ![Karta ve světlém motivu](https://raw.githubusercontent.com/matata86/fns-floorplan/master/docs/assets/screenshots/cs/card-light.png) |
