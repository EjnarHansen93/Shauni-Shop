# Shauni's Shop — context voor Claude Code

Antwoord altijd in het **Nederlands** (Vlaams). Houd uitleg kort en direct; doe het werk zelf.

## Wat is dit
Gedeelde gsm-webapp waarmee Ejnar en Shauni hun online doorverkoop bijhouden: aankopen (stock), verkopen per maand en winst.
- Live: https://ejnarhansen93.github.io/Shauni-Shop/
- Repo: github.com/EjnarHansen93/Shauni-Shop (branch `main`, GitHub Pages serveert `index.html` uit de root)
- Toegangscode in de app: `shauni` (constante `PIN` in index.html, bewaard via localStorage `ss_unlocked`)

## Opbouw
- **Alles zit in één bestand: `index.html`** (HTML + CSS + vanilla JS in een IIFE, geen build-stap, geen dependencies).
- Zes tabs (tabbalk schuift zijwaarts op gsm): **Verkoop** (`buildVerkoop`), **Stocklijst** (`buildStock`), **Vintedkast** (`buildKast`: al ingepakte artikelen met kastnummer, gesorteerd op nummer), **Winst** (`buildWinst`), **Jimmy** (`buildJimmy`: per maand de gedeelde verkopen: omzet samen, winst en het deel om over te dragen aan Jimmy), **Accounts** (`buildAccounts`: per account de maanden van nieuw naar oud met omzet/winst, plus "Zonder account").
- Verkoop-tab: het omzetblok bovenaan toont de huidige kalendermaand (`heroMonth()`, anders de bovenste maand); totalen over alle maanden staan op de Winst-tab. Maanden zijn inklapbaar (standaard enkel de bovenste open, `monthOpen`), verkopen staan als één lijn en er is er telkens één open om te bewerken (`openRow`). Stocklijst werkt hetzelfde (`openArt`), twee blokken: "In stock" en "Uitverkocht" (alfabetisch, standaard ingeklapt, `soldOpen`). Die weergavestatus wordt niet bewaard.
- Na elke wijziging: `render()` + `scheduleSave()` (debounce 700 ms → `doSave`).
- Sync tussen toestellen: `pull(true)` elke 9 s als de pagina zichtbaar is; lokale cache in localStorage `ss_cache`.

## Data (Supabase)
- Project URL: `https://lkzxkovpswyllzunrqks.supabase.co` (anon key staat in index.html als `SUPA_KEY`).
- Tabel `shauni_shop`, **één rij** met `id = 'main'`, kolommen `data jsonb`, `updated_at timestamptz`. Zie `supabase/schema.sql`.
- Opslaan = upsert via REST (`Prefer: resolution=merge-duplicates`).
- Vorm van `data`:
```json
{
  "stock":  [{ "id": "abc123", "name": "Artikel", "qty": "5", "buy": "12.50", "soldOutAt": "2026-09-01" }],
  "accounts": [{ "id": "c1", "name": "Vinted Shauni" }],
  "months": [{ "id": "m1", "label": "September 2026",
               "rows": [{ "id": "r1", "articleId": "abc123", "qty": "1", "sold": "25", "accountId": "c1" }] }]
}
```
- `stock[].total` (optioneel) = totaal betaald voor de batch. In de app geef je dit in; `buy` (per stuk) wordt dan berekend als `total / qty` (ook opnieuw bij wijziging van `qty`). Alle winstberekeningen blijven `buy` gebruiken. Oude artikelen zonder `total` houden hun `buy`; het veld toont dan `buy × qty`.
- Vintedkast: gewone `stock`-artikelen met `kast: true` en `nr` (kastnummer als tekst), `buy` is altijd `"0"`. Bewust in `stock` (geen aparte lijst): verkoop, resterend aantal en winst werken zo vanzelf, en een toestel met een oudere versie wist ze niet bij het opslaan. Ze staan niet in de Stocklijst-tab, wel in de keuzelijst bij Verkoop (groep "Vintedkast", met nummer vooraan via `plainName`); in de verkooplijsten zelf staat geen nummer. Uitverkocht (`soldOutAt`) = uit de kast: `syncSoldOut()` haalt `nr` weg (bewaard als `oldNr`) en het artikel staat in de Stocklijst bij "Uitverkocht". Wordt de verkoop teruggedraaid, dan keert het terug met zijn oude nummer, of met het laagste vrije als dat intussen bezet is. Nieuwe artikelen krijgen het laagste vrije nummer (`nextKastNr`).
- `accounts` en `rows[].accountId` zijn optioneel. Een nieuwe verkoop krijgt standaard het laatst gekozen account (localStorage `ss_lastacct`). Account verwijderen maakt `accountId` leeg bij de verkopen. Potlood naast de naam = hernoemen; bij "Zonder account" maakt het een account aan en zet alle verkopen zonder account erin (`nameUnassigned`). Maanden in de tab Accounts klappen open (`acctMonthOpen`) en tonen de verkopen; tik op een verkoop opent die in de Verkoop-tab.
- Winst delen met Jimmy: `rows[].jimmy: true` (optioneel) = winst 50/50. `rowWinstFull` = volledige winst, `rowWinst` = mijn deel (helft bij `jimmy`), `rowJimmy` = Jimmy's deel; verlies wordt ook gedeeld. Omzet blijft altijd de volledige verkoopprijs. Alle winst in de app (Verkoop, Stock, Winst, Accounts) is mijn deel.
- Aantal bij een verkoop: leeg wordt automatisch "1" bij het kiezen van een artikel en bij Klaar (`fillQty`).
- Getallen worden als tekst bewaard; altijd via `parseNum()` lezen (accepteert komma).
- Berekeningen: winst per rij = `sold − qty × buy` van het gekoppelde artikel (gedeeld met Jimmy: de helft); resterende stock = `stock.qty − som(verkochte qty)`; `soldOutAt` wordt automatisch gezet in `syncSoldOut()`.
- Maandlabels zijn `"<Maand> <jaar>"` met de Nederlandse namen uit `MONTHS`.

## Werkafspraken
- Behoud de datastructuur (bestaande data in Supabase moet blijven werken). Nieuwe velden: optioneel maken en in `normalize()` opvangen.
- Test lokaal door `index.html` te openen of `npx serve .` te draaien. Let op: lokaal schrijf je naar de **echte** live database.
- Deployen = committen en pushen naar `main`; GitHub Pages werkt de site binnen ~1 minuut bij.
- Bedragen tonen met `euro()` (nl-BE, EUR).
