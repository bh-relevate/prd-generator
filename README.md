# PRD Generator

A Claude Skill that turns project briefs, conversations, or feature descriptions into structured Product Requirements Documents (PRDs). It produces two files: a `.docx` for circulation and review, and a `.md` that serves as a portable working reference and as input to downstream deliverables (work breakdown structures, measurement plans, POC decks).

## What it does

Give Claude a project brief, uploaded documents, or just a description of a product idea, and the skill will:

- Extract everything it can from the context you've already provided, and map it to PRD sections
- Ask targeted questions only for critical gaps (users, problem, success criteria, scope boundaries) rather than a long intake form
- Draft a PRD of up to 15 sections, omitting sections that don't apply and noting what was left out
- Auto-generate requirement IDs with a project-specific prefix (e.g. `US-CN01`, `FR-CN-01`, `R-CN-01`)
- Tag every user story and functional requirement with a MoSCoW priority (Must / Should / Could) so the PRD maps cleanly onto a WBS
- Write success metrics with a definition, target, and measurement method so they translate into a measurement plan
- Default to a business-value-first, plain-language tone, shifting toward technical precision when the audience is engineering

## What's in this repo

```
prd-generator/
├── SKILL.md                    # Skill definition: triggers, workflow, ID conventions, tone, quality checks
└── references/
    └── prd-template.md         # Full 15-section PRD template the skill follows
```

`SKILL.md` is the entry point. It defines when the skill activates and the step-by-step workflow, and it points Claude to `references/prd-template.md` for the section-by-section structure when it is time to write.

## The 15 sections

1. Executive Summary
2. Product Overview
3. Goals & Objectives
4. User Personas
5. User Stories & Requirements
6. System Architecture
7. Functional Requirements
8. Non-Functional Requirements
9. User Interface Requirements
10. Technical Specifications
11. Assumptions & Dependencies
12. Out of Scope
13. Success Metrics
14. Risks & Mitigations
15. Appendix

Sections that don't apply (for example, System Architecture for a purely process-oriented project) are omitted and the document is renumbered. Omitted sections are listed in a note at the end of the document.

## Requirements

- A Claude product that supports Skills: **Claude Code**, **Claude Cowork**, or **claude.ai**
- The **docx skill** (or equivalent Word-document capability) available in the same environment, since this skill hands off to it to produce the `.docx` output

## Installation

### Claude Code (CLI)
1. Copy the `prd-generator/` folder into your skills directory, typically `~/.claude/skills/` (available across all projects) or `.claude/skills/` inside a specific repo.
2. Restart or reload Claude Code so the skill is picked up.

### Claude Cowork / claude.ai
1. Open your skill or Project settings and add a custom skill.
2. Upload the entire `prd-generator/` folder (or a zip of it) with the structure intact: `SKILL.md` at the top and `references/prd-template.md` inside. Flattening the folders will break the template reference.
3. Enable the skill.

> If your environment expects a zip, zip the `prd-generator/` folder itself (not just its contents) so it unpacks to `prd-generator/SKILL.md`.

## Usage

Once installed, just ask naturally. You don't need to name the skill:

- "Create a PRD for this project" *(with a brief or notes attached)*
- "Write up requirements for [feature or product]"
- "Turn this project brief into a PRD"
- "Document the product scope for..."

Claude will review what you've provided, ask only about critical gaps, then produce `[Project_Name]_PRD.docx` and `[Project_Name]_PRD.md`. It finishes by noting which sections were drafted from inferred content and need review, which were omitted, and any open questions.

## Customizing

- **Section structure and defaults**: edit `references/prd-template.md` to add, remove, or reword sections, change table columns, or adjust the cover-page fields
- **Tone**: the "Tone and framing" section of `SKILL.md` defaults to business-value-first, non-technical language. Change it if your audience is primarily engineering
- **Domain framing**: the intro in `SKILL.md` describes the PRD structure as optimized for "healthcare, pharma, and enterprise digital projects." Edit it to match your own domain
- **Visual styling of the `.docx`**: formatting comes from the docx skill, not this one. Apply your own brand colors and fonts there or in a follow-up request

## Downstream workflow

The PRD is designed to feed other deliverables:

| Downstream deliverable | What it draws from |
|---|---|
| Work Breakdown Structure | Prioritized user stories and module-grouped functional requirements |
| Measurement Plan | Success Metrics (definition, target, measurement method) |
| POC / Demo Deck | Product Overview, key user flows, and the Out of Scope section |

## License

Add a license file appropriate for your organization's policy before making this repo public.
