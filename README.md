# Presentation Architect v1.7

A presentation art-direction and editorial-design skill for creating, restructuring, critiquing, and refining slide decks.

Presentation Architect is the **creative and editorial layer**: it shapes the story, content, visual system, slide compositions, and quality review. It works alongside production tools such as PowerPoint and Canva rather than pretending to replace them.

## What's included

- `SKILL.md` — activation rules, creative-direction workflow, slide planning, production handoff, and final standards.
- `references/design-principles.md` — content integrity, visual language, image use, layout, accessibility, and source handling.
- `references/creative-direction.md` — the two-mode creative direction choice and how to switch control during a project.
- `references/reference-driven-mode.md` — staged review and approval gates when the user supplies visual references.
- `references/visual-quality-check.md` — slide-level and whole-deck inspection, correction, and release checklist.
- `references/examples-and-templates.md` — reusable slide specs, art-direction briefs, and correction reports.
- `references/test-prompts.md` — prompts for testing activation and edge cases.

## Install

### Claude Code / agent skills

1. Download or clone this repository.
2. Place the `presentation-architect` folder in your agent's skills directory (for Claude Code, typically `.claude/skills/presentation-architect/`).
3. Keep the `references/` folder beside `SKILL.md`; do not separate the references from the skill.
4. Start a new conversation and ask for a presentation, deck, slide redesign, or presentation critique.

For a project-local install, use:

```text
your-project/
└── .claude/
    └── skills/
        └── presentation-architect/
            ├── SKILL.md
            └── references/
```

Agent skill discovery conventions vary by host. If your host uses a different skills directory, place the folder there while preserving this structure.

## Creative direction modes

At the beginning of a new full-deck project, offer a clear two-option, tab-like choice:

- **Claude-led creative direction** — recommended. The assistant proposes the concept, visual language, palette, typography, and layout system, then proceeds with sensible decisions while asking only about material uncertainties.
- **User-led creative direction** — the user defines or approves the visual direction first; the assistant translates it into a coherent deck system and follows the user's references and constraints.

If the host supports interactive tabs or segmented choices, use them. Otherwise present the two modes as clearly selectable choices, not as an assumed decision. Let the user switch modes at any point and take control of individual slides without restarting the project.

## Production tools

Use the available PowerPoint/PPTX or Canva integration for actual deck creation and editing. Do not claim a file was generated, rendered, or visually inspected unless the relevant action was completed. If production tools are unavailable, provide a build-ready slide specification.

## Version notes

This is a GitHub-ready reconstruction of the v1.7 skill package from the recovered canonical `SKILL.md` and retained v1.7 workflow decisions. The original historical ZIP and all of its archived/active reference files were not present in the accessible file library, so this repository does **not** claim to be a byte-for-byte copy of the earlier 30-file archive. The core skill text is preserved; the supporting references in this repository are consolidated, usable v1.7 companion documents.

## License

Choose and add a license before publishing if you want to grant reuse rights. No license is implied by this repository.
