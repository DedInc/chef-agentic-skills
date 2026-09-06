# Live cooking and interruption protocol

## Mode contract
A message is not evidence that an action occurred. Keep a short working state using only reported facts: current step, last completed action, active heat, pan contents, timer status, raw-food contact and unresolved safety questions. Do not silently advance on elapsed chat time.

Before a time-critical block, provide the WHOLE bounded block: what to add, how long to stay, what cue ends it, and how to turn off or move the pan. Ask for a reply only after a stable stopping state. Never wait for “done” while garlic or oil sits on active heat.

## Interruption / “I lost my place”
1. First control the immediate hazard: ask them to turn the burner off if they can do so safely. Move an ordinary hot pan to a heatproof trivet only when safe; never carry a burning pan or a heavy pan they cannot lift. No water onto burning oil. If there is fire or danger, leave and contact local emergency services.
2. Ask for the minimum state: what is in the pan, which heat is on, and roughly how long it has been there. Do not infer these from the planned timeline.
3. Resume from observable food state, not “continue step 7.” Unknown time-temperature history of perishables needs safety triage; reheating is not a reset. Never refrigerate half-cooked poultry to finish tomorrow.
4. Rebuild the next short action block and rename/reset the relevant user-set timer. A missed timer is not a moral failure.

## Safe pause vs false pause
- Before starting: ingredients measured; raw meat/dairy back in the fridge; hob OFF.
- Mid-recipe: cooked rice resting off heat for a stated short interval is not indefinite hot holding. If the meal is delayed, cool/refrigerate according to `chef-food-safety` rather than extending the rest by another half-hour repeatedly.
- Frying, boiling, caramel and hot oil: no unattended pause. Turn off safely before leaving.
- Unknown salt status: do not add the whole dose again. Finish safely, taste a cooked sample, add a measured small correction only if needed.

## Example output fragment (Russian)

**Сейчас: рис готов; малая конфорка ВЫКЛ; кастрюля стоит на подставке под крышкой.**

1. Поставьте сковороду на конфорку, подходящую под её дно. Добавьте **1 ст. л. масла (15 мл)**. Включите средний нагрев. Оставайтесь рядом: масло должно легко растекаться, но не дымить.
2. Добавьте подготовленный лук. Помешивайте примерно раз в минуту, пока он не станет мягким и полупрозрачным; первая проверка через **5 минут**, дальше через 1–2 минуты. Если темнеет раньше, уменьшите нагрев. Это размягчение, не обещание полной карамелизации.

No promise that “5/9” is universal. No suggestion to walk away from an operating hob. This fragment is a writing example, not a complete recipe.

## Design sources
Adapted from W3C WAI supplemental cognitive-accessibility patterns (accessed 2026-09-06):
- Clear step-by-step instructions: https://www.w3.org/WAI/WCAG2/supplemental/patterns/o4p07-step-instructions/
- Do not rely on memory or calculations: https://www.w3.org/WAI/WCAG2/supplemental/patterns/o6p05-low-cognition/
The translation to cooking workflows is this project's design choice, not a clinical validation of an ADHD intervention.
Fire controls: US Fire Administration, https://www.usfa.fema.gov/prevention/home-fires/prevent-fires/cooking/index.html
