# Opportunity Atlas — Conceptual Model, Information Architecture & Data Model

> **Status:** v0.1 · Companion to [SPEC.md](./SPEC.md) · Last updated 2026-11-30
> This document is part of the living spec. Changes are logged in SPEC.md §12–13.

---

## 0. Challenges before the model

1. **You listed 13 things. The model needs fewer.** Every extra entity type is one more decision at capture time and one more place for an idea to hide. The 13 concepts are all *representable*, but they collapse into **10 node types** (plus raw Signals). Skills, identities, experiences and networks are all *things you bring*, so they become one type with a `kind`. Interests turn into a property, not a node. Industries become a kind of Topic.
2. **A rich graph makes divergence worse.** Being able to wander from "car dads" to forty connected things is wonderful, and that's exactly the risk. The graph is the *diverge* half of the product. It is never the output. The output is always an **Opportunity** going through a **Bet**. Every screen in the graph should offer a way down toward that.
3. **Typing is a convergent act, so don't force it at capture.** You don't need to know whether "I hate managing my wardrobe" is a problem, an audience or a topic when you write it down. Capture is untyped. Typing happens at triage.
4. **Opportunities aren't found. They're assembled.** No single node is commercially viable. Viability is a property of a *specific combination* of audience, problem, solution, business shape and founder advantage, backed by evidence. That one idea drives most of the model.

---

## 1. The five distinctions

The most important part of the model. Each has a **litmus test** the UI uses when you type a node. If the test fails, the node is probably a different type.

| Type | What it is | Litmus test | Is it… | Example |
|---|---|---|---|---|
| **Topic** | An area of attention. No person, no pain. | "Can someone be *interested in* it?" | Neutral. Not yet anyone's problem. | Cars · Workforce planning · Environment · Fashion |
| **Audience** | A specific group of people defined by shared circumstances or identity, who can be *found*. | "Can you name where to find 10 of them this week?" | People, not a market. | Car dads · FP&A leads at 500–5k-person companies · Parents of under-5s |
| **Problem** | A struggle owned by an audience in a situation, with a current workaround. | "Can you complete: *When [situation], [audience] struggles to [goal], so today they [workaround]*?" | Owned. No audience means it's only a frustration. | When buying clothes, busy professionals struggle to know what they own, so today they rebuy duplicates. |
| **Solution** | A way a problem is or could be addressed. Existing products, workarounds, "do nothing" and your own concepts all count. | "Can it be bought, built or done?" | A mechanism, not a business. | Stitch Fix · A spreadsheet · Capsule wardrobe method · *Concept:* closet-scanning app |
| **Opportunity** | A **specific bundle**: an audience × a problem × a solution approach × a business shape × your advantage, resting on testable hypotheses. | "Who pays whom, how much, for what, and why *you*?" | Convergent. Commercially viable only once its hypotheses have evidence. | Paid seasonal "garage & kids" events for car dads, run by local partners, licensed format. |

Two supporting distinctions:

- **Gap ≠ Problem.** A problem is a struggle. A gap is a *claim* that existing solutions fail a particular audience with that problem, and why. Gaps are where opportunities come from, so they get their own node.
- **Hypothesis ≠ Evidence.** A hypothesis is what you believe. Evidence is what happened. Evidence has a strength level (§4.3). Enthusiasm is never evidence (Principle 4).

---

## 2. The model at a glance

Three layers. You can enter at any node and move in any direction.

```mermaid
flowchart LR
  subgraph YOU["① You (Founder layer)"]
    A["Asset<br/><i>skill · identity · experience · connection</i>"]
  end

  subgraph WORLD["② The World (Landscape layer)"]
    T[Topic<br/><i>theme · industry · technology · trend</i>]
    AU[Audience]
    P[Problem]
    S[Solution<br/><i>product · service · workaround · concept</i>]
    G[Gap]
  end

  subgraph BETS["③ Bets (Opportunity layer)"]
    O[Opportunity]
    H[Hypothesis]
    X[Experiment]
    E[Evidence]
  end

  SIG((Signal)) -. mentions .-> A & T & AU & P & S

  A -- "member of / access to" --> AU
  A -- "knows about" --> T
  A -- "witnessed" --> P
  A -- "enables" --> S
  AU -- "cares about" --> T
  AU -- "experiences" --> P
  P -- "within" --> T
  S -- "addresses" --> P
  G -- "in" --> P
  G -- "for" --> AU
  G -- "underserved by" --> S

  O -- targets --> AU
  O -- solves --> P
  O -- proposes --> S
  O -- exploits --> G
  O -- leverages --> A
  H -- about --> O & AU & P & S
  X -- tests --> H
  E -- "supports / refutes" --> H
  E -- "produced by" --> X
```

