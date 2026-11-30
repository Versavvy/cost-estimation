# Homework Flow — Cost Estimator

`index.html` is a single, self-contained, interactive cost model for the
**ClevStudy Homework Help (Tier 2)** flow, plus summary figures for **live lesson sessions** and the
one-off **KS3 + KS4 curriculum build**. Open it in any browser — no server, build step, or internet
connection required. All CSS/JS is inline.

## Deploying

This is a pure static site (one HTML file, no dependencies, no build). To deploy, serve this
folder on any static host — the tool loads at `/` because the file is named `index.html`:

- **Drag-and-drop:** zip this folder and drop it on Netlify / Vercel / Cloudflare Pages.
- **Azure Static Web Apps / GitHub Pages:** point the app at this folder (app location = `/`).
- **Local check:** `python -m http.server 8080` in this folder, then open `http://localhost:8080`.

Files in this folder:
- `index.html` — the interactive estimator (the deployable app)
- `homework-cost-verification.md` / `.pdf` — reconciles every figure the estimator shows against published provider prices
- `homework-cost-estimator-EXPLAINED.md` / `.pdf` — plain-English guide to every section
- `General Cost Estimation Document (Updated).pdf` — source figures for the curriculum build
- `README.md` — this file
- `build_pdf.py` / `build_verification_pdf.py` — regenerate the two PDFs from their markdown (see bottom)

## What it models

Every homework cost driver is mapped to the actual code in the tutor engine's `app/modules/homework/`.
Every homework LLM call runs on **Claude Haiku 5.5** (`anthropic/claude-haiku-5.5`, routed via OpenRouter).

| Phase | Code | Service | Per session |
|-------|------|---------|-------------|
| **Intake** | `extractor.py` | Claude Haiku 5.5 (`HOMEWORK_INTAKE_MODEL`) — vision for image / scanned PDF; text cleanup for PDF/docx | 1 call **only for uploads** — typed text = 0 |
| **Classify & gate** | `analyzer.py` | Claude Haiku 5.5 (`HOMEWORK_INTAKE_MODEL`) | `analyze_question` + `match_lesson` (the safety/scope gate rides on the analyze call); `omni-moderation-latest` is **free** |
| **Build walkthrough** | `solver.py` `build()` | Claude Haiku 5.5 (`REASONING_MODEL`) for calculation questions; the 3A explanation uses `HOMEWORK_TUTOR_MODEL` (also Haiku) | 5 calls: steps (A) · parallel (B) · demo (C) · 3A explanation · answer key (D). A→B→C scale by a retry factor |
| **Interaction** | `validator.py` / `homework.py` | Claude Haiku 5.5 (`MARKING_MODEL` for attempts, `HOMEWORK_TUTOR_MODEL` for Q&A) | 1 call per typed attempt + 1 per follow-up “ask” |
| **Visuals** | `visual_assets/illustration_providers.py` | Gemini 3.1 Flash Image Light (Nano-Banana-Light) | **1 image every session** (fixed, regardless of input or depth) |
| **Audio** | `media.py` | Speechify (per character) | 3A + every solution & demo step + intros/completion + feedback + Q&A |

> **One route still points at gpt-4.1 in code.** In `solver.py`, the build calls for **explanation-type**
> questions (English, Biology prose, History) still return gpt-4.1 (`CLOSED_SOURCE_CONTENT_MODEL`). That route
> is unused while production homework is maths-only, and the estimator prices it on Haiku 5.5. If non-maths
> homework launches before it moves, an explanation session costs **~$0.04 more** than shown.

## Adjustable parameters

**Executive summary (top):** number of students and questions per student per month. These drive the
monthly / yearly totals; they don't change the per-session cost.

**Live sliders (left column):**
- Users and sessions per user, and the calculation-vs-explanation split. The split sets which output-token
  profile and which measured audio length apply. Both routes are priced on Haiku 5.5.
- How the question arrives: one input method (typed / photo / document), or a mix across sessions.
- Build retry factor (A→B→C can regenerate on a failed self-check).
- Attempts per session and follow-up questions per session.
- Audio toggle, plus the **measured average** characters per session for the calculation route (4,758)
  and the explanation route (12,611).
