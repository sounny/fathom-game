# Fathom: The Rarest-Answer Dive

A rarest-answer trivia dive game built for **OpenArcade**. Every prompt accepts dozens to hundreds of real answers: skip the obvious first guess and plunge your mini-submersible (**Nautie**) into deeper ocean zones. Every point sinks you **10 metres**, up to **7,000 m** in a 7-prompt Classic dive (or deeper still in Endless).

## Play it

- **Standalone (GitHub Pages):** https://sounny.github.io/fathom-game/
- **OpenArcade:** https://openarcade.sounny.com/
- **Offline:** open `index.html` directly in any modern browser.

## Modes

- **Classic** - 7 non-repeating prompts with a gentle ramp from broad Surface categories to deeper Trench prompts. 25 seconds per prompt.
- **Today's Dive** - Deterministic 7-prompt daily challenge seeded locally from today's date (`YYYY-MM-DD`). Zero server, zero sync, same 7 prompts offline.
- **Endless** - Unlimited prompts with **3 O₂ Air Tanks**. Passing or timing out drains 1 tank; landing an **Abyssal Gem (100 pts)** restores +1 tank (up to 3). Dive past Challenger Deep (10,994 m) into Earth's crust and upper mantle.

## Scoring Tiers

| Tier | Points | Depth |
| --- | ---: | ---: |
| Surface | 10 | +100 m |
| Shallow | 15 | +150 m |
| Pelagic | 30 | +300 m |
| Twilight | 60 | +600 m |
| Deep Cut | 85 | +850 m |
| Abyssal Gem | 100 | +1,000 m |

Typo-tolerant fuzzy matching (Damerau-Levenshtein), diacritic stripping, alias expansion, plural/singular normalization, and wordplay prefix/suffix stripping all run 100% locally with **lazy on-demand indexing** across **989 prompts** (252 standalone curated prompts + 737 compact semantic/spelling facets), **42,700+ canonical answers**, and **9,100+ aliases**.

## Controls

- **Type + Enter** (or **Dive** button) - submit an answer
- **Pass** - skip the prompt (`No Catch`, loses 1 O₂ tank in Endless)
- **Esc** - close open dialogs, close the OpenArcade cabinet when embedded, or pause/resume standalone
- **P** - pause/resume when not typing in the answer box
- **M** - mute/unmute synthesized WebAudio SFX when not typing
- **Enter / Space** on the reveal card - advance to the next prompt

## The OpenArcade Rules (Non-Negotiable)

- **Zero tracking, zero analytics, zero ads.**
- **Zero external network calls.** Strict `Content-Security-Policy` with `default-src 'none'; connect-src 'none'`.
- **Zero cookies, zero localStorage/sessionStorage.** Session high scores reset on refresh.
- **Fully self-contained static HTML/CSS/JS** - open `index.html` directly offline in any browser or deploy to GitHub Pages.

## Play Offline / Deploy

- **Offline:** open `index.html` in any modern browser.
- **GitHub Pages:** push to `main` and the included `.github/workflows/pages.yml` deploys the repository root automatically.

## Repository Layout

- `index.html` - the entire game (HTML, CSS, Canvas 2D ocean engine, WebAudio SFX, lazy indexer, fuzzy matcher, and embedded 989-prompt bank)
- `BRIEF.md` - build brief, depth milestones, and OpenArcade rules
- `icon.svg`, `banner.svg` - OpenArcade flat vector artwork
- `.github/workflows/pages.yml` - GitHub Pages static deployment workflow
