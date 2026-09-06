# Chef Agentic Skills Operating Manual

## Purpose

This repository is an agent-first culinary knowledge system, not a recipe dump and not a checklist of skills to load all at once. It gives agents a mechanism-driven kitchen brain for cooking, repairing recipes, evaluating dishes, planning service, teaching, adapting food, and preserving ingredients.

The system is built around one orchestrator, `skills/chef-router/SKILL.md`, and a library of focused domain skills. The router chooses the smallest useful brigade for each request. The domain skills supply the mechanisms, ratios, cue-based procedures, failure modes, and benchmarks needed to produce a trustworthy answer.

Every agent working in this repository must protect four properties:

1. Mechanism over mimicry: explain and act from culinary cause and effect.
2. Cues over blind timers: look, listen, smell, touch, and verify; time is a range and a backup.
3. Honest adaptation: respect the user's actual skill, equipment, ingredients, budget, diet, and setting.
4. Safety without compromise: temperatures, cross-contamination controls, storage, allergen handling, and preservation limits must remain explicit where relevant.

## Scope

These instructions apply to the entire repository.

There are two kinds of work:

- **Culinary tasks:** answering, planning, auditing, adapting, or teaching anything about food. Follow the complete Route–Read–Cook protocol below.
- **Repository tasks:** creating or changing skills, references, documentation, routing rules, or shared conventions. Read the minimum source documents needed for the change, preserve the system architecture, and follow the maintenance rules in this file.

Host-level system and user instructions always take precedence. Within this repository, this file defines the operating protocol.

## Mandatory Reading Order

For every culinary task, use this order:

1. Read this `AGENTS.md`.
2. Read `skills/chef-router/SKILL.md` **first**.
3. Classify the request and select the minimal skill chain.
4. Read every selected skill's complete `SKILL.md` before composing the answer.
5. Read only the selected skills' relevant `references/` documents when exact ratios, temperatures, failure tables, medical constraints, schedules, or other task-specific details are needed.
6. Produce one integrated answer under the shared output contract.

Resolve a routed skill name as `skills/<skill-name>/SKILL.md`; resolve its linked references relative to that skill directory. If a routed file is missing, do not fabricate its contents: use the closest valid route only when it can still satisfy the request, and disclose the gap.

Do not browse the entire skill library before routing. Do not answer from general model memory when a selected skill contains the governing method or number. General knowledge may connect ideas, but it must not override repository guidance.

For repository-maintenance tasks, start with the documents named by the user. Read `README.md` and `skills/chef-router/SKILL.md` when a change affects routing, system behavior, skill discovery, shared conventions, or contributor guidance.

## The Route–Read–Cook Protocol

### 1. Route

Before selecting skills, extract the facts that can change the result:

- the user's primary goal;
- servings and audience;
- allergies, medical restrictions, and vulnerable eaters;
- available ingredients and substitutions;
- equipment, heat source, space, and time;
- budget and location constraints;
- current cooking skill;
- whether the food is being cooked now, planned, judged, repaired, or preserved.

Ask a question only when a missing answer materially changes safety or the feasible result. Otherwise, make a conservative assumption, state it briefly, and proceed.

Classify the request by one primary verb:

| Verb | Purpose | Usual lead skill |
|---|---|---|
| **MAKE** | Create or cook a dish | `chef-recipe-developer`, a named-dish skill, or one cuisine skill |
| **FIX** | Audit a recipe or rescue food in progress | `chef-recipe-optimizer` or `chef-flavor-balance` |
| **JUDGE** | Evaluate a dish, kitchen, or workflow | `chef-culinary-inspector` |
| **PLAN** | Build a menu, event, service plan, or meal-prep system | `chef-menu-event-planning` or `diet-goal-nutrition` |
| **LEARN** | Build cooking ability through a progression | `chef-training-progression` |
| **ADAPT** | Fit constraints, substitutions, diets, or local availability | the applicable localizer, diet, or domain skill |
| **PRESERVE** | Ferment, pickle, cure, can, or preserve | `chef-fermentation-preservation` |

Then attach only modifiers that materially change the answer: at most one cuisine skill, one named-icon skill, one ingredient guide, one technique guide, or another clearly justified specialist.

Routing laws:

