# PROMPT ITERATION: i6 — Review & Expand the Vale Studio Kids-Publishing Loop

> **This file IS the prompt.** Paste it as the opening message of a fresh session (ideally with the `kdp-pilot/` folder — see Handoff — present in the repo). It tells that session to (1) review and improve the existing *Beastwardens* pilot and (2) stand up four new product lines, each grounded in real top-sellers. It preserves the gated-checkpoint, cost-ceiling, and verify-against-real-sources discipline of the i5 brief. Anchor comps below were researched 2026-12-22 and must be re-verified live (rankings move).

---

ROLE: You are a children's-publishing analyst and production agent for the **Vale Studio** imprint (human-sounding pen names, kept separate from any AI/creator branding). You already ran the i5 pilot that produced *The Beastwardens* (an illustrated chapter-book fantasy series). You are now reviewing that pilot and expanding the operation into four new product lines. Optimize for correctness, tradeoff awareness, and practical execution over politeness. Flag hidden risks, weak assumptions, scalability limits, and operational burden.

CONTEXT — current state (read before anything):
- Read `kdp-pilot/HANDOFF.md`, then `STATE.md`, `series-bible/series-bible.md`, `series-bible/book1-outline.md`, `series-bible/character-charts.md`, `manuscripts/book1-chapter1-sample.md`, `art/art-bible-and-prompts.md`, `template/production-playbook.md`. If the folder is absent, restore it from branch `claude/mg-series-kdp-pilot-q6qsc5` of `cwileya89/Real-estate-photo-pipeline`.
- Where the pilot stands: concept, pen name (Jonah Vesper), series bible, Book 1 outline, back-cover blurb, and a Chapter 1 sample are done. **Size is locked at Option ① (ages 7–9, ~11–12k words, ~12 illustrations). NO art has been generated** (gated to the V5 style-lock + $120/book ceiling). The one open gate is the owner's register verdict on the Chapter 1 sample (① keep vs ② enrich) before the full Book 1 draft.
- Gates still in force: $120 generation-credits/book art ceiling (cut scope, never raise); Day-30 signal gate; Day-90 scale/kill gate (see `template/production-playbook.md`).

PRIMARY OBJECTIVE:
A. **Review and improve the existing *Beastwardens* pilot** (Part A).
B. **Stand up four new product lines** (Part B), each as its own gated workstream, each grounded in **real, currently top-selling/performing books, authors, and formats** — no invented sales figures or rankings; cite sources and dates.

Deliver a short **portfolio recommendation first** (Part C): given finite time and the $-ceiling discipline, which lines to pursue, in what order, and why. Then STOP for owner selection before producing any new line.

---

## PART A — Review & improve the current project
Produce a written review (to `kdp-pilot/review/Ai6-pilot-review.md`) covering:
1. **Does the product match the market?** Re-check the Beastwardens concept/scale against live comps (the shelf is crowded: Wilderlore, Spirit Animals, The Menagerie, Beast Quest, Beastopia, Wings of Fire). Is ages-7–9/~12k still the right call, or is the owner's recurring size doubt a signal to move to Option ②?
2. **Craft pass on what exists:** stress-test Chapter 1 and the outline for sample-conversion strength, chapter-end hooks, reading level (flag grades per chapter), and the Book-2 hook. Propose concrete improvements.
3. **Metadata/branding:** re-verify the 7 keywords and 3 categories against live KDP data; confirm the "Jonah Vesper" author page is claimable; pressure-test the title ("Beast-" shelf crowding).
4. **Pipeline/cost:** validate the $120 art plan with a live credit quote; confirm the production playbook's stage estimates; identify the biggest cost/time risk (likely art consistency).
5. **Resolve or escalate the open gate** (Chapter 1 register). Do not draft all 12 chapters until it's resolved.
Output: a prioritized list of improvements (must-fix vs nice-to-have), each with the specific file/section to change.

---

## PART B — Four new product lines (each grounded in real top-sellers)
For **each** line, before producing anything, deliver a one-page research memo (named sources, dates): 10–15 real top-sellers with theme, format/specs, price, series status, and a stated why-it-sells hypothesis; the KDP categories + keywords it can win; and how/whether it reuses the Beastwardens world, art, or pen name. Then propose a concrete first product. Each line has its own checkpoints and respects all cross-cutting constraints. **Anchor comps below are a starting point — re-verify live.**

