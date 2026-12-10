# Marinović Bravarija – web stranica

Statična web stranica bravarskog obrta Marinović Bravarija iz Požege.

Cijela stranica je u jednoj datoteci, `index.html` (HTML, CSS i JavaScript), uz slike u istoj mapi. Nema build koraka ni ovisnosti.

## Lokalno pokretanje

```
python -m http.server 8000
```

Zatim otvori http://localhost:8000.

## Objava

Na hosting (npr. Cloudflare Pages) se kopiraju sve datoteke iz mape, bez build naredbe.

## Slike

- `*-mala.jpg` – umanjene slike za galeriju; puna veličina (`*.jpg`) otvara se u povećanom prikazu
- `favicon-32.png`, `apple-touch-icon.png` – ikonice izrezane iz `logo.jpg`
