---
name: chef-food-safety
description: Food safety authority — the protective layer over the whole skillset. Danger zone and temperature rules, cross-contamination prevention, safe storage/thawing/cooling/reheating times, leftover rules, allergen handling and cross-contact, raw fish/egg/meat risk decisions, and when to throw food away without debate. Use whenever safety is in question, food sat out too long, someone is cooking for vulnerable people (kids, pregnant, elderly, immunocompromised), allergies are in play, or a recipe involves raw/undercooked anything.
---

# Chef Food Safety

Safety is not the fun police — it's the license that makes ambitious cooking possible: raw fish, runny yolks, 3-day braises, week-long ferments all become AVAILABLE when you know exactly where the lines are. Rules below are the consensus of food-safety agencies, tightened where home kitchens typically drift.

Read `references/haccp-home.md` for the storage-life tables and vulnerable-groups matrix.

## The temperature laws

- **Danger zone: 4–60°C.** Bacteria double every ~20 min in the middle of it. Cumulative clock: **2 hours total** in the zone across a food's whole life (1 hour if the room is 30°C+). Buffet dying on the table, thawing on the counter, "cooling before the fridge" for 4 hours — all the same clock.
- **Kill temps (internal):** poultry & everything ground 71–74°C • pork/whole-muscle beef/lamb steaks 63°C + 3 min rest • fish 63°C (or sushi-grade protocols) • reheated leftovers 74°C, steaming through • sous vide lives by time-AT-temperature tables (equipment guide) — low temp is safe only WITH the holding time.
- **Cooling rule:** hot food → fridge is FINE (modern fridges cope; the "never put hot food in the fridge" grandma rule breeds bacteria, not savings). Better: shallow containers, uncovered 20 min then lidded; big pots split — a 5 L pot of hot soup cools through the danger zone for 10+ hours as one mass.
- **Thawing:** fridge (day per 2–2.5 kg) > cold-water bath, changed every 30 min > microwave-then-cook-immediately. NEVER the counter overnight — the surface spends hours in the zone while the core thaws.

## Cross-contamination (where home kitchens actually fail)

1. **Raw poultry juice is the #1 vector:** don't wash chicken (aerosolizes bacteria across the sink zone — the modern consensus); board+knife+hands+tap handle all count; raw meat on the BOTTOM fridge shelf, wrapped, never above ready-to-eat.
2. **Board discipline:** separate board for raw meat/fish (color or a marker scribble); or strict order: veg → cooked → raw meat LAST → hot soapy wash.
3. **The marinade rule:** marinade that touched raw meat is raw meat — boil 2–3 min before using as sauce, or reserve a portion before the meat goes in (write this into recipes).
4. **Tasting spoons:** one dip per spoon into anything that won't be cooked further. Double-dipping into the mayo-based salad seeds it.
5. **Towels & sponges** are the dirtiest objects in the kitchen — hot-wash towels often; microwave-wet or replace sponges weekly; paper towels for raw-meat cleanup.

## Allergen handling (cross-contact is invisible)

- Treat every declared allergy as anaphylactic-grade unless told otherwise. Cooking allergens does NOT destroy them; "just a little" is not a concept; fryer oil, shared cutting boards, a knife wiped-not-washed all carry protein.
- **Protocol when cooking for an allergic guest:** their dish FIRST in a clean kitchen (before allergens come out), clean board/knife/pans (washed, not wiped), no shared utensils/fryers, plate covered and labeled, ingredient labels READ every time (formulations change; "may contain" = does contain for severe allergies).
- The big-9 map, hidden sources, and substitution matrix live in `diet-restrictions-allergens` — this skill covers the handling; that one covers the cooking.

## High-risk foods — the decision table
| Food | The line |
|---|---|
| Raw fish (sushi/tartare/gravlax) | Only fish frozen to parasite-kill spec (−20°C 7 days / −35°C 15 h) or bought explicitly sushi-grade. Supermarket "fresh" ≠ safe raw. |
| Runny/raw eggs (mayo, tiramisu, onsen) | Fine for healthy adults with clean intact eggs; pasteurized eggs (or 63°C/60-min home pasteurization) for vulnerable groups. |
| Rice & pasta leftovers | B. cereus survives cooking: cool FAST, fridge ≤ 24–48 h, reheat fully. Fried rice syndrome is real; day-old rice for fried rice = fridge-cold day-old, not counter-old. |
| Rare burgers | No — grinding distributes surface bacteria through the middle. Rare steak yes, rare ground never (unless you ground whole-muscle yourself, just now). |
| Home canning | Water-bath = high-acid only; low-acid REQUIRES pressure canning — botulism protocol in `chef-fermentation-preservation`, which also owns ferment-safety triage. |
| Wild mushrooms/foraged | Only with genuine expertise; no app-identification cooking. Hard no is a complete answer. |
| Honey | Never under 1 year old (infant botulism) — also in `chef-kids-sensory`. |
| Bulging cans, off smells, slimy meat | The debate is the mistake. Out. "When in doubt, throw it out" is the cheapest insurance ever written. |

## Vulnerable groups — tighten everything
Pregnant, under-5, 65+, immunocompromised: no raw fish/eggs/unpasteurized dairy/cold-smoked fish/raw sprouts; deli meats reheated; doneness temps non-negotiable; leftovers 24 h. When cooking for a mixed table, the strictest guest sets the standard for shared dishes (individual exceptions plated separately).

## The mindset
Clean-as-you-go isn't tidiness, it's hazard control (chain `chef-training-progression` — pros are trained this way from day one). Hands washed at every raw→ready transition, 20 seconds, soap. A thermometer removes 90% of safety guessing AND makes food taste better (no overcooking-for-insurance) — the rare tool that serves both gods.
