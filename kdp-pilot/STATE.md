# KDP Pilot — State Anchor

Cross-session progress tracker for the Vale Studio middle-grade series pilot (prompt iteration i5).
Branch: `claude/mg-series-kdp-pilot-q6qsc5`

## Vertical progress
| V | Deliverable | Status | Gate |
|---|---|---|---|
| V1 | Market research memo + category/keyword rec | ✅ DONE → `research/V1-market-research-memo.md` | ✅ Owner confirmed reposition to ages 7–10 |
| V2 | 3 series concepts + 3 pen names | ✅ DONE → `research/V2-concepts-and-names.md` | ✅ Owner selected Thornhollow + Jonah Vesper |
| V2b | Mock first chapters (HP/LOTR steer) | ✅ DONE → `research/V2b-concept-mockups.md` | ✅ Owner chose Direction A (Beastwardens) |
| V3 | Series bible + Book 1 outline + blurb (REWRITTEN for Beastwardens) | ✅ DONE → `series-bible/series-bible.md` + `series-bible/book1-outline.md` | **Owner approves + confirms §11 choices** |
| V4 | Book 1 manuscript (8–12k words) | ⬜ | — |
| V5 | Style lock (char sheet + style ref) + $120 art PASS/FAIL | ⬜ | Owner approves art spend |
| V6 | Book 1 interior art (1/chapter, 300 DPI) | ⬜ | Report credit cost |
| V7 | Covers (ebook + wrap + thumbnail test) | ⬜ | Owner approves |
| V8 | Assembly (EPUB + interior PDF + cover PDF) | ⬜ | Publish checklist |
| V9 | Book 2 manuscript + Book 3 outline (NO ART) | ⬜ | — |
| V10 | Pilot template + ARC plan + content brief + ads notes | ⬜ | — |

## Locked decisions
1. ✅ Positioning: illustrated chapter book / early-MG, ages 7–10, grades 3–5 (~12k words/book).
2. ✅ Concept: **Direction A — The Beastwardens** (hidden academy + magical lands of creatures, HP/LOTR feel). Hero **Bram Flint** (Arlo Finch collision avoided). Supersedes Birdie/Thornhollow.
3. ✅ Pen name: **Jonah Vesper** (owner still to verify Amazon author-page/handle free before publish).

## Locked decisions (cont.)
4. ✅ Size: **Option ① — illustrated chapter book, ~11–12k words, ages 7–9, ~12 illustrations** (Dragon Masters scale, NOT Wings-of-Fire scale). Fast illustrated loop preserved.
5. Defaults set (veto before V4): series title *The Beastwardens* · Book 1 *The Door Behind the Clock* · hero Bram Flint (boy, 10) · keep mother-Warden arc · epic-but-safe peril.

## Open decision blocking progress
6. **[V3→V4] Register verdict on `manuscripts/book1-chapter1-sample.md`:** "① keep" → draft remaining 11 chapters at that register · "② enrich" → rewrite Ch.1 + draft at ages 8–10 (~22–28k), update locked spec. Then V4.

## Handoff package (2026-11-22)
Self-contained handoff created for porting to a new repo. Entry point: **`HANDOFF.md`**. Added: `series-bible/character-charts.md`, `art/art-bible-and-prompts.md` (specs + generation prompt scripts; NO art generated yet — gated to V5), `template/production-playbook.md` (reusable loop + gates). To resume elsewhere: copy the whole `kdp-pilot/` folder; read HANDOFF.md → STATE.md → series-bible.

## Hard constraints (do not violate)
- No art generation before V5 approval. No Book 2/3 art at all this pilot.
- Art ceiling: $120 generation credits/book, enforced at V5. Over ceiling = cut chapters / simplify style, never raise ceiling.
- No trademarked characters; no imitation of a named living illustrator.
- No invented sales figures/rankings. Report art credit costs at every art checkpoint.
- Pen name stays separate from AI/Vale branding in all consumer-facing copy.
