# Handoff: Sabrina & Luca — Save the Date

An animated, single-page wedding "Save the Date." A sealed envelope sits centered on
the page; on click the top flap opens, the invitation card slides fully up and out, the
envelope keeps sliding down off the screen and fades away, and the card eases up to
center while a celebratory confetti burst rains down. Once settled, a message and an
RSVP link to the couple's Zola wedding site appear below the card.

---

## What's in this bundle

```
design_handoff_save_the_date/
├── README.md                 ← this file
├── index.html                ← DEPLOYABLE. Single self-contained file. This is the site.
└── source/                   ← reference originals (not needed to deploy)
    ├── Save the Date.dc.html ← authoring source of the design
    ├── support.js            ← runtime the source depends on
    └── assets/
        └── save-the-date.jpeg← the invitation card art
```

**`index.html` is the whole website.** Everything — runtime, the card image (inlined as
a data URI), and all markup — is baked into that one file. No build step, no server-side
code, no environment variables. The only external request it makes is to Google Fonts
(Cormorant Garamond) over a CDN. It works offline-ish; the font is the lone network
dependency and degrades gracefully to Georgia if unavailable.

> Unlike a typical design handoff, this is a finished, self-contained artifact and the
> intent is to **deploy `index.html` directly**, not to re-implement it in a framework.
> The `source/` folder is included only for reference if you ever want to edit the design.

---

## Fidelity

**High-fidelity.** Final colors, type, spacing, timing, and interactions. Ship as-is.

---

## TASK: put it online (GitHub repo → Cloudflare Pages)

The goal: create a GitHub repository, push this folder's `index.html` to it, and connect
it to Cloudflare Pages so it is served at a public URL.

### 1. Make the repo and push

From inside `design_handoff_save_the_date/`:

```bash
git init
git add index.html README.md
git commit -m "Save the Date — Sabrina & Luca"
gh repo create sabrina-luca-save-the-date --public --source=. --remote=origin --push
```

(If `gh` isn't authed, run `gh auth login` first. Without the GitHub CLI, create the repo
in the web UI and `git remote add origin … && git push -u origin main`.)

`index.html` must be at the **repository root** (or set the Cloudflare build output dir to
the subfolder that contains it).

### 2. Deploy to Cloudflare Pages

**Option A — Git-connected (recommended; auto-deploys on every push):**
1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Pick the `sabrina-luca-save-the-date` repo.
3. Build settings: **Framework preset: None**, **Build command: (leave empty)**,
   **Build output directory: `/`** (the repo root, since `index.html` is there).
4. **Save and Deploy.** Cloudflare serves `index.html` at `https://<project>.pages.dev`.

**Option B — Direct upload via Wrangler (no Git connection):**
```bash
npm i -g wrangler
wrangler login
wrangler pages deploy . --project-name=sabrina-luca-save-the-date
```

### 3. (Optional) Custom domain
In the Pages project → **Custom domains** → add e.g. `savethedate.example.com`. If the
domain's DNS is already on Cloudflare, it's a one-click CNAME; otherwise point a CNAME at
the `*.pages.dev` target.

### Notes for deployment
- No environment variables, secrets, server runtime, or functions are required — it is a
  pure static asset.
