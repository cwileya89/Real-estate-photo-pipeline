# PROJECT HANDOFF — *The Beastwardens* (KDP illustrated-series pilot)

**Purpose:** everything needed to resume this project from scratch in a different repo. This `kdp-pilot/` folder is self-contained — copy the whole folder into the new repo and start from this file.
**Last updated:** 2026-12-23 · **Imprint:** Vale Studio · **Pen name:** Jonah Vesper · **Original branch:** `claude/mg-series-kdp-pilot-q6qsc5` (repo `cwileya89/Real-estate-photo-pipeline`).

> **i6 expansion (2026-12-23):** project is now a multi-line publishing loop. See `template/i6-review-and-expand-prompt.md` (the next-phase prompt) and `series-bible/voice-craft-system.md` (the Dahl-led voice system for the upper-MG line). Build sequence of record: Beastwardens Book 1 → coloring book → YouTube Shorts → Dahl-voiced upper-MG (ages 8–12; the owner's "YA" ask, reframed) → moral picture books. Beastwardens register locked to Option ①; Book 1 drafting underway.

---

## 0. How to resume in a new repo
1. Copy the entire `kdp-pilot/` directory into the new repo (it is self-contained; nothing depends on the real-estate-photo-pipeline code around it).
2. Read in this order: **this file → `STATE.md` → `series-bible/series-bible.md` → `series-bible/book1-outline.md` → `manuscripts/book1-chapter1-sample.md`.**
3. The project runs as a **gated pipeline (V1–V10)**; each vertical ends in an owner checkpoint. Do not skip gates. Current position is in §4.
4. **Immediate next action** is in §7.

---

## 1. What this is
A pilot to produce an **illustrated chapter-book fantasy series** for Amazon KDP (ebook + paperback, enrolled in Kindle Unlimited) under a human-sounding pen name, as the test run of a **repeatable, low-cost, rapid-release production loop**. Ship Book 1 fully (text + art + covers + files), get Book 2 manuscript-ready, outline Book 3, and document the reusable template — risking full production cost only once.

- **Series:** *The Beastwardens* · **Book 1:** *The Door Behind the Clock* · **Author (pen name):** Jonah Vesper
- **Audience:** readers **7–9** (lower end of 8–12 MG); **buyer is the parent** on Kindle/KU. Cover thumbnail, review count, and the free first-chapter sample drive conversion.
- **Format/scale (LOCKED):** ~11–12k words · 12 chapters · **1 illustration per chapter (~12)** · grades 3–5 reading level · 6×9 paperback trim.

## 2. Business thesis & economics (condensed from V1 research — see `research/V1-market-research-memo.md`)
- **Win on series read-through, not single books.** KU pays per page read (~$0.004–0.0048/KENP page); a fully-read ~12k book earns only ~$0.25–0.50/borrow. Profit comes from readers finishing Book 1 → borrowing 2, 3. A $0.99–2.99 sale earns more than a full KU read, so price still matters.
- **Cliffhanger chapter endings** maximize KU page-reads. Baked into the outline.
- **Compete where indies can win:** illustrated + short + KU-priced for ages 7–9. The epic-creature shelf (Wings of Fire ~52k, Wilderlore ~60k, Spirit Animals) is longer/older prose — we deliver the *feel* at chapter-book scale (Dragon Masters / Beast Quest / Beastopia tier).
- **Conversion levers:** cover thumbnail + first-chapter sample + review count. Interior art is table-stakes cadence, **not** the differentiator — spend design energy on the **cover**.
- **Two-stage economic gate (enforced later):** ART CEILING **$120 generation credits/book** (hard; over ceiling = cut chapters/simplify style, never raise it). DAY-30 gate (any organic signal → fund Book 2 art + $150–250 ads). DAY-90 gate (40% spend recovery or rising month-over-month → scale; else kill the loop, books stay live for residual KU).

## 3. Branding
- **Series name:** *The Beastwardens* (default). The "Beast-" shelf is crowded (Beast Quest, Beastopia, Spirit Animals); keyword strategy compensates. Ownable alternates if ever wanted: *The Wild Wardens*, *Wardenhold*.
- **Author line:** **Jonah Vesper** only. **Never** put "Vale Studio" or any AI/creator branding on the author line or consumer-facing copy. (Imprint appears in back-matter only.) **Action still open:** confirm the Amazon author-page + handle/domain for "Jonah Vesper" are unclaimed before publishing; fall back to a verified-clean alt (Tansy Webb / Posy Lane / Wren Castellan — see `research/V2-concepts-and-names.md`) if taken.
- **Title treatment (series consistency):** every cover carries the series name, the **book number**, a consistent title font/badge, and the mascot **Ash** (smoke-fox). Numbered, collectible look.
- **KDP categories (final at upload):** Juvenile Fiction › Fantasy & Magic · Animals › Dragons, Unicorns & Mythical · Action & Adventure.
- **7 keywords:** `magical creatures fantasy series for kids 8-10` · `illustrated fantasy adventure chapter books` · `hidden magical world academy for kids` · `kids fantasy books like wings of fire` · `beast and warden adventure series` · `fantasy series on kindle unlimited` · `read aloud epic fantasy for children`.
- **AI disclosure:** disclose AI-assisted content to Amazon at upload (required). Keep the pen name clean of AI branding. Do not imitate any named living illustrator.

## 4. Pipeline status (gated V1–V10)
| V | Deliverable | Status |
|---|---|---|
| V1 | Market research memo + category/keyword rec | ✅ `research/V1-market-research-memo.md` |
| V2 | Series concepts + pen names (→ revised to magical → mock chapters) | ✅ `research/V2-concepts-and-names.md`, `research/V2b-concept-mockups.md` |
| V3 | Series bible + Book 1 outline + back-cover blurb | ✅ `series-bible/series-bible.md`, `series-bible/book1-outline.md` |
| — | Size lock + Chapter 1 sample (decision aid) | ✅ `manuscripts/book1-chapter1-sample.md` — **awaiting owner register verdict (① keep vs ② enrich)** |
| V4 | Book 1 full manuscript (~12k, 12 ch) | ⬜ next — needs the go |
| V5 | Style lock: 1 character sheet + 1 style ref @ print res · art-cost PASS/FAIL vs $120 | ⬜ (art gated until owner approves here) |
| V6 | Book 1 interior art (1/chapter, 300 DPI @ 6×9) | ⬜ |
| V7 | Covers (ebook 1600×2560 + paperback wrap + thumbnail test) | ⬜ |
| V8 | Assembly: EPUB (epubcheck/Kindle Previewer) + print interior PDF + cover PDF | ⬜ |
| V9 | Book 2 full manuscript + Book 3 outline (NO ART) | ⬜ |
| V10 | Pilot template doc + ARC plan + launch-content brief + Amazon ads notes | ⬜ (seed started in `template/production-playbook.md`) |

**NO artwork has been generated.** Art is gated until the owner approves the V5 style lock and cost projection. `art/art-bible-and-prompts.md` contains the full spec + generation prompt scripts so art can be produced immediately after that approval.

## 5. Locked decisions (do not relitigate without owner)
1. **Positioning:** illustrated chapter book, ages 7–9, grades 3–5, ~12k words, 1 illustration/chapter. (Owner rejected true-MG/longer scale to preserve the fast cheap loop.)
2. **Concept:** Direction A — *The Beastwardens* (hidden academy + magical lands of creatures, HP/LOTR *feel*). Chosen after fae concepts were rejected and three HP/LOTR mock chapters were written (`research/V2b-concept-mockups.md`).
3. **Pen name:** Jonah Vesper (verify availability before publish).
4. **Hero:** Bram Flint, boy, 10 — renamed off the real "Arlo Finch" series (collision avoided). Swappable to a girl if owner wants.
5. **Arc:** keep the mother-Warden legacy thread (powers the trilogy). Antagonists: the Shrike (agent) + the Unmade (sealed ancient danger).
6. **Peril:** epic-but-safe — menace, bloodless, no on-page child death, no romance, "safe scares."

## 6. Key risks carried forward (flagged honestly)
- **Crowded shelf:** Wilderlore, Spirit Animals, The Menagerie, Beast Quest, Beastopia, Wings of Fire. Demand proof *and* competition. Edge = border-guardian frame + illustrated-short-KU-for-7–9 slot + iron/clock hook.
- **Cold start:** new pen name = zero reviews; the whole conversion triad starts empty. ARC reviews (V10) + sample quality (V4) + cover (V7) are load-bearing.
- **AI-content backlash/policy:** disclose correctly; human editorial pass; reputational risk to the imprint is real.
- **Short-book KU economics:** only clears on read-through across 3 books + direct sales. Day-30/Day-90 gates are the guardrail.
- **Owner size ambivalence:** owner toggled on size twice; Option ① is locked but soft. The Chapter 1 sample exists to settle it — confirm before drafting all 12 chapters.

## 7. IMMEDIATE NEXT ACTION
Owner reads `manuscripts/book1-chapter1-sample.md` and gives a one-word verdict:
- **"① keep"** → draft the remaining 11 chapters at that register → V4 complete → V5 style-lock.
- **"② enrich"** → rewrite Ch.1 + draft at ages-8–10 register (~22–28k target, fewer illustrations), update the bible's locked spec, then V4.

Everything else (bible, outline, branding, art specs, character charts, playbook) is ready and does not change under either choice except word-count/register.

## 8. File manifest
```
kdp-pilot/
├── HANDOFF.md ..................... this file (entry point)
├── STATE.md ...................... live progress tracker + open decisions
├── research/
│   ├── V1-market-research-memo.md . market basis, comps, categories/keywords
│   ├── V2-concepts-and-names.md ... concept exploration + verified pen names
│   └── V2b-concept-mockups.md ..... 3 HP/LOTR mock first chapters (A chosen)
├── series-bible/
│   ├── series-bible.md ............ THE anchor: world, cast, rules, arc, specs
│   ├── book1-outline.md .......... Book 1 12-chapter outline + back-cover blurb
│   └── character-charts.md ....... detailed character reference sheets (art+writing)
├── manuscripts/
│   └── book1-chapter1-sample.md .. Chapter 1 sample (register decision aid)
├── art/
│   └── art-bible-and-prompts.md .. print specs + image-generation prompt scripts
└── template/
    └── production-playbook.md .... stage-by-stage reusable loop (V10 seed) + gates
```
