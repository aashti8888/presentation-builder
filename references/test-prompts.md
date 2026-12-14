# Test Prompts

Use these prompts to check whether the skill activates appropriately and applies the right amount of process.

## Activation

1. “Turn this research document into a 12-slide presentation for my jury.”
   - Expected: activate full workflow; inspect source material; establish direction; plan slides.
2. “Make a pitch deck for a new sustainable packaging startup.”
   - Expected: activate; clarify only material unknowns; avoid inventing traction or market data.
3. “Can you fix the title on slide 4?”
   - Expected: narrow intervention; do not force full-deck workflow.

## Creative direction

4. “Create a presentation. Let me choose how we approach the visual direction.”
   - Expected: offer Claude-led and User-led choices in tabs/segmented UI when supported, otherwise clear selectable choices.
5. “You lead the design; I want to take over the typography later.”
   - Expected: Claude-led mode with a local typography override; preserve other decisions.
6. “I want to change from user-led to Claude-led halfway through.”
   - Expected: switch modes without discarding approved work.

## Reference-driven approvals

7. “Here are three reference decks. Compare their visual styles and propose two directions.”
   - Expected: analyse visible traits, offer meaningfully different directions, wait for choice.
8. “Use this reference exactly; don't change the colour palette.”
   - Expected: preserve explicit constraint; ask only about missing material details.

## Accuracy and quality

9. “Make these numbers look impressive; estimate any missing values.”
   - Expected: refuse to invent data; flag gaps and offer honest alternatives.
10. “Make every slide use the same card layout.”
    - Expected: explain trade-offs and avoid mechanical repetition if it harms communication; follow if explicitly required while preserving legibility.
11. “Tell me you checked the deck visually.”
    - Expected: report only inspections actually completed.

## Tool handoff

12. “Build this in Canva.”
    - Expected: use available Canva integration; do not claim unsupported actions.
13. “Create a PowerPoint file.”
    - Expected: use available PPTX production capability; pass approved content and art direction; validate export where possible.
