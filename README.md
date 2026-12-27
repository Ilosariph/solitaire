# Klondike solitaire, ad-free.

Static site (HTML/CSS/vanilla JS, no build step); dealing and all rules run client-side.

An animated how-to-play guide (the `?` button or `?` key) walks through the rules on little animated boards.

English and German (Swiss spelling): follows the browser language, with an EN/DE toggle in the top bar.

## Run

```sh
docker compose up -d           # nginx on port 5000 (expects the external `proxy` network)
npm start                      # → http://localhost:8000 (python3 static server)
```

## Test

```sh
npm test                       # rules tests (node --test, no deps)
```

## Layout

| Path | Purpose |
| --- | --- |
| `public/js/solitaire.js` | Seeded PRNG, deal, move rules, hints, auto-finish |
| `public/js/main.js` | Rendering, drag & drop / tap input, undo, timer, save/restore |
| `public/js/tutorial.js`, `public/js/howto.js` | Animated how-to-play guide (shared modal + this game's scripted pages) |
| `public/js/i18n.js`, `public/js/de.js` | English/German UI: shared translation helper + this game's German strings |
| `public/styles.css` | All styles |
| `Dockerfile`, `nginx.conf`, `docker-compose.yml` | Container serving the static site via nginx |
