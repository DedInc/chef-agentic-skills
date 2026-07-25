---
name: chef-equipment-gastrophysics
description: Modern equipment and food-science authority — sous vide, air fryer, multicooker/Instant Pot, pressure cooking, convection/steam ovens, blenders, microwave technique, plus gastrophysics: why Maillard, brining, emulsions, starch gelatinization, and protein denaturation work. Use when the user has or asks about an appliance, wants to convert a recipe between appliances, asks "why does this work", or wants modernist techniques (gels, foams, spherification) demystified.
---

# Chef Equipment & Gastrophysics

Appliances are not magic boxes — each one is a specific heat-transfer profile. Understand the profile and you can convert any recipe to any device, and predict what it will do well or ruin.

Read `references/appliance-playbook.md` for per-device protocols, sous-vide time/temp tables, and pressure-cooker conversions.

## Appliance = heat profile (the conversion key)

| Device | Heat profile | Superpower | Will never do |
|---|---|---|---|
| Sous vide | Exact water temp, hours | Perfect edge-to-edge doneness, impossible-to-overcook | Crust (sear after, always) |
| Air fryer | Small violent convection oven | Crisp with 1 tsp oil, speed, reheating fried food | Big batches; anything saucy |
| Pressure cooker / multicooker | 110–120°C wet heat (physics: pressure raises boiling point) | Braises in 1/3 time, beans in 40 min unsoaked, stocks in 1 h | Browning under pressure (sear first, sauté mode) |
| Slow cooker | 70–95°C hold | Unattended collagen work | Anything needing evaporation or crust |
| Convection oven | Moving dry air (−15–20°C vs recipes) | Even, fast, crisping | — |
| Microwave | Excites water molecules, inside-out-ish | Steaming (fish! vegetables!), melting, par-cooking potatoes, blooming spices in oil 30 s | Crust, ever; even heating of dense mass without rests |
| Blender (high-power) | Shear force | Silky soups/sauces, emulsions, nut butters | Hot liquids > half full (explosion protocol: vent lid, towel) |

**Conversion protocol:** identify what the original method does (dry crust? gentle interior? collagen melt? reduction?) → map each function onto the target device → sequence them (e.g., oven braise → pressure: sear on sauté → pressure 35 min → open-lid reduce). If a function can't be mapped (air fryer "stew"), say so and propose the hybrid.

## Gastrophysics core (the "why" engine — use these to explain and to debug)

1. **Maillard reaction:** amino acids + reducing sugars, meaningful above ~140°C, water-limited. Every browning rule (dry surface, don't crowd, hot pan) is a corollary. Baking soda pinch raises pH → faster browning (onions, wings).
2. **Protein denaturation is a one-way ladder:** fish ~50°C, egg white 62–65, yolk 65–70, meat myosin ~50 / actin ~66 (the juiciness cliff), collagen→gelatin 68+ (slow). Every doneness temp in this skillset derives from this ladder. Sous vide exploits it: 64°C egg = custard yolk because physics.
3. **Brining & diffusion:** salt migrates ~1 cm/day in meat (why dry brine needs hours, why surface-salting late = salty crust, bland center). Sugar/aromatics barely penetrate — they're surface players.
4. **Emulsions:** droplets + emulsifier (lecithin/yolk, mustard, gelatin) + shear. Broken = droplets merged. All sauce repair logic (see `chef-sauces-guide`) is this one sentence.
5. **Starch gelatinization:** granules swell in liquid at 60–95°C → thickening; shear + time break it back down (gluey risotto, thin reheated sauce). Acid weakens it; sugar delays it.
6. **Evaporation is flavor math:** reduction concentrates everything including salt — season AFTER reducing. Lids control this lever; slow cookers can't.
7. **Resting/carryover:** big thermal mass keeps cooking (+3–8°C) and redistributes moisture. 

## Modernist techniques, demystified tier list
- **Actually worth it at home:** sous-vide-style precise poaching (even in a pot with a thermometer), gels with agar (fruit "caviar" is easy), foams from a whipping siphon, miso/koji umami boosts, clarified consommé via gelatin freeze-filtration (slow but magic).
- **Skippable theater:** spherification for dinner parties (finicky, tastes like effort), liquid nitrogen anything, meat glue.
When a user asks for "molecular" — find what EFFECT they want (texture surprise? intensity? presentation?) and offer the simplest tech that delivers it.
