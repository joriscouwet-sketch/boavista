# Boa Vista – instructies voor Claude

Lees dit eerst bij elke sessie. Gebouwd en beheerd door Joris; de app is van Kristoff & Simon (Boa Vista Portugal). Communiceer met Joris in het Nederlands.

## Wat is dit
"Ask Kristoff & Simon": een gastengids voor het vakantiehuis Boa Vista in Alfeizerão (Silver Coast, Portugal), met stranden, sport, eten, uitstappen, een kaart, info over het huis en contact.
- Installeerbare web-app, in het Engels en het Nederlands.
- Live via GitHub Pages: `joriscouwet-sketch.github.io/boavista` (branch `main`). Elke push naar `main` staat binnen een minuut live. Er is geen testomgeving.
- De repo en de site zijn **openbaar**. Zet nooit wachtwoorden, pincodes of privégegevens in de code.

## Structuur
| Bestand | Rol |
| --- | --- |
| `index.html` | De hele app: HTML, CSS en JS in één bestand (±800 regels). |
| `version.json` | Versie voor de automatische update. Hoort bij `APP_VERSION` in `index.html`. |
| `places.json` | **Wordt niet door de app gebruikt.** Diende alleen om de Google Sheet de eerste keer te vullen. |
| `setup/apps-script.txt` | Kopie van het Google Apps Script achter de sheet. Het echte script staat in de Google Sheet zelf. |
| `manifest.webmanifest` | App-naam, iconen, kleuren. |
| `img/` | Foto's, iconen en de cartoons van Kristoff en Simon. |

## Waar komen de plekken vandaan (belangrijk)
Plekken staan op drie plaatsen. Alleen de eerste telt live:
1. **Google Sheet "Boa Vista Gids", tabblad `Places`.** Dit is de echte bron. De app haalt de plekken op via het Apps Script (`CONFIG.api`) en bewaart ze lokaal in `bv-places-v1`.
2. **Ingebouwde lijst in `index.html`**: 84 regels `add("b"|"s"|"e"|"f", …)`. Dit is alleen een reserve voor als de sheet niet bereikbaar is.
3. **`places.json`**: een export van die ingebouwde lijst, alleen gebruikt door `setup()` in het Apps Script. De app leest dit bestand niet.

Gevolg:
- **Een plek toevoegen, aanpassen of verbergen doe je in de Google Sheet, of via de pagina Beheer (`#beheer`, met pincode).** Niet in de code.
- Pas de ingebouwde lijst of `places.json` alleen aan als Joris daar uitdrukkelijk om vraagt.
- Categorieën: `b` stranden, `s` sport, `e` eten, `f` fun/uitstappen. Subcategorieën staan in `const SUBS=`.
- De kolommen van de sheet (`COLS` in het Apps Script) en `norm()` in `index.html` moeten op elkaar blijven passen.

## Apps Script
- Acties: `doGet` geeft de zichtbare plekken terug, zonder pincode. `doPost` doet `add` (plek toevoegen) en `hide` (plek verbergen), en vraagt altijd de pincode.
- **De pincode staat alleen in het echte script in de sheet, nooit in deze repo.** `setup/apps-script.txt` bevat bewust een placeholder. Houd dat zo.
- Een wijziging aan `setup/apps-script.txt` doet niets, tot Joris ze in de sheet plakt (Extensies → Apps Script) en opnieuw implementeert. Komt er daarbij een nieuwe web-app-URL, pas dan `CONFIG.api` in `index.html` aan.

## Werkwijze bij elke wijziging aan de app
1. Pas `index.html` aan.
2. **Verhoog de versie op twee plaatsen, met exact dezelfde waarde:** `const APP_VERSION="…"` in `index.html` en `"v"` in `version.json`. Gebruik het formaat `JJJJ-MM-DD.N` (bv. `2026-12-10.14` → `2026-12-14.1`). Vergeet je er één, dan blijven gasten met de app op hun iPhone-beginscherm de oude versie zien, of herlaadt de app telkens.
3. Nieuwe of gewijzigde tekst komt in beide talen in `const UI={`: `en` en `nl`. Elke plek heeft ook een `en`- en een `nl`-tekst.
4. Maak per wijziging een aparte commit met een duidelijke Nederlandse omschrijving.
5. Gebruik geen bundler of framework, en splits het bestand niet op zonder overleg.
6. **Vlak vóór het mergen:** haal de laatste `main` binnen en zet het versienummer hoger dan wat op dat moment op `main` staat, in `index.html` én in `version.json`. Er kan meer dan één persoon aan deze app werken. Kiezen twee pull requests hetzelfde versienummer, dan merget GitHub de tweede zonder conflict, maar krijgen gasten met de app op hun beginscherm die tweede wijziging niet. Geeft GitHub een conflict, los het dan op in de sessie en controleer daarna het versienummer opnieuw.

## Waar staat wat in `index.html`
- `const CONFIG={` – namen en contact van Kristoff (B) en Simon (A), wifi, links (Google Maps-lijst, Instagram, website), locatie van het huis, `api` (Apps Script), `sheet` (link naar de sheet), `myMaps`.
- `const UI={` – alle teksten in `en` en `nl`.
- `const SUBS=` – subcategorieën voor sport, eten en fun.
- `function ask(` – "Ask Kristoff & Simon": een zoekfunctie op trefwoorden in de plekken, zonder AI.
- `function loadPlaces(` / `setPlaces(` / `norm(` – plekken laden uit de sheet.
- `function renderAdmin(` – de pagina Beheer.
- `function checkVersion(` – automatische update (werkt alleen op `github.io`).
- Schermen (`id="v-…"`): home, menu, house, beaches, sports, eat, fun, answers, map, contact, beheer.
- Opslag op het toestel: `bv-lang` (taal), `bv-pin` (pincode van de beheerder), `bv-places-v1` (plekken uit de sheet), `bv-upd` (update-controle, sessionStorage).

## Let op: openbaar
- **Wifi:** `CONFIG.wifi` is leeg. Vul geen wifi-wachtwoord in zonder akkoord van Joris: de site en de repo zijn voor iedereen zichtbaar.
- **Google Sheet:** de link staat leesbaar in de code. Die sheet mag niet op "iedereen met de link kan bewerken" staan.

## Vaste beslissingen
Nog aan te vullen door Joris. Pas niets aan aan de opzet, de toon of de inhoud van de gids zonder overleg.

## Nog niet ingevuld in `CONFIG`
`whatsapp` en `phone` van Kristoff en Simon, `wifi` en `myMaps`. Zonder `myMaps` toont de kaart een gewone Google Maps rond Alfeizerão.