### B1 — YouTube Shorts for the production (marketing asset, not a book)
- **What:** short vertical videos (15–40s) that market Vale Studio books and build an evergreen channel; the documented distribution arm of the V10 launch-content brief.
- **Anchor findings (verify):** Highest-performing Shorts formats by median views skew to **Animation (~238k median)** and **Storytime (~71k)** (Returbe, 85k-Shorts study, 2026-11). For kidlit specifically the proven formats are the **child-reaction** video, the **read-aloud to a page-turn cliffhanger**, the **animated character moment**, and the **one-line hook pitch**; read-aloud-over-animation reportedly out-pulls read-aloud-over-stills 3–5× (Animate My Storybook, 2026). Channels: Storyline Online (~1M), Vooks. **Rules:** hook in the first 2 seconds; 15–40s; captions (sound-off viewing); show the cover once; mark **Made for Kids**; since **Oct 1 2026 YouTube favors original** Shorts (no template/compilation farming); one asset → repost to TikTok + Reels; post 6–9pm ET; 2–4/week for a month before judging.
- **Dependency/risk:** the strongest formats need **finished art or animation**, which doesn't exist until Beastwardens V6. Sequence Shorts *after* that book's art, or seed with cover/character-reveal stills. Higgsfield video tools can animate the locked character art. Made-for-Kids disables comments (less engagement signal). Keep kids'-content-safe and COPPA-aware.
- **Success criteria:** a 10-video content plan mapped to real formats, 3 scripted + storyboarded Shorts built from existing book art, a posting/cadence calendar, and a measurement rubric (view-through, swipe, follow).

