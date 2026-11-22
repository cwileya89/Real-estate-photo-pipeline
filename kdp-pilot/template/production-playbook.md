# Production Playbook — the repeatable loop (V10 seed)

The reusable stage-by-stage process for producing one illustrated chapter book and running the business gates. This is the pilot template in progress; finalize into the formal V10 doc after Book 1 ships. Prompt-revision labels for future tuning: **i6, i7, …**

**Golden rules:** (1) every stage ends in an owner checkpoint — don't skip gates. (2) No art before the V5 approval. (3) The $120/book art ceiling is hard — cut scope, never raise it. (4) Report actual cost/time at each art stage. (5) Keep the series bible (`series-bible/series-bible.md`) as the single source of truth; update it when anything changes.

---

## Stage pipeline (per book)

| Stage | Output | Owner gate | Rough time | Rough cost |
|---|---|---|---|---|
| Research (V1, series-level, once) | market memo + categories/keywords | deliver | — | $0 (research only) |
| Concept + name (V2, once) | series concept + pen name | select | — | $0 |
| Series bible + outline + blurb (V3) | bible + 12-ch outline + blurb | approve | ~½–1 day | $0 |
| Manuscript (V4/V9) | ~12k-word, 12-ch draft, reading level flagged | approve | ~1–2 days drafting+edit | $0 (LLM) |
| Style lock (V5) | 1 style ref + 1 character sheet @ print res + **PASS/FAIL vs $120** | **approve before batch art** | ~½ day | counts vs ceiling; quote first |
| Interior art (V6) | 12 illustrations, 300 DPI @ 6×9, grayscale-safe | report actual credits | ~½–1 day | bulk of the $120 |
| Covers (V7) | ebook 1600×2560 + paperback wrap + 60px thumbnail test | approve | ~½ day | remainder of ceiling |
| Assembly (V8) | EPUB (epubcheck/Kindle Previewer) + interior PDF + cover wrap PDF | publish checklist | ~½ day | $0–low (tools) |

*Times/costs are planning estimates, not measured — capture real numbers during Book 1 and replace these.* Art credit cost per image depends on the generator's live pricing — **quote with `estimate_image_cost` / `show_plans_and_credits` before any batch** (do not assume a number).

## Reusable stage prompts (the "scripts")

**V4 — manuscript drafting prompt (per book):**
> "Using `series-bible/series-bible.md` and `series-bible/book1-outline.md`, write Chapter [N] of [BOOK]. ~900–1,000 words, ages 7–9, grades 3–5 reading level (short-to-medium sentences, concrete vocabulary, dialogue-forward). Match the register of `manuscripts/book1-chapter1-sample.md`. End on the pull-forward beat specified in the outline. Keep machinery simple; deliver wonder through imagery and momentum. Do not introduce characters/rules not in the bible. After drafting, report the chapter's approximate Flesch-Kincaid grade level."

**V4 — reading-level QA:** after each chapter, flag approximate grade level; target 3–5. Flag any chapter that drifts high (long sentences, abstract words) and simplify.

**V5/V6 — art:** use the prompt scripts in `art/art-bible-and-prompts.md` (§3). Lock style ref → character sheets → then batch chapter images with sheets+seed held constant. Quote first; PASS/FAIL vs $120 at V5.

**V7 — covers:** cover prompt (art §3d) → typeset title treatment (art §4) → 60px thumbnail legibility test → approve.

**V8 — assembly & publish checklist:**
- Build EPUB (e.g., Pandoc from the manuscript markdown + embedded images); **validate with epubcheck and Kindle Previewer**.
- Build print interior PDF at 6×9, 300 DPI images, correct margins/bleed; build cover wrap PDF (spine from final page count).
- Report **word count, image count, total art cost**.
- KDP upload: **KU enrollment ON**; price **$0.99–2.99**; **AI content disclosure to Amazon at upload**; **publish paperback simultaneously**; set 3 categories (expand to ~10 via support post-launch); enter the 7 keywords; verify the author page is "Jonah Vesper".

## Business gates (enforce on schedule)

- **ART CEILING (at V5):** $120 generation credits/book. Projection over ceiling → cut chapters or simplify style. **Never raise the ceiling mid-run.**
- **DAY 30 (Book-2 art-spend + ads gate):** ANY organic signal — sales, KU page reads, or reviews beyond the ARC set → (a) start Book 2 art from the template, targeting release **60–90 days** after Book 1, and (b) run **$150–250 Amazon ads** on Book 1 using the V10 ads notes. **Zero signal → hold; reassess Day 60 before killing.**
- **DAY 90 post-trilogy (scale/kill gate):** **40% recovery of total spend (incl. ads) OR month-3 revenue > month-2** → SCALE (new series on the template; candidate categories include search-driven nonfiction). Neither → KILL the loop; leave books live for residual KU reads.

## V10 deliverables still to write (after Book 1 ships)
- **Full template doc:** this playbook + measured per-stage cost/time from Book 1 + "what to change for run 2" (label i6, i7…).
- **ARC plan:** recruit 10–20 advance readers from the owner's network for pre-launch reviews (owner executes outreach); timeline so reviews land at/just after launch.
- **Launch-content brief (CAS/Vale distribution angle):** 3–5 content pieces repurposed from existing book art (e.g., character reveals, a "meet Ash" short, world snippets) for social/launch — a documented distribution asset.
- **Amazon ads setup notes:** target keywords from V1 research + comparable-author/comp-title targeting (Wings of Fire, Spirit Animals, Beast Quest readers), so the Day-30 ads trigger is a ~20-minute execution, not a research project.

## What to change for run 2 (seed — expand with real data)
- Replace all estimated times/costs with Book 1 actuals.
- Lock the single most time-consuming step (likely art consistency) with a tighter prompt/seed recipe.
- If Book 1 read-through is weak, revisit length (Option ② heft) or hook strength before producing the next series.
