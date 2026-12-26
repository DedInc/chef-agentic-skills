---
name: chef-food-safety
description: >-
  Food-safety authority for cooking temperatures, cross-contamination, cooling,
  thawing, leftovers, raw or undercooked animal foods, vulnerable eaters and
  allergen handling. Use whenever safety is material, food sat out or storage
  history is uncertain, severe allergies are involved, or a recipe uses raw,
  low-temperature, preserved or otherwise high-risk food.
---

# Chef Food Safety

Safety controls are not texture preferences. Use current, applicable public-health guidance and state which jurisdiction/source governs when a number matters. Read `references/haccp-home.md` for storage, pathogen/toxin traps, water activity, mold triage, and decision tables.

## Cooking endpoints

For ordinary home cooking using the current FoodSafety.gov chart:

- Poultry, including duck, ground poultry, and stuffing inside poultry: **74°C (165°F) internal**.
- Ground beef, pork, veal, lamb and comparable non-poultry ground meat: **71°C (160°F) internal**.
- Whole cuts of beef, pork, veal and lamb: **63°C (145°F) internal + 3 minute rest**.
- Fin fish: **63°C (145°F)**, unless using another species-specific official endpoint.

Use a food thermometer where an objective endpoint governs safety. Color (premature browning or persistent pink at pH >6.0 / smoke rings), clear juices, firmness, dumpling float, shrimp curl, or a timer can help with quality but do not replace the required check. Low-temperature/sous-vide cooking is a separate complete time-temperature-thickness process (see Baldwin/FSIS tables in `chef-equipment-gastrophysics`); never convert a bath setting into a pasteurization claim by itself.

## Cross-contamination & raw-ingredient hazards

- Keep raw animal foods and their tools away from ready-to-eat food. Do not wash raw poultry. Wash hands with **soap and water** (alcohol hand sanitizers do NOT kill norovirus) and sanitize contaminated surfaces at raw-to-ready transitions.
- A marinade that contacted raw meat must be treated as raw: reserve a clean portion before contact, or bring used marinade to a **rolling boil for several minutes (conservatively 5 minutes)** before using as sauce.
- **Raw flour (*E. coli* / *Salmonella*):** never taste raw dough or batter, and do not give children homemade raw-flour salt dough to play with.
- **Raw/undercooked eggs:** neither Swiss meringue (50–55°C), Italian meringue (hot syrup cools to ~55–60°C in the bowl; high sugar increases *Salmonella* heat resistance), nor homemade acidic mayonnaise in the fridge is a validated pasteurization process. Use **pasteurized eggs** for no-bake mousses, torched meringues, mayo, carbonara, or soft eggs when serving vulnerable groups (note UK *British Lion* vs US FDA distinction in `/SAFETY.md`).
- **Allergies:** check the actual label (US Big 9 including sesame; EU 14) and the guest's stated restriction. Shared fryers, boards, utensils, condiment jars and preparation surfaces can create cross-contact. Never infer that `plant-based`, `tamari`, `ghee`, `einkorn/spelt`, or `gluten-free style` proves a product is safe for a specific allergy or celiac disease.

## Cooling, storage and reheating

Refrigerate perishable leftovers promptly in shallow portions; do not leave a large hot pot or broth on the stove overnight to "cool first" (*C. perfringens* doubles in <10 min at 43–45°C and its spores survive boiling). General leftover windows and rice-specific rules differ; choose the product-specific rule rather than averaging them.

This library uses the Food Standards Agency's conservative rice rule when no other jurisdiction is specified: cool cooked rice quickly (ideally within 1 hour), refrigerate it, use within **24 hours**, and reheat no more than once until steaming hot throughout. Boiling or reheating food does **not** destroy heat-stable toxins (*B. cereus* cereulide survives 121°C/30 min; *S. aureus* enterotoxin survives boiling) or reset previous storage history.

If time/temperature history is unknown and the missing fact changes the safety decision, ask that one fact or recommend discarding rather than inventing a safe history.

## Raw seafood, preservation and natural toxins

- Freezing can reduce parasite risk for appropriate fish (FDA: −35°C for 15 h or −20°C for 7 days; home freezers often fall short) but does not kill all harmful germs. `Sushi-grade` is not a complete safety process.
- For home canning, fermentation, curing and garlic/herbs in oil, route to `chef-fermentation-preservation` and use a validated product-specific method (non-acidified garlic/herbs in oil: ≤4°C for ≤4 days or freeze). Shelf stability cannot be inferred from flavor, smell, salt percentage or one pH statement alone.
- Never use raw stone-fruit pits/kernels (amygdalin releases HCN cyanide), toxic ornamental flowers (e.g., *Narcissus*), or unboiled dry red kidney beans (PHA lectin).

## Vulnerable eaters and medical constraints

Pregnancy, young children (<12 months: **no honey** due to infant botulism), older adults and immunocompromised people have stricter public-health guidance (e.g., *Listeria* in cold ready-to-eat foods, *Hepatitis E* in undercooked pork liver/boar, *Brucella* in unpasteurized dairy). Apply the user's known requirement or the applicable authority; medical nutrition belongs to `diet-medical-adaptation`.

## Discard rule

Bulging/leaking shelf-stable containers, obvious spoilage, unsafe time-temperature history, fuzzy mold on soft/wet foods, or a failed validated preservation process are not rescue projects. Do not taste or sniff food to prove it is safe.

Sources and project-level responsibility language: see `/SAFETY.md` and `/DISCLAIMER.md`.
