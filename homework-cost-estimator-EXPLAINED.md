# Homework Cost Estimator — Explained in Plain English

This is a friendly walkthrough of the cost estimator tool. No jargon. If you only read one
thing, read **"The big idea"** below, then dip into whichever section you're curious about.

---

## The big idea

Every time a student uses **Homework Help**, your app quietly pays a few different companies for
the work behind the scenes — a bit like a restaurant paying for ingredients every time it serves
a meal.

The estimator answers one question:

> **"On average, how much does one homework session cost me — and what does that add up to per month?"**

You change the dials (how many students, what kind of questions, etc.), and it instantly
recalculates the bill. With the default settings, one session costs about **$0.147** and 200 students
asking 10 questions each costs about **$293 a month**.

There is **no real money being spent** by this tool. It's a calculator, like a mortgage estimator.

---

## The Executive Summary (top of the tool) — for management & stakeholders

The blue panel at the very top is the **only part most people need**. It has no technical jargon.

**Two dials:**

- **How many students use it** — distinct students in a month.
- **Questions each student asks** — how many homework questions an average student brings per month.

You can type a number or drag the slider. These two are the same as the detailed "Users & volume"
sliders lower down — move either place and both update together.

**Four headline cards:**

- **Average cost per session** — the average price of one student taking one question through the
  whole flow. This is *the* number to remember.
- **Average cost per month** — the whole monthly bill for all your students.
- **Average sessions per user** — questions per student per month (the second dial).
- **Total / year** — the monthly bill, annualised.

**"Show cost breakdown by service"** opens four small cards showing what each part of one session costs:

| Card | What it means |
|------|---------------|
| **Reasoning model** | Claude Haiku 5.5 reading, working out and explaining the question. |
| **Text-to-speech (audio)** | Speechify reading the walkthrough aloud. |
| **Diagram generation** | The one diagram image drawn for every session. |
| **Safety check** | Screens every question before it runs. **Free.** |

Everything under this panel (the toolbar, Sections 1–5, Advanced assumptions) simply lets you refine
the assumptions behind these headline numbers.

---

## Who gets paid, and for what

Think of it as **four suppliers**. Each does one job:

| Supplier | Plain-English job | When it costs money |
|----------|-------------------|---------------------|
| **Claude Haiku 5.5** | The "brain." Reads uploaded photos, works out what the question is, solves the practice question step by step, writes the explanations, and checks the student's answers. | Every session. Maths/science questions make it think harder, so they use a little more of it — but it is cheap either way. |
| **Gemini Flash Image Light** | The "artist." Draws one diagram to go with the walkthrough. | Every session — exactly **one** picture each time. |
| **Speechify** | The "voice actor." Reads everything out loud. | Whenever audio is switched on. Charged per character (per letter spoken). |
| **Moderation** | The "safety guard." Checks the question isn't inappropriate. | **Free.** Always runs, never costs anything. |

The colour-coded dots in the tool match these suppliers: **orange and blue** are both Claude Haiku 5.5
(orange for calculation questions, blue for reading, sorting and explanation questions), **green** is
Gemini, **pink** is Speechify, and **grey** is the free safety guard.

---

## What happens in ONE session (the story)

Imagine a student named Ade opens Homework Help. Here's the journey the tool is pricing,
step by step:

1. **Ade gives the question** — either *types it* (free) or *uploads a photo/PDF*.
   If it's an upload, **Claude Haiku 5.5** has to "read" it first. That costs a tiny amount.

2. **The app figures out what the question is** — what subject, is it safe, is it a real
   homework question, and which lesson it relates to. This is **Claude Haiku 5.5** doing two quick
   checks, plus the **free** safety guard.

