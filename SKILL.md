---
name: prd-generator
description: "Generate structured Product Requirements Documents (PRDs) from project briefs, conversations, or feature descriptions. Use this skill whenever the user asks to create a PRD, product requirements document, product spec, requirements spec, functional spec, or BRD — or when they describe a product idea and want it formalized into a structured document. Also trigger when the user says 'write up requirements for', 'document the product scope', 'create a spec for', or provides a project brief and asks to 'turn this into a PRD'. Produces both a .docx for circulation and a .md for ongoing reference and downstream artifact generation (WBS, measurement plans, POC decks). Do NOT use for technical architecture documents, API specs, or design system documentation — those are different deliverables."
---

# PRD Generator

Generate professional Product Requirements Documents following a proven structure optimized for healthcare, pharma, and enterprise digital projects. The output is designed to serve as the single source of truth that feeds downstream deliverables: work breakdown structures, measurement plans, POC decks, and design specs.

## Workflow

### Step 1: Assess available context

Before asking questions, extract everything possible from what the user has already provided — uploaded documents, conversation history, prior artifacts, or inline descriptions. Look for:

- Product or project name
- Business problem / opportunity
- Target users and their roles
- Desired capabilities or features
- Technical constraints or preferences
- Known integrations or dependencies
- Success criteria or KPIs
- What's explicitly out of scope
- Timeline or phase information

Map each extracted item to the PRD section it belongs in. Identify which sections have enough to draft and which have gaps.

### Step 2: Fill gaps (only what's missing)

If critical sections lack enough context to draft meaningfully, ask targeted questions — but only for what's actually missing. Group questions by theme rather than firing them one at a time. Critical gaps that warrant questions:

- **Who are the users?** (if no personas are inferable)
- **What problem does this solve?** (if no business context is provided)
- **What does success look like?** (if no KPIs or success criteria exist)
- **What's out of scope?** (if boundaries are unclear)

Non-critical sections (glossary, revision history, detailed API endpoints) can be drafted with reasonable defaults and flagged for review. Never block PRD generation waiting for nice-to-have details.

### Step 3: Generate the PRD

Read the full template at `references/prd-template.md` before writing. Then generate two files:

1. **Markdown file** (`[Project_Name]_PRD.md`) — clean, portable, serves as the working reference for future iterations and downstream artifact generation
2. **Word document** (`[Project_Name]_PRD.docx`) — professionally formatted for internal circulation and stakeholder review

Use the docx skill for Word document creation. Follow its gotchas (US Letter sizing, table widths in DXA, no literal bullets, etc.).

### Section flexibility

Not every project needs all 15 sections. Apply this logic:

| Section | Include when... |
|---|---|
| Executive Summary | Always |
| Product Overview | Always |
| Goals & Objectives | Always |
| User Personas | Always (even if lightweight) |
| User Stories & Requirements | Always |
| System Architecture | Project has technical components |
| Functional Requirements | Always |
| Non-Functional Requirements | Project has a built/deployed system |
| User Interface Requirements | Project has a UI |
| Technical Specifications | Project has engineering scope |
| Assumptions & Dependencies | Always |
| Out of Scope | Always |
| Success Metrics | Always |
| Risks & Mitigations | Always |
| Appendix | Include if glossary, references, or revision history add value |

If a section is excluded, don't leave a gap — simply omit it and renumber. Note excluded sections in a brief comment at the end of the document so the team knows they were intentionally omitted, not forgotten.

### ID conventions

Auto-generate requirement IDs using project-specific prefixes derived from the project name. Pattern:

```
[Category]-[Module Abbrev]-[Sequential Number]
```

Examples for a project called "Care Navigator":
- User Stories: `US-CN01`, `US-CN02`
- Functional Requirements: `FR-CN-01`, `FR-CN-02`
- Non-Functional Requirements: `NFR-CN-01`
- Assumptions: `A-CN-01`
- Dependencies: `D-CN-01`
- Risks: `R-CN-01`

When a project has distinct modules, add module abbreviations:
- `FR-CN-DH-01` (Care Navigator, Dashboard, requirement 01)
- `FR-CN-QE-01` (Care Navigator, Query Experience, requirement 01)

State the prefix convention at the top of the User Stories section so the team can extend it consistently.

### Tone and framing

Default to a **business-value-first, non-technical** tone:

- Lead with what the product enables, not how it works technically
- Frame architecture decisions as business choices ("closed-loop AI ensures data stays within the controlled environment" rather than "implements VPC-isolated inference endpoints")
- Use plain language for stakeholders who have strategic vision but limited technical depth
- Reserve technical detail for the Technical Specifications and System Architecture sections, where it belongs
- Frame constraints as partnership decisions, not limitations

If the user indicates a technical audience (engineering team, platform architects), shift toward more precise technical language — but still lead sections with business context before diving into implementation.

### Downstream artifact readiness

Structure the PRD so it directly feeds:

- **Work Breakdown Structures**: User stories with clear priority tiers (Must/Should/Could) map to WBS phases. Functional requirements with module groupings map to task decomposition.
- **Measurement Plans**: Success Metrics section uses consistent metric/definition/target/measurement-method columns that translate directly into measurement matrices.
- **POC Decks**: Product Overview and key user flows provide talk-track foundations. Out of Scope section prevents scope confusion in demos.

To support this, every user story gets a MoSCoW priority. Every functional requirement gets a priority and a module grouping. Every success metric gets a definition, target, and measurement method.

### Quality checks before delivery

Before presenting the files:

1. Verify every user story has an ID and priority
2. Verify every functional requirement has an ID, priority, and module grouping
3. Verify success metrics have definitions, targets, and measurement methods
4. Verify Out of Scope items have brief descriptions explaining *why* they're excluded
5. Verify the revision history has the current date and author
6. Check that no section is just a placeholder — either draft it with reasonable content or omit it

### Presenting the output

Save both files to `/mnt/user-data/outputs/` and present them using `present_files`. Lead with the .docx (the primary deliverable), followed by the .md.

After presenting, briefly note:
- Which sections were drafted with inferred content and may need review
- Which optional sections were omitted and why
- Any open questions that surfaced during generation
