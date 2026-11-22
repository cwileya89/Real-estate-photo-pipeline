# Art Bible + Image-Generation Prompt Scripts — *The Beastwardens*

**Status: NO ART GENERATED YET.** Interior/cover art is gated until the owner approves the **V5 style lock + cost projection ≤ $120/book**. This file is the complete spec and the reusable prompt "scripts" so art can be produced consistently the moment that gate clears. Pair with `series-bible/character-charts.md`.

---

## 1. Hard print specs (non-negotiable)
- **Trim:** 6×9 in. **Resolution:** 300 DPI → full-page image = **1800×2700 px** min. Spot/half-page scaled accordingly.
- **Interior art:** design **print-safe in grayscale** — the paperback interior is B&W/grayscale, so never rely on color alone for legibility or meaning. Generate in color for the ebook, verify a grayscale conversion reads cleanly.
- **Bleed/margins:** keep key content inside safe margins; if full-bleed, add 0.125 in bleed (allow ~1838×2738 px). Most interior spots are **non-bleed, framed**.
- **Ebook:** interior images embedded at ≥ the print resolution (Kindle downsamples; start high).
- **Cover ebook:** **1600×2560 px** (Kindle spec). **Paperback:** full **wrap** PDF (back + spine + front); spine width computed from final page count × paper stock (compute at V7 after interior is paginated).
- **Count:** ~12 interior illustrations (1/chapter) + 1 character sheet + 1 style reference + 1 cover (front) + 1 paperback wrap. Keep total generations within the $120 ceiling — **quote before batch** (see §5).

## 2. Style definition (the locked look)
> **Style string (reuse verbatim in every prompt):**
> *"warm atmospheric children's storybook illustration, confident clean ink linework with soft painterly color, cozy-but-epic mood, lantern-gold light against deep twilight blue and violet, iron-grey and smoke-silver tones with ember-orange accents, gentle not scary, detailed but uncluttered, strong readable silhouettes, high contrast focal point, suitable for ages 7-9, no text, no watermark, no signature."*

- **Palette tokens:** twilight blue `#2A2E55`-ish, violet `#4B3A6B`, iron grey `#6B6E76`, lantern gold `#E8B557`, smoke silver `#C9CCD4`, ember orange `#E8743B`. (Indicative — tune at style lock.)
- **Mood:** wonder + warmth, a little danger; the Keep is cozy, the Wild is awe + mild menace. Never gory, never cutesy.
- **Consistency doctrine:** (1) generate the **style reference** image first and approve it; (2) generate the **character sheet** (turnaround) and lock it; (3) for every chapter illustration, **pass the locked character sheet + style reference as image references and reuse the same seed/model** so characters stay on-model. Regenerate off-model results rather than accepting drift.

## 3. Prompt scripts — reusable templates
Tooling note: a Higgsfield design MCP is available in-session (`generate_image`, `estimate_image_cost`, `show_plans_and_credits`, character-sheet workflow via `get_workflow_instructions {workflow:"character-sheet"}`). Use `estimate_image_cost`/quote BEFORE any batch. Any capable image model works; keep the style string + references constant.

### 3a. STYLE REFERENCE (generate first, approve, reuse as reference everywhere)
```
A single mood-and-style reference plate for a children's fantasy chapter-book series.
Scene: a cozy lantern-lit stone keep gate at dusk under a deep twilight-blue and violet sky,
a few small glowing creatures in the air, warm gold light spilling from an arched doorway.
[STYLE STRING from §2]. 6x9 portrait, 300 DPI, no text.
```

### 3b. CHARACTER SHEET (one per locked character; lock before any scene art)
```
Character reference sheet / model sheet of [CHARACTER] for a children's fantasy chapter book.
Show the SAME character 3 ways on a neutral background: full-body front, 3/4 view, and a head
close-up, consistent proportions and costume across all three.
[CHARACTER DESCRIPTION — copy the "Appearance / Costume / Art anchors" block from character-charts.md]
[STYLE STRING from §2]. Clean neutral background, even lighting, no text, no watermark.
```
Generate sheets for: **Bram, Ash, Vane, Nettle** (and Rook/Corvin/the Shrike as needed). Ash and Bram are mandatory (every cover).

### 3c. CHAPTER ILLUSTRATION (×12 — one per chapter)
```
Interior storybook illustration for Chapter [N] of a children's fantasy chapter book, ages 7-9.
Depict: [CHAPTER ILLUSTRATION NOTE — copy verbatim from book1-outline.md].
Characters must match the attached character sheets exactly [attach Bram/Ash/etc. sheets].
[STYLE STRING from §2]. Portrait orientation, framed (non-bleed), 1800x2700 px / 300 DPI,
must also read clearly in grayscale, single clear focal point, no text, no speech bubbles.
```
Book 1 illustration notes are already written per chapter in `series-bible/book1-outline.md` §chapters — paste each into `[CHAPTER ILLUSTRATION NOTE]`.

### 3d. FRONT COVER (generate LAST, after interior; V7)
```
Front book cover illustration for "THE BEASTWARDENS, Book One: The Door Behind the Clock",
a children's illustrated fantasy-adventure series for ages 7-9.
Hero image: Bram (small boy in a too-big patched coat, listening tilt) stepping through a small
glowing black-wood door into the Wild, the smoke-fox Ash with glowing amber eyes at his shoulder,
the lantern-lit towers of Wardenhold beyond under a deep twilight-blue sky; sense of wonder + a
little danger. Leave clear space at top for series title and at bottom for book title/number.
Characters match the attached sheets. [STYLE STRING]. 1600x2560 px. Bold, high-contrast,
legible as a tiny thumbnail. No text in the image (title typeset separately).
```
Then **typeset** title/series/number/author over it (consistent treatment, see §4) and **test at ~60 px** thumbnail for legibility before approval.

### 3e. PAPERBACK WRAP (V7, after page count known)
Compose back + spine + front into one wrap at the KDP-calculated size (front art reused; spine carries series name + number + mascot; back carries blurb + tiny mascot + barcode safe zone). Export print-ready PDF/X.

## 4. Cover branding / title treatment (consistent across books)
- **Series title** band top; **book title + number** bottom; **author "Jonah Vesper"** small. Same font family, color, and layout every book (numbered collectible look).
- **Mascot Ash** appears on every front cover and on the spine.
- Test every cover at **~60 px thumbnail**: series name legible, focal creature readable, number visible.

## 5. Cost control (the $120/book ceiling)
1. Before generating, run a **credit quote/estimate** for the planned set (style ref + character sheets + 12 chapter images + cover + wrap).
2. If projected spend > $120 → **cut the plan, not the ceiling**: fewer chapters/illustrations, simpler compositions, or reuse compositions. Never raise $120.
3. Report **PASS/FAIL vs $120 at V5** (this is the explicit checkpoint) and report **actual credits spent at V6 and V7**.
4. Character sheets + style ref are a one-time **series** cost (reused across all books) — amortize them, but still count Book 1's share against Book 1's ceiling.

## 6. Guardrails
- Grayscale-safe; thumbnail-legible; 300 DPI @ 6×9; print bleed/margins correct.
- No imitation of any named living illustrator; no trademarked characters/styles.
- Keep beasts menacing-but-bloodless (KDP children's guidelines).
- Lock character sheets + seed before batching; regenerate drift, don't accept it.
