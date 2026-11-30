# DESIGN.md — vov.cat «Un dia de Lao Liu» rebuild (branches: dia-rebuild, videos-separate)

Concept in one sentence: **老六的一天 · Un dia de Lao Liu** — the white kitten's
ordinary day, told as a warm cream-paper editorial: Japanese 見本 discipline
(specimen-first, nothing decorative without a job) on a Swiss 12-column grid.
A real browsable site — navbar, hero, day chapters, gallery, videos, diary,
contact, footer — not a single-screen novelty. The day itself (Matí → Migdia → Tarda →
Nit) is the site's only ornament and its organising idea.

Supersedes the SELENE (moon/space) design on this branch. The SELENE version is
preserved at git tag `selene-final`. No moon, no space, no orbit counters, no
parallax theatre.

## Colour tokens

| Token | Value | Role |
|---|---|---|
| `--paper` | `#FAF5EC` | Page ground — warm cream paper |
| `--paper-2` | `#F3EBDA` | Raised ground — chapter bands, cards, chip fills |
| `--ink` | `#201A15` | Primary text, display type |
| `--muted` | `#6E6257` | Secondary text, captions, metadata |
| `--accent` | `#2F5D3A` | THE accent — deep leaf green. Links, active nav state, filter-chip active fill, CTA fill, focus rings, status dot. Used nowhere else. |
| `--accent-deep` | `#274E31` | Accent pressed/hover state only |
| `--line` | `#E3D9C6` | Hairlines — 1px borders instead of shadows, everywhere |

Contrast (WCAG, computed programmatically at build time, all on `--paper`):
ink 15.85:1 · muted 5.45:1 · accent 7.04:1 · paper-on-accent 7.04:1.
Every text pairing ≥ 4.5:1. Hairlines are decorative and exempt.

### Deliberate exceptions (documented, not accidental)
1. **Music player** — a standing user order outranks this system: the floating
   player keeps its existing design verbatim (bottom-CENTRE dark pill, pulsing
   `#ceff1c` round play button, «播放音乐» hint chip, progress + volume). It is
   a preserved artefact, not part of the dia token system.
2. **Day-arc progress bar** — the slim 3px bar at the very top fills as you
   scroll, its gradient passing dawn → noon → dusk → night hues. Decoration
   only: it never carries text, state, or controls.
3. **Favicon** — the existing paw print in `#ceff1c` on black, kept as-is.

## Typography

- Display/headings: **Noto Serif SC** (Google Fonts), weights 600/900.
  Display weight never exceeds 900 for Chinese serif legibility; Latin
  display lines pair with the same face for a single voice.
- Body/UI: **Noto Sans SC**, weights 400/500/700. No 700+ weights in sans UI
  text except small bold labels; body is 400.
- Type scale (Minor Third 1.2 from 16px): 13 · 14 · 16 (body) · 19 · 23 ·
  28 · 34 · 41 · clamp display up to 76px for the hero masthead and the
  footer wordmark (viewport-scaled).
- Line height: body 1.75 (CJK editorial), headings 1.15. Letter spacing:
  headings −0.01em; small caps labels +0.14em.
- Bilingual rule: Catalan first, Chinese second, in the same line or the
  line below in `--muted`. Never Chinese-only UI, never Catalan-only UI.

## Spacing & shape

- Base unit 4px. Spacing steps: 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96.
- Max content width 1200px; Swiss 12-column grid, 24px gutters.
- Section gap 96px desktop / 64px mobile.
- Radius scale: 2 / 4 / 6 / 12 / 9999. Cards and images ≤ 12px. Chips and
  the player are pills (9999).
- Shadows: none for layout separation (hairlines do that job). Only the
  preserved music player and the lightbox carry their own shadows.

## Layout & components

- **Navbar**: slim, sticky, paper ground, hairline under. Wordmark left
  («vov.cat · 老六的家»), links right: Inici · El dia · Galeria · Vídeos ·
  Diari · Contacte. Active section in `--accent` (scrollspy). No hamburger —
  six short links fit 390px (the row scrolls horizontally if needed).
- **Hero**: masthead serif «La casa de Lao Liu» + «老六的家», hero portrait
  (tap = random real meow + paw stamp), one-line intro, two CTAs
  («Veure el dia» accent fill → #dia; «Escriu-nos» hairline outline → mailto).
  Status line (Ara mateix) and Mèu del dia quote as editorial marginalia.
- **El dia**: four chapters (01 Matí · 02 Migdia · 03 Tarda · 04 Nit), each
  with its harvested title/text and its photos woven into the grid.
- **Galeria**: all 22 photos, filter chips per day part (Tots / Matí /
  Migdia / Tarda / Nit), lightbox with bilingual caption + body, prev/next.
  Photos only — the two videos live in their own section (below).
- **Vídeos**: its own section between Galeria and Diari — the day's two
  videos (bottle, Matí; phone, Nit) as large cards with native controls and
  posters; both are portrait, so the media is height-constrained and centred
  on black.
- **Diari**: the three harvested diary entries as editorial quote cards.
- **Contacte**: full-width CTA band, giant mailto.
- **Footer** (footer.design pattern): link columns, a status line
  («Estat: dormint com un tronc» + accent dot), then a giant «vov.cat»
  wordmark across the bottom and the © line.

## Motion

- Scroll-driven only, reversible, nothing on timers. Reveal: opacity +
  8px translate, 0.5s, staggered per chapter. No pointer parallax.
- Day-arc bar width tracks scroll progress (rAF-throttled).
- Paw-print stamp on hero portrait tap: ≤1s, non-blocking.
- `prefers-reduced-motion`: all reveals and the stamp disabled.

## Do / Don't

DO: Catalan first everywhere · one accent only · hairlines instead of
shadows · serif display + sans body · lazy-load every image below the fold ·
keep the player's design byte-faithful.
DON'T: no moon/space imagery or copy · no decorative gradients (the day-arc
bar is the single documented exception) · no neon · no X/GitHub/social links
(the only external link is `mailto:rbiovv@gmail.com`) · no invented facts
about Lao Liu (sex/age stay «待主人补充») · no long intro — the page opens
directly on the hero · no card radius above 12px.

## Assets

Photos are real files in `img/` (WebP ≤1600px + JPEG fallback), videos at
repo root (`gallery-bottle.mp4`, `gallery-phone.mp4`), audio at repo root
(`bgm.mp3`, `meow-0..4.mp3`). Nothing is inlined as data URIs any more.
Moon assets (`moon-hero.jpg`, `zero-gravity.jpg`, `moon-ambient.mp4`,
`bg.mp4`) stay in the repo for history but are referenced nowhere.
