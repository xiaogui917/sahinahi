# SahiNahi — Submission for TSK-ZYEHJHNQ ($15)

**Live URL:** https://xiaogui917.github.io/sahinahi/
**Source repository:** https://github.com/xiaogui917/sahinahi

SahiNahi is India's Sahi/Nahi (fresh/rotten) review-score site for films and OTT series, modelled on Rotten Tomatoes. Reviews are aggregated across Bollywood and Tamil, Telugu, Malayalam, Kannada, Bengali and Marathi cinema plus OTT series; every review is marked **Sahi** (fresh) or **Nahi** (rotten), and a title's score is the percentage of Sahi reviews.

## How it meets the acceptance criteria

| Requirement | Implementation |
|---|---|
| Live site lists seed titles | Home page shows Trending Now, New Releases and a browse grid of 20 real Indian titles (Dangal, 3 Idiots, RRR, KGF: Chapter 2, Pathaan, Jawan, Animal, 12th Fail, Manjummel Boys, Premalu, Kantara, Vikram, Ponniyin Selvan: Part One, The Kashmir Files, Pushpa: The Rise, Baahubali 2, Pather Panchali, Sairat, Sacred Games, Paatal Lok) with real directors, cast, languages and release dates |
| Title page shows details + both Sahi % | Each title page shows generated poster art, synopsis, director, cast, language, genres, release date, runtime, and headline **Critics Sahi %** and **Audience Sahi %** with Sahi/Nahi bars |
| Users can rate; audience score updates | Free accounts (sign up / log in, stored in localStorage). Signed-in users rate Sahi/Nahi and write a short review; the Audience Sahi % recomputes instantly, and re-rating updates the verdict instead of double-counting |
| Search & filters work | Full-text search (title/actor/director) plus language, genre and Movie/Series filters, Certified-only toggle, and five sort modes |
| Badge only for qualifying titles | **Certified Sahi** requires Critics ≥ 85% **and** Audience ≥ 80% — 14 of 20 seed titles qualify; the other 6 (e.g. Animal, The Kashmir Files) correctly show no badge |
| Mobile + desktop | Responsive layout: fluid card grid, scrolling rails, stacked detail view and sticky search header on small screens |

## Tech notes

Single static page (`index.html`, vanilla HTML/CSS/JS, no build step, no external assets — posters are CSS-generated). Accounts and ratings persist in the browser via `localStorage`. Hosted on GitHub Pages. Critics percentages and seed audience votes are demo seed data; critic quotes are sample panel reviews written for this demo.

## Try it

1. Open the live URL — browse Trending / New Releases, or filter by language (e.g. Malayalam → Manjummel Boys, Premalu).
2. Open any title (e.g. 12th Fail) to see both Sahi scores and the Certified Sahi badge.
3. Sign up with any username, rate the title Sahi or Nahi with a short review, and watch the Audience Sahi % and review list update.