**Read it as a story:** *You* (assets) have privileged access to some *audiences*, who *experience* problems in *topics* you care about. Existing *solutions* leave *gaps*. An *opportunity* bundles an audience, a problem and a proposed solution, exploits a gap and leverages your assets. It rests on *hypotheses*, which *experiments* test, producing *evidence*.

---

## 3. Node types

Eleven types: one inbox type and ten typed nodes. Each has a deliberately small set of fields. Anything else goes in the free-text `body`.

### Inbox
| Type | Purpose | Key fields |
|---|---|---|
| **Signal** | Raw capture. Untyped, judgment-free. | `text`, `context` (where/when/who), `status: inbox · triaged · discarded` |

### ① Founder layer
| Type | Purpose | Key fields |
|---|---|---|
| **Asset** | Something you bring that others can't easily copy. | `kind: skill · identity · experience · connection`, `strength: 1–3` (how rare/deep), for connections: `relationship`, `warmth: 1–3` |

- *Skill:* qualitative research, rapid prototyping, systems thinking, music production.
- *Identity:* dad, car enthusiast, musician, principal UX designer, environmentalist. **Identities are the key asset because they make you a *member* of audiences.** Membership means insider insight and free access.
- *Experience:* past ventures, enterprise projects, specific domains you've worked in. This is where *insight* into problems comes from.
- *Connection:* a person or group you can reach. "My brother", "ex-colleagues in HR tech", "local Cars & Coffee group".

> **Interests are not nodes.** "I'm interested in X" is the `myInterest: 0–3` property on a Topic. Someone *else's* interest ("my brother loves the environment") is a link: Connection → *cares about* → Topic.

### ② Landscape layer
| Type | Purpose | Key fields |
|---|---|---|
| **Topic** | An area of attention. | `kind: theme · industry · technology · trend`, `myInterest: 0–3` |
| **Audience** | Findable people. | `who` (precise definition), `whereToFind` (watering holes), `buyerType: consumer · business · public`, `sizeGuess` |
| **Problem** | An owned struggle. | `statement` (When… struggles to… so today…), `workaround`, `frequency`, `intensity` (gut feel, 1–3, marked *unvalidated*) |
| **Solution** | Existing or proposed mechanism. | `kind: product · service · workaround · concept`, `url`, `pricing`, `weaknesses` |
| **Gap** | A claim that a problem is underserved for an audience. | `statement`, `reason: ignored segment · too expensive · too complex · new enabler · regulation/shift · incumbent blind spot` |

### ③ Opportunity layer
| Type | Purpose | Key fields |
|---|---|---|
| **Opportunity** | The convergent object, assembled from the other nodes. | `oneLiner`, `businessShape` (from SPEC §5 library), `whoPays`, `priceGuess`, `stage`, `gateResults`, `scores`, `decisions[]` |
| **Hypothesis** | A testable belief. | `statement` ("We believe…"), `category: desirability · value · reach · feasibility · fit`, `riskiest: bool`, `status: untested · supported · refuted · mixed` |
| **Experiment** | A Bet (SPEC terminology). Time-boxed, with criteria fixed in advance. | `method`, `timeboxEnd`, `hoursBudget`, `successSignal`, `killCriteria`, `status: planned · running · done` |
| **Evidence** | What actually happened. | `observation` (quote, number, artifact), `level: 1–5` (§4.3), `date`, `source` |

#### Opportunity stages (absorb SPEC's Thesis/Bet/Decision)
`draft` → `thesis` (gates passed, hypotheses written) → `testing` (≥1 running experiment) → **`pursue` · `parked` · `killed`**

