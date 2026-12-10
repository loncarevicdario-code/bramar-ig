# Marinović Bravarija – web stranica

Statična web stranica bravarskog obrta Marinović Bravarija iz Požege.

Cijela stranica je u mapi `public/`: jedna datoteka `index.html` (HTML, CSS i JavaScript) i slike. Nema build koraka ni ovisnosti.

## Lokalno pokretanje

```
python -m http.server 8000 -d public
```

Zatim otvori http://localhost:8000.

## Objava

Stranica se objavljuje kao Cloudflare Worker sa statičnim datotekama (`wrangler.jsonc`). Cloudflare je spojen na ovaj repozitorij i nakon svakog pusha na `main` sam pokreće `npx wrangler deploy`, koji objavi sadržaj mape `public/`.

## Slike

- `*-mala.jpg` – umanjene slike za galeriju; puna veličina (`*.jpg`) otvara se u povećanom prikazu
- `favicon-32.png`, `apple-touch-icon.png` – ikonice izrezane iz `logo.jpg`
