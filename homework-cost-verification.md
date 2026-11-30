# Homework Flow & Curriculum Build — Cost Verification & Provider Reconciliation

> **Purpose.** This document lets us *confirm* the costs the estimator shows: the per-session cost of the
> Homework Help (Tier 2) flow (Sections 1–7), and the one-off cost to build the whole KS3 + KS4 curriculum
> (Section 8). It checks every provider unit price against live provider documentation, then shows exactly
> how the largest variable line — **TTS audio** — is counted on the **measured average** narration length,
> how image generation is costed at **one diagram per session** on **Gemini 3.1 Flash Image Light**, and
> explains the **Claude Haiku 5.5** LLM line, including its thinking tokens.
>
> **Bottom line up front:** the unit prices are *correct and current*. Every homework LLM call runs on
> **Claude Haiku 5.5 ($0.10 / 1M input · $0.50 / 1M output)**, so the model is a small line: **$0.009** of a
> **$0.147** blended session (+15% buffer included), about 6%. **Audio (~55%) and the one diagram image
> (~39%)** make up almost all of the cost. Audio is billed on the **MEASURED AVERAGE** narration length
> (Section 2), route-specific, measured across real homework sessions, with 24,000 characters kept as the
> worst-case bound. Homework prices carry a **+15% buffer**. Image generation is a single diagram per session
> on **Gemini 3.1 Flash Image Light (Nano-Banana-Light)** at **$0.05/image** (Section 3). The figures to keep
> validating on a real invoice are the **audio character count** (Section 2) and that **Speechify supports
> the SSML / per-word pronunciation control** the flow relies on.

---

## 1. Provider unit prices — confirmed against documentation

| Service | Model | Published list price | In estimator | Confirmed |
|---|---|---|---|---|
| LLM — every homework call (calculation + prose routes, intake, classification, marking) | **Claude Haiku 5.5** | **$0.10 / 1M input · $0.50 / 1M output** | $0.10 / $0.50 | ✅ matches Anthropic (Nov 2026) |
| Diagram image | **Gemini 3.1 Flash Image Light** (Nano-Banana-Light) | **$0.05 / image** | $0.05 | ✅ matches (Jul 2026) |
| Text-to-speech | **Speechify** | **$8.00 / 1M characters (Pro plan)** | $8 | ✅ matches Speechify (Jul 2026) |
| Safety | omni-moderation | Free | $0 | ✅ |

*The $0.10 / $0.50 rate applies to prompts up to **100K tokens**. Every homework call sends under 2K input
tokens, so the higher long-prompt rate ($0.50 / $2.50) never applies. Haiku 5.5 cached input is $0.01 / 1M
and the Batch API is 50% off; neither discount is modelled.*

> **One route still points at gpt-4.1 in code.** In the tutor engine, intake, classification, the
> calculation build, the 3A explanation, Q&A and marking all run on Haiku 5.5. The build calls (steps,
> parallel, demo, answer key) for **explanation-type** questions still route to gpt-4.1
> (`app/modules/homework/solver.py`). That route is unused while production homework is maths-only. The
> estimator prices it on Haiku 5.5 on the assumption it moves before non-maths homework launches. Left on
> gpt-4.1, an explanation session would cost **~$0.04 more** than shown here.