- A `_headers` file is optional. If you want long-lived caching, you can add:
  `/index.html` → `Cache-Control: public, max-age=300` (short, since it's the only file).
- Confirm the Zola link works after deploy: it should open
  `https://www.zola.com/wedding/sabrinaandluca2027` in a new tab.

---

## The single screen

**Save the Date (one page, mobile-first, fills the viewport).**

Page background: radial gradient `radial-gradient(120% 90% at 50% 12%, #faf8f3, #efece4 68%, #e8e4da)`.
Content is centered with flexbox. Font family throughout:
`'Cormorant Garamond', Georgia, serif`.

### Sizing model
All geometry is derived from one base width, `--cw` = `min(78vw, 296px)` (the card width):
- Card: `--cw` wide × `--ch` tall, where `--ch = --cw * 1.2778` (portrait card aspect).
- Envelope footprint: `--ew = --cw * 1.16` wide × `--eh = --ch` tall.
- Card lift distance out of the envelope: `--rise = --ch * 0.58`.

### Layered elements (z-order, bottom → top)
1. **Envelope back wall** (z1) — `linear-gradient(160deg, #ece0cc, #e0d2b9)`, radius 9px,
   inset highlight/shadow. Drops and fades with the envelope.
2. **Invitation card** (z2) — `assets/save-the-date.jpeg`, `object-fit: cover`, radius 4px,
   shadow `0 22px 50px -20px rgba(86,70,46,.5), 0 2px 8px rgba(86,70,46,.16)`. Clickable.
3. **Lower pocket flaps** (z3) — three CSS `clip-path` triangles (left/right/bottom) that
   form the envelope's front pocket. Tones `#e7dac4`→`#ddcfb4` (sides), `#f2e8d6`→`#e9dcc4`
   (bottom). Drop and fade with the envelope.
4. **Top flap** (z4) — `clip-path: polygon(0 0,100% 0,50% 48%)`, gradient `#f6eedc`→`#ebdfc8`,
   `transform-origin: 50% 0%`. Rotates open and fades on click. Clickable.
5. **"click to open" hint** (z5) — italic, `letter-spacing:.14em`, color `#7c715e`,
   gentle opacity pulse (`stdHintPulse`, 2.4s). Hidden once opened.
6. **Confetti** (z40) — 52 small rects, fixed-position rain across the viewport, palette
   below; only present while playing.
7. **Message block** (z6) — appears below the card after settle. Copy is exact:
   - Line 1 (heading): **"Sabrina & Luca are getting married!"** — `clamp(23px,6.2vw,31px)`,
     weight 500, color `#5b4f3c`.
   - Line 2: **"We can't wait to celebrate with you."** / **"May 18, 2027 | Rome, Italy"**
     (line break between) — `clamp(16px,4.4vw,19px)`, color `#7c715e`.
   - Line 3: **"View our wedding website and RSVP _here_."** where **here** links to
     `https://www.zola.com/wedding/sabrinaandluca2027` (`target="_blank" rel="noopener"`),
     color `#bd6b3c`, italic, underlined, `text-underline-offset: 3px`.

---

## Interactions & behavior (the animation, in phases)

State is a single `phase` integer (0→3). Click anywhere on the card or flap to start;
it only fires from phase 0 (not re-playable — by design, the Replay control was removed).

| Phase | Trigger | What happens |
|------|---------|--------------|
| 0 | initial | Sealed envelope, "click to open" pulsing. |
| 1 | on click | Top flap rotates open (`rotateX(-158deg)`, .75s) & fades; card slides up out of the envelope `translateY(-var(--rise))` over 1s `cubic-bezier(.22,1,.36,1)`; confetti rains; hint fades out. |
| 2 | +1500ms | Envelope (back wall + lower flaps) slides down `translateY(122vh)` and fades to 0 over .8s/.7s, then is removed from layout. |
| 3 | +2300ms | Whole stage eases up `translateY(-clamp(64px,12vh,112px))` (.85s) to optically center the lone card; message block fades in (.85s); page `overflow` switches to `hidden auto` so the message is always reachable by scroll on short screens. |

Timing easings:
- Card rise: `cubic-bezier(.22,1,.36,1)`, 1s.
- Top flap: `cubic-bezier(.4,.1,.2,1)`, .75s (transform), .55s (opacity).
- Envelope drop: `cubic-bezier(.5,.05,.25,1)`, .8s transform / .7s opacity.
- Stage recenter: `cubic-bezier(.22,1,.36,1)`, .85s.

Confetti: 52 pieces, sizes 5–17px, palette
`['#e89a4c','#4a86d8','#3f51b5','#2bb1c4','#6b4f3a','#e26d8a','#8ab66f','#e0c14e']`,
each falls from `-12vh` to `112vh` with a random horizontal drift (`--dx`, ±110px) and
rotation (`--spin`), durations ~2.6–4.3s, staggered delays starting ~1.7s.

---

## Design tokens

**Colors**
| Role | Hex |
|------|-----|
| Page gradient | `#faf8f3` → `#efece4` → `#e8e4da` |
| Body fallback bg | `#f1efe9` |
| Envelope back wall | `#ece0cc` → `#e0d2b9` |
| Envelope side flaps | `#e7dac4` → `#ddcfb4` |
| Envelope bottom flap | `#f2e8d6` → `#e9dcc4` |
| Top flap | `#f6eedc` → `#ebdfc8` |
| Heading text | `#5b4f3c` |
| Body text / hint | `#7c715e` |
| Link / accent (terracotta) | `#bd6b3c` |
| Confetti palette | see list above |

**Type** — Cormorant Garamond (Google Fonts; ital,wght 400/500/600 + italic 400/500),
fallback Georgia, serif.

**Radii** — card 4px, envelope back wall 9px, confetti 2px.

**Card shadow** — `0 22px 50px -20px rgba(86,70,46,.5), 0 2px 8px rgba(86,70,46,.16)`.

---

## Assets
- `source/assets/save-the-date.jpeg` — the invitation card artwork (floral wreath with the
  couple's names, date, and venue). Already inlined as a data URI inside `index.html`.
- Cormorant Garamond — loaded from Google Fonts CDN at runtime.

## If you want to edit the design later
Edit `source/Save the Date.dc.html` in the original design tool (it depends on
`source/support.js`), then re-export a standalone `index.html`. Don't hand-edit the
compiled `index.html` — the image is base64 and the runtime is minified.