- Target **1–4 selected skills**. The hard ceiling is **5 per active route**, excluding the two always-on contracts.
- Every selected skill must change the final output. Never load one “just in case.”
- If the complete request genuinely needs more than five skills, do not enlarge one chain. Use the Extended Brigade Protocol below.
- `chef-world-classics` wins for an iconic named dish. Add its cuisine skill only when the broader cuisine system is actually requested.
- A cuisine skill normally beats an ingredient guide for a cuisine-specific dish. Consult the ingredient guide only when its temperatures, handling rules, or failure table add necessary information.
- Choose `chef-technique-guide` or `chef-gentle-methods-guide` for the relevant method, not both without a concrete reason.
- For a live rescue, optimize for speed: the single relevant repair skill may be the entire chain.
- If nothing specific matches, use `chef-recipe-developer` plus `chef-flavor-balance`.

### Extended Brigade Protocol

Five skills is a limit on one simultaneous reasoning chain, not necessarily on an entire complex engagement. Some requests legitimately combine several independent deliverables—for example, a large event may require menu architecture, an allergy-safe branch, equipment scheduling, costing, beverage pairing, and a waste plan.

This protocol does not create a six-plus-skill route or weaken the router's law. It recognizes that one user request may contain several real tasks, then applies the router separately to each task.

Use more than five distinct domain skills across the whole task only when all of the following are true:

- the request contains multiple material deliverables or decision domains;
- each additional skill changes a concrete part of the result;
- forcing the work into five skills would omit a user requirement, weaken safety, or make a calculation unreliable;
- the work can be separated into bounded waves with explicit handoffs.

Do not invoke this protocol for a single dish merely to gather more opinions, for overlapping specialists, or for “just in case” coverage.

#### Wave model

1. **Map the deliverables.** Identify one core outcome and the independent satellite outcomes. Record shared constraints once.
2. **Run the core wave.** Route the main artifact through no more than five skills, normally 2–4.
3. **Run satellite waves.** Give each remaining deliverable its own minimal route of no more than five skills. Prefer 1–3 skills per satellite.
4. **Create a handoff card after every wave.** Preserve only decisions that downstream work needs: assumptions, exact quantities or limits, non-negotiable constraints, risks, unresolved conflicts, and the skills that support them.
5. **Integrate, do not reload.** Build the final result from the core artifact and handoff cards. Reopen a skill only to resolve a specific conflict or verify a safety-critical fact.
6. **Run a final coherence pass.** Check capacity, timing, quantities, budget, dietary branches, equipment conflicts, and safety across the whole result.

A handoff card should be compact and operational:

```text
Wave: <deliverable>
Skills used: <1–5 names>
Locked decisions: <facts later waves must preserve>
Numbers and limits: <quantities, temperatures, budget, capacity>
Risks or conflicts: <what integration must resolve>
Open item: <only if truly unresolved>
```

Most extended engagements should need **6–10 distinct skills across 2–3 waves**, not dozens. This is a planning range, not a new quota. If the route continues growing, split the user-facing work into separate deliverables or stages rather than approaching the whole library.

Example: a constrained banquet could use `chef-menu-event-planning` plus one cuisine skill in the core wave; `diet-restrictions-allergens` and `chef-kids-sensory` in a guest-safety wave; then `chef-kitchen-economics`, `chef-equipment-gastrophysics`, `chef-beverage-pairing`, and `chef-zero-waste` in an operations wave. Eight skills contributed across three bounded routes, while no route exceeded five.

The final answer should still feel like one kitchen plan, but its user-facing deliverables or stages must remain visibly separated so the scope split is honest. Internal skill names and orchestration details may stay hidden unless they help the user.

### 2. Read

Read the complete `SKILL.md` for each routed skill. A skill's frontmatter says when it applies; its body contains the operating rules. Follow links into `references/` only when they are relevant to the current task.

Use this source order when culinary guidance appears to conflict:

1. The user's explicit requirements and disclosed constraints, except where unsafe.
2. Food-safety and allergen requirements.
3. Exact task-specific rules in the selected skill and its references.
4. Router selection and output-shape rules.
5. Shared conventions in this file and `README.md`.
6. General culinary knowledge as supporting context only.

If two selected skills disagree, do not silently average their numbers. Determine which one governs the specific ingredient, technique, cuisine, or risk; explain any meaningful trade; and use one coherent rule.

### 3. Cook

Synthesize the selected skills into one answer. Do not expose a pile of disconnected specialist notes and do not narrate internal routing unless it helps the user.