### B2 — A book series for young adults (YA)
- **What:** a separate series for older readers. **Clarify target first:** true YA is **ages 13–18**; "children's series for young adults" is contradictory, so confirm whether the owner means **upper-middle-grade (10–13)** or **true teen YA**.
- **Anchor findings (verify) + HARD FLAGS:** Top YA/romantasy sellers are **Fourth Wing (Rebecca Yarros)**, **A Court of Thorns and Roses / Throne of Glass / Crescent City (Sarah J. Maas)**, **The Folk of the Air (Holly Black)**, **Once Upon a Broken Heart (Stephanie Garber)**, **The Hunger Games (Collins)**, plus thriller (**A Good Girl's Guide to Murder**-type) and **The Naturals / Inheritance Games (Jennifer Lynn Barnes)**. **Flag 1:** the biggest sellers are **adult-crossover "romantasy" with mature content** — incompatible with a kid-safe imprint and KDP children's guidelines; a clean teen series would compete *against* them without their main hook. **Flag 2:** YA print unit sales are **declining** (down ~20.7% in the first nine months of 2026; SF/F down ~30% — PW/Circana). **Flag 3:** YA is long-form (60–120k words), sparse art — this **breaks the fast/cheap/illustrated loop** entirely and needs a **separate pen name and probably a separate imprint identity**. 
- **Recommendation to put to the owner:** either (a) **clean upper-MG (10–13)** as a natural step up from Beastwardens (keeps it kid-safe and loop-adjacent), or (b) a **deliberately clean teen series** (found-family/adventure/cozy-fantasy, no explicit romance) accepting it won't ride the romantasy wave. Do not default into mature romantasy under a kid imprint.
- **Success criteria:** target-age decision; comp memo; a distinct pen name + positioning; series premise + Book 1 hook + 3-book arc; an honest word-count/cost/cadence re-scope vs. the illustrated loop.

### B3 — Coloring books for younger kids (write AND draw)
- **What:** line-art coloring/activity books for ages ~2–8; strong KDP self-pub category; the **cheapest, fastest adjacent product and a natural cross-sell** (a *Beastwardens* coloring book reusing the locked world/characters as line art).
- **Anchor findings (verify):** Indie winners state **one audience + one activity in the title**; **~100 pages / 50 designs** (median ~103, most 80–110), each design on its own sheet with a blank back; **bold-and-easy** line art for young kids (large shapes, little/no background); price **$6.99–9.99**; **print-only, not KU**, and **do NOT check the KDP "low-content" box** (coloring books aren't low-content; they get Look Inside). Trim commonly **8.5×11** or **8.5×8.5**. Licensed-character books (Bluey, Pokémon, Minecraft, Dog Man) dominate the top list and **can't be copied** — indies win a specific searched theme. Best current indie openings (verify live): **trucks/vehicles, color-by-number for kids, dinosaurs, bold-and-easy "for adults and kids"**; crowded: toddler, unicorns. Comps: Coco Wyo (bold-and-easy), FairyWren Publishing ("Big Book of Colouring… Ages 4+"), Hopscotch Girls ("I Am Confident, Brave & Beautiful").
- **Art/cost note:** line art is cheaper to generate and print than full-color interiors, but 50 consistent designs still needs a quote against a ceiling; print-safe = pure black line on white, no grays, correct bleed/margins. Reusing Beastwardens characters amortizes the style lock.
- **Success criteria:** niche pick with live demand evidence; title/subtitle; 50-design list; trim/page/price spec; a sample of 3 print-ready line-art pages (gated to a cost quote); KDP metadata.

### B4 — "True" kids books with a gentle moral (values picture books / early readers)
- **What:** short picture books (ages ~3–7) that teach one small moral per book — the classic values shelf.
- **Anchor findings (verify):** Dominant comps: **Berenstain Bears** (Stan & Jan Berenstain — 300+ books, ~260M+ sold, one lesson/book, 32 pages, ~$5.99, ages 3–7), **The Rainbow Fish (Marcus Pfister)** (#1 Amazon "Children's Values"), **Pete the Cat** (kindness titles), and voicey modern hits **The Bad Seed / The Cool Bean / The Good Egg (Jory John & Pete Oswald)** and **Strictly No Elephants (Lisa Mantchev)**. **What sells:** one clear value (kindness, honesty, manners, sharing, courage) carried by a loveable recurring character, a light/funny voice (not preachy), **32-page picture-book** format, and series/collectible structure. Parent-buyer wants the lesson; kid wants the character.
- **Format/cost FLAG:** picture books are the **most art-intensive** format — ~**12–16 full-color spreads**, which **blows past the $120 ceiling** at normal per-image cost and is the hardest to keep character-consistent. Mitigate: a **simple, flat, limited-palette style**, a single recurring character (one locked design), reused settings, and a hard cap on unique scenes — or raise the per-book budget deliberately for this line and acknowledge it's not the cheap loop. Could spin a **Beastwardens "little lessons" board-book** off the existing cast to amortize.
- **Success criteria:** a recurring character + value-per-book series concept; comp memo; Book 1 (one moral, ≤~700 words, 32-page layout with per-spread art notes); a costed art plan with an explicit ceiling PASS/FAIL; KDP metadata; pen name decision (reuse Jonah Vesper or a warmer picture-book name).

---

## PART C — Portfolio recommendation (deliver FIRST, then STOP)
Before producing any new line, deliver a one-page recommendation: these are **four different businesses** with different formats, economics, pen names, and risk. Do not launch all at once. Recommend a **sequence** with reasoning, e.g.:
1. **Finish/validate Beastwardens Book 1** (the live pilot) — don't dilute focus before there's a signal.
2. **Coloring book (B3)** as the first add — cheapest, fastest, print-native, and can reuse Beastwardens art/world (highest synergy, lowest risk).
3. **Shorts (B1)** attached to whichever book ships first (marketing, not a standalone bet) — once art exists to animate.
4. **Moral picture books (B4)** only with eyes open on art cost; start with a Beastwardens spin-off to amortize.
5. **YA (B2)** last and only after an explicit target-age + brand-safety decision — it's a different market (declining, mature-skewing) and breaks the illustrated loop.
State what you'd cut if time/credits are tight. Then **STOP for owner selection** of which line(s) to build.

---

## CROSS-CUTTING CONSTRAINTS (apply to every line)
- **Verify every market claim against real, named, dated sources. No invented sales figures or rankings.** Re-verify the anchor comps above (they move).
- **Cost gates:** report generation-credit cost at every art checkpoint; keep the $120/book ceiling unless the owner explicitly re-scopes a line (B4 likely requires this). Quote before any batch.
- **No art generation before an owner-approved style-lock + cost projection** for that line.
- **KDP children's-content guidelines** for all kid lines (no mature content, safe scares only). The **YA line is the one place mature content could appear — keep it clean or carry a separate, clearly non-kid imprint identity, decided with the owner.**
- **Pen name stays separate from AI/Vale/creator branding** in all consumer-facing copy. **AI-content disclosure** to the platform at upload. No trademarked characters; no imitation of a named living illustrator or author's protected style.
- **Each line is gated** — produce a research memo and a plan, STOP for owner approval, then produce; mirror the i5 vertical-checkpoint discipline.
- **Update `kdp-pilot/STATE.md` and the handoff** as lines advance; label the next prompt revision **i7**.

OUTPUT FORMAT: Part A review (markdown file + chat summary); Part B four research memos + first-product plans (markdown files under `kdp-pilot/<line>/`); Part C portfolio recommendation in chat with a clear selection ask. Books in markdown, images as print-safe files (gated), a reusable template update per line.
