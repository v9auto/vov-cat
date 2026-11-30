# DESIGN.md — vov.cat «Aurora» cinematic system (branch: aurora-hero)

Concept in one sentence: **老六的一天 · Un dia de Lao Liu**, told as a film —
one continuous deep-green-black world from the first frame to the footer,
where light (never paint) carries the colour: an aurora that sweeps once,
settles, and breathes; luminous serif headlines that descend into place;
every section below the hero is the same room at a later hour, not a new site.

Built on `videos-separate` (photos-only gallery of 22, Vídeos as its own
section — now five films). Content, copy and interactions are unchanged from
the dia build; the design language is replaced wholesale. Supersedes the
cream-paper system (retired palette: paper #FAF5EC / ink #201A15 / hairline
#E3D9C6 / leaf accent #2F5D3A — kept here as history only, used nowhere).

## Colour tokens

| Token | Value | Role |
|---|---|---|
| `--bg` | `#070B09` | The ground — deep green-black, every section |
| `--bg-2` | `#0A0F0C` | Alternate ground — gallery wall, contact band |
| `--panel` | `#0C120E` | Raised surface — video cards, diary gradient top |
| `--ink` | `#F2EFE6` | Luminous warm white — headlines, primary text |
| `--ink-2` | `#C6CDBD` | Secondary text, nav links, captions |
| `--muted` | `#A3AF9B` | Tertiary text, Chinese companion lines, metadata |
| `--gold` | `#E4B954` | THE accent as light — primary CTA fill, active states, focus rings, footer wordmark gradient |
| `--gold-deep` | `#C99B3F` | Gold pressed/secondary |
| `--gold-ink` | `#171106` | Text on gold fills |
| `--aurora` | `#7EF0C0` | Live light only — status dot, kicker highlights, day tags, hero sweep |
| `--line` | `rgba(242,239,230,.13)` | Hairlines — light at low alpha instead of shadows |

Contrast (WCAG, computed programmatically at build time, on `--bg` unless
noted): ink 17.2:1 · ink-2 12.1:1 · muted 8.6:1 · gold 10.7:1 · aurora 14.3:1 ·
gold-ink on gold 10.2:1. Every text pairing ≥ 4.5:1. Hero copy sits on a
title-card scrim (left + bottom gradients, combined alpha ≥ .87 across the
whole content box, over the portrait graded to brightness .78) — measured
≥ 4.5:1 for every hero text colour at the brightest sampled point of the
photo and the weakest scrim point of the box. Hairlines and glows are
decorative, exempt.

### The aurora trio — light, never paint
Teal-green `#7EF0C0`, leaf light, warm gold `#E4B954` exist ONLY as light:
sweeps, glows, gradients in motion, the status dot's halo, the wordmark's
luminous gradient. Never as flat UI fills — the single exception is the gold
CTA fill, which is a light-source object (it glows on hover), not a surface.

### Deliberate exceptions (documented, not accidental)
1. **Music player** — a standing user order outranks this system: the floating
   player keeps its existing design and code verbatim (bottom-CENTRE dark
   pill, pulsing `#ceff1c` round play button, «播放音乐» hint chip, progress +
   volume). On the dark ground it harmonises natively; not one byte changed.
2. **Day-arc progress bar** — the slim 3px bar at the very top fills as you
   scroll, its gradient passing dawn → noon → dusk → night hues. Decoration
   only: it never carries text, state, or controls.
3. **Favicon** — the existing paw print in `#ceff1c` on black, kept as-is.
4. **Film grain** — an SVG-noise overlay at 5% opacity (mix-blend overlay)
   above page content but below the player and lightbox, which stay pristine.

## Typography

- Display/headings: **Noto Serif SC** (Google Fonts), weights 600/900 —
  the site's identity, now at cinematic scale (hero clamp to 106px).
- Body/UI: **Noto Sans SC**, weights 400/500/700.
- Type scale (Minor Third 1.2 from 16px): 13 · 14 · 16 (body) · 19 · 23 ·
  28 · 34 · 41 · display clamps for hero and the footer wordmark.
- Line height: body 1.75 (CJK editorial), headings 1.15. Letter spacing:
  headings −0.01em; small bilingual labels +0.14–0.16em, used sparingly.
- Bilingual rule: Catalan first, Chinese second, in the same line or the
  line below in `--muted`. Never Chinese-only UI, never Catalan-only UI.

## Spacing & shape

- Base unit 4px. Spacing steps: 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96.
- Max content width 1200px; Swiss 12-column grid, 24px gutters.
- Section gap 110px desktop / 72px mobile.
- Radius scale: 2 / 4 / 6 / 12 / 16 (glass status bar) / 28 (hero frame) /
  9999 (chips, player). The hero frame is the one large-radius object.
- Shadows: none for layout separation (hairlines do that job). Depth comes
  from light: glows, scrims, the hero frame's drop shadow.

## Layout & components

- **Navbar**: slim, sticky, dark glass (blur 16px, ground at 72% alpha,
  hairline under) — the same register from top to bottom of the page.
  Wordmark left («vov.cat · 老六的家»), links right: Inici · El dia ·
  Galeria · Vídeos · Diari · Contacte. Active section in `--gold`
  (scrollspy). No hamburger — six short links fit 390px.
- **Hero — the title sequence**: a full-viewport cinematic frame (inset
  clamp(12px,2.2vw,28px), radius 28px; full-bleed on mobile) holding Lao
  Liu's portrait (img/hero.webp) under a teal-green cinematic grade and a
  left scrim. One aurora pass sweeps the frame on load and settles; a faint
  breathing glow remains. «La casa de Lao Liu» + «老六的家» descend into
  place line by line. CTAs: gold «Veure el dia» → #dia, round glass play
  button → #videos. Tap the cat anywhere on the frame = random real meow +
  gold paw stamp. Below the frame, a glass status bar carries Ara mateix
  （实时状态）, Mèu del dia （今日喵语） and the «Fes mèu» greeting.
- **Presentació + perfil**: the profile as a dark spec ledger — hairline
  rows, quiet labels, luminous values. Eight rows; sex/age stay
  «待主人补充» — never invented.
- **El dia**: four cinematic acts (01 Matí · 02 Migdia · 03 Tarda · 04 Nit),
  ghost-gold act numbers, photos woven in, one light-through pass as each
  photo enters.
- **Galeria**: a dark gallery wall — all 22 photos (Matí 5 · Migdia 4 ·
  Tarda 11 · Nit 2), filter chips, luminous on the dark ground; lightbox
  dark to match, bilingual caption + body, prev/next, indices exact.
- **Vídeos**: a cinema room — five films in day-arc order (biberó · Matí,
  pastanaga · Migdia, llitet · Tarda, ploma · Tarda, mòbil · Nit) on one
  fixed stage height, video contained on black; the Nit finale spans the
  full row. Native controls, poster first.
- **Diari**: the three entries as quiet dark editorial cards, gold quote
  mark, light-through on entry.
- **Contacte**: full-width band with a faint aurora glow, giant gold mailto.
- **Footer** (footer.design pattern): link columns, a status line
  («Estat: dormint com un tronc» + aurora status dot), then a giant
  luminous «vov.cat» wordmark (light-gradient serif) and the © line.

## Motion — the template's grammar, everywhere

- Nothing flashes, nothing bounces, nothing loops loudly. Motion is light
  moving once, then getting out of the way.
- Hero: Ken Burns drift 26s (scale 1.12 → 1.02); aurora pass 3.6s
  cubic-bezier(.6,.05,.2,1) starting at .5s, one pass; breathing glow 9s
  alternate at ≤7% alpha after 4.2s; headline settle 1.5s
  cubic-bezier(.19,.7,.22,1), lines staggered .38s / .60s, intro .95s,
  CTAs 1.2s, status bar 1.45s, caption 1.7s.
- Sections: reveals are opacity + ≤16px settle, .9–1.1s; photos and cards
  get exactly one light-through sweep (1.5s, same easing family) when they
  enter. Section heads settle slower (1.1s) than body copy.
- Micro-interactions (Felix numbers): press = scale .96 at 150ms
  cubic-bezier(.2,.8,.2,1); hover effects only inside `@media (hover:hover)`.
- Day-arc bar width tracks scroll progress (rAF-throttled).
- Paw-print stamp on hero tap: ≤1s, non-blocking.
- `prefers-reduced-motion`: every animation above is disabled and all
  content rests visible — aurora, Ken Burns, sweeps, settles, pulses.

## Do / Don't

DO: one ground everywhere · Catalan first · light instead of paint ·
hairlines instead of shadows · serif display + sans body · lazy-load every
image below the fold · keep the player's design byte-faithful.
DON'T: no light/paper register anywhere below (or above) the hero · no
style cliff between sections · no decorative gradients except as light
(aurora sweep, contact glow, wordmark) · no neon fills · no X/GitHub/social
links (the only external link is `mailto:rbiovv@gmail.com`) · no invented
facts about Lao Liu · no long intro — the page opens on the title sequence.

## Assets

Photos are real files in `img/` (WebP ≤1600px + JPEG fallback), five videos
at repo root (`gallery-bottle.mp4`, `gallery-carrot.mp4`, `gallery-bed.mp4`,
`gallery-wand.mp4`, `gallery-phone.mp4` — 720-wide H.264, faststart, each
with a poster in `img/`), audio at repo root (`bgm.mp3`, `meow-0..4.mp3`).
Original camera files for the three newest videos are staged in
`incoming/` (git-ignored, never committed). Moon assets (`moon-hero.jpg`,
`zero-gravity.jpg`, `moon-ambient.mp4`, `bg.mp4`) stay in the repo for
history but are referenced nowhere.
