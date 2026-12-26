---
name: chef-baking-doughs-guide
description: >-
  Bread and dough engineering: baker's percentages, hydration, DDT temperature
  math, yeast conversions, altitude baking, dough development, fermentation
  stages, shaping and baking. Use for bread, pizza dough, flatbreads, yeasted
  dough, pasta or dumpling dough, recipe scaling and dough failures. Let
  chef-pastry-confectionery lead creams, chocolate, sugar work and laminated
  pastry; use chef-fermentation-preservation for starter maintenance.
---

# Chef Baking & Doughs

Own the dough, not every dessert. Choose the dough family before prescribing
water, mixing or fermentation. Do not apply wheat-bread gluten cues to all doughs.
Read `references/dough-baselines.md` for DDT formulas, rye/wheat reference tables,
Figoni weight conversions, pizza baking specs, and failure diagnosis.

## Formula before folklore

Set total flour to 100%; ingredient percentage = ingredient mass / total flour * 100.
Include flour and water contributed by preferments. A 100%-hydration starter
contains equal masses of flour and water; include both exactly once.
Do not count oil as water. Explain the basis used for enriched dough.

Example arithmetic, not a universal bread recipe: 500 g total flour and 325 g
water means 65% hydration; 10 g salt means 2% of flour. If 100 g of the starter
above is used, the remaining flour is 450 g and remaining water is 275 g.

## Yeast conversions & fermentation control

- **Yeast conversion by mass (King Arthur / Lesaffre / Hamelman):** **Fresh : Active Dry : Instant ≈ `1.00 : 0.40 : 0.33`** (e.g., 10 g fresh ≈ 4 g active dry ≈ 3.3 g instant). In everyday home baking, modern active dry and instant often swap ~1:1 with +15–20 min proof; rehydrate active dry strictly at **41–46°C** so dead cells don't leach gluten-slackening glutathione.
- **Dough temperature (Hamelman):** target **24–25.5°C** for wheat, **26.5–29°C** for rye (yeast dies ~59–60°C). Compute water temperature via DDT (`references/dough-baselines.md`).
- **Autolyse & folds:** 20–60 min flour+water rest cuts mixing up to 40% (skip for rye; include liquid levain/poolish if used). For artisan hearth loaves, stop mixing *before* a fully transparent windowpane (preserves carotenoids/flavor) and build strength with folds (>1.5 h wheat bulk). Use *bassinage* (>70% hydration: hold back some water until gluten forms).
- **Hidden dough enemies:** **scalding milk** to **82°C** (then cooling) denatures glutathione that otherwise weakens dough; **cinnamon** (and nutmeg/clove) inhibits yeast — either raise yeast or layer cinnamon onto rolled dough; **sugar >10%** slows standard yeast (use osmotolerant yeast).
- **Rye dough:** ~8% pentosans block gluten; rye starch gelatinizes at 50–60°C while amylases stay active to 80°C → **rye sourdough is mandatory** at high rye % to lower pH and prevent gummy starch attack. Wait **24–72 h** before slicing high-rye loaves.

## Scaling, altitude & substitutions

- Scale ingredient masses, not fermentation time or pan geometry linearly.
- **High-altitude baking (e.g., Almaty ~800–900 m+ — McGee / Figoni):** lower boiling point causes bubbles to over-expand and moisture to escape before structure sets. For cakes/quick breads: **increase liquid, reduce leavening (baking powder/soda), reduce sugar/fat slightly, add egg/flour, and raise oven temp slightly**. **Remove baking soda from cookies** at high altitude to prevent excess spread.
- **Convection ovens (Figoni):** reduce temp **−15°C (−25°F)** and time **−25%** (turn off heavy fan for soufflés/delicate sponges).
- **Whole-grain & GF:** when increasing whole-grain flour, add **+1% water per 10% whole grain** (plus 2–5% vital wheat gluten in yeasted dough if desired). Never promise 1:1 gluten-free wheat swaps; see `diet-restrictions-allergens` for the universal GF blend.
- **Staling:** bread stales fastest in the fridge (**0–10°C**, 1 day at 7°C ≈ 6 days at 30°C; reversible >60°C). Keep at room temp <=2 days or freeze sliced.

## Output

Give formula, staged method, dough cues, bake/check plan and cooling endpoint (slice tender bakes <=38°C).
For raw flour or egg dough, apply `chef-food-safety`: **NEVER taste raw flour dough** to check salt (weigh salt accurately at mise en place — overrides older bread-book advice!).

Sources: King Arthur Baking (https://www.kingarthurbaking.com/pro/reference/bakers-percentage), Hamelman *Bread* (2nd ed.), Figoni *How Baking Works* (3rd ed.), McGee (2004).
