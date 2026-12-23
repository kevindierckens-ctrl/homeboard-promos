# homeboard-promos

Wekelijkse supermarktpromo's (Delhaize, Colruyt, Aldi, Albert Heijn) voor het Homeboard van De Dirie's.

Het board haalt `promos.json` hier automatisch op:
`https://raw.githubusercontent.com/kevindierckens-ctrl/homeboard-promos/main/promos.json`

Een geplande taak werkt het bestand elke week bij. Prijzen onder voorbehoud: kijk altijd in de folder of in de winkel.

## Formaat

```json
{
  "delhaize": {
    "shop": "Delhaize",
    "from": "2026-12-17",
    "until": "2026-12-25",
    "checked": "2026-12-21",
    "src": "promotiez.be",
    "offers": [
      { "n": "Kroketten", "p": "5,93", "o": "7,90", "a": "2de aan -50%", "k": ["kroketten"] }
    ]
  }
}
```

- `n` naam, `p` promoprijs, `o` gewone prijs, `a` actie, `k` zoekwoorden (waarop het board items van de boodschappenlijst koppelt)
- `from` / `until` mogen ook per promo, als die afwijken van de folder
- datums als `JJJJ-MM-DD`
