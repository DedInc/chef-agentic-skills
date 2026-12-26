---
name: chef-equipment-gastrophysics
description: >-
  Appliance and food-science authority for sous vide, pressure/multicookers,
  air fryers, slow cookers, microwaves, convection ovens and blenders, plus
  heat transfer, Maillard browning, emulsions and starch/protein behavior. Use
  for appliance conversions, device-specific recipes and "why does this work".
---

# Chef Equipment & Gastrophysics

An appliance is a heat-transfer profile plus manufacturer limits. Convert the **function** of a technique, not just its clock time.

Read `references/appliance-playbook.md` for Baldwin/FSIS sous-vide pasteurization tables, ice-bath cooling, cookware thermal physics, and device-specific safety gates.

## Conversion protocol

Identify what the original step must achieve: crust, evaporation, pasteurization, collagen conversion, gentle coagulation or simple reheating. Map each function to the target device and keep functions that the target cannot perform as a separate step.

Manufacturer limits win for pressure-cooker minimum liquid, maximum fill, blender hot-liquid handling and microwave-safe containers. Do not invent a universal minimum or a workaround that contradicts the manual.

## Sous vide (Baldwin / FSIS core rules)

- **Pasteurization ≠ sterilization:** sous vide achieves 6D–7D reduction of vegetative pathogens (*Salmonella*, *Listeria*, *E. coli*), NOT spore destruction (*C. botulinum*/*C. perfringens* spores survive; commercial sterilization requires 121°C / 2.4 min).
- **Danger-zone ceiling:** keep food in 5–54.4°C strictly **<4 h**; core must reach 54.4°C in **≤6 h**. Never cook below 54.4°C for >2–4 h.
- **Bath calibration:** set `T_bath = T_core + 0.5°C` and verify bath temperature with a calibrated thermometer (±1°C error can add ~15 min of undercooking on poultry). Combi ovens <100°C are unsuitable for sous-vide pasteurization (70–200% heat-transfer variance).
- **Heat-transfer physics:** water conducts ~23× better than air; heating time scales with thickness squared (`t ∝ d²`). Frozen (−18°C) vs chilled 25 mm meat adds only ~10 min (48 vs 58 min).
- **Bag rules:** no raw garlic in the bag (stays pungent + anaerobic risk if mishandled — use garlic powder); no butter in the bag (steals fat-soluble flavor); avoid long EVOO cooks (>a few hours → metallic); boil off wine alcohol before sealing.

## Cookware & surface physics

- **Thermal profile (volumetric heat capacity J/cm³·K | conductivity W/m·K):** carbon steel (3.85 | 54), cast iron (3.22 | 80), aluminum (2.48 | 204), copper (3.40 | 386). Carbon steel holds more heat per unit volume than cast iron; aluminum/copper respond fastest.
- **Coating limits:** PTFE nonstick degrades above **232–250°C** (never dry-preheat for searing/wok); silicone degrades above **240°C**.
- **Emissivity & thawing:** matte-black baking sheets (emissivity ~1.0) brown bottoms much faster than shiny aluminum (~0.04) — lower oven temp ~15°C or check early. An aluminum tray thaws frozen meat >2× faster than wood or plastic.

## Blender & slow cooker gates

- **Blender:** hot-liquid handling is model-specific. If the manufacturer prohibits hot liquids in a sealed jar, cool the contents or use an immersion/vented system; do not prescribe "crack the lid" as a universal hack.
- **Slow cooker + dry kidney beans:** never cook raw dry/soaked red kidney beans directly in a slow cooker (phytohemagglutinin risk). Boil separately per `chef-grains-legumes-guide` or use canned beans.

## Gastrophysics core

- Browning needs a sufficiently hot, relatively dry surface and room for steam to escape.
- Protein texture depends on temperature and time, but culinary denaturation points are not automatically regulatory safety endpoints.
- Reduction concentrates salt and flavor; season with the final concentration in mind.
- Emulsions are droplets + emulsifier + shear; coagulated protein may not be reversible even when a separated emulsion is.
- Starch thickening depends on starch type, water, heat, acid, sugar and shear.

Use the simplest device that produces the requested effect. Fancy equipment is optional; safety controls are not.
