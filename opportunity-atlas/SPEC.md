# Opportunity Atlas — Living Product Specification

> **Status:** v0.2 · Draft for founder review · Last updated 2026-11-30
> **Companion docs:** [MODEL.md](./MODEL.md) (conceptual model, information architecture, data model)
> **Owner:** Founder (sole user) · **Co-authored with:** Claude (strategy, UX architecture, engineering)
> **How to use this doc:** This is the single source of truth. Every meaningful change to direction lands here first, with a line in the [Changelog](#13-changelog) and, if it's a choice between alternatives, an entry in the [Decision Log](#12-decision-log). Sections marked **⚠ Assumption** are unvalidated and must be tested, not trusted.

---

## 0. The uncomfortable starting point

Before vision, the challenges. These shape everything below.

1. **The biggest risk to this project is this project.** A highly divergent builder who prefers creating to operating, faced with "pick a business," will happily spend six months building a beautiful tool for picking businesses. Opportunity Atlas is the most comfortable possible form of procrastination. *Implication:* the tool is judged solely by the decisions and real-world experiments it produces, it gets a hard build budget, and it must be usable (on paper) before it's software.

2. **You probably don't have an idea-generation problem or an information problem. You have a commitment problem.** Converging means closing doors, and closing doors feels like loss to a divergent thinker. More frameworks and more scoring won't fix that. What fixes it: making commitments *small, time-boxed and reversible* (bets, not marriages), and making "no" cheap and explicit rather than leaving ideas in limbo.

3. **"I enjoy creating, not operating" is a business-model constraint, not a personality footnote.** Almost every business eventually needs operating. So the real question isn't "what business?" but "what *shape* of business lets someone else — or something else — do the operating?" (Build-to-sell, licensing/IP, a studio that hands off to operators, a co-founder who loves operating, productized assets with near-zero ops.) Shape should be scored as seriously as market.

4. **Your interests are better lenses than markets.** Cars, music, family experiences, education and environment are emotionally rich but often crowded, hobbyist and low willingness-to-pay as *consumer* markets. Enterprise software is where your access, credibility and buyers with budgets live. The highest-leverage opportunities may sit at intersections — e.g. enterprise buyers *in* education, climate, or automotive — rather than in the passion itself. **⚠ Assumption** to test, not a ruling.

5. **"Compounding strengths" needs to be more specific than skills.** Principal-level UX, research and rapid prototyping are real strengths — and they're being commoditized fast by AI tooling. What compounds is the stuff that's hard to copy: *insight* (problems you've seen up close that others haven't), *access* (people who'll take your call, buyers you know), *credibility* (a track record in a domain), and *assets* (things you build once that keep paying). The Atlas should score unfair advantage, not just skill fit.

6. **Your constraints are the most valuable input you have.** Limited hours, a good salary, two young kids — these aren't obstacles to design around; they're the filter that makes convergence possible. Most opportunities should die at the constraint check in under two minutes.

7. **"Discover a business" may be the wrong goal.** It's possible the right outcome for you is a *portfolio of small options* (a licensed asset, an advisory practice, a micro-product, an equity stake in someone else's company as the "creating" partner) rather than one company. The Atlas should not assume the end state is "quit and found."

---

## 1. Product vision

**Opportunity Atlas helps one divergent, time-constrained creator turn a constant stream of ideas into a small number of deliberate, evidence-backed bets — and into businesses whose shape fits the founder's actual life.**

One-line version: *Diverge freely. Converge on a schedule. Bet small. Decide on evidence.*

What it feels like to use: a calm, private studio where ideas are welcome, nothing is lost, and every Sunday it gently but firmly asks, "Which of these are you actually going to test, and what would make you stop?"

### The core loop

```
 Signal  ──▶  Opportunity  ──▶  Thesis  ──▶  Bet  ──▶  Decision
 (capture)    (shape it)      (why me,     (cheap,    (pursue /
  anything    who/what/        why now,     time-boxed  park /
  2 seconds   for whom)        why this     test with   kill —
                               shape)       kill        with reasons)
                                            criteria)
        ▲                                                  │
        └──────────── learning feeds future signals ───────┘
```

**How the loop maps to the model (see MODEL.md):** Signals are untyped captures that get triaged into typed nodes. *Opportunity*, *Thesis* and *Decision* are **stages and records of one Opportunity node**, not separate objects. A *Bet* is an **Experiment** node. Around the loop sits a graph of Assets (you), Topics, Audiences, Problems, Solutions and Gaps (the world). It feeds divergence and gives every opportunity its "why me".

- **Signal** — a raw observation, frustration, idea, link, conversation snippet. Zero friction, zero judgment.
- **Opportunity** — a signal shaped into *a problem, for someone, worth solving*. Can connect multiple signals (your synthesis strength).
- **Thesis** — the argument for *you specifically*: unfair advantage, business shape, life fit. Passes the constraint check.
- **Bet** — a small, time-boxed real-world test (≤ 2–4 weeks, ≤ a defined number of hours) with a stated success signal and kill criteria *written before starting*.
- **Decision** — pursue (next, bigger bet), park (with a revisit trigger), or kill (with the reason recorded). All three are successes.

---

## 2. Who it's for (persona of one)

The founder, as described and as inferred. Correct anything wrong here — it drives everything.

| Dimension | What we know | Design consequence |
|---|---|---|
| Craft | Principal UX designer; qualitative research, systems thinking, product strategy, rapid prototyping, connecting disparate ideas | Bets should lean on research & prototyping (cheap, fast, enjoyable). The tool should support synthesis, not just lists. |
| Experience | Experienced entrepreneur | Skip the beginner content. Surface *your own past patterns* (what killed past ventures?) — **open question**. |
| Cognitive style | Highly divergent; struggles to converge | Separate diverge and converge modes in time and UI. WIP limits. Forced, scheduled decisions. |
| Energy | Loves creating/discovering; drained by operating/scaling | Business *shape* is a first-class scoring dimension. Favour handoff-able models. |
| Time | Full-time well-paid job; two young children | Design for ~15-minute sessions and one weekly review. Assume **3–6 hrs/week total** for venture work. **⚠ confirm** |
| Money | Well paid | Low financial urgency = permission to be picky, but also no forcing function. The tool must supply the forcing function. |
| Interests | Cars, music, environment, education, family experiences, enterprise software | Use as lenses and sources of insight/access; don't assume they're markets. |

### Anti-persona
Anyone else. This is not a product for teams, other founders, or the market (yet — see Non-goals).

---

## 3. Jobs to be done

Framed as *When … I want to … so I can …*. Ranked by importance to the core problem (convergence), not by frequency.

### Core jobs (the reason it exists)
1. **Converge without grief.** When I have more interesting ideas than time, I want a structured, low-drama way to choose a few and explicitly set the rest aside, so I can make progress without feeling I've lost something.
2. **Know if it's *mine*.** When an opportunity excites me, I want to quickly test it against my unfair advantages, preferred business shape and real life constraints, so I don't fall for ideas that are good — but good for someone else.
3. **Design the cheapest honest test.** When I'm drawn to an opportunity, I want help designing a small, time-boxed bet with pre-committed success and kill criteria, so I learn from the world instead of from my own enthusiasm.
4. **Decide on evidence, on a schedule.** When a bet ends, I want a prompt to make and record a pursue/park/kill decision, so ideas don't linger in limbo and drain attention.

### Supporting jobs
5. **Capture in seconds.** When a thought strikes (in the car, at the piano, at a client meeting, at bedtime), I want to capture it in under 10 seconds so I can stop holding it in my head.
6. **Connect the dots.** When I review my signals, I want to see themes and unexpected connections across them, so I can use my synthesis strength to find opportunities that sit between domains.
7. **Remember what I learned.** When I revisit an old idea, I want to see why I parked or killed it and what I've learned since, so I don't relitigate decisions — or so I know exactly when a revisit is warranted.
8. **See the portfolio.** When I zoom out, I want to see where my limited hours are going and whether my bets are balanced across risk and shape, so I can steer deliberately.

### Emotional & social jobs
9. **Feel like a builder, not a dabbler.** Visible record of decisions and experiments — proof of momentum even when nothing has "launched."
10. **Protect family time without guilt.** Explicit hour budgets so venture work has a container and doesn't leak.

---

## 4. Design principles

Each principle includes the tension it resolves, so it can actually decide things.

1. **Diverge freely, converge on a schedule.** Capture is always open and judgment-free. Evaluation happens only in scheduled converge sessions. *(Over: continuous scoring, which kills divergence.)*
2. **Constraints are features.** Hour budgets, WIP limits (max **3 active bets**) and time boxes are enforced by the tool, not just displayed. *(Over: flexibility.)*
3. **Founder fit before market size.** An opportunity must pass "is this mine and does it fit my life" before anyone looks at TAM. *(Over: generic opportunity quality.)*
4. **Evidence over enthusiasm.** Excitement is logged but never counted as evidence. Every advancement past Thesis requires something from outside your head. *(Over: elegant reasoning.)*
5. **Bets, not commitments.** Every forward step is small, time-boxed and reversible, with kill criteria written in advance. *(Over: big plans.)*
6. **"No" is a first-class outcome.** Killing and parking are celebrated, recorded with reasons, and given revisit triggers. Nothing is deleted; nothing lingers undecided. *(Over: keeping options open indefinitely.)*
7. **Shape is strategy.** How a business operates (and who operates it) is evaluated as seriously as what it sells. *(Over: idea-centric evaluation.)*
8. **The tool must not become a job.** Target ≤ 15 min/session, ≤ 45 min/week of tool time. Every feature must reduce, not add, overhead. *(Over: completeness.)*
9. **A sparring partner, not an oracle.** AI challenges, connects and drafts; the founder decides. AI never scores on your behalf without showing its reasoning. *(Over: automation.)*
10. **Private by default, portable forever.** Your ideas are yours: local-first, plain-text exportable, no lock-in. *(Over: cloud convenience.)*

---

## 5. Evaluation model (v0)

Deliberately simple. Two gates, then a short score. Gates kill fast; scores only compare survivors.

### Gate 1 — Life fit (pass/fail, < 2 minutes)
- Can the next bet be run in **≤ my weekly hour budget** without touching evenings reserved for family? **⚠ define reserved times**
- Does it avoid conflict with my employer (IP, non-compete, conflict of interest)?
- Is the capital at risk within my stated limit? **⚠ define limit**

### Gate 2 — Is it mine? (must score ≥ 1 on at least two)
- **Insight** — I've seen this problem up close in a way most people haven't.
- **Access** — I can reach 10 potential customers within two weeks.
- **Credibility** — buyers in this space would take me seriously.
- **Craft leverage** — research/prototyping/systems design is the core of the value, not a side skill.

### Score (1–5 each; comparative, not absolute)
| Dimension | Question |
|---|---|
| Pain | How acute and frequent is the problem for a specific, nameable buyer? |
| Willingness to pay | Is there evidence of money already being spent on this problem? |
| Shape fit | How little ongoing operating does this require from *me*? (5 = asset/licence/handoff; 1 = services treadmill) |
| Compounding | Does working on it make me more valuable regardless of outcome (assets, network, reputation, skills)? |
| Energy | Honest gut check: do I want to spend Saturday mornings on this? |
| Time-to-signal | How quickly can a bet produce real evidence? |

*Compounding* and *time-to-signal* are weighted ×2 in v0, because they best protect a time-constrained founder. Weights are a hypothesis — revisit after 10 decisions.

### Business shapes library (to make Principle 7 concrete)
Build-to-sell · Licensing / IP · Productized research or toolkit · Micro-SaaS with automated ops · Studio (build, then hand to an operator) · Co-founder as "creating partner" with equity · Advisory/fractional (bridge, not destination) · Content/education asset · Community with paid tiers (warning: ops-heavy).

---

## 6. Rituals (the product is half software, half habit)

| Ritual | Cadence | Duration | Purpose |
|---|---|---|---|
| Capture | Anytime | < 10 sec | Empty your head |
| Weekly converge | Sunday (or chosen slot) | 30 min | Triage new signals, check active bets, make due decisions |
| Bet close-out | When a bet's time box ends | 15 min | Pursue / park / kill with reasons |
| Quarterly atlas review | Every 90 days | 90 min | Revisit parked items, check principles and success criteria, update this spec |

The weekly converge is the heartbeat. If it doesn't happen, the product has failed regardless of features.

---

## 7. Success criteria

### For the founder (the only ones that matter)
**90-day horizon (by ~2027-03-01):**
- ≥ **1 bet run to completion** with external evidence (e.g. 10+ customer conversations, a pre-sale, a signed LOI, a landing page with real traffic).
- ≥ **5 explicit kill decisions**, each with a recorded reason. (Kills are a leading indicator of convergence.)
- Weekly converge ritual held in **≥ 10 of 13 weeks**.
- Venture time stays within budget in ≥ 80% of weeks (family time protected).

**12-month horizon:**
- One opportunity reaches a **revenue or equity signal** (paying customer, pre-orders, licence deal, or a co-founder agreement) — *or* a confident, evidence-backed decision that none of the current directions are worth pursuing.
- Founder self-reports: "I know what I'm working on and why, and I'm not anxious about what I'm not working on." (Monthly 1–5 clarity rating, target trend upward.)

### For the tool
- Capture-to-triage rate: ≥ 90% of signals triaged within 2 weeks (no backlog guilt).
- Tool time ≤ 45 min/week on average.
- Ratio of **decisions to captures** trends up over time.
- **Build budget:** v0 software ships in ≤ **20 founder-hours** of build time. If it's taking more, we're in the procrastination trap (Challenge #1) — stop and reassess.

### Failure signals (tripwires)
- More time spent building Atlas than running bets for 3 consecutive weeks.
- Zero kills in a month.
- An active bet past its time box without a decision.
- Adding a feature that isn't tied to a JTBD above.

---

## 8. Explicit non-goals

1. **Not a second brain / general PKM.** No general notes, journaling, or knowledge management. If it's not plausibly an opportunity signal, it doesn't belong here.
2. **Not a business operations tool.** No CRM, invoicing, project management or financial modeling. When a bet graduates into a business, it graduates *out* of the Atlas.
3. **Not a business-plan or pitch-deck generator.** Documents are not evidence.
4. **Not a market-intelligence platform.** No scraping trend feeds or "AI-found opportunities." The inputs are your observations; that's the unfair advantage.
5. **Not multi-user, not social.** No sharing, collaboration or teams in v0–v1. (A "share a bet with an advisor" export may come later.)
6. **Not a product to sell — yet.** The temptation to turn Atlas into a startup will be strong. It must enter the pipeline as a signal like everything else and pass the same gates. Until then it is a personal tool.
7. **Not a motivation app.** No streaks, gamification or nagging beyond the weekly ritual. Respect the founder's life.
8. **Not optimizing for idea volume.** Capturing more ideas is not success.
9. **No configurable ontology.** No user-defined node types or relations. The relation grammar changes only through this spec.
10. **No whole-graph visualisation.** Exploration is always focused on a neighbourhood (1–2 hops). The hairball is mesmerising and generates nothing.

---

## 9. Product scope by phase

### Phase 0 — Paper prototype (now → 2 weeks) · *no code*
Run the loop manually to validate it before building. A spreadsheet with two tabs, **Nodes** and **Links**, using the MODEL.md types and relation vocabulary, plus the litmus questions on a card. Hold two weekly converge sessions. **Exit criteria:** at least one bet designed with kill criteria; at least 3 kills; a list of friction points that software would genuinely remove.

### Phase 1 — Atlas v0 (≤ 20 build hours)
> **⚠ Budget risk (v0.2):** the graph model makes v0 bigger. We're keeping the 20-hour budget and cutting presentation instead: list-based node pages, no spatial graph view, no matrix until Phase 2. If it still doesn't fit, the prompts engine is cut next.

- Quick capture (mobile-friendly web, works offline) → Signal inbox with triage-to-type
- Nodes + links store with the relation grammar (MODEL.md §7)
- Node page template: fields, prompts from missing links, grouped connections (MODEL.md §6.2). **Rendered as a list, not a visual graph.**
- "Assemble opportunity from here" on every landscape node
- Pipeline board by Opportunity stage, with viability lights (MODEL.md §4.5)
- Gate checklist + score card at the *thesis* stage
- Bet template with time box, hours budget, success signal, kill criteria
- WIP limit enforcement (3 active bets)
- Weekly converge flow (guided 30-min sequence)
- Decision log (pursue/park/kill + reason + revisit trigger)
- Plain JSON/markdown export

### Phase 2 — Sparring partner (only if Phase 1 is used ≥ 6 weeks)
- AI "challenge my thesis" — surfaces counter-arguments, missing evidence, cheaper bets
- AI "connect the dots" — clusters signals into candidate opportunities across domains
- Parked-item revisit triggers (date or condition)
- Portfolio view: hours by bet, balance across shapes and risk
- Spatial Neighbourhood view, Lens filter, Audience × Problem Matrix (MODEL.md §6.3)
- Reawakening of parked opportunities when new evidence lands (MODEL.md §5.4)

### Later / maybe
Voice capture while driving · Advisor share links · Pattern review across past decisions ("you tend to kill ideas at the Access gate").

---

## 10. Technical approach (technical-cofounder view)

Optimise for: near-zero ops (practising what we preach), privacy, speed to v0, and longevity.

- **Form:** static web app (this repo is GitHub Pages), installable as a PWA for phone capture.
- **Data:** local-first in the browser (IndexedDB), with one-click export/import as JSON. Optional later sync via a private Git repo or file in personal cloud storage. No backend in v0.
- **Stack:** plain HTML/CSS + a small amount of vanilla JS or a lightweight framework. No build step if we can avoid one. Boring on purpose.
- **AI (Phase 2):** calls to the Claude API with a user-supplied key, made client-side or via a tiny serverless proxy; prompts versioned in the repo. Nothing sent anywhere without explicit action.
- **Hosting:** GitHub Pages from this repo, under `/opportunity-atlas/`.
- **Privacy note:** if the repo is public, the *app* can be public but *data never lives in the repo*.

---

## 11. Open questions for the founder

These are the inputs that most change the design. Answers go into Section 2 and the gates.

1. **Hours:** realistically, how many hours per week can go to venture work, and which slots are off-limits?
2. **Goal:** in 3 years, what does success look like — extra income, freedom to leave the job, a sale, creative satisfaction, building something with/for your kids? (Pick one primary.)
3. **Money:** how much capital are you willing to risk per bet and per year?
4. **Employer:** any IP or non-compete constraints we need to respect?
5. **History:** what were your previous ventures, and what actually ended them? (Your past patterns are the best predictor we have.)
6. **Partners:** would you take on an operating co-founder, or do you want to stay solo?
7. **Inventory:** what are 10–20 ideas currently in your head? (These seed Phase 0 — and will test the gates immediately.)

---

## 12. Decision log

| # | Date | Decision | Alternatives considered | Rationale |
|---|---|---|---|---|
| D1 | 2026-11-30 | Spec lives as markdown in the repo, versioned with the code | Separate doc tool | Single source of truth next to the build; diffable history of how thinking evolved |
| D2 | 2026-11-30 | Phase 0 is a paper prototype before any code | Build v0 immediately | Directly counters Challenge #1; validates the loop cheaply |
| D3 | 2026-11-30 | Hard WIP limit of 3 active bets | No limit; limit of 1 | 1 is too brittle for a divergent thinker; >3 exceeds realistic weekly hours |
| D4 | 2026-11-30 | Local-first static PWA, no backend in v0 | Hosted SaaS stack; Notion/Airtable | Zero ops, privacy, fits GitHub Pages, honours Principle 8 |
| D5 | 2026-11-30 | Atlas is a personal tool; commercialization is a non-goal until it passes its own gates | Plan for multi-user from day one | Prevents the meta-trap; keeps scope tiny |
| D6 | 2026-11-30 | Generic **nodes + links** schema with a controlled relation grammar | A table per entity plus join tables; a graph database | Many-to-many everywhere at no schema cost; one config drives validation, inverse labels and prompts |
| D7 | 2026-11-30 | Collapse 13 requested concepts into 10 node types (+ Signal): Skill/Identity/Experience/Network → Asset.kind; Industry → Topic.kind; Interest → Topic.myInterest | One type per concept | Fewer decisions at triage; nothing becomes unrepresentable |
| D8 | 2026-11-30 | Links carry no properties; a relationship that needs evidence is promoted to a node (Gap, Opportunity) | Weighted / attributed edges | Avoids edges-on-edges; keeps evidence attached to things that can be tested |
| D9 | 2026-11-30 | Hypotheses attach to the lowest-level node they concern, and evidence rolls up to opportunities | Hypotheses only on opportunities | Research compounds across ideas instead of being trapped in one |
| D10 | 2026-11-30 | Viability is computed from five evidence-level lights (desirability, value, reach, feasibility, fit) | Subjective viability score | Makes convergence objective; enthusiasm can't count as evidence |
| D11 | 2026-11-30 | Capture is untyped; typing happens at triage | Typed capture forms | Typing is a convergent act; capture must stay under 10 seconds |

---

## 13. Changelog

- **v0.2 — 2026-11-30** — Added MODEL.md (conceptual model, five distinctions, relation grammar, evidence ladder, viability, IA, data model). Mapped the core loop onto the model. Revised Phase 0/1/2 scope. Added non-goals 9–10 and decisions D6–D11. Flagged build-budget risk (§9).
- **v0.1 — 2026-11-30** — Initial draft: challenges, vision, persona, JTBD, principles, evaluation model, rituals, success criteria, non-goals, phases, technical approach, open questions, decision log.