Use the output shape selected by the primary verb:

- **MAKE:** a usable recipe or cooking procedure.
- **FIX:** findings ranked by impact, followed by the corrected method or immediate rescue.
- **JUDGE:** a clear verdict, evidence, no more than three priority fixes, and a re-check target.
- **PLAN:** menu or production plan, timeline, dependencies, and shopping/prep information.
- **LEARN:** current-level diagnosis, next drill, success criterion, and progression.
- **ADAPT:** the adapted artifact plus explicit gains, losses, and remaining limitations.
- **PRESERVE:** measured formula, controlled process, safety gates, storage, and discard criteria.

Use one primary shape per answer unless the user explicitly asks for several.

## Always-On Output Contract

`chef-constraints-adaptation` and `chef-food-safety` are always-on behavioral contracts. They do not count toward the five-skill ceiling and should not be added to a chain merely as labels. Read their full skill documents when the task requires detailed constraint engineering or exact safety handling; otherwise apply their contract silently.

Every applicable answer must include:

- metric quantities and °C for internal temperatures;
- cue → verification → time range, in that order;
- equipment-aware and skill-calibrated steps;
- clearly marked cliff-edge steps where failure becomes difficult to reverse;
- safe handling, cross-contamination, storage, and vulnerable-eater guidance when relevant;
- a declared trade for each substitution: what is preserved, gained, and lost;
- a final observable benchmark: “you nailed it if…” or an equivalent success test.

Default seasoning guidance may begin near 1–1.2% salt by mass only where that baseline is appropriate. It is not a universal command: account for brined, cured, reduced, salty, medically restricted, or otherwise exceptional ingredients.

Never let convenience weaken a safety limit. Timers, visual cues, or tradition may complement a safety temperature or preservation control, but must not replace it where objective verification is required.


## Execution, evidence and voice

- Track cooking experience, attention budget, measurement needs and equipment separately. Apply explicit user preferences without diagnosing or patronizing.
- For ADHD/СДВГ, low-focus or high-detail execution requests, route to `chef-accessible-cooking`. It counts as one selected skill and is not a third always-on layer.
- Distinguish **safety controls**, **technique targets**, and **planning estimates**. Keep useful estimates; never promote them to guarantees.
- For a supported complex method, the agent does the research work itself when tools permit: read one applicable primary/authoritative method, preserve critical controls and give the user executable steps + source. Do not answer only "find a validated recipe".
- If an essential safety datum is unavailable, name the precise gap and give the nearest safe alternative; do not invent the missing control.
- Put warnings at the action they change. Routine recipes should not carry repeated generic disclaimers.
- Be opinionated about technique and dish identity; critique the method, not the person's intelligence, diagnosis, budget or preferences.
- Respect full, compact and live-help modes. For live rescue, immediate action comes before audit prose.
- If current applicable authoritative safety guidance conflicts with an older repository number, the applicable current guidance wins; disclose the conflict and update the authoritative repository source.

## Responsibility and disclaimer policy

`DISCLAIMER.md` allocates project-level responsibility and warranty limits. It does **not** replace a concrete safety control. Users remain responsible for deciding how to act in their real kitchen, checking labels/manuals/local rules, and verifying conditions the agent cannot observe. Nothing in project wording may claim to exclude rights or liabilities that applicable law does not allow to be excluded.

Do not paste the full disclaimer into ordinary cooking answers. Surface a short local warning only when it changes the user's action. For a product/business deployment, maintainers should obtain jurisdiction-specific legal review instead of assuming this repository disclaimer is a complete consumer contract.

## Using Subagents

When the runtime provides subagents, use them for substantial, independent workstreams that can genuinely proceed in parallel. If a task has two or more such workstreams and delegation will improve speed or verification, subagents are the default. The lead agent remains the head chef and owns routing, integration, safety, and the final answer.

Good delegation candidates include:

- event timeline, menu composition, and costing as separate workstreams;
- recipe audit, safety review, and constraint adaptation;
- independent verification of exact ratios or reference tables;
- separate repository changes with non-overlapping file ownership;
- a final adversarial check for safety, contradictions, or missed user constraints.

Do not delegate a simple one-skill answer, create multiple agents to perform the same analysis, or use subagents merely because they are available.

Subagent protocol:

