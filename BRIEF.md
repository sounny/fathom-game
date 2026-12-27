# Build Brief - Fathom: The Rarest-Answer Dive

A self-contained, 100% offline rarest-answer trivia dive game built for **OpenArcade**, inspired by Krillion Unlimited.

## The Game

Clean flat rounded Canvas 2D ocean world in the OpenArcade style: sunlit sky, striped lighthouse, bobbing dive boat, hero mini-submersible (**Nautie**), layered ocean zones, depth-reactive headlight beam, ambient sea creatures, and bathymetric milestones, paired with crisp accessible HTML overlays, lazy on-demand indexing, and an embedded 989-prompt knowledge bank (252 standalone curated prompts + 737 compact semantic/spelling facets, 42,700+ unique canonical answers, and 9,100+ aliases).

### Core Loop

1. Pick **Classic** (7 prompts, ramping difficulty), **Today's Dive** (deterministic daily seed generated locally from the calendar date), or **Endless** (unlimited prompts with **3 O₂ tanks**).
2. Read the open category prompt. You have **25 seconds** to type one real answer that fits and press **Dive** (or Enter).
3. Unrecognized answers are refused with no turn or tank penalty - only clock time passes. Try again until accepted or the clock hits zero (any text still in the box auto-submits on timeout).
4. Your first accepted answer locks in and plunges Nautie deeper: **10 metres per point**:
   - **Surface** - 10 pts (+100 m)
   - **Shallow** - 15 pts (+150 m)
   - **Pelagic** - 30 pts (+300 m)
   - **Twilight** - 60 pts (+600 m)
   - **Deep Cut** - 85 pts (+850 m)
   - **Abyssal Gem** - 100 pts (+1,000 m, restores +1 O₂ tank in Endless)
5. Classic and Today's Dive top out at 700 pts (7,000 m). Endless continues indefinitely past the Challenger Deep (10,994 m) into Earth's crust and upper mantle.
6. End-of-dive results include total depth, ocean zone badge, estimated percentile distribution curve (for 7-prompt dives), clipboard emoji summary export, and expandable native `<details>` breakdowns showing sample answers across all 6 tiers.

## Oceanographic Depth Landmarks

- **40 m** - Recreational scuba limit
- **200 m** - Twilight Zone begins
- **332 m** - Deepest scuba dive ever
- **500 m** - Emperor penguin dive
- **1,000 m** - Midnight Zone (zero sunlight)
- **1,800 m** - Grand Canyon depth
- **2,700 m** - Giant squid territory
- **3,800 m** - Wreck of the Titanic
- **4,000 m** - Abyssal Plain (2 °C)
- **6,000 m** - Hadal Trench begins
- **7,000 m** - Classic Dive floor
- **8,849 m** - Mount Everest inverted
- **10,994 m** - Challenger Deep, Mariana Trench
- **15 km / 35 km / 100 km** - Oceanic crust, upper mantle, deep lithosphere

## OpenArcade Guidelines (Hard Rules)

- Zero tracking, zero analytics, zero ads.
- Zero external network calls at runtime (no CDNs, no web fonts, no remote images or scripts). System font stack only.
- Zero cookies, zero `localStorage` / `sessionStorage` / `indexedDB`, zero fingerprinting. Session bests live only in memory.
- Strict `Content-Security-Policy` in `index.html` (`default-src 'none'; connect-src 'none'`).
- Fully self-contained static files that run offline from `file://` or any static host / GitHub Pages.
- All art is drawn procedurally in Canvas 2D or original inline SVG; all sound effects are synthesized via WebAudio with a mute toggle.

## Craft Bar

- DPR-scaled `requestAnimationFrame` loop with clamped delta time (`<= 0.05s`).
- Respects `prefers-reduced-motion`, high-contrast `:focus-visible`, WCAG-compliant text/icon rarity cues, native `<dialog>` with light-dismiss fallback, centralized `aria-live="polite"` announcements, and keyboard-safe hotkeys (`P` / `M` never trigger while typing).
- Responsive across desktop (`1280×720`) and mobile (`390×844`) viewports.
