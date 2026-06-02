# Hire an Expert — Handoff

Static HTML landing + onboarding flow for a deck-redesign service. Deployed to GitHub Pages.

## Live URLs

- **Landing (v5, current):** https://manivasakan-arch.github.io/Hire-an-Expert/v4/hire-an-expert-v5.html
- **Timeline options preview:** https://manivasakan-arch.github.io/Hire-an-Expert/v4/timeline-options.html
- **Landing (v3, legacy):** https://manivasakan-arch.github.io/Hire-an-Expert/v3/hire-an-expert-v3.html
- **Onboarding modal:** https://manivasakan-arch.github.io/Hire-an-Expert/onboarding/onboarding.html

## Repo

- **GitHub:** https://github.com/manivasakan-arch/Hire-an-Expert
- **Branches:**
  - `main` — source attachments + working files
  - `gh-pages` — published static site (built from `.context/attachments/`)

## Source layout

```
.context/attachments/
├── v3/                       legacy landing + shared image assets (illus-*, cta-bg-*, t-*, deck-*)
├── v4/
│   ├── hire-an-expert-v4.html
│   ├── hire-an-expert-v5.html   ← CURRENT landing page
│   └── timeline-options.html
└── onboarding/
    ├── onboarding.html          ← upload, pay, brand & style, confirmation modal
    ├── logo.png, gdpr.png, soc2.png
    └── team-1..5.jpg            designer avatars
```

`v5.html` sets `<base href="/v3/">` so it resolves shared assets (illustrations, footer bg, avatars, deck thumbs) from `v3/`. The deploy script rewrites the base to `../v3/` so it works under the GitHub Pages project subpath.

## Local dev

From the repo root:

```bash
python3 -m http.server 8745 -d .context/attachments
```

Then open:
- http://127.0.0.1:8745/v4/hire-an-expert-v5.html
- http://127.0.0.1:8745/onboarding/onboarding.html

Use `python3`, not `python`.

## Deploy to GitHub Pages

Atomic deploy script (used after any edit under `.context/attachments/`):

```bash
REPO="/Users/manivasakanjay/conductor/workspaces/Hire an Expert/calgary"
ATT="$REPO/.context/attachments"
GHP="/tmp/he-ghpages"

cd "$REPO"
git fetch origin gh-pages --quiet
git worktree remove --force "$GHP" 2>/dev/null || true
rm -rf "$GHP"
git worktree add --force "$GHP" gh-pages --quiet

cd "$GHP"
git reset --hard origin/gh-pages --quiet
rsync -a --delete "$ATT/v3/"        ./v3/
rsync -a --delete "$ATT/v4/"        ./v4/
rsync -a --delete "$ATT/onboarding/" ./onboarding/

# Rewrite absolute /v3/ base and /onboarding/ paths for the project subpath
/usr/bin/sed -i '' -E \
  's#href="/v3/"#href="../v3/"#g; s#/onboarding/onboarding\.html#../onboarding/onboarding.html#g' \
  v4/*.html

touch .nojekyll
git add -A
git commit -q -m "Deploy: <short message>" || echo "(no changes)"
git push origin gh-pages --quiet
```

## Tech notes

- Pure static HTML + CSS + vanilla JS. No build step, no framework.
- Phosphor icons via CDN. Inter + Hedvig Letters Serif via Google Fonts.
- Onboarding opens inside an iframe overlay (`.ob-overlay`) on the landing page. The iframe URL receives query params: `slides`, `slideLbl`, `speed` (standard/expedited/sprint), `hours` (72/24), `total`, plus `embed=1` and a cache-bust timestamp.
- `.context/` is not deployed; only `v3/`, `v4/`, `onboarding/` are.

## Pricing engine (v5.html + onboarding.html)

Tier-flat lookup, identical in both files:

| Slide tier  | Standard (72h) | Overnight (24h) |
|-------------|----------------|-----------------|
| 1–20        | $799           | $1,199          |
| 21–40       | $1,199         | $1,799          |
| 41–60       | $1,599         | $2,399          |
| Strategy Sprint (5d) | $10,000 flat | — |

```js
function tierIndex(slides) {
  if (slides <= 20) return 0;
  if (slides <= 40) return 1;
  return 2;
}
function standardPrice(slides)  { return [799, 1199, 1599][tierIndex(slides)]; }
function expeditedPrice(slides) { return [1199, 1799, 2399][tierIndex(slides)]; }
```

Strategy Sprint is a fixed `payFixed(10000)` button — not driven by the slide selector.

## Onboarding flow

Steps (4-dot stepper):

1. **Upload** — drag/drop deck file (.pptx/.pdf/.key/.zip) or paste a shareable link. Opens as a centered modal on the landing page.
2. **Payment** — Stripe-style standalone screen. After confirm, jumps to step 3 with a success banner.
3. **Brand & Style** — website URL (auto-fills brand via microlink.io) + style direction chips + optional "Additional information" textarea.
4. **Done** — confirmation with project summary + designer avatars.

Back button is hidden globally (single forward flow).

### Overage handling

If the uploaded deck exceeds the paid slide cap, the user picks between two buttons (not radios):
- **Summarize to N slides** — Included (no extra charge)
- **Keep all N slides** — adds `+$X` to the live total, updates the checkout amount immediately

## Asset swap guide

To replace a card illustration, testimonial avatar, designer avatar, or footer bg:

1. Drop the new file into `.context/attachments/v3/` (landing assets) or `.context/attachments/onboarding/` (onboarding assets), keeping the existing filename.
2. If needed, resize: `sips -Z 320 path/to/img.png` (320px square for card illus; 192px for avatars).
3. Run the deploy script.
4. If the browser still shows the old image, the HTML `<img src>` already includes a cache-bust query (`?v=YYYY-MM-DD`) — bump the date and redeploy, or hard-refresh (Cmd+Shift+R).

## Browser support

Tested on Chrome / Safari (macOS). Uses `backdrop-filter`, `:has()`, CSS `clamp()`, IntersectionObserver. No IE / legacy support.

## Known constraints

- The Google Drive MCP that was used to generate the pricing/country spreadsheets cannot update existing files or add tabs — new tabs require creating a new spreadsheet. The most recent merged sheet ID is `1uaxhU79dOTEaN82Q-_5obHDdjP1_k5lqW0ZyDoqibi0`.
- `python3 -m http.server` sends no `Cache-Control` headers, so local browsers aggressively cache images. Cache-bust query strings are baked into `<img src>` for the testimonials and pricing illustrations.
