# Creative Direction Modes

Use this choice for a new, substantial presentation. Do not force it for a one-slide edit or a quick wording correction.

## Present the choice before designing

Offer two clearly labelled choices in an actual tabbed or segmented interface when the host supports one. Otherwise show two selectable options in plain language. Do not silently choose for the user.

### Claude-led creative direction (recommended)

The assistant leads the creative direction. It studies the brief and material, then proposes:
- A central visual concept or organising idea, where useful.
- Mood and tone appropriate to the subject and audience.
- Colour palette with functional roles and rationale.
- Typography hierarchy and pairing.
- Image, illustration, diagram, and graphic language.
- Grid, margins, spacing, and layout behaviour.
- A small set of representative slide compositions.

The assistant may make routine design decisions independently. It must still ask about decisions that materially affect meaning, brand compliance, factual accuracy, or the user's intended outcome.

### User-led creative direction

The user supplies or approves the visual direction. Ask for only the missing essentials, such as references, brand rules, palette, typography, mood, or a preferred example. Translate those inputs into a consistent system without overriding them for stylistic preference.

When the user provides visual references and asks to choose a direction, follow `reference-driven-mode.md` and its approval gates.

## Switching control

The user may switch modes at any time. Preserve approved work and decisions; do not restart the deck or discard existing slides.

The user may also take control of one slide or one design dimension (for example, typography, colour, image treatment, or layout) while the rest of the project remains assistant-led. Record the local override and apply it consistently where relevant.

## Approval boundaries

- Do not ask for approval of every routine choice in Claude-led mode.
- Do not proceed past an explicit approval gate in reference-driven mode.
- Do not treat silence as approval when the user has explicitly requested staged review.
- If the host cannot render interactive tabs, state the two modes as selectable choices without pretending a tab UI exists.
