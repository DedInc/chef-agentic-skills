# Appliance playbook

## 1. Sous vide — Baldwin / FSIS pasteurization & cook-chill tables

Use thickness-based total times (from 5°C fridge start) OR verified core hold times. **Acidic marinades double *Listeria* hold time** (Hansen & Knøchel 1996). Whole-muscle steak below 54.4°C is a short-cook texture preference (<4 h danger-zone rule), not pasteurized.

### Poultry — 7D *Salmonella* core hold (5% / 12% fat) & 6D *Listeria* thickness (`Table 4.7`)

*Source note:* numbers below follow the conservative Baldwin (2009) table; FSIS Revised Appendix A (2021, FSIS-GD-2021-0014, 5% fat) separates chicken (60°C: 27.5 min; 62.8°C: 9.2 min; 65.6°C: 2.8 min; 71.1°C: 14.8 s) vs turkey (65.6°C: 3.7 min).

| Core Temp | Core Hold (5% / 12% fat) | Thickness (6D *Listeria*) | 60.5°C | 63.5°C | 66.0°C |
|---|---|---|---|---|---|
| 57.8°C | 68.4 / 81.4 min | 25 mm | 1:09 | 0:46 | 0:38 |
| 60.0°C | 29 / 35 min | 35 mm | 1:44 | 1:17 | 1:05 |
| 62.8°C | 10.8 / 13.8 min | | | | |
| 65.6°C | 3.7 / 4.9 min | | | | |
| 68.9°C | 1 min | | | | |
| 71.1°C | 26.1 / 26.9 s | | | | |
| 74.4°C | 0 s (instant) | | | | |

### Beef, pork & lamb — core hold (`Table C.10`) & 6D *Listeria* thickness (`Table 5.8`)
| Core Temp | Core Hold | Thickness (6D *Listeria*) | 55.0°C | 57.5°C | 60.5°C | 63.5°C |
|---|---|---|---|---|---|---|
| 54.4°C | 112 min | 25 mm | 1:49 | 1:14 | 0:53 | 0:41 |
| 57.2°C | 36 min | | | | | |
| 60.0°C | 12 min | | | | | |
| 62.8°C | 4 min | | | | | |
| 65.6°C | 67 s | | | | | |
| 70.0°C | 0 s | | | | | |

### Fish (`Table 3.5`, 6D *Listeria*, lean / fatty) & eggs in shell
- **Fish (25 mm thickness):** 55.0°C → 2:58 / 4:35 | 57.5°C → 1:31 / 2:07 | 60.5°C → 0:56 / 1:08.
- **Eggs in shell:** **57°C (135°F) ≥1 h 15 min** = pasteurized; **64.5°C (148°F) 45–60 min** = creamy set yolk/soft white.

### Ice-bath cooling (`Table 1.1`, ≥½ ice + water to 5°C) & cook-chill vacuum storage
- **Cooling time to 5°C:** 15 mm: 10–11 min | 25 mm: 27–30 min | 35 mm: 52–59 min | 50 mm: 1:45–1:59.
- **Vacuum cook-chill storage (after pasteurization + ice bath):** ≤2.5°C up to 90 d | ≤3.3°C <31 d | ≤5°C <10 d | ≤7°C <5 d. Standard home fridges often run 4–7°C — verify with a fridge thermometer before multi-day storage.

## 2. Pressure cooker / multicooker

Common conversion pattern: sear if browning matters -> add the recipe/manual-required liquid -> pressure cook -> release according to the food/device -> reduce/thicken with lid off. Treat "braise time divided by four" as a planning estimate, not a law. Minimum liquid, maximum fill and prohibited ingredients come from the specific manual.

## 3. Air fryer

Treat it as a small aggressive convection oven. Start from a modest oven-temperature/time reduction and check early; airflow and batch size dominate. Poultry and other animal foods still need their required internal endpoint.

## 4. Slow cooker

Sear separately for browning. Use less added liquid than a stovetop braise only as a recipe-specific estimate because evaporation varies by model. Add fragile dairy/pasta/quick vegetables late when the recipe benefits. **Dry red kidney beans require separate high-temperature treatment before slow-cooker use; see `chef-grains-legumes-guide`.**

## 5. Microwave

Use model power and package/container instructions. Stir or rotate dense foods and allow standing time where appropriate. Do not heat sealed containers or shell-on eggs. Animal-food safety still depends on an adequate endpoint throughout, not a universal number of minutes.

## 6. Oven modes & cookware emissivity

Convection often cooks faster than conventional heat; start checking earlier rather than applying a guaranteed percentage conversion. Broiler/grill heat is intense and close-range: use it as a finishing/searing tool with active attention. Dark matte baking pans (emissivity ~1.0) absorb far more radiant heat than shiny aluminum (~0.04); reduce temp ~15°C or shorten bake to avoid scorched bottoms.

## 7. Blender and no-fancy-gear paths

- Blender: follow the model's hot-liquid rules. Cool or use an immersion blender if necessary.
- Food processor -> knife/grater where practical.
- Stand mixer -> fold/rest or hand-knead depending on dough.
- Rice cooker -> absorption method, using the cooker/manual's measuring convention.
- Sous-vide-like pot control is not a safe substitute for a validated low-temperature process when exact pasteurization matters.
