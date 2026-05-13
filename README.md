# Abhay Mishra — Product Portfolio Site

A static portfolio site built end-to-end. Premium minimal aesthetic — Fraunces serif + Inter + JetBrains Mono. Off-white paper with restrained oxblood accent. No framework, no build step, no dependencies. Just HTML and CSS.

---

## Files in this folder

```
portfolio/
├── index.html              ← landing page
├── case.css                ← shared styles for case studies
│
├── text-to-sql.html        ← shipped work case study #1
├── manager-assist.html     ← shipped work case study #2
│
├── frontify.html           ← teardown #1 (strongest)
├── cars24.html             ← teardown #2
├── omni.html               ← teardown #3
├── gostops.html            ← teardown #4
│
├── README.md               ← this file
│
└── [drop your PDFs here ↓]
    ├── Frontify_product_teardown.pdf
    ├── Cars24_Strategy_Memo_AbhayMishra_v2__1_.pdf
    ├── Omni_Pitch_Deck_Abhay_Mishra.pdf
    ├── goSTOPS_Product_Teardown_Pitch_Deck.pdf
    └── abhay-mishra-resume.pdf
```

---

## Before you deploy — drop your PDFs in

The HTML files link to PDFs by filename. Copy your existing PDFs into this folder, keeping these exact filenames (or update the `href` in each HTML file):

| HTML file | Expected PDF |
|---|---|
| frontify.html | `Frontify_product_teardown.pdf` |
| cars24.html | `Cars24_Strategy_Memo_AbhayMishra_v2__1_.pdf` |
| omni.html | `Omni_Pitch_Deck_Abhay_Mishra.pdf` |
| gostops.html | `goSTOPS_Product_Teardown_Pitch_Deck.pdf` |
| index.html | `abhay-mishra-resume.pdf` (rename `Abhay_Mishra_13th_MAY.pdf` to this) |

---

## Deploy in 3 minutes (Vercel — recommended)

1. **Make a GitHub repo.** Create a new public repo called `portfolio` (or anything). Drop all these files in. Commit.
2. **Go to vercel.com.** Sign up with GitHub (free).
3. **Click "Import Project."** Select the repo. Vercel auto-detects it as a static site. Click Deploy.
4. **Done.** You'll get a URL like `abhay-portfolio.vercel.app` in about 30 seconds.
5. **Custom domain (optional).** In Vercel project settings → Domains, add your domain (e.g. `abhaymishra.com`). Vercel walks you through the DNS setup.

---

## Alternative: deploy on Netlify

1. Go to netlify.com, sign up.
2. Drag the entire `portfolio` folder onto the Netlify drop zone.
3. Done. You get a URL immediately.

---

## Alternative: GitHub Pages (free, slowest)

1. Push to a GitHub repo.
2. Settings → Pages → enable Pages on the `main` branch.
3. Wait ~2 minutes. Visit `yourusername.github.io/portfolio`.

---

## Customizing the site

### Change the accent color
Open any HTML file (or `case.css`), find `--accent: #6b2737;` at the top, and change it. Suggested alternatives:

- Forest: `#2d4a3e`
- Deep blue: `#1e3a5f`
- Charcoal: `#2c2c2e`
- Ink black: `#1a1814` (no accent — pure monochrome)

The accent is used sparingly so changing it affects ~10 places site-wide.

### Update content
All copy lives inline in the HTML files. Just open in any text editor and edit. No build step, no rebuild needed — refresh the page.

### Add a new case study
Duplicate any case study file (e.g. `text-to-sql.html`), rename it, edit the content. Then add a card in `index.html` linking to it.

---

## Design notes (for your reference)

**Typography stack:**
- Display: Fraunces (variable serif, optical sizing) — for titles
- Body: Inter — for paragraphs
- Accent: JetBrains Mono — for labels, navigation, metadata

**Color palette:**
- Paper background: warm off-white `#f5f1ea`
- Deep paper: `#ede6d9` (for hover states, callouts)
- Ink: near-black `#1a1814`
- Accent: oxblood `#6b2737`

**Why these choices:**
- Off-white background reads as "considered" and avoids the generic-AI-portfolio white. Easier on eyes.
- Fraunces with optical sizing gives editorial weight without being overly literary.
- Oxblood is uncommon for portfolios — it differentiates from the purple/blue defaults without screaming.
- Generous whitespace and one-accent restraint communicates seniority.

---

## Suggested next steps

1. **Deploy first, perfect later.** A live site you can share today beats a perfect site in two weeks.
2. **Get a custom domain.** `abhaymishra.com` reads way more senior than `abhay-portfolio.vercel.app`. Namecheap or Cloudflare are fine; ~$10/yr.
3. **Add a Loom video on the Frontify page.** 90 seconds of you walking through the thesis. Single biggest differentiator vs. other PM candidates.
4. **Track who's clicking.** Add Plausible or Fathom (privacy-friendly, $14/mo) — useful when you're applying to roles to see who's actually opening it.

---

Built end-to-end by you. Designed and copy-written without templates.