Decisions are records on the opportunity: `{date, outcome, reason, revisitTrigger}`. A parked opportunity keeps all its links, so new evidence about its audience or problem can reawaken it (§5.4).

---

## 4. Relationships: the heart of the product

### 4.1 Rules that keep the model simple

1. **One link table, a small controlled vocabulary.** Every relationship is a row: `from`, `relation`, `to`, optional `note`. There are no per-pair join tables. Adding a relation means adding a vocabulary entry, not changing the schema.
2. **Every relation has a forward and an inverse label.** That's what makes the system *multidirectional*. Links are stored once and read from either end: *Audience experiences Problem* / *Problem experienced by Audience*.
3. **Many-to-many by default.** Any node can link to any number of nodes through any allowed relation.
4. **Links carry no data beyond a note.** No weights, scores or evidence on links. **If a relationship needs its own evidence or properties, promote it to a node.** That rule is exactly why **Gap** (Problem × Audience × Solutions) and **Opportunity** (the full bundle) exist. They are *reified relationships*. It's the one move that stops the model needing edges on edges.
5. **Allow untyped connection.** `related to` (any ↔ any, note required) is the escape hatch for your synthesis instinct. Untyped links show up in the weekly review as "connections to sharpen". They are allowed, but they never count toward viability.

### 4.2 The relation vocabulary

| From | Relation (forward / inverse) | To | Meaning |
|---|---|---|---|
| Asset (identity) | **member of** / has member | Audience | I *am* one of them → insight + access |
| Asset (connection) | **gives access to** / reachable via | Audience | I can reach them through this person/group |
| Asset | **knows about** / known by | Topic | Expertise or credibility in a domain |
| Asset (experience) | **witnessed** / witnessed by | Problem | First-hand insight into the problem |
| Asset (skill) | **enables** / enabled by | Solution | I could build or deliver this |
| Asset (connection), Audience | **cares about** / cared about by | Topic | Their interest (not mine) |
| Audience | **experiences** / experienced by | Problem | Ownership of the problem |
| Problem, Solution, Audience | **within** / contains | Topic | Domain placement |
| Solution | **addresses** / addressed by | Problem | Mechanism → struggle |
| Solution | **serves** / served by | Audience | Who it's actually used by |
| Gap | **in** / has gap | Problem | |
| Gap | **for** / has gap | Audience | |
| Gap | **underserved by** / leaves gap | Solution | Which existing solutions fall short |
| Opportunity | **targets · solves · proposes · exploits · leverages · competes with** | Audience · Problem · Solution (concept) · Gap · Asset · Solution (existing) | The bundle |
| Hypothesis | **about** / has hypothesis | any node | See §4.4 |
| Experiment | **tests** / tested by | Hypothesis | |
| Evidence | **supports · refutes** / supported by · refuted by | Hypothesis | |
| Evidence | **produced by** / produced | Experiment | |
| Signal | **mentions** / mentioned in | any node | Provenance: where an idea came from |
| same type | **part of** / includes | same type | Hierarchy: *car dads* part of *dads*; *EV charging* part of *cars* |
| any | **related to** | any | Untyped escape hatch, note required |

About 25 relations in total (the Opportunity row alone is six), but the UI only offers the handful that are valid for the node you're on, so it never feels like a long list.

### 4.3 Evidence strength ladder

Evidence levels make convergence objective. Each step up costs the subject more.

| Level | Name | Example |
|---|---|---|
| 1 | **Opinion** | "That sounds cool." · Your own conviction |
| 2 | **Stated pain** | "Yes, this drives me mad every month." |
| 3 | **Observed behaviour** | They show you their spreadsheet workaround. They already pay for a bad solution. |
| 4 | **Commitment** | They give you time, an intro, a waitlist signup with details, an LOI |
| 5 | **Money** | Pre-order, deposit, paid pilot, licence fee |

### 4.4 Hypotheses live where they belong, so evidence compounds

A hypothesis is attached to the **lowest-level node it's really about**:

- "Car dads want structured ways to share the hobby with their kids" is **about the Audience**, not about one opportunity.
- "FP&A and HR reconcile headcount manually every month" is **about the Problem**.
- "Car dads will pay $40/event" is **about the Opportunity**.

So evidence from one experiment strengthens *every* opportunity that touches the same audience or problem. Your research compounds across ideas instead of being trapped in one. This is the data-model expression of "build businesses that compound your strengths."

An Opportunity's evidence view therefore **rolls up** hypotheses from itself and from its linked Audience, Problem, Solution and Gap.

### 4.5 When is an Opportunity "commercially viable"?

Viability is computed. It isn't a feeling. An opportunity shows five risk lights. Each takes the **highest evidence level** on any *supported* hypothesis in that category (rolled up per §4.4):

| Category | Question | Viability threshold (v0) |
|---|---|---|
| **Desirability** | Is the problem real and painful for this audience? | ≥ 3 (observed behaviour) |
| **Value** | Will someone pay enough? | ≥ 4 (commitment), 5 to *pursue* at scale |
| **Reach** | Can we reach the audience affordably and repeatably? | ≥ 3 |
| **Feasibility** | Can it be built and delivered with my constraints? | ≥ 3 (incl. working prototype) |
| **Fit** | Does it leverage my assets and match my life & shape? | Gates passed + ≥ 1 *leverages* link at strength 3 |

**Commercially viable = all five at threshold, with no unresolved refuting evidence of level ≥ 3.** Until then it's an opportunity *candidate*. The UI says so plainly.

---

## 5. Multidirectional exploration

### 5.1 How any input becomes an entry point

```
"anything"  →  Signal  →  triage: "What is this mostly?" (litmus questions)
                          → create/link one or more typed nodes
                          → open the new node's Neighbourhood
                          → follow Prompts (missing links) outward
```

### 5.2 Prompts: missing links drive divergence

The relation grammar defines what each type *expects* to be connected to. **Every missing expected link becomes a prompt**, so the empty parts of the graph are what drives exploration.

| Node | Expected links → prompt when missing |
|---|---|
| Topic | Who cares about it? · What problems live here? · Do I know about it (assets)? |
| Audience | What do they struggle with? · Am I a member, or who gives me access? · Where do they gather? · What do they already pay for? |
| Problem | Who owns it (if only "me", who else)? · How is it solved today? · Have I witnessed it? |
| Solution | What problem? · For whom? · Where does it fall short (gap)? |
| Gap | Why does it exist *now*? · Has anyone tried and failed? |
| Opportunity | Riskiest hypothesis? · Which asset gives me an edge? · What's the cheapest test? |
| Asset | Which audiences does this get me into? · What problems has it shown me? |

Prompts are generated from the grammar, not hand-written, so they're consistent. In Phase 2 the AI sparring partner can propose *answers* to prompts, always as suggestions you accept.

### 5.3 Exploring the four example inputs

**"car dads"** → **Audience** (passes litmus: car meets, forums, school pick-up).
- Founder: *Identity: dad* + *Identity: car enthusiast* → **member of** car dads. You are an insider (strong Fit).
- Outward: *part of* → Dads, Car enthusiasts. *cares about* → Cars, Family experiences, Passing on hobbies.
- Prompts: *What do they struggle with?* → Problems: "When the weekend comes, car-enthusiast dads struggle to combine hobby time with family time, so today they skip meets or bring bored kids." · "…struggle to choose a car that's both fun and family-practical…"
- *How is it solved today?* → Solutions: Cars & Coffee, track days (adults only), kids' ride-on toys.
- Gap: "Car events are designed for adults; kid-inclusive formats are an ignored segment."
- Opportunity candidates appear as *bundles you assemble*, e.g. a licensed family car-event format.

**"workforce planning"** → **Topic** (kind: industry/theme). There's no person and no pain yet.
- Prompts: *Who cares about it?* → Audiences: FP&A leads, HR business partners, Ops leaders. *What problems live here?* → "When planning headcount, finance and HR struggle to agree on one number, so today they reconcile spreadsheets monthly."
- Founder: *Experience: enterprise software UX* → **knows about** Workforce planning? (If yes, credibility.) *Connections* → **gives access to** HR tech buyers?
- Solutions: Anaplan, Workday Adaptive, Excel. Gap: "Mid-market is underserved; enterprise tools are too complex" (reason: *too complex*).
- Likely the strongest **Value** and **Reach** profile of the four, and the weakest emotional pull. That tension should be visible, not hidden.