**The +15% safety buffer (homework).** Every homework price above is multiplied by **1.15** inside the
estimator before any figure is shown, as an internal margin for retries, prompt drift and future price moves.
So the effective rates the estimator charges against are: Claude Haiku 5.5 **$0.115 / $0.575** per 1M,
Gemini **$0.0575** per image, Speechify **$9.20** per 1M characters. Throughout, we show **both** columns:
*"list"* (the provider's published price, for reconciliation) and *"+15%"* (what the estimator displays).
The one-off **curriculum build** (Section 8) is costed separately.

---

## 2. Text-to-speech (Speechify) — billed on the MEASURED AVERAGE narration length

Speechify bills **per character** sent to synthesis. The estimator costs audio on the **measured** characters
the homework flow actually sends to TTS across real sessions (`homework_tts_char_count.py`, 6 sessions), not
on the conservative **24,000-char maximum**. It is also **route-specific**: prose *explanation* sessions
narrate 2–4× longer than *calculation* sessions, so the blended figure follows the calculation / explanation
mix.

| Route (what the question needs) | Measured avg TTS chars / session | % of the 24,000 ceiling | n |
|---|---|---|---|
| **Calculation route** (Maths / Physics / Chemistry sums) | **4,758** | 20% | 3 |
| **Explanation route** (English, Biology prose) | **12,611** | 53% | 3 |
| **Blended average (50/50 default)** | **8,685** | 36% | 6 |

**Cost of the blended 8,685-char average:** list `8,685 ÷ 1,000,000 × $8` = **$0.0695** · +15% = **$0.0799**.
Per route: calculation `4,758 × $8/1M` = **$0.0381** list / **$0.0438** (+15%); explanation
`12,611 × $8/1M` = **$0.1009** list / **$0.1160** (+15%).

> **Re-measure on Haiku 5.5.** These character counts were measured on sessions run before the switch to
> Haiku 5.5. The narrated text is written by the LLM, so a different model can change its length. Audio is
> now the largest line in a session, so this is the figure most worth re-checking.

The 24,000-char maximum remains a safe worst-case bound, but the measured average is ~**2.8× lower**, so it is
the realistic figure for a blended forecast. Speechify gets cheaper as monthly character volume grows, so a
real audio invoice can come in lower than the Pro-plan rate:

| Speechify tier | $ / 1M characters | Cost of the 8,685-char avg session |
|---|---|---|
| Starter | $10.00 | $0.087 |
| **Pro (what we estimate on)** | **$8.00** | **$0.069** |
| Scale | $6.00 | $0.052 |
| Enterprise | Volume discount | lower |

> **Check Speechify's SSML support and billing.** The homework flow relies on SSML / intermediate-representation
> markup and per-word `/IPA/` pronunciation control (equation read-out, phoneme overrides). Confirm Speechify
> supports this control **and** how it counts characters for billing (whether SSML tags are charged), since
> that changes the effective rate.

---

## 3. Image generation (Gemini 3.1 Flash Image Light) — one diagram per session

Homework Help generates **exactly one diagram image per session**, regardless of walkthrough depth or how
the question arrived. This is homework-only behaviour: a single supporting diagram is produced for the
session and reused across the walkthrough steps rather than re-generated at each phase.

```
images / session = 1   (fixed — one diagram per session)
```

Because it doesn't scale with walkthrough depth, this line is flat. The image runs on **Gemini 3.1 Flash
Image Light (Nano-Banana-Light)**, priced at **$0.05**:

| Images / session | Cost (list @ $0.05) | Cost (+15%) |
|---|---|---|
| **1 (fixed)** | **$0.05** | **$0.0575** |

> **Now the second-largest line in a session.** At one image, generation is **$0.05 list / $0.0575
> buffered**: about half of a calculation session and ~39% of a blended one, now that the LLM line is small.
> If in future the flow needs more than one diagram per session, raise the image assumption in the
> estimator and this line scales linearly.

---

## 4. Claude Haiku 5.5 — calculation (reasoning) route: tokens and cost

The calculation route covers **calculation / derivation** questions (Maths, Physics, Chemistry,
computational Science). The build pipeline is five LLM calls (steps A · parallel B · demo C · 3A
explanation · answer key D). A→B→C can regenerate on a self-check failure, so they carry a retry factor
(default **1.15×**).

The token counts below are **estimates, not yet measured on Haiku 5.5**. Output tokens are set to **include**
thinking tokens: Haiku 5.5 thinks before it answers (adaptive thinking, on by default) and bills that
thinking at the output rate. The counts sit near the output-token budgets in `solver.py` (close to worst
case), which keeps the estimate conservative. Re-tune them once real Haiku sessions are billed (see
Section 4.3).

### 4.1 Per-call token assumptions (calculation route)

| Call | Input tok | Output tok | Runs / session | Haiku cost (list) |
|---|---|---|---|---|
| A · Solution steps | 700 | 3,000 | 1.15 | $0.0018 |
| B · Parallel question | 800 | 2,500 | 1.15 | $0.0015 |
| C · Parallel demo (worked) | 900 | 3,000 | 1.15 | $0.0018 |
| 3A · Explanation | 600 | 2,200 | 1.00 | $0.0012 |
| D · Private answer key | 900 | 3,000 | 1.00 | $0.0016 |
| Validate attempt | 700 | 1,500 | 3.00 | $0.0025 |
| Follow-up Q&A | 800 | 1,500 | 1.00 | $0.0008 |
| **Calculation-route subtotal** | **~7,160** | **~20,975** | | **$0.0112** |

Plus the fixed intake/classify calls that run in **every** session (image extract + analyze + match), also
on Haiku 5.5: **$0.0007**.

### 4.2 Per-session Haiku 5.5 cost (the math)

```
Haiku input :  7,160 tok ÷ 1,000,000 × $0.10 = $0.0007
Haiku output: 20,975 tok ÷ 1,000,000 × $0.50 = $0.0105
Haiku total (list)                            = $0.0112  →  +15% = $0.0129
```

### 4.3 Thinking-token variance

**The unit price is right ($0.10 / $0.50); the residual risk is the token count.** Haiku 5.5 bills its
*thinking* tokens at the **output** rate, and a single answer can use several thousand of them. Our model
already assumes ~21,000 output tokens for a whole calculation session (near the high end), but if Haiku
thinks *harder*, cost scales. At **$0.50 / 1M output**, even a 3× jump in thinking adds only ~**$0.021**
list per calculation session. This table shows a full **calculation** session (Haiku LLM + intake/classify +
the measured-average calc audio $0.038 on Speechify + the one-image $0.05 line) as thinking load rises:

| Thinking load | Output tok / session | Calc session (list) | Calc session (+15%) |
|---|---|---|---|
| **As modelled** | ~21,000 | $0.100 | **$0.115** |
| 1.5× harder | ~31,500 | $0.105 | $0.121 |
| 2× harder | ~42,000 | $0.110 | $0.127 |
| 3× harder | ~63,000 | $0.121 | $0.139 |

> The output-token counts are **editable** in the estimator's *Advanced assumptions*. Tune them to a sample
> of real billed sessions and the estimate tracks reality. Haiku's effort setting also controls how much it
> thinks: the tutor engine sets it per stage (`HOMEWORK_*_REASONING_EFFORT`), and lower effort means fewer
> output tokens.

---

## 5. Full homework-session confirmation table

Per-session cost by service, with **audio at the measured average** (route-specific) and **one real-time
image**. Both **calculation** and **explanation** sessions use Claude Haiku 5.5; the LLM column includes the
intake/classify calls. The **blended** row is the estimator default (50/50, image intake, audio on).

| Session type | Claude Haiku 5.5 (LLM) | Gemini image (×1) | Speechify audio (avg) | **Total (list)** | **Total (+15%)** |
|---|---|---|---|---|---|
| Calculation | $0.012 | $0.050 | $0.038 | **$0.100** | **$0.115** |
| Explanation | $0.004 | $0.050 | $0.101 | **$0.155** | **$0.178** |
| **Blended (default)** | $0.008 | $0.050 | $0.069 | **$0.127** | **$0.147** |

Every number is reproducible from Sections 2–4 with the published unit prices. That is the confirmation:
**provider price × quantity = the estimator's figure.** With every LLM call on Haiku 5.5, the model is now a
**minor line** (~3–12% of a session). **Audio** is the largest line (~38% of a calculation session, ~65% of an
explanation session) and the **one image** is next (~32–50%). This is why an explanation session, which
narrates more, now costs more than a calculation session even though it thinks less. Audio is a measured
line, not a worst-case ceiling.

---

## 6. Scaling to volume (monthly / yearly)

Using the **blended buffered** cost of **$0.147** per session, scaled by each preset's monthly session
count (the *range* uses the calculation-only and explanation-only bounds, $0.115 → $0.178):

| Preset | Students × questions | Sessions / month | Monthly (blended) | Yearly (blended) | Monthly range |
|---|---|---|---|---|---|
| **Reset to defaults** | 200 × 10 | 2,000 | **$293** | **$3,518** | $230 – $356 |
| **Light usage** | 300 × 20 | 6,000 | **$879** | **$10,554** | $690 – $1,069 |
| **Heavy usage** | 600 × 40 | 24,000 | **$3,518** | **$42,215** | $2,758 – $4,278 |

*Monthly figures use the blended-default per-session cost, matching what the estimator displays. With every
LLM call on Haiku 5.5, the biggest levers are **audio** (the explanation / calculation mix, since prose sessions narrate 2–4× more,
and Speechify's **plan tier**: $10 Starter → $8 Pro → $6 Scale → enterprise volume discount) and the
**diagram image**. The Haiku thinking-token count (Section 4.3) is a minor lever.*

---

## 7. Reconciliation summary (homework)

1. **Unit prices are correct and current.** Claude Haiku 5.5 at **$0.10 / $0.50** per 1M tokens (verified
   November 2026) for every homework LLM call. Gemini 3.1 Flash Image Light at $0.05/image and Speechify at
   **$8 per 1M characters (Pro plan)**, both as verified July 2026.
2. **The LLM line is small.** It is $0.009 buffered per blended session (~6%). The calculation route alone
   is $0.0112 list / $0.0129 buffered. A blended session is **$0.147**.
3. **Audio is a measured-average line, route-specific.** Calculation ~4,758 chars, explanation
   ~12,611 chars, blended ~8,685 chars ≈ $0.069 list / $0.080 buffered on Speechify Pro ($8), measured across
   6 real sessions. The 24,000-char maximum remains a safe worst-case bound (~2.8× higher). Audio is the
   **largest** line in a session.
4. **Image generation is a single diagram per session.** One **Gemini 3.1 Flash Image Light
   (Nano-Banana-Light)** image at **$0.05 list / $0.0575 buffered**, the second-largest line.
5. **Homework carries a +15% buffer**, so the estimate stays deliberately conservative.
6. **Validate three things on real usage:** (a) the **average narrated characters** per session vs. the
   measured 4,758 / 12,611 / 8,685 figures, the largest line, measured before the switch to Haiku; (b) Haiku
   5.5's thinking-token count (Section 4.3), a minor line since output bills at $0.50; and (c) that
   **Speechify supports the SSML / per-word pronunciation control** the flow relies on, and how it counts
   characters for billing.

### Recommended checks before committing to a budget
- Confirm the **average narrated characters** per session (per route) on Haiku 5.5, against a larger sample than 6.
- Pull the **actual Haiku 5.5 output-token count** (thinking included) from a dozen real calculation sessions
  vs. the ~21,000/session estimate (cheap at $0.50/1M either way).
- Confirm **Speechify feature parity** (SSML / phoneme control) and how it counts characters for billing, then
  decide the **plan tier** (Starter $10 → Pro $8 → Scale $6 → enterprise volume discount).
- Before non-maths homework launches, move the explanation-route build calls in `solver.py` off gpt-4.1, or
  add ~$0.04 per explanation session to this estimate.

---

## 8. Full curriculum build — one-off content generation (separate from homework)

This is **not** a per-homework-session cost. It is the **one-off** cost to generate every lesson across the
KS3 + KS4 curriculum, costed on **gpt-4.1** (the most expensive content model).

### 8.1 Basis

Each lesson includes its script, narration audio, helpers, and **~30 whiteboard images**. The images run on
**Gemini 3.1 Flash Image** at **~$1.05 per lesson** (source: *General Cost Estimation Document
(Updated).pdf*). The per-subject figures are below.

### 8.2 Per key stage

**Key Stage 3**

| Subject | Units | Lessons | Cost |
|---|---|---|---|
| Mathematics | 6 | 57 | $278.7 – $333.1 |
| English | 8 | 27 | $132.0 – $157.8 |
| Physics | 7 | 43 | $210.3 – $251.3 |
| Chemistry | 8 | 32 | $156.5 – $187.0 |
| Biology | 6 | 38 | $185.8 – $222.1 |
| **Total** | **35** | **197** | **$963.3 – $1,151.3** |

**Key Stage 4**

| Subject | Units | Lessons | Cost |
|---|---|---|---|
| Mathematics | 6 | 74 | $361.9 – $432.5 |
| English | 11 | 38 | $185.8 – $222.1 |
| Physics | 7 | 34 | $166.3 – $198.7 |
| Chemistry | 10 | 49 | $239.6 – $286.4 |
| Biology | — | — | — |
| **Total** | **34** | **195** | **$953.5 – $1,139.6** |

### 8.3 Whole curriculum

| Whole curriculum (KS3 + KS4) | Units | Lessons | Cost |
|---|---|---|---|
| **Combined** | **69** | **392** | **$1,916.9 – $2,290.9** |

*Biology KS4 was not in the source curriculum count, so it is left blank rather than estimated. The combined total is the sum of the two Key-Stage totals.*

---

## 9. Live lesson session — why the LLM call count runs 16 to 24

The live lesson cost is not a flat per-minute rate. It is driven almost entirely by **how many LLM calls the
check-in questions trigger**, so the call count is derived here rather than assumed.

### 9.1 Lesson shape

A lesson is **4 segments × 6 chunks = 24 chunks**. Chunks are narration; they do not each carry a question.
`_apply_segment_checkin_rhythm` (`app/modules/content_generator.py`) marks exactly **two pause points per
segment** — one mid-segment (chunk index 2, 3 or 4, chosen at random) and one on the last chunk — each asking
**one question**.

| | Per segment | Per lesson |
|---|---|---|
| Chunks | 6 | 24 |
| Check-in pause points | 2 | 8 |
| **Questions asked** | **2** | **8** |

Worked examples and the quiz are excluded: they are served from cache and make no live call, and their text is
not spoken live, so they contribute neither LLM tokens nor TTS characters.

### 9.2 The three calls behind one question

Each check-in is generated fresh at lesson time — nothing is read from the pre-built `QuestionBank`, which
serves the practice quiz and the pre/post assessment instead. All three calls route through
`POST /lessons/{id}/ask-question`.

| Call | Fires | Capped? |
|---|---|---|
| 1. Generate the question | **Always** — written against the chunk (or the whole segment, on the last chunk) | — |
| 2. Spoken feedback | **Always** — the prompt branches on correct/incorrect, so a right answer still costs a call | — |
| 3. Re-explain the concept | **Only after a wrong answer** | **Max 1 per question**; the lesson then auto-advances |

**Floor = 8 × 2 = 16 calls. Ceiling = 8 × 3 = 24 calls.**

### 9.3 Why 24 is reachable, and why nothing exceeds it

The floor of 16 assumes a student answers **all eight check-ins correctly, first time**. That is the best case,
not the typical one. Four things push a real session toward the ceiling:

1. **Two-option multiple choice.** Check-ins offer exactly 2 options, so a student who is guessing is wrong
   about **half** the time. Blind guessing alone lands on ~4 re-explanations — **20 calls** — which makes 20,
   not 16, the statistically neutral midpoint.
2. **This tier assumes no prior knowledge.** The Foundation script is written for students starting from
   zero, which is precisely the cohort most likely to miss a check-in. The content tier and the wrong-answer
   rate are correlated, so this tier skews to the upper half of the range.
3. **&ldquo;Explain again&rdquo; is one tap and free to the student.** It is the only route to hearing the idea a
   second time, so when it is offered it is usually taken. Offered ≈ taken, in practice.
4. **Wrong answers cost more on both sides.** The re-explain is the largest prompt of the three (~4,700
   characters in) and produces the longest spoken reply (~700 characters), so each one adds LLM *and* voice
   cost together.

The ceiling holds at 24 because the re-explain is capped at one per question in code — a second attempt is
never offered, and the lesson advances as soon as the single re-explanation finishes speaking. The only way
past 24 is the free-text answer path, which inserts an extra on-topic validation call; multiple choice is the
default and free-text is not used for check-ins.

### 9.4 Cost across the range

Prompt sizes are measured from the actual prompt builders, including the backend system prompt and wrapper
added to every call. Narration audio is pre-generated and cached, so the voice line covers only text composed
live — the question, the feedback, and any re-explanation. Costs include the +15% buffer.

| Scenario | Live calls | Tokens in | Tokens out | LLM (Claude Haiku 5.5) | Voice chars | Voice (Speechify) | **Total / student** |
|---|---|---|---|---|---|---|---|
| Every check-in correct | 16 | 13,662 | 800 | $0.002 | 3,200 | $0.029 | **$0.031** |
| **Half wrong — planning case** | **20** | **18,371** | **1,500** | **$0.003** | **6,000** | **$0.055** | **≈ $0.058** |
| Every check-in wrong | 24 | 23,080 | 2,200 | $0.004 | 8,800 | $0.081 | **$0.085** |

**Budget on ~$0.058 per student per lesson; size headroom for ~$0.085.**

*The live-lesson LLM line is costed on **Claude Haiku 5.5 ($0.10 / $0.50)**, with voice on **Speechify Pro
($8/1M)**. The check-in calls are short and output-light, so the LLM line is only $0.003 in the planning case
and voice is ~95% of the per-student cost. The live voice character count and the Speechify plan tier are the
only real levers here.*

---

### Sources
- Anthropic Claude Haiku 5.5 API pricing ($0.10 / $0.50 per 1M tokens for prompts up to 100K tokens; $0.50 /
  $2.50 above; cache reads $0.01 / 1M; Batch API 50% off; thinking tokens billed at the output rate), verified
  November 2026: <https://platform.claude.com/docs/en/about-claude/pricing>
- Speechify TTS API pricing (Pro plan $8 / 1M characters; Starter $10, Scale $6, enterprise volume discount):
  <https://speechify.ai/pricing> · <https://speechify.com/blog/best-text-to-speech-api-voice-quality-price/>
- Measured TTS characters: `homework_tts_summary.pdf` / `homework_tts_char_count.py` (6 sessions, 2026-07-10).
- Curriculum build figures: `General Cost Estimation Document (Updated).pdf` (per-lesson gpt-4.1 with Gemini 3.1
  Flash Image).

*Figures are grounded in the estimator's editable token / character / image assumptions; tune those to your
real provider contracts and billed usage.*
