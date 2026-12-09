# SahiNahi — India's Sahi/Nahi Review Scores

**Live site:** https://xiaogui917.github.io/sahinahi/

SahiNahi is a Rotten-Tomatoes-style web app for Indian cinema and OTT. It aggregates reviews of Bollywood films and Tamil, Telugu, Malayalam, Kannada, Bengali and Marathi titles, plus OTT series. Every review is marked **Sahi** (fresh / positive) or **Nahi** (rotten / negative), and each title's score is the percentage of Sahi reviews.

## Features

- **Home page** — Trending Now and New Releases rails, plus a full browse grid of all 20 seed titles.
- **Title pages** — generated poster art, synopsis, director, cast, language, genres, release date, runtime, and two headline scores: **Critics Sahi %** and **Audience Sahi %**, each with a Sahi/Nahi bar.
- **Search & filters** — full-text search (title, actor, director) plus filters by language, genre and type (Movie/Series), Certified-only toggle, and sorting (trending, newest, critics, audience, A–Z).
- **User accounts** — sign up / log in (stored in `localStorage`), rate any title Sahi or Nahi and write a short review. The Audience Sahi % updates immediately; rating again updates your verdict instead of double-counting.
- **Certified Sahi badge** — awarded only when Critics ≥ 85% **and** Audience ≥ 80%. 14 of the 20 seed titles currently qualify.
- **Responsive** — mobile and desktop layouts (fluid grid, horizontally scrolling rails, stacked detail view on small screens).

## Seed catalog (20 real titles)

Dangal, 3 Idiots, RRR, KGF: Chapter 2, Pathaan, Jawan, Animal, 12th Fail, Manjummel Boys, Premalu, Kantara, Vikram, Ponniyin Selvan: Part One, The Kashmir Files, Pushpa: The Rise, Baahubali 2: The Conclusion, Pather Panchali, Sairat, Sacred Games (series), Paatal Lok (series) — with real directors, principal cast, languages and release dates. Critics percentages and seed audience votes are demo seed data; critic quotes are sample panel reviews written for this demo.

## Tech

Single static page (`index.html`, vanilla HTML/CSS/JS, no build step, no external assets — posters are CSS gradients). Accounts and ratings persist in the browser via `localStorage`. Hosted on GitHub Pages.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Acceptance checklist

- [x] Live site lists the 20 seed titles
- [x] Title pages show details plus both Critics and Audience Sahi %
- [x] Signed-in users can rate Sahi/Nahi + short review; Audience % updates
- [x] Search and language/genre/type filters work
- [x] Certified Sahi badge only on titles meeting Critics ≥ 85% & Audience ≥ 80%
- [x] Responsive on mobile and desktop