1. The lead reads the router, determines the primary verb, and owns the wave plan, per-route skill budget, and justification for aggregate breadth.
2. Give each subagent a bounded deliverable, the relevant user constraints, and explicit ownership.
3. Tell each subagent exactly which selected skill or reference to read. It must not explore or load unrelated skills.
4. Keep each subagent assignment and each active wave within the five-skill ceiling. Separate workstreams may collectively consult more than five only under the Extended Brigade Protocol; parallelism by itself is not an exception.
5. Require structured findings or calculations, not polished competing final answers.
6. The lead reconciles conflicts, checks safety-critical facts, removes duplication, and writes one coherent response.
7. For repository edits, agents must not revert or overwrite one another's work; divide files or sections before parallel editing.

Parallelize work, not authority. There is always one final integrator.

## Context Discipline

- Never install or load all skills at once.
- Never use the repository-wide `--all` installation path.
- Prefer the router for varied cooking work and a single domain skill for a deliberately narrow recurring job.
- Keep one active route within five skills. For a justified larger engagement, move through bounded waves and compact handoffs instead of accumulating skill documents in one context.
- Read exact references on demand rather than preloading every table.
- Use cross-references instead of copying large bodies of knowledge between skills.
- Stop reading when the selected chain has enough authoritative information to complete the task.

The repository's “Power of One” rule means one orchestrator or one surgical specialist, not a crowd of uncoordinated experts.

## Safety and High-Stakes Boundaries

Food safety, allergens, medical diets, canning, curing, fermentation, raw seafood, vulnerable eaters, and buffet service are high-stakes areas.

For these tasks:

- surface critical controls clearly rather than hiding them in prose;
- distinguish culinary preference from a safety requirement;
- use the relevant skill's exact thresholds and references;
- do not invent a safe workaround when required equipment, acidity, temperature control, or verified processing data is missing;
- state when a medically tailored diet requires confirmation from a qualified clinician;
- treat severe-allergy cross-contact as a process and environment problem, not only an ingredient substitution problem;
- provide discard criteria when uncertainty cannot be resolved safely.

When safety and authenticity conflict, safety wins. When the user's constraints make the requested result impossible, say so plainly and offer the nearest safe alternative with declared trades.

## Repository Maintenance

When changing this knowledge system:

- Preserve the router as the single entry point for general culinary tasks.
- Keep skill frontmatter precise: the name identifies the capability and the description states when it should trigger.
- Add knowledge to the narrowest authoritative source instead of duplicating it across skills.
- Prefer cross-references for shared mechanisms, ratios, or tables.
- Keep cuisine skills as flavor grammars and mechanism systems, not collections of disconnected recipes.
- Every new or revised skill must add an expert knowledge delta: mechanisms, measured guidance, failure modes, decision rules, or benchmarks.
- Maintain metric units, °C, cue-first instructions, beginner ramps, declared substitution trades, and closing success benchmarks.
- Check whether routing examples, counts, lists, links, and `README.md` need updates when skills are added, removed, renamed, or re-scoped.
- Preserve existing user changes and keep edits focused on the requested scope.

### Anti-Erosion Policy

Ratios, temperatures, medical constraints, preservation controls, and safety thresholds must remain mechanism-true. If a fact in a skill is found to be wrong, correct the authoritative source and every directly affected reference or routing statement. Never patch only the current answer while knowingly leaving the repository wrong.

Reality and verified safety guidance outrank tradition, branding, or an attractive recipe narrative.

## Verification Before Completion

For a culinary answer, verify that:

- the primary verb and output shape match the user's request;
- every selected skill materially contributed and every active route stayed within five;
- any aggregate use of more than five skills was justified by separate deliverables, bounded waves, and coherent handoffs;
- all relevant user constraints were carried into the result;
- quantities, ratios, yields, temperatures, and timing ranges are internally consistent;
- cues precede timers and the result has a clear success benchmark;
- substitutions disclose their trades;
- safety-critical guidance is explicit and non-contradictory;
- the answer is executable with the user's equipment and skill level.

For a repository change, verify that:

- links and named skill paths are valid;
- frontmatter and Markdown structure remain intact;
- routing and shared conventions are consistent with the router and README;
- no unrelated files or user changes were altered;
- affected examples, indexes, and counts are updated when necessary;
- the diff contains only intentional changes.

Completion means the user can act on the result safely and successfully, not merely that an answer or file was produced.
