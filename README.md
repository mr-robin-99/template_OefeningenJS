# Werkwijze: oefeningen JavaScript in deze repository

In deze repository komt **al het werk** dat je maakt voor de JavaScript-oefeningen.
Je werkt **gestructureerd per hoofdstuk** en **per oefening**, en je commit + push **zo vaak mogelijk nuttig** (minstens op het einde van elke oefening).

---

## 1) Mappenstructuur (verplicht)

### Per hoofdstuk een map

* Maak voor elk hoofdstuk een map aan, bijvoorbeeld:

  * `hoofdstuk-01`
  * `hoofdstuk-02`
  * `hoofdstuk-03`
* Gebruik een vaste en duidelijke naamgeving.

### Per oefening een map in het hoofdstuk

* In elk hoofdstuk maak je per oefening een aparte map aan, bijvoorbeeld:

  * `hoofdstuk-01/oefening-01`
  * `hoofdstuk-01/oefening-02`
  * `hoofdstuk-02/oefening-01`

**Voorbeeld**

```
repo/
  hoofdstuk-01/
    oefening-01/
    oefening-02/
  hoofdstuk-02/
    oefening-01/
```

---

## 2) Projectstructuur per oefening

Elke oefeningmap bevat dezelfde basisstructuur zodat je altijd meteen correct kan starten.

### Tip: werk met een template map

* Maak één keer een map `template/` met de juiste structuur.
* Bij een nieuwe oefening **kopieer** je die template naar de nieuwe oefeningmap.

### Aanbevolen template structuur

```
projectNaam/
│── index.html
│── assets/
│   ├── css/
│   │   └── style.css
│   ├── img/
│   └── js/
│       └── script.js
```

### Nieuwe oefening aanmaken met template

1. Maak de oefeningmap aan: `hoofdstuk-01/oefening-03/`
2. Kopieer de inhoud van `template/` naar die map.
3. Pas daarna pas de code aan voor die oefening.

Belangrijk:

* **Elke oefening staat volledig apart**.
* Geen “alles in één map”.
* Geen losse bestanden in de root van de repository.

---

## 3) Alles komt in de repository

* Alles wat je maakt voor oefeningen staat **in deze repo**.
* Geen oefeningen op je bureaublad of andere locaties laten staan.
* Als je klaar bent, moet je werk op GitHub staan via een push.

---

## 4) Comitten: zoveel mogelijk nuttige commitmessages

Je commit niet alleen op het einde. Je commit telkens wanneer je een **logische stap** hebt afgerond.

### Wanneer commit je?

Voorbeelden van nuttige momenten:

* Projectstructuur aangemaakt voor een oefening
* Basis HTML klaar
* Basis CSS klaar
* JavaScript logica stap 1 werkt
* Bug gefixt
* Extra uitbreiding toegevoegd
* Eindresultaat afgewerkt

### Regels voor commitmessages

Een goede commitmessage is:

* Kort maar duidelijk
* Beschrijft **wat** je gedaan hebt
* Bij voorkeur: werkwoord + inhoud

**Goede voorbeelden**

* `Init structuur voor oefening 03`
* `Voeg basis HTML layout toe`
* `Styling: navigatie en card layout`
* `JS: bereken totaalprijs op basis van input`
* `Fix: voorkom NaN bij lege invoer`
* `Refactor: functies opgesplitst voor leesbaarheid`
* `Oefening 03 afgewerkt`

**Slechte voorbeelden**

* `update`
* `aanpassing`
* `werkt`
* `oefening`
* `test`
* `fix`

---

## 5) Pushen: op het einde van elke oefening

* Je **pusht op het einde van elke oefening**.
* Meerdere commits tijdens de oefening zijn perfect.
* Op het einde moet alles zeker gepusht zijn naar GitHub.

---

## 6) Standaard workflow per oefening

1. Ga naar de juiste hoofdstukmap (maak die indien nodig).
2. Maak een nieuwe oefeningmap (`oefening-xx`).
3. Kopieer de `template/`-structuur naar de oefeningmap.
4. Open het project in je editor.
5. Werk aan de oefening.
6. Commit regelmatig met nuttige commitmessages.
7. Op het einde:

   * Controleer of alles werkt
   * Commit je laatste wijzigingen
   * Push naar GitHub

---

## 7) Checklist vóór je pusht

* [ ] Oefening staat in de juiste hoofdstukmap
* [ ] Oefening heeft de correcte projectstructuur
* [ ] Geen rommelbestanden in de repository
* [ ] Duidelijke commitmessages gebruikt
* [ ] Laatste wijzigingen gepusht
