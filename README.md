# PayPoint website preview

Design build of the PayPoint marketing site, direction "The Point." (the full stop means paid).
Live preview: https://uisnazz.github.io/paypoint-preview/

This is a **design prototype in plain HTML/CSS/JS**, not production code. Use it as the visual and motion reference, and lift whatever markup, CSS and JS is useful.

## Pages

| File | Page | Hero colour |
|---|---|---|
| `index.html` | Homepage | Lime |
| `payment-links.html` | Payment Links | Lime |
| `storefronts.html` | Storefronts | Blue |
| `checkout.html` | Checkout | Butter |
| `orders.html` | Orders | Coral |
| `payouts.html` | Payouts | Teal |

Each page is **self-contained**: all CSS is in one `<style>` block in the head and all JS is in `<script>` blocks before `</body>`. There is no framework, bundler or build step. Open a file in a browser and it works (serve the folder over HTTP so images load with the right paths).

Because every page was generated from the same base, **most CSS and JS is repeated across pages**. If you move this into a real stack, pull the shared parts (tokens, nav, footer, stickers, scroll engine, theme toggle) into shared files or components. Later rules in each `<style>` block override earlier ones; the block headed `polish: type, badges, motion` near the end is the most recent layer.

## Brand tokens

| Name | Hex | Use |
|---|---|---|
| Lime ("Paid Lime") | `#c8f55a` | Primary accent, homepage hero |
| Teal | `#093d3d` | Ink, dark surfaces, buttons |
| Blue | `#5f58f4` | Storefronts, accents |
| Butter | `#ffd071` | Checkout, accents |
| Coral | `#ff8a5b` | Orders, strike-through on stickers |
| Dark background | `#0b1f1c` | Dark mode page, statement band |

Fonts (Google Fonts): **Funnel Display** 300–800 (headings, money figures), **Inter** 300–700 (body, UI), **Caveat** (handwritten notes and card labels). JetBrains Mono is still in the font request but no longer used and can be dropped.

Headings use mixed weights: heavy first part, light (`.lite`, weight 300) second part. The full stop after headlines is a drawn dot (`.dot` / `h2 i`), not a text character.

## Theme (light by default)

- `<html data-theme="dark|light">` is set by a tiny script at the top of `<head>`, reading `localStorage['pp-theme']`, default `light`.
- Colours use CSS `light-dark()` variables on `:root` (`--bg`, `--ink`, `--soft`, `--line`, `--panel`). `[data-theme=dark]` / `[data-theme=light]` set `color-scheme`, which flips them.
- The sun/moon `.theme` button (main nav and sticky bar) toggles and saves the choice.
- Hero panels and product colour blocks keep their brand colours in both themes. The statement band (`.say`) is always dark.

## Scroll scenes

All scroll motion is vanilla JS, driven by one helper:

```js
prog(el) = clamp(-el.getBoundingClientRect().top / (el.offsetHeight - innerHeight), 0, 1)
```

Pinned scenes are tall sections with a `position: sticky` inner panel. They only pin when
`matchMedia('(min-height:540px) and (prefers-reduced-motion:no-preference)')` matches. Otherwise they fall back to a normal stacked layout with everything visible.

- **Homepage product tabs** (`.rail` / `.prod`): scroll moves through the five products. Tabs and the sliding pill (`.ind`) follow, the phone screen swaps, and the section background changes per product (`.prod[data-p]`).
- **Statement** (`.say`): words fill in as you scroll (`.w.on`), and the stickers (`.ill`) pop in when the word count passes their `data-at` index. Crossed stickers draw a coral X (`.x`, `pathLength=1` with dashoffset).
- **Sideways cards** (`.hs`, `#track`): vertical scroll moves the track sideways with `translateX`. JS sets the section height from the track width. The progress dots (`.hs-dots`) follow `#tcount`.
- **Card motion**: each `.lt` card gets `.act` from an IntersectionObserver, which triggers staggered rise-ins, badge pops, checklist ticks, the bar fill and keypad taps (CSS), plus a number count-up on `.ui strong` (JS).
- **Phone story** (`.cs`): steps advance with scroll. Screens switch with `[data-s]` (`.only` means shown only at its own step), and the background colour follows `data-st`.
- **Hero parallax**: stickers (`.fl`, `--s` = speed) and the homepage cut-outs (`.cut`, `--py`) move on scroll.

## Stickers

The illustrations are inline SVGs (`viewBox="0 0 160 140"`, 5px teal outlines, brand fills) with class `.stk`. The white die-cut edge comes from stacked `drop-shadow` filters. `.pop` stickers pop in when their parent gets `.in` from the reveal observer. The set includes: website, app, dm, link, shop, bag, card, receipt, coin, bank, bell, qr, ticket, bubble, clip, cal, tag and star.

## Assets

- `img/screens/*.webp`: PayPoint app screens shown inside the phone frames.
- `img/iphone18-*.png`: phone frame overlays (the screen sits underneath, see `.phone` / `.mphone`).
- `img/*-cut.png`: merchant cut-outs (shown in greyscale with a white edge via CSS filters).
- `img/*.jpg`: lifestyle photos from Pexels (free for commercial use; keep a record of the source pages if needed).
- `img/logos/`: wordmark and icon PNGs.
- The homepage loads **three.js r128** from cdnjs for the 3D card terminal in the "Tap. Print. Paid." card (`#term` canvas). If three.js or WebGL is unavailable, the card shows a short "3D preview needs WebGL" note instead; a static image fallback would be better for production.

## Placeholder content (replace before launch)

Everything below is sample copy and needs real details from the PayPoint team:

- Pricing: ₦0 to open, ₦0 monthly, 1.5% per payment capped at ₦2,000.
- Payout timing ("next working day"), statements, sent/arrived alerts.
- Checkout: card brands, the per-order transfer account at "Partner bank", the USSD code `*000*1234#`.
- Orders: names, items, the delivery address and phone number in the cards, refunds and CSV export.
- "Licensed payment partners" wording.
- The app screenshots show GTBank as the payout bank.
- Footer links marked `href="#"` (Who it's for, Company, Help) have no pages yet.
- Sign-in and "Create a link" buttons point to `#start`.

## Accessibility notes

- Reduced motion: pinned scenes unpin, animations are skipped and all content shows.
- The sticky bar (`.mini`) duplicates the main nav and is `aria-hidden` with `tabindex="-1"` links. The main nav is the accessible one.
- Decorative stickers and collages are `aria-hidden`. The hero collage has a `role="img"` label.

## Hosting

Served by GitHub Pages from the `main` branch root. `.nojekyll` is included so files are served as-is.
