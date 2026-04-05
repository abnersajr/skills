---
name: code-to-prd
description: Reverse-engineer a codebase, feature, or folder into a Product Requirements Document. Use when you want to document existing code, extract business logic from code, prepare for re-implementation in another stack, or understand what a codebase does without reading it.
---

# Code to PRD

Reverse-engineer existing code into a business-first, implementation-agnostic PRD. The output captures *what* the system does and *why*, so you can re-implement it in any framework, language, or database.

## Workflow

### 1. Parse User Intent

Before touching any code, extract directives from the user's request:

- **Scope**: Full codebase, specific folder, single file, or named feature?
- **Focus areas**: What should get deep analysis vs. structural coverage?
- **Exclusions**: What can be skipped?
- **Special requests**: Tech stack section, metrics, estimates (none included by default)

If the user provides no directives, default to: full current directory, all areas equally, no tech stack section.

### 2. Determine Input Source

- If the user specified a path → use that
- If the user specified a git URL → clone to a temp directory, analyze, then clean up
- Otherwise → use the current working directory

### 3. Structural Scan

Do a fast pass to build a map of the codebase. Look for:

**Entry points and routing:**
- `package.json` scripts, `main`/`entry` fields
- Route definitions (`routes/`, `api/`, `controllers/`, `views/`, `pages/`)
- Framework config files (`next.config.js`, `vite.config.ts`, `webpack.config.js`, etc.)
- Server entry points (`server.js`, `app.py`, `main.go`, `index.ts`, etc.)

**Data layer:**
- Schema files (`schema.prisma`, `models/`, `entities/`, `migrations/`)
- ORM config (`prisma/`, `sequelize/`, `typeorm/`, `drizzle/`, etc.)
- Database config files

**Auth and middleware:**
- Auth providers, middleware, guards, interceptors
- Session config, JWT setup, OAuth config

**External integrations:**
- API client files, webhook handlers, service integrations
- Environment variable files (`.env.example`, config files) for service names
- Third-party SDK imports

**Frontend (if applicable):**
- Page/component directories
- State management (stores, contexts, reducers)
- UI component libraries

**Background jobs and async:**
- Workers, queues, cron jobs, scheduled tasks

From this scan, build an inventory of what exists:
- [ ] REST/GraphQL API (count endpoints)
- [ ] Frontend pages/components
- [ ] Auth layer (type)
- [ ] Data models (count entities)
- [ ] External integrations (list services)
- [ ] Background jobs/workers
- [ ] Middleware/interceptors

### 4. Scope the PRD

Based on the scan and user directives:

- **Full codebase** → system-level PRD with all relevant sections
- **Specific folder/file** → feature-level PRD scoped to that area
- **Named feature** → find related files across the codebase, produce feature PRD

Determine which sections are relevant. Only include sections that have actual content.

### 5. Ask Clarifying Questions

Ask 2-5 targeted questions about things the code cannot answer. Focus on:

- **Ambiguous business logic**: "I see a status field with values `pending`, `active`, `suspended` — what triggers each transition?"
- **Missing pieces**: "There's a `/webhooks/stripe` route but no handler — is this incomplete?"
- **User context**: "I see admin and customer roles but no signup flow — is this an internal tool?"
- **Deprecated code**: "There's a `legacy/` folder and a `v2/` folder — should I document both or only v2?"
- **User directive confirmation**: "You mentioned focusing on payments — should I also document the notification system that triggers after payment?"

Do NOT ask questions about things the code makes clear. Do NOT ask about implementation preferences.

### 6. Generate the PRD

Write the PRD using the template below. Only include sections that have content.

#### PRD Template

```markdown
# [Product Requirements Document: <System Name>]
# or
# [Feature Specification: <Feature Name>]

## Overview

What this system/feature does and who uses it. 2-3 sentences.

## User Roles & Actors

Who interacts with the system. Include system actors (webhooks, cron jobs, other services) if applicable.

## Features & User Stories

Numbered list of user stories:
1. As an <actor>, I want <feature>, so that <benefit>

Make this extensive. Cover all aspects found in the code.

## Business Logic & Rules

Domain rules, validations, workflows, state machines, calculations.

Each rule should be explicit:
- "A user cannot place an order if their account is suspended"
- "Order total = sum(line items) + tax - discounts"
- "Webhook retries 3 times with exponential backoff"

## API Surface

(if applicable — only include if there are APIs)

For each endpoint or group:
- Method and path
- Brief description of what it does
- Key request parameters (names and types, not full schemas)
- Key response fields (names and types)
- Auth requirements

Do NOT include full request/response JSON. Capture the shape, not the boilerplate.

## Data Models

(if applicable — only include if there are data models)

For each entity:
- Name
- Key fields and types
- Relationships to other entities
- Constraints or validations

Do NOT include database-specific details (indexes, column types) unless they encode business rules.

## External Integrations

(if applicable — only include if there are third-party services)

For each integration:
- Service name
- What it's used for
- Direction (we call them / they call us / both)
- Key data exchanged
- Error handling approach

## Implementation Decisions

Architectural choices evident in the code:
- How concerns are separated
- How data flows through the system
- How errors are handled globally
- How authentication/authorization works

Do NOT include file paths or code snippets. They become outdated.

## Out of Scope

What this system/feature deliberately does NOT do. Infer from:
- Missing features that seem like natural extensions
- TODO comments
- Gaps between what the code handles and what it doesn't

## Open Questions

[UNCLEAR: <description of what's ambiguous or missing from the code>]

Examples:
- [UNCLEAR: What happens when a payment fails after the order is created?]
- [UNCLEAR: The `notifyUser` function is called but its implementation is not found in this scope]
- [UNCLEAR: Whether the `admin` role can delete other admin users or only regular users]
```

### 7. Offer Alternative Formats

After generating the PRD, ask:

> "PRD generated. Want me to:
> 1. Split this into separate files (one per section)?
> 2. Export as structured JSON?
> 3. Export as YAML?
> 4. Keep it as-is?"

If the user chooses splitting, create a `prd/` directory with one file per section.
If the user chooses JSON/YAML, generate the structured format alongside the markdown.

## Guidelines

- **Business-first, implementation-agnostic** — Capture *what* and *why*, not *how it's currently coded*
- **User directives are king** — Priority areas get deep analysis; everything else gets structural coverage
- **No estimates, no metrics** — Unless explicitly requested
- **Tech stack section on demand only** — Not included by default
- **`[UNCLEAR: ...]` markers** — For anything the code doesn't make explicit. Never guess or infer
- **Only include sections with content** — No empty sections, no "N/A" placeholders
- **Keep it concise** — The PRD should be readable and scannable. If it's longer than needed, the analysis wasn't focused enough
- **No file paths or code snippets in the PRD** — They become outdated. Capture intent, not implementation