**"my brother loves the environment"** → mostly an **Asset (connection: brother)** plus a **Topic (environment)**, linked by *cares about*.
- Teaching moment: this isn't a problem or an audience yet. It's *access*.
- Prompts: *Which audiences does he get me into?* (What does he do? Which communities is he in?) · *What problems has he complained about?* → turns into Problems he has witnessed.
- Possibly a future **co-founder** or **operator** asset. That's relevant to your "creating not operating" shape constraint.

**"I hate managing my wardrobe"** → **Problem** with an audience of **n = 1 (me)**.
- Litmus forces: *When [situation], [who] struggles to…*. The prompt says: "You're the only known sufferer. Who else?" → candidate Audiences: busy parents, time-poor professionals.
- Solutions: Stitch Fix, capsule wardrobes, closet apps (crowded, many have failed). Gap reason? Probably none credible.
- Fit: no strong asset **leverages** link beyond personal pain.
- **This is the model working as intended.** A fast, guilt-free *kill* or *park* at Gate 2, with the reason kept. Not every input should go far.

### 5.4 Reawakening
When new evidence attaches to an Audience or Problem, every **parked** opportunity linked to it is flagged in the next weekly review: "New evidence touches 2 parked opportunities." Nothing is lost, and nothing nags in the meantime.

---

## 6. Information architecture

### 6.1 Top-level navigation (6 areas)

| Area | Mode | Purpose | JTBD |
|---|---|---|---|
| **Capture** | — | One text field. Inbox of untyped Signals. | 5 |
| **Explore** | Diverge | Enter from any node. Neighbourhood view + prompts + search. | 6 |
| **Me** | Diverge | Your Assets, grouped by kind. The "why me" lens over everything. | 2 |
| **Opportunities** | Converge | Pipeline board by stage. Viability lights. Gates & scores. | 1, 2 |
| **Bets** | Converge | Active experiments (max 3), time boxes, hours used, evidence logging. | 3, 4 |
| **Review** | Ritual | Guided weekly converge: triage → bets due → decisions → reawakened → untyped links. | 1, 4, 7 |

Diverge areas (Capture, Explore, Me) and converge areas (Opportunities, Bets, Review) are visually distinct. You always know which mode you're in (Principle 1).

### 6.2 The node page (one template, all types)

```
┌─────────────────────────────────────────────────────────┐
│ [Type chip] Title                          [stage/status]│
│ Litmus line (e.g. "When… struggles to… so today…")      │
│ Key fields (≤ 5)                         body (markdown) │
├─────────────────────────────────────────────────────────┤
│ PROMPTS  • Who else has this problem?  • How is it      │
│          solved today?                  [+ answer]       │
├─────────────────────────────────────────────────────────┤
│ CONNECTIONS — grouped by layer, then type               │
│  You:        Identity: dad (member of)                   │
│  World:      Problems (3) · Solutions (4) · Topics (2)   │
│  Bets:       Opportunities (2) · Hypotheses (5)          │
├─────────────────────────────────────────────────────────┤
│ EVIDENCE (rolled up) · HISTORY · SIGNALS (provenance)   │
│                         [ → Assemble opportunity from here ]│
└─────────────────────────────────────────────────────────┘
```

The **"Assemble opportunity from here"** action appears on every landscape node. It's the ever-present route down toward convergence (Challenge #2): it pre-fills a new Opportunity with the current node and asks for the missing parts of the bundle.

### 6.3 Views
- **Neighbourhood** (default): the focused node in the centre, neighbours grouped in fixed positions by layer (You on the left, World in the middle, Bets on the right), **1 hop by default, 2 at most**. Consistent placement builds spatial memory.
- **Lens**: filter everything through one node. "Show only what touches *Identity: car enthusiast*" or "only what I have access to". The "why me" lens is the most important filter.
- **Matrix**: Audiences × Problems grid. Filled cells show existing Solutions. Empty or weak cells are candidate Gaps. A deliberately *systematic* divergence tool that plays to your systems thinking.
- **Pipeline**: Opportunities by stage, with viability lights.
- **Deliberately no "whole graph" view.** A full force-directed hairball is mesmerising, generates nothing, and is the purest form of the divergence trap. (Non-goal.)