3. **The app builds the walkthrough** — this is the main event. It does **5 pieces of work**:
   - works out the *method* (the steps),
   - invents a *similar practice question* (so it never just hands Ade the answer — that's the law),
   - *solves that practice question* fully as a demo,
   - writes a *plain-English explanation* of what Ade's question is asking,
   - and quietly works out the *answer key* so it can mark Ade's attempts.

   **Claude Haiku 5.5** does all five. On a **calculation** question it thinks harder before
   answering, which uses a little more of it.

4. **Ade has a go** — every time Ade types an answer, the app checks it (one small charge).
   Every time Ade asks a follow-up question, the app answers it (another small charge).

5. **The artist (Gemini) draws one diagram** for the session.

6. **Everything gets read aloud** by **Speechify** (if audio is on).

That whole journey is **one session**. The big number at the top of the tool is the average
cost of that journey.

---

## The dials, explained one by one

Click **"Show detailed breakdown"** to see Sections 1–5.

### Section 1 — Users & volume

- **Active users / month** — how many distinct students use Homework Help in a month.
- **Sessions per user / month** — how many questions an average student brings. One *session* =
  one student taking one question through the whole flow (upload → walkthrough → complete).
- **Total sessions / month** (shown, not a slider) — the two multiplied together. This is the real
  volume driver: more users *or* more sessions each = a bigger monthly bill. (Neither changes the
  *per-session* cost — that's set by the dials further down.)

- **Calculation questions (%)** — out of all questions, how many are "work-it-out" maths/science
  problems versus "explain/write" essay ones.
  - Both kinds are handled by **Claude Haiku 5.5**.
  - Calculation questions make it think harder, but they are read aloud for **much less time**.
  - Explanation questions are read aloud **2–3× longer**, and the voice costs more than the thinking.
  - So **slide this up and the cost goes down slightly**: a calculation session is about $0.115,
    an explanation session about $0.178.

### Section 2 — How the question arrives

A student only ever uses **one** way to give their question per session, so by default you just
**pick one** from a short list (like ticking a box):

- **Typed text** — the student types it in. **Cheapest**, because nothing has to "read" an upload.
- **Photo / image** — the student snaps a picture. Costs a tiny bit extra to "read" it.
- **PDF / Word** — the student uploads a document. Same idea, slightly cheaper than a photo.

Whatever you pick is treated as *the* method for the session you're pricing.

- **"Model a mix across sessions" switch** — flip this on only if you want to be realistic about a
  *whole month* where different students use different methods. It swaps the single choice for three
  percentage sliders (e.g. 60% type, 30% photo, 10% document). The tool blends them and, if they
  don't add to 100%, quietly adjusts — nothing breaks. Leave it **off** for the simple "one session,
  one method" view.

- **"Does it contain a diagram?"** — kept for reference only. One diagram is drawn for **every**
  session whatever was uploaded, so this slider doesn't change the cost.

### Section 3 — Walkthrough depth

- **Average solution steps** — how many steps a typical walkthrough breaks into. Shown for reference;
  audio is priced on the measured length of real sessions (Section 5), so this doesn't change the cost.

- **Build retry factor** — sometimes the app's first attempt at a walkthrough isn't good enough
  and it tries again. This dial says *how often* that happens, on average:
  - **1.0×** = it always nails it first time (cheapest),
  - **2.0×** = it always has to redo it (most expensive),
  - **1.15×** (the default) = it occasionally retries.

  Think of it as "how many do-overs the kitchen needs on average."

### Section 4 — Interaction

- **Attempts / session** — how many times the student types an answer to be checked. Each check
  is one small charge.
- **Follow-up questions / session** — how many times the student asks something mid-way
  ("why did we do that?"). Each answer is one small charge.

  More back-and-forth = more helpful for the student, but a bit more cost.

### Section 5 — Audio (the voice)

- **Generate audio (on/off switch)** — turn the voice on or off. Off = the **Speechify** cost
  drops to zero.

- The two sliders below it set **how much gets spoken** per session, measured in *characters* (letters).
  The defaults were measured from real homework sessions:
  - **Calculation chars / session** — about **4,758** characters for a maths/science question.
  - **Explanation chars / session** — about **12,611** characters for an essay-type question.

  Because Speechify charges *per letter*, more talking = more cost. The note under the sliders
  shows the blended number of letters spoken per session for your current mix.

---

## Reading the results (right-hand side)

- **One session · 1 user, 1 question** — what a single trip through the flow costs.
- **Per user / month** — that single-session cost multiplied by the "sessions per user" slider, i.e.
  what one student costs you over a whole month.

- **Calculation session vs Explanation session** — two example price tags side by side. The
  explanation session is usually the dearer one, because it is read aloud for longer.

- **Cost per session by service** — coloured bars showing which supplier eats the most of your
  money. Usually the biggest bars are **Speechify** (talking) and **Gemini** (the diagram); Claude
  Haiku 5.5 is a small slice.

- **Cost per session by phase** — a table showing where the money goes across the *journey*
  (reading the upload, sorting the question, building the walkthrough, interaction, drawing,
  audio). Handy for spotting "oh, audio is half my cost" type insights.

---

## Live lesson session (Part 2)

This block prices something different: a student working through an **already-built lesson** with
the live tutor. Each lesson pauses for **8 quick check-in questions**. For each one the app writes
the question, gives spoken feedback on the answer, and — only after a wrong answer — explains the idea
again. That's **16 to 24** small Claude Haiku 5.5 calls per lesson, plus Speechify reading the replies.

- Every answer right: about **$0.031** per student.
- Half wrong (the planning case): about **$0.058** per student.
- Every answer wrong: about **$0.085** per student.

Almost all of this (~95%) is the voice. The lesson narration itself is recorded in advance, so only
the live replies cost money. These are fixed figures — the dials above don't change them.

---

## Full curriculum build — the one-off cost

Further down there is a **separate** block for the **one-time cost** to *build the lesson content* in
the first place — writing each lesson's script, recording its audio, drawing its ~30 whiteboard images,
and the small helper calls. You pay it once per lesson when the content is generated, not every time a
student opens it. It is costed on **gpt-4.1**, the most expensive content model, so it errs high.

| Key Stage 3 | Units | Lessons | Cost |
|-------------|-------|---------|------|
| Mathematics | 6 | 57 | $278.7 – $333.1 |
| English | 8 | 27 | $132.0 – $157.8 |
| Physics | 7 | 43 | $210.3 – $251.3 |
| Chemistry | 8 | 32 | $156.5 – $187.0 |
| Biology | 6 | 38 | $185.8 – $222.1 |
| **Total** | **35** | **197** | **$963.3 – $1,151.3** |

| Key Stage 4 | Units | Lessons | Cost |
|-------------|-------|---------|------|
| Mathematics | 6 | 74 | $361.9 – $432.5 |
| English | 11 | 38 | $185.8 – $222.1 |
| Physics | 7 | 34 | $166.3 – $198.7 |
| Chemistry | 10 | 49 | $239.6 – $286.4 |
| Biology | — | — | — |
| **Total** | **34** | **195** | **$953.5 – $1,139.6** |

**Whole curriculum (KS3 + KS4 combined): 69 units · 392 lessons · $1,916.9 – $2,290.9.**

> **Biology KS4** was not in the source curriculum count, so it is shown blank rather than guessed. The
> combined total is simply the two Key-Stage totals added together. These are fixed figures — the dials
> don't change them.

---

## The summary — everything in one place

Near the bottom, one panel puts all the costs side by side: one homework session, one live lesson
session, the two added together, and the one-off curriculum build.

It also has its **own** set of projection dials — number of students, live lessons per student per
month, homework sessions per student per month, and how many months to project. These are **separate**
from the homework dials at the top, so you can play with them without disturbing anything else. The
curriculum build is not included in the projection.

---

## Advanced assumptions (the fine print at the bottom)

This section is for when you want the numbers to be *accurate to your real bills* rather than
my best-guess defaults.

- **Unit prices** — what each supplier actually charges you. My defaults are public list prices,
  **not your contract**: Claude Haiku 5.5 at $0.10 per million *tokens* it reads (a token is roughly
  part of a word) and $0.50 per million it writes, Gemini at $0.05 per picture, Speechify at $8 per
  million characters. If you've
  negotiated rates, type them in here and everything above recalculates. (Haiku has two price boxes —
  one for calculation questions, one for everything else — so you can change either on its own.)

- **Per-call token assumptions** — a more technical table showing, for each piece of work, how
  much "reading" and "writing" it does. *You can leave this alone* unless you want to fine-tune.
  The one thing worth knowing: Claude Haiku 5.5 does some invisible "thinking" before it answers,
  and you pay for that as writing, which is why the calculation numbers look big.

- **A hidden safety margin** — every price is quietly increased by **15%** before it's shown, to cover
  retries and price changes. The boxes still show the real list prices.

---

## Three quick-start buttons (top of the tool)

- **Reset to defaults** — puts everything back to the sensible starting point (200 students × 10 questions).
- **Light usage preset** — 300 students × 20 questions a month.
- **Heavy usage preset** — 600 students × 40 questions a month.

The presets only change the **volume**, so the cost per session stays the same and only the monthly
and yearly totals move.

---

## The honest caveats

- It's an **estimate**, like a fuel-cost calculator — close, but verify against your real invoices.
- The biggest unknown is **how much gets read aloud**, because the voice is the largest cost. The
  defaults come from a small number of real sessions, so check them against more.
- Claude Haiku 5.5's "thinking" is the other unknown, but it is cheap, so even big swings there barely
  move the total.
- The tool **doesn't** account for savings from caching (when the same audio or text is reused,
  you don't pay twice). So real costs will often be a little **lower** than what it shows —
  it errs on the safe side.

---

**Bottom line:** play with the dials in Sections 1–5, watch the big number and the coloured bars
move, and you'll quickly build an intuition for what makes Homework Help cheap or expensive to run.
