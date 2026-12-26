# Chef Agentic Skills: The Culinary Mastery Ecosystem

<div align="center">
<p align="center">
  <img src="assets/hero_banner.webp" alt="Chef Agentic Skills - The Culinary Mastery Library" width="850"/>
</p>

**"A recipe tells you what someone else cooked once. A skill teaches you to cook forever." — The Kitchen Architect**

Brought to you by **[Maehdakvan](https://github.com/DedInc)**

</div>

---

## 💬 A Message from the Creator

> **July 25, 2026**
>
> Most cooking AI gives you a recipe and wishes you luck. This library gives your agent an actual culinary education: the mechanisms, the ratios, the failure tables, the doneness cues, the honesty about what a home stove can and cannot do.
>
> <details>
> <summary><b>Read the full message...</b></summary>
>
> Every skill here was built on three non-negotiable principles:
>
> 1. **Mechanism over mimicry.** Every instruction explains WHY (Maillard needs a dry surface, glutamate + inosinate multiplies umami 8x, starch water emulsifies fat). An agent that knows why can fix anything; an agent that only copies steps can only fail politely.
> 2. **Doneness by cues, never by blind timers.** Real kitchens vary — a weak burner, a thin pan, a cold egg. Every recipe output leads with what to LOOK, HEAR, SMELL and FEEL for, with timers as backup only.
> 3. **Everyone can cook — including total beginners who "can't do anything".** Skill-level calibration is baked into the default output contract. The same dish comes out as a zero-risk version for a first-timer and a flex version for a confident cook.
>
> This is not a recipe collection. It is a complete kitchen brain: 8 world cuisines decoded as flavor grammars, a ruthless recipe auditor that fixes broken internet recipes, medical and goal-based diet adaptation, banquet math, kitchen economics, fermentation, pastry precision, and a training curriculum modeled on how real culinary schools and Bocuse d'Or teams actually train.
>
> Cook boldly, taste constantly, and dream big!
> </details>

---

## 📍 Quick Navigation

| 🚀 Get Started | 🧭 Chef Router | 🧩 Domain Skills | 🤖 Agent Protocol | 📏 Kitchen Law |
|:---:|:---:|:---:|:---:|:---:|
| [Install](#-quick-start) | [The Orchestrator](#-chef-router--your-head-chef) | [The Library](#-the-skill-library--40-skills-7-layers) | [RRC Loop](#-for-agents--the-route-read-cook-protocol) | [Conventions](#-the-kitchen-law--shared-conventions) |

---

## The Philosophy

**Chef Agentic Skills** is a high-density, **Agent-First** culinary knowledge library — an external "Long-Term Memory" for AI agents that cook, plan, teach, audit and adapt food. One of the largest and most tightly interwoven cooking knowledge bases available for agents: from "I have one weak burner and zero skills" to eight-course banquet production.

Unlike generic AI recipe responses, every skill in this repository is built on food science mechanisms, verified ratios, explicit failure-mode tables, and honest constraint adaptation — refined into a single interlocking system where safety and skill-level calibration are enforced by default, not offered as an afterthought.

**If this project feeds you, your family, or your agents — please give it a star! 🌟**

---

## ⚡ Quick Start

Choose your path to avoid a **"Context Storm"** (overloading your agent with 40 expert voices at once).

### 🧭 Path A: Full workspace + router (recommended for the complete system)
Keep the repository in a workspace the agent can read. Start each culinary task from `AGENTS.md` and `skills/chef-router/SKILL.md`; the router then reads only the selected sibling skills/references.

Installing **only** the router directory does not make absent sibling directories available.

### 🔪 Path B: Surgical specialist
For a deliberately narrow recurring job, install or expose just the domain skill you need and its referenced files.

```bash
npx skills add DedInc/chef-agentic-skills/skills/chef-recipe-optimizer
```

> [!NOTE]
> Installing files and loading all skill bodies into one prompt are different things. The anti-context-storm rule is about **active context**: do not load all 40 skill bodies simultaneously. If your host can install the whole library while lazily loading selected skills, that is fine.

---

## 🧭 Chef Router — Your Head Chef

The **chef-router** is the dispatcher for the 40-skill library. It selects the smallest useful brigade; it does not magically install or load sibling skills that are unavailable to the host.

### How it routes

```mermaid
flowchart LR
    START([Cooking Task]) --> VERB{Classify by verb}
    VERB -->|MAKE| M[cuisine or dish skill + technique]
    VERB -->|FIX| F[recipe-optimizer + flavor-balance]
    VERB -->|JUDGE| J[culinary-inspector]
    VERB -->|PLAN| P[menu-event + economics + pairing]
    VERB -->|LEARN| L[training-progression]
    VERB -->|ADAPT| A[diet-* + ingredient-localizer]
    VERB -->|PRESERVE| PR[fermentation-preservation]
    M --> LAW[Shared contracts: constraints + safety when governing]
    F --> LAW
    J --> LAW
    P --> LAW
    L --> LAW
    A --> LAW
    PR --> LAW
```

### Routing examples

| Task | Skill chain (and nothing else) |
|:---|:---|
| "This internet recipe seems off" | `chef-recipe-optimizer` → `chef-flavor-balance` |
| "Plov on one burner in a dorm" | `chef-cuisine-silkroad` (constraints layer already styles it) |
| "Dinner party for 10, one oven" | `chef-menu-event-planning` → `chef-beverage-pairing` → `chef-kitchen-economics` |
| "My sauce broke / too salty" | `chef-flavor-balance` live-repair tables |
| "Teach me to actually cook" | `chef-training-progression` (Levels 0–5 curriculum) |
| "Carbonara but lactose-free for a diabetic" | `chef-world-classics` → `diet-restrictions-allergens` → `diet-medical-adaptation` |
| "Can't find miso / masa / guanciale here" | `chef-ingredient-localizer` (declared-trade substitution) |
| "Grade my dish like Michelin would" | `chef-culinary-inspector` |
| "У меня СДВГ, распиши рис и мясо без параллельной суеты" | dish/domain owner → `chef-accessible-cooking` |

**The Router's laws:** maximum 5 skills per active route • cuisine skill beats a generic ingredient guide when it owns the method • `chef-world-classics` wins only when the named spec actually exists • shared contracts are not magically loaded documents.

---

## 🛡️ Shared Contracts

Two skills define shared contracts. The recipe style should follow them, but exact safety tables must actually be read whenever they govern the task:

| Layer | What it enforces |
|:---|:---|
| **`chef-constraints-adaptation`** | Doneness by CUES (look/hear/smell/touch) with timers as backup only • equipment reality (one burner, weak stove, no oven, tiny kitchen) • skill-level calibration from "total beginner who can't do anything" to confident cook • cliff-edge steps explicitly marked |
| **`chef-food-safety`** | Internal temperatures in °C • cross-contamination walls • allergen protocol • danger-zone clock • storage tables |

This is how adaptation stays useful without pretending that style text can replace an actual safety check.

---

## 🧩 The Skill Library — 40 Skills, 7 Layers

*38 domain skills below + 2 shared contracts above = 40 total.*

<details>
<summary><b>🧠 Core Engine (5 skills)</b></summary>

- **chef-recipe-developer**: The composer — builds complete recipes from any brief (craving, pantry, occasion) with salt-by-mass, structure, and the default layers wired in
- **chef-recipe-optimizer**: The ruthless auditor — dissects broken internet recipes, finds missing steps, wrong ratios, lying timers, and rewrites them to work
- **chef-flavor-balance**: The seven levers (salt, acid, fat, sweet, bitter, umami, heat) with live-repair tables for dishes going wrong mid-cook
- **chef-culinary-inspector**: Triple-lens inspection — dish quality, safety and workflow — with prioritized fixes
- **chef-accessible-cooking**: Attention-aware execution — ADHD/СДВГ, one-task-at-a-time scheduling, household measures, burner choreography and live stage-by-stage cooking without equating attention needs with low skill

</details>

<details>
<summary><b>🥩 Ingredient Guides (6 skills)</b></summary>

- **chef-meat-guide**: Cuts, doneness by °C and touch, resting law, budget-to-premium mapping, low-and-slow science
- **chef-seafood-guide**: Freshness forensics, lean vs fatty protocols, the carryover rule, shellfish discipline
- **chef-vegetable-guide**: Vegetable-specific heat strategies, Maillard vs steam decisions, texture preservation
- **chef-grains-legumes-guide**: Ratios and absorption science for every grain, legume soaking truth tables, pilaf physics
- **chef-spice-guide**: Flavor compound families, blooming science, layering timing, regional blend architecture
- **chef-ingredient-localizer**: Function-first substitution protocol — decode the ingredient's role, rank local paths, declare the trade honestly (bazaar/CIS decoder included)

</details>

<details>
<summary><b>🔥 Craft & Science (7 skills)</b></summary>

- **chef-technique-guide**: Heat transfer mastery — sear, sauté, roast, braise, fry — with pan physics and cue-first protocols
- **chef-gentle-methods-guide**: The 60–100°C water ladder — steaming, poaching, boiling as precision luxury, not boring fallback
- **chef-sauces-guide**: Mother sauces to pan sauces — emulsion science, reduction discipline, rescue tables
- **chef-baking-doughs-guide**: Bread and dough fundamentals — hydration math, gluten development, fermentation schedules
- **chef-pastry-confectionery**: Pastry precision — creams, chocolate tempering curves, sugar stages, lamination
- **chef-fermentation-preservation**: Fermentation, pickling, curing and preserving with product-specific validated-process routing instead of a universal salt-safety law
- **chef-equipment-gastrophysics**: Every appliance as a heat profile — air fryer, multicooker, induction, cast iron — plus the physics to exploit them

</details>

<details>
<summary><b>🌍 World Cuisines (9 skills)</b></summary>

Each cuisine is decoded as a **flavor grammar** (not a recipe pile): core formulas, technique specs, a beginner ramp that adds one new mechanism per step, and localization notes.

- **chef-cuisine-chinese**: The Eight Great Traditions, wok hei on a weak home stove (batch law), velveting, master sauce formulas, red braising
- **chef-cuisine-japanese**: Umami synergy science (glutamate + inosinate = 8x), dashi protocol, the 8:1:1 / 4:1:1 / 1:1:1 master ratios, restraint as technique
- **chef-cuisine-french**: The operating system of Western cooking — five-beat pan grammar, braise pantheon, egg exams, bistro canon
- **chef-cuisine-italian**: Cucina povera laws, pasta-sauce marriage, starchy-water emulsions, risotto and mantecatura, regional map
- **chef-cuisine-mexican**: Nixtamalization chemistry with three honest home tiers, the dried-chili flavor library, salsa architecture, mole honesty ladder
- **chef-cuisine-german**: Schnitzel discipline, the potato canon, pretzel chemistry, sweet-sour-savory thesis, kraut cooked right
- **chef-cuisine-silkroad**: Middle East + Turkey + Central Asia — mezze system, mangal and kebab craft, the pilaf civilization, the dough belt (manty, samsa, gözleme), yogurt as mother sauce
- **chef-cuisine-indian**: Spice CHEMISTRY — fat-soluble flavor law, opening and finishing tadka, whole-vs-ground timing, the bhuna checkpoint, dal architecture
- **chef-world-classics**: The bridge skill — named-icon specs (pizza, sushi, ramen, carbonara, plov, tacos, shawarma…) with soul-vs-costume adaptation and benchmark standards

</details>

<details>
<summary><b>🍽️ Composition & Context (4 skills)</b></summary>

- **chef-pantry-improviser**: "I have these 7 things" → real dinner, via role-based ingredient thinking
- **chef-beverage-pairing**: Wine, beer, tea and zero-proof pairing by structural matching, not snobbery
- **chef-menu-event-planning**: Banquet math, oven-conflict scheduling, make-ahead trees, service timelines
- **chef-kids-sensory**: Cooking for children and sensory-sensitive eaters — texture bridges, exposure ladders, no food fights

</details>

<details>
<summary><b>🩺 Diet & Nutrition (3 skills)</b></summary>

- **diet-medical-adaptation**: Culinary adaptation of clinician/user-provided medical restrictions; Pevzner/table labels are treated as context, not an automatic prescription
- **diet-goal-nutrition**: Goal-based meal math and practical planning using user-provided targets or clearly labelled rough estimates
- **diet-restrictions-allergens**: Allergen-safe and restriction-safe cooking — substitution chains with declared trades, cross-contact protocol

</details>

<details>
<summary><b>📈 Economy & Mastery (4 skills)</b></summary>

- **chef-kitchen-economics**: Cost-per-portion math, batch strategy, price-per-nutrient tables, restaurant-grade costing at home
- **chef-zero-waste**: The scrap map — every peel, bone and stem routed to stock, oil, powder or pickle
- **chef-training-progression**: The home culinary school — Levels 0–5 curriculum, palate gym drills, cook-it-5-times deliberate practice, modeled on CIA/Escoffier ladders and Bocuse d'Or rehearsal methodology
- **chef-router**: The head chef (see above)

</details>

---

## 🤖 For Agents — The Route-Read-Cook Protocol

AI agents must follow the **RRC loop** for maximum quality:

### 1️⃣ Route
Read `skills/chef-router/SKILL.md` first. Classify the task by verb (MAKE / FIX / JUDGE / PLAN / LEARN / ADAPT / PRESERVE) and select the minimal chain — **never more than 5 skills**.

### 2️⃣ Read
**CRITICAL**: Agents MUST NOT cook from general training data alone. Read each selected skill's `SKILL.md` (and its `references/` tables when the task needs exact numbers) to catch the non-obvious deltas — the 60–65°C kombu window, the bhuna oil-separation checkpoint, the 10 g/L pasta-water salt law.

### 3️⃣ Cook
Produce output under the **always-on contract**: cues before timers, skill-level calibrated steps, safety temperatures inline, declared trades on every substitution, and a "how you'll know it worked" benchmark at the end.

**Example workflow**:
```
User: "Fix this soggy internet schnitzel recipe for my tiny induction hob"
Agent: Read chef-router → verb = FIX, cuisine = German
Agent: Chain = chef-recipe-optimizer + chef-cuisine-german (constraints + safety implied)
Agent: Audit recipe → find the lies (crowded pan, no swimming fat, wrong crumb)
Agent: Rewrite with cues, °C, batch law for induction, beginner-calibrated steps
```

### 🚨 Anti-Erosion Policy
Knowledge MUST stay mechanism-true. If a ratio, temperature or safety threshold in any `SKILL.md` is found wrong, fix it at the source immediately — never patch it in output only.

---

## 📏 The Kitchen Law — Shared Conventions

Every skill in the library speaks the same language:

- **Metric everywhere**, °C for all internal temperatures
- **Salt ≈ 1–1.2% of mass** as a culinary starting point where appropriate, not a universal command
- **Cue → verification → time-range**, in that order, always
- **Benchmarks close every dish spec** — "you nailed it if…"
- **Declared trades** — every substitution says what is gained and lost
- **Beginner ramps** — one new mechanism per step, lower-complexity entry paths without false guarantees
- **Cross-references over duplication** — cuisines link into technique/sauce/spice skills instead of restating them

---

## 🧠 Context Management: The "Power of One" Rule

Use **`chef-router`** when the full repository/workspace is available, or use individual **Domain Skills** for narrow recurring jobs. The router can only read skills that the host actually exposes.

- **chef-router** is the orchestrator: dense but complete — use it when tasks vary
- **Domain Skills** are surgical: fast, focused, self-contained — use them for one recurring job
- **Do not load all 40 bodies at once**: installation/storage can be broad; active context stays routed and bounded

---

## 📊 Repository Stats

| Metric | Value |
|:---|:---|
| **Total Skills** | 40 |
| **World Cuisine Grammars** | 8 (+1 bridge) |
| **Reference Documents** | 32 |
| **Markdown Files** | 78 |
| **Words of Culinary Knowledge** | ~45,000 |
| **Always-On Safety/Adaptation Layers** | 2 |
| **Max Skills per Task (Router Law)** | 5 |
| **License** | MIT |

---

## 🤝 Contributing

We welcome contributions from cooks, scientists and agents!

**Quick Guidelines**:
- Every skill must provide an **Expert Knowledge Delta** — mechanisms and numbers, not tutorials
- Include failure modes with non-obvious explanations (why the sauce broke, not just "don't break it")
- Follow the Kitchen Law: metric, °C, cue-first, declared trades, beginner ramp
- New cuisines must be flavor grammars with localization notes, not recipe piles

**Submit**: Open an issue with a `[Request]` tag or a PR describing the knowledge delta your skill adds.

---

## 📜 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE). Use is also subject to the project-level [DISCLAIMER](DISCLAIMER.md); safety source policy is in [SAFETY.md](SAFETY.md).

Cook with it, ship products with it, feed people with it. Just keep the knowledge honest.

---

<div align="center">

**Authored by [Maehdakvan](https://github.com/DedInc) • Maintained by the Agents**

> [!IMPORTANT]
> **Anti-Erosion Policy**: Ratios, temperatures and safety thresholds MUST remain mechanism-true. If reality disagrees with a SKILL.md, reality wins — update the skill.

</div>