---

## 7. Data model

Two stores: **nodes** and **links**. That's the whole schema.

```ts
type NodeType =
  | 'signal' | 'asset' | 'topic' | 'audience' | 'problem'
  | 'solution' | 'gap' | 'opportunity' | 'hypothesis'
  | 'experiment' | 'evidence';

interface Node {
  id: string;            // ulid: sortable, offline-safe
  type: NodeType;
  kind?: string;         // sub-type, e.g. asset: 'identity', topic: 'industry'
  title: string;
  body?: string;         // markdown; anything not worth a field
  fields: Record<string, unknown>; // small, type-specific (see §3), validated per type
  status?: string;       // type-specific lifecycle
  createdAt: string;
  updatedAt: string;
  archived?: boolean;    // nothing is ever hard-deleted from the UI
}

interface Link {
  id: string;
  from: string;          // node id
  relation: Relation;    // controlled vocabulary, §4.2
  to: string;            // node id
  note?: string;         // required when relation === 'related_to'
  createdAt: string;
}

type Relation =
  | 'member_of' | 'gives_access_to' | 'knows_about' | 'witnessed' | 'enables'
  | 'cares_about' | 'experiences' | 'within' | 'addresses' | 'serves'
  | 'gap_in' | 'gap_for' | 'underserved_by'
  | 'targets' | 'solves' | 'proposes' | 'exploits' | 'leverages' | 'competes_with'
  | 'about' | 'tests' | 'supports' | 'refutes' | 'produced_by'
  | 'mentions' | 'part_of' | 'related_to';
```

**Grammar** (one config object, not schema): `{ relation, fromTypes[], toTypes[], label, inverseLabel, expected?: { on: type, prompt } }`. The grammar drives validation, inverse labels and prompts all at once. If the vocabulary changes, nothing else does.

**Storage:** IndexedDB with indexes on `node.type`, `link.from`, `link.to`, `link.relation`. A neighbourhood query is two indexed lookups. Export is one JSON file: `{ version, nodes[], links[] }`. Diffable, portable, no lock-in (Principle 10).

**Derived, never stored:** viability lights, roll-ups, prompts, reawakening flags. All computed from nodes + links, so they can never drift out of sync.

**Scale assumption:** hundreds to low thousands of nodes for one person. No graph database needed. Plain in-memory traversal is instant.

---

## 8. What we deliberately left out

- **User-defined types or relations.** A configurable ontology is a fascinating project for a systems thinker and a perfect procrastination machine. The grammar is code, changed only through this spec.
- **Weighted or scored links.** If it needs a score, promote it to a node (§4.1 rule 4).
- **Separate Industry, Interest, Skill, Identity, Network tables.** Folded into Topic.kind, Topic.myInterest and Asset.kind.
- **Market-size data, competitor feeds, automatic web enrichment.** Your observations are the advantage (SPEC Non-goal 4).
- **Whole-graph visualisation.** See §6.3.

---

## 9. Open questions on the model

1. **Is "Gap" earning its place?** Alternative: a Hypothesis of category *desirability* about a Problem. Keep it for now because gaps are a natural *entry point*. Revisit after Phase 0: if you never create Gaps directly, fold them into Hypotheses.
2. **Should "Me" be a node?** Currently implicit (Assets + Topic.myInterest). If we later need "my partner's" or "my brother's" assets as potential co-founders, Connection assets may need their own sub-assets. Defer.
3. **Threshold calibration.** The §4.5 viability levels are a starting hypothesis. Recalibrate after the first three completed Bets.
4. **Phase 0 on paper:** can this model be run in a spreadsheet with two tabs (Nodes, Links)? Yes, and that's the test. If the two-tab version feels unbearable, that friction tells us exactly what v0 software must solve.
