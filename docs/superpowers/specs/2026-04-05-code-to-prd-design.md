# Design: code-to-prd Skill

## Problem

Developers need to reverse-engineer existing code (full codebases, features, or specific components) into a Product Requirements Document so they can:
- Re-implement in a different framework or language
- Extract backend-only from a full-stack app
- Understand business logic, domain rules, and decisions independent of implementation details

## Solution

A skill that acts as an **active interviewer** with the codebase. It starts with a structural scan, asks targeted clarifying questions, then produces a business-first, implementation-agnostic PRD.

## User Stories

1. As a developer, I want to reverse-engineer a full codebase into a PRD, so that I can re-implement it in a different tech stack
2. As a developer, I want to document a specific feature or folder, so that I can extract just that portion for reuse
3. As a developer, I want to specify what to focus on at invocation time, so that the skill prioritizes my areas of interest
4. As a developer, I want the PRD to capture business logic and domain rules, not implementation details, so that I can make different technical choices (database, framework, etc.)
5. As a developer, I want unclear or ambiguous areas marked as `[UNCLEAR: ...]`, so that I know what needs investigation
6. As a developer, I want the option to export the PRD as split files or structured JSON/YAML, so that I can consume it in different workflows

## Scope

**In scope:**
- Full codebase reverse-engineering
- Feature-level documentation (single folder, file, or logical feature)
- API surface documentation (endpoints, request/response shapes, auth)
- Data model extraction (entities, relationships)
- Business logic and domain rules
- External integrations and dependencies
- User roles and actors
- Implementation decisions evident in the code

**Out of scope:**
- Code estimates or timelines
- Metrics and analytics (unless explicitly requested)
- Tech stack documentation (included only on request)
- Implementation details tied to current framework (unless they encode business rules)

## Implementation Decisions

### Input Sources
- Current working directory (default)
- Local path (user-specified)
- Remote git URL (cloned for analysis)

### Scope Detection
- If user points to a specific file/folder → feature-level PRD
- If user points to a full codebase → system-level PRD
- If user specifies a feature name → find related code, produce feature PRD

### User Directives
- Parsed before code analysis
- Become priority areas for deep analysis
- Everything else gets structural scan

### PRD Sections (adaptive — only include sections with content)
- Product Overview / Feature Summary
- User Roles & Actors
- Features & User Stories
- Business Logic & Rules
- API Surface (if applicable)
- Data Models (if applicable)
- External Integrations (if applicable)
- Implementation Decisions
- Out of Scope
- Open Questions (`[UNCLEAR: ...]` markers)

### Output Format
- Default: single markdown file
- On-demand: split into multiple files, or JSON/YAML export
- Offered at the end of generation

### Ambiguity Handling
- `[UNCLEAR: ...]` markers for anything the code doesn't make explicit
- No inference or guessing — transparency over completeness

## Testing Decisions

- The skill is prompt-driven; testing is via manual invocation on sample codebases
- Prior art: mattpocock/skills uses the same pattern (no automated tests for skills)

## Further Notes

- Inspired by mattpocock/write-a-prd, assimovt/prd-writing, coleam00/second-brain-prd, and pm-claude-code-setup
- Key differentiator: reverse-engineering existing code into PRD, not writing from scratch
- Business-first, implementation-agnostic output enables re-implementation in any stack
