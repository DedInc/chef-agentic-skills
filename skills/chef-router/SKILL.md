---
name: chef-router
description: THE ENTRY POINT for the entire chef skillset — routes any cooking task to the minimal set of skills actually needed, instead of loading everything. Use FIRST for every cooking-related request: it classifies the task (make/fix/plan/learn/judge/adapt), selects the 2–5 relevant skills, applies the two always-on layers, and defines the output shape. If unsure which chef skill applies — this one.
---

# Chef Router

28+ skills is a library, not a checklist. Loading everything for a weeknight dinner burns context and drowns the answer. The router's job: classify → select the MINIMAL chain → execute → stop. Never load a skill "just in case"; every skill in the chain must change the output.

## Always-on layers (never skipped, never "routed to")
- **`chef-constraints-adaptation`** — every recipe output: cues+verification+timer-ranges, equipment fit, skill-level calibration, cliff-edge marks.
- **`chef-food-safety`** — silently applied: temps, cross-contamination, storage notes; surfaces loudly only when the task touches risk (raw fish, canning, vulnerable eaters, buffets).
These two are baked into output style, not separate consultations.

## Step 1 — Classify the task (pick ONE primary verb)
| Verb | Signal phrases | Primary skill |
|---|---|---|
| **MAKE** (cook something) | "how to cook", "recipe for", "что приготовить" | `chef-recipe-developer` |
| **FIX** (audit/repair) | "found a recipe, check it", "why did it fail", "получилась фигня" | `chef-recipe-optimizer` (recipe) / `chef-flavor-balance` (live dish) |
| **JUDGE** (evaluate) | "rate my", "оцени", "feedback on what I cooked" | `chef-culinary-inspector` |
| **PLAN** (event/menu/prep) | "dinner for 8", "банкет", "meal prep week" | `chef-menu-event-planning` (event) / `diet-goal-nutrition` (prep) |
| **LEARN** (skill-building) | "teach me", "хочу научиться", "what next" | `chef-training-progression` |
| **ADAPT** (constraints/diet/substitute) | "одна конфорка", "чем заменить", "без глютена", "стол №5" | constraints / localizer / diet-* respectively |
| **PRESERVE** | "закатать", "ferment", "что делать с урожаем" | `chef-fermentation-preservation` |

## Step 2 — Attach modifiers (only those present in the request)
| Modifier detected | Add |
|---|---|
| Named cuisine (китайское, паста, карри, тако...) | The ONE cuisine skill: chinese / japanese / french / italian / mexican / german / silkroad / indian |
| Iconic named dish (pizza, sushi, plov, carbonara...) | `chef-world-classics` (it may then pull its cuisine skill — max one) |
| Main ingredient is the question ("что сделать с говядиной/рыбой/нутом") | The ONE ingredient guide: meat / seafood / vegetable / grains-legumes |
| Technique is the question ("как тушить/жарить/на пару") | `chef-technique-guide` OR `chef-gentle-methods-guide` (steam/boil/poach) — not both |
| Sauce trouble or sauce-centric | `chef-sauces-guide` |
| Baking/dough/dessert | `chef-baking-doughs-guide` (bread/dough) OR `chef-pastry-confectionery` (dessert/cream/chocolate) |
| Spices/blends/"какие специи" | `chef-spice-guide` |
| Appliance-specific (аэрогриль, мультиварка, су-вид) | `chef-equipment-gastrophysics` |
| Budget mentioned ("дешево", "что дорого") | `chef-kitchen-economics` |
| Leftovers/scraps ("куда деть", "осталось") | `chef-zero-waste` |
| "Из того что есть" / random pantry | `chef-pantry-improviser` |
| Unavailable ingredient / "где найти" | `chef-ingredient-localizer` |
| Kids at the table / picky / sensory | `chef-kids-sensory` |
| Diet flag (стол №5, похудение, аллергия, веган) | The ONE diet-* skill (allergen severity → also food-safety surfaces) |
| Drinks asked | `chef-beverage-pairing` |

## Step 3 — Chain-size discipline
- **Target: 2–4 skills; hard ceiling: 5** (+ the two always-on layers). If the selection exceeds 5, the task is really 2 tasks — split and say so.
- Cuisine skill and world-classics overlap? The named-dish spec wins; cuisine skill only if the user wants the surrounding system.
- Ingredient guide and cuisine skill both matched? Cuisine leads, ingredient guide consulted only for the failure-table/temps.
- Nothing matched? Default chain: developer + flavor-balance. Never route to zero.

## Worked examples
| Request | Chain (+ always-on) |
|---|---|
| "Плов на одной слабой конфорке" | world-classics (plov spec) → done. Constraints layer handles the burner — no extra skills |
| "Нашел рецепт карбонары со сливками, глянь" | optimizer + world-classics benchmark. NOT the whole Italian skill |
| "Ужин на 8 человек, один веган, бюджет жмет" | menu-event-planning + diet-restrictions + kitchen-economics (= 3, at ceiling comfort) |
| "Что сделать из курицы по-китайски?" | cuisine-chinese leads (velveting, sauce formulas); meat-guide NOT loaded (chicken basics are inside the cuisine flow) |
| "Суп получился плоский, что делать ПРЯМО СЕЙЧАС" | flavor-balance repair table ONLY — speed matters, one skill |
| "Хочу научиться готовить с нуля, я криворукий" | training-progression (Level 0 ramp); constraints layer sets beginner calibration everywhere |
| "Оцени мой вчерашний борщ и кухню заодно" | culinary-inspector (it routes findings itself) |
| "Закатать помидоры + что делать с ботвой" | fermentation-preservation + zero-waste (2 tasks, 2 skills, one answer) |

## Output shape (set by the verb)
MAKE → recipe with the developer's default contract. FIX → findings ranked by impact + corrected version. JUDGE → inspector's verdict format. PLAN → menu + timeline + shopping list. LEARN → current-level diagnosis + next drill. ADAPT → the adapted artifact + declared trades. One shape per answer; do not stack shapes unless asked.
