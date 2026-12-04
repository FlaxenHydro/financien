# Financiën – online zetten via GitHub Pages

Op het webadres komt alleen de app te staan, niet jullie gegevens. Het databestand
(`huishoudboekje.json`) blijft in jullie gedeelde iCloud-map en wordt alleen op je eigen
apparaat geopend. De app mag geen verbinding naar buiten maken, dat staat in de app zelf vastgelegd.

> **Upload nooit `huishoudboekje.json` of een back-up naar GitHub.** Alles wat in deze
> opslagplaats staat, is openbaar.

## Wat er in deze map zit

| Bestand | Wat het is |
|---|---|
| `index.html` | de app zelf |
| `manifest.webmanifest` | naam en icoon voor op het beginscherm |
| `sw.js` | zorgt dat de app ook zonder internet opent (bewaart alleen de app, geen gegevens) |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | iconen |
| `LEESMIJ.md` | deze handleiding |

## Eenmalig: online zetten (± 15 minuten)

1. **GitHub-account**: maak een gratis account op github.com.
   Zet daarna **tweestapsverificatie** aan: je profielfoto → *Settings* → *Password and authentication* →
   *Enable two-factor authentication*. Dit is de belangrijkste beveiliging: wie in je account komt, kan de app aanpassen.
2. **Nieuwe opslagplaats**: klik rechtsboven op **+** → *New repository*.
   - *Repository name*: bijvoorbeeld `financien`
   - Kies **Public** (gratis GitHub Pages werkt alleen met openbaar; er staan geen gegevens in)
   - Klik *Create repository*.
3. **Bestanden uploaden**: klik op de link *uploading an existing file*.
   Pak eerst de zip uit en sleep de **zes bestanden** (niet de map, niet de zip) naar het venster.
   Klik onderaan op *Commit changes*.
4. **Pages aanzetten**: in de opslagplaats → *Settings* → *Pages* (in het menu links).
   Bij *Build and deployment* → *Source*: **Deploy from a branch**, *Branch*: **main** en **/ (root)** → *Save*.
5. Wacht 1 à 2 minuten en ververs de pagina. Bovenaan staat dan het adres, bijvoorbeeld
   `https://jouwgebruikersnaam.github.io/financien/`.

## Op iPhone en iPad

1. Open het adres in **Safari**.
2. Tik op het deelicoon (vierkantje met pijl; in nieuwere iOS-versies eerst op de knop met drie puntjes → *Deel*)
   → **Zet op beginscherm** → *Voeg toe*. Staat er een schakelaar *Open als webapp*, laat die aan.
3. Open de app voortaan via het icoon **Financiën**.
4. **Openen**: kies in iCloud Drive (de gedeelde map) het bestand met de **nieuwste datum en tijd**
   in de naam, bijv. `huishoudboekje_2026-12-01_1345.json`.
5. **Opslaan**: tik op *Opslaan* → *Verder* → **Bewaar in Bestanden** → gedeelde map → *Bewaar*.
   Elke keer opslaan maakt een nieuw bestand met datum en tijd; de vorige blijven staan als reservekopie.
   (Liever altijd dezelfde naam? Dat zet je om in *Algemeen → Bestand*; dan kies je bij opslaan **Vervang**.)

Je partner doet hetzelfde met hetzelfde adres.

### Eerst even testen

Maak voor de eerste keer een kopie van `huishoudboekje.json` (in de app Bestanden: lang drukken → *Dupliceer*).
Open daarna het origineel in de app, verander iets kleins, sla op en open het nieuwe bestand (met de
datum en tijd van nu in de naam). De melding "Geopend: versie …" moet het nieuwe versienummer tonen.

### Goed om te weten op iOS

- Safari kan de werkkopie in de browser wissen als je de app ongeveer een week niet gebruikt.
  Je bestand in iCloud blijft gewoon staan, maar **sla op iOS altijd op als je klaar bent**.
- Liefst niet tegelijk werken. Is het toch gebeurd, open dan het bestand van de ander: de app voegt de
  wijzigingen samen en laat je kiezen waar jullie allebei hetzelfde hebben veranderd. Sla daarna op.
- Afdrukken/PDF werkt ook: *Afdrukken / PDF* → deelmenu → *Bewaar in Bestanden* of *Druk af*.

## Op de Mac

Je kunt het lokale bestand blijven gebruiken (`Huishoudboekje.html`), of ook het webadres in Firefox
openen. Beide werken met hetzelfde `huishoudboekje.json`. Let op: elk adres heeft zijn eigen werkkopie in
de browser, dus begin altijd met **Openen**.

## Een nieuwe versie van de app plaatsen

In de opslagplaats: *Add file* → *Upload files* → sleep de nieuwe `index.html` erin → *Commit changes*.
De app werkt zich vanzelf bij zodra je hem opent met internet. Zie je op de iPhone nog de oude versie,
sluit de app dan helemaal (omhoog vegen in de appkiezer) en open hem opnieuw.