- *Shown for reference only (no effect on the total):* the share of uploads containing a diagram (one
  image is generated every session regardless) and average solution steps (audio is costed on measured
  characters, not per step).

**Advanced assumptions (collapsible):**
- Unit prices for Claude Haiku 5.5 (calculation route, and prose & intake — two cells at the same price
  so either route can be repriced alone), Gemini image, Speechify TTS — **edit to match your contracts**.
- Per-call input/output token counts for all 11 call types. Calculation-route output figures sit near the
  output-token budgets in `solver.py` because Haiku's thinking tokens are billed as output.
- Every price is multiplied by a hidden **+15% safety buffer** (`PRICE_BUFFER`) before any figure is shown;
  the inputs still display published list prices.

## Outputs

- Blended **cost per session**, **per month**, **per year** (default: $0.147 / session, $293 / month)
- Separate **calculation-session** vs **explanation-session** cost cards
- **By-service** bar breakdown (Haiku 5.5 calculation route / Haiku 5.5 prose & intake / Speechify / Gemini / moderation)
- **By-phase** table (Intake / Classify & gate / Build / Interaction / Visuals / Audio) with $/session, $/month, %
- **Live lesson session** cost per student: 16–24 live LLM calls on Claude Haiku 5.5 plus Speechify voice,
  ≈ **$0.058** in the planning case (range $0.031–$0.085). This is a fixed figure, not driven by the dials.
- **Full curriculum build** (one-off, KS3 + KS4, costed on gpt-4.1 with ~30 images per lesson):
  **$1,916.9 – $2,290.9**, copied from the *General Cost Estimation Document (Updated)*.
- **Summary** combining one homework session with one live lesson session, plus its own projection dials
  (students, lessons and homework per month, months).

## Default prices — verified against published pricing

These defaults were checked against the providers' published pricing pages, **not** guessed.
They are list prices — your negotiated/volume rate may be lower, so still tune them:
- **Claude Haiku 5.5: $0.10 / 1M input, $0.50 / 1M output** for prompts up to 100K tokens (every homework
  call is far below that; longer prompts are $0.50 / $2.50). Cache reads $0.01 / 1M, Batch API 50% off;
  neither is modelled. Verified November 2026 — [source](https://platform.claude.com/docs/en/about-claude/pricing)
- Gemini 3.1 Flash Image Light (Nano-Banana-Light): **$0.05 / image** (verified July 2026) — [source](https://ai.google.dev/gemini-api/docs/pricing)
- Speechify: **$8 / 1M characters** on the Pro plan; $10 Starter, $6 Scale, enterprise volume discount
  (verified July 2026) — [source](https://speechify.ai/pricing)
- omni-moderation: **free**

Tune the unit prices in *Advanced assumptions* before trusting any total.

## Caveats

- It's an estimate, not billing. `homework-cost-verification.md` shows every figure rebuilt from unit
  price × quantity.
- **Audio is the largest line** (~55% of a blended session), so the measured character counts matter most.
  They were measured on 6 sessions before the switch to Haiku; re-measure on Haiku.
- The per-call token counts are estimates, not yet measured on Haiku 5.5. Haiku thinks by default and bills
  that thinking as output, so verify against real usage. At $0.50 / 1M output this is a minor line.
- Caching (audio clips cache on a content hash; identical text is not re-synthesised) is **not**
  modelled — real audio cost will be lower than the per-session figure on repeat content.
- `build()` retries beyond the bounded self-check, occasional truncation re-tries, and the rare
  scope-strip path are approximated by the single retry factor.

## Regenerating the PDFs

Both PDFs are built from their markdown. After editing a `.md`, run the matching script:

```powershell
python -m pip install markdown   # one-time
python build_pdf.py               # homework-cost-estimator-EXPLAINED.md -> .pdf
python build_verification_pdf.py  # homework-cost-verification.md -> .pdf
```

Each renders the markdown to styled HTML and prints it to PDF with headless Edge/Chrome (whichever
is installed) — no external services.
