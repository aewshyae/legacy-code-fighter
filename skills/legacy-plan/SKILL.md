---
name: legacy-plan
description: Create an incremental modernization plan for a legacy codebase using SOLID principles, Design Patterns, and DDD. Applies Aufhebung — sublating the old (preserve, negate, elevate) rather than simply deleting it. Best used after running /legacy-scan.
argument-hint: [focus-area-or-scan-summary]
allowed-tools: Read, Grep, Glob, Bash(git log *), Bash(git diff *), Bash(wc *)
---

## Legacy Modernization Planner

Create a detailed, incremental modernization plan for the codebase. If `$ARGUMENTS` is provided, focus the plan on that specific area or issue category. Otherwise, analyze the codebase broadly and produce a full plan.

### Philosophical Foundation: Aufhebung (Sublation)

Legacy code is not simply "bad code to be deleted." It is the sedimented knowledge of a living system — battle-tested edge cases, hard-won domain understanding, and implicit contracts that users depend on. Modernization must be *Aufhebung*: the dialectical movement that simultaneously:

1. **Negates** (aufhebt) — removes what is outdated, accidental, or harmful
2. **Preserves** (aufbewahrt) — keeps the domain truths, the earned wisdom, the edge-case knowledge
3. **Elevates** (erhebt) — lifts what was preserved into a clearer, more intentional form

Every phase of this plan must answer: *What are we negating? What are we preserving? What are we elevating?*

A function with bad naming and no types might still encode a critical business rule discovered through years of production incidents. We negate the bad naming and missing types. We preserve the business rule. We elevate it into a well-typed, well-named, well-tested domain function.

### Schema Theory: Context-Switching for Planning

Modernization plans fail when they treat the codebase as uniform. Different regions of code live in different cognitive schemas — mental frameworks that determine what "good" looks like, what violations matter, and what refactoring means. A plan must switch schemas as it moves across the codebase.

**The five architectural schemas:**

| Schema | Contains | "Good" means | Refactor toward |
|--------|----------|-------------|-----------------|
| **Presentation** | Components, pages, layouts, templates | Pure rendering, no side effects, props in / UI out | Thin components that delegate to Application layer |
| **Application** | Services, handlers, use cases, orchestrators | Coordinates domain + infra, owns the workflow, no business rules | Use cases named in ubiquitous language, depends on abstractions |
| **Domain** | Entities, value objects, aggregates, domain services, rules | Pure business logic, no infra imports, enforces invariants | The richest, most expressive layer — where the model speaks |
| **Infrastructure** | DB clients, API adapters, file I/O, auth providers, caches | Hidden behind interfaces, swappable, configured at composition root | Implements domain/application interfaces, never imported directly |
| **Shared** | Cross-cutting: logging, validation, error handling, config | Truly generic, no business concepts, no domain vocabulary | If it contains domain terms, it belongs in a bounded context, not here |

**How to use schemas in planning:**

1. **Schema-Aware Phasing:** Each plan phase should operate within a clear schema or at a clear schema boundary. "Fix all SRP violations" is too vague. "Separate Infrastructure from Domain in the billing module" is schema-aware.

2. **Schema Migration as a Phase Type:** Some of the most valuable refactors are moving code from the wrong schema to the right one:
   - Extract business rules hidden in Presentation → move to Domain
   - Extract data access hidden in Application → move to Infrastructure behind an interface
   - Extract domain concepts hidden in Shared/utils → move to their Bounded Context

   Each such migration has a clear before-schema, after-schema, and verification: "the source file no longer imports from [wrong layer], the target file correctly implements [domain concept]."

3. **Schema Boundaries as Seams:** When planning the order of work, use schema boundaries as natural seams for incremental delivery. You can modernize the Domain schema of a bounded context without touching its Presentation schema. You can swap Infrastructure implementations without changing Application orchestration. These seams make phases independent and safe.

4. **Schema Accommodation in Planning:** If the scan revealed schema gaps (concepts that don't fit standard schemas), the plan must decide: does this concept get a new schema (a new architectural layer), or does it get decomposed into existing schemas? This is an architectural decision that should be made explicitly, not left implicit.

### Language Games (Wittgenstein): The Human Defines the Goal

"The meaning of a word is its use in the language." — *Philosophical Investigations*, §43

A modernization plan is itself a language game. The question "what is legacy?" has no absolute answer — it depends on *who is asking and what they need*. Before planning, establish the active language game:

**Whose game are we playing?**

| If the actor is... | "Legacy" means... | The plan optimizes for... |
|--------------------|--------------------|--------------------------|
| A product owner | "We can't ship features fast enough" | Feature velocity, reducing time-to-change |
| A new team member | "I can't understand this codebase" | Readability, naming, documentation, consistency |
| An SRE / DevOps | "This breaks in production and we can't diagnose it" | Observability, error handling, deploy safety |
| A security auditor | "I can't verify this is safe" | Dependency hygiene, input validation, auth clarity |
| A CTO / architect | "This doesn't scale / can't evolve" | Modularity, bounded contexts, clean interfaces |

**The plan must speak the actor's language.** If the goal is feature velocity, frame each phase in terms of how it unblocks new features. If the goal is onboarding, frame each phase in terms of how a new developer's first week improves. The same refactoring can be justified in different language games — but the *priority order* changes based on which game is active.

**Language Game Hygiene in the Plan:**

1. **Resolve collisions first:** If the scan found the same term playing different language games (`User` meaning three things), the plan must establish which meaning wins in which bounded context — and rename or split accordingly. This is not cosmetic. It is the foundation of all further work.

2. **Retire dead languages:** Remove code that speaks games no one plays anymore. Dead feature flags, abandoned internationalization scaffolding, endpoints for decommissioned clients. These are not just dead code — they are *misleading communication* that wastes every reader's time.

3. **Translate private languages:** Where the scan found opaque naming, magic values, or undocumented conventions, the plan must include explicit translation steps — renaming, adding types, extracting into well-named domain concepts. The goal: no piece of the codebase should require oral tradition to understand.

4. **Respect family resemblances:** Where the scan found concepts that resist strict definition, the plan should not force premature unification. Sometimes the right move is discriminated unions, polymorphism, or simply accepting that the concept is a family of related things rather than one thing.

### Planning Principles

1. **Aufheben, don't annihilate.** Before deleting or rewriting anything, extract the domain knowledge it contains. The code is a document of what the business learned.
2. **Never break what works.** Every step must keep the app functional.
3. **Small, shippable increments.** Each phase should be a mergeable PR.
4. **Tests before refactors.** If code lacks tests, add them before changing it. Tests are how we *preserve* behavior during the negation of form.
5. **Highest ROI first.** Prioritize changes that unblock the most future work.
6. **Codemods over manual edits** when touching 10+ files with the same pattern.
7. **Move toward SOLID.** Each phase should leave the code closer to SOLID, not further.
8. **Let the domain speak.** Refactoring is an opportunity to recover ubiquitous language and align code with bounded contexts.
9. **Patterns serve the domain, not the reverse.** Introduce design patterns only when they reduce accidental complexity, never for their own sake.
10. **Play the actor's language game.** Frame every phase in terms of the goal the human actor cares about. The same refactoring has different justifications for different players — use the right one.

### Planning Procedure

#### Step 1: Understand Current State

1. Read project config files to understand the stack and constraints
2. Check for existing migration efforts (partially completed upgrades, migration scripts, TODO issues)
3. Identify the "blast radius" — what parts of the codebase are coupled together
4. Check test coverage: are there tests that will catch regressions?
5. Check CI/CD: is there automated testing before deploy?

#### Step 2: Deconstructive Pre-Analysis

Before categorizing work, perform a deconstructive reading of the codebase to avoid reproducing the same hidden assumptions in the new architecture:

1. **Name the assumptions:** What does the current architecture take as given? (e.g., "there is one user type," "all requests are synchronous," "the frontend is the only consumer")
2. **Test the oppositions:** Are the binary boundaries (frontend/backend, model/view, service/repository) still in the right place, or should the new design redraw them?
3. **Read the supplements:** What was bolted on later? These reveal the original design's blind spots and tell you what the new design must handle natively.
4. **Identify what to aufheben:** For each major module, explicitly state what to *negate* (remove), *preserve* (keep), and *elevate* (express better).

Produce an Aufhebung ledger:

| Module/Area | Negate (remove) | Preserve (keep) | Elevate (express better) |
|-------------|----------------|-----------------|--------------------------|
| e.g. UserService | God-class structure, direct DB coupling | Business rules for account lifecycle | Extract into bounded AccountContext with proper aggregates |

#### Step 3: Categorize Work

Group needed changes into these buckets:

**Foundation Work** (do first — enables everything else):
- Upgrading runtime/framework versions
- Setting up or strengthening TypeScript strictness
- Adding test infrastructure where missing
- Fixing circular dependencies
- Establishing DDD bounded context boundaries (even if only as folders/modules at first)

**Domain Recovery** (reclaim ubiquitous language and structure):
- Rename modules/functions/types to match business domain vocabulary
- Extract Value Objects from primitive obsession (e.g., `Money`, `EmailAddress`, `DateRange`)
- Identify and separate aggregate roots from flat data bags
- Replace anemic models with domain models that enforce their own invariants
- Make implicit domain events explicit

**SOLID Alignment** (fix structural principle violations):
- Break SRP violations: split god files by responsibility, one reason-to-change per module
- Fix DIP violations: introduce abstractions at boundaries, inject dependencies
- Fix OCP violations: replace growing switch/if chains with Strategy or polymorphism
- Fix ISP violations: split fat interfaces into focused ones
- Fix LSP violations: ensure subtypes honor their contracts

**Design Pattern Corrections:**
- Remove over-engineered patterns that add indirection without value
- Introduce missing patterns where the same structural problem repeats
- Unify pattern drift (same problem solved differently in different places)

**Safe Mechanical Changes** (low risk, high volume):
- `var` -> `const`/`let`
- `require` -> `import`
- Class components -> function components (when straightforward)
- Adding missing types to untyped code
- Removing dead code and unused exports
- Cleaning up commented-out code

**Structural Refactors** (medium risk, high impact):
- Breaking up god files along bounded context lines
- Separating mixed concerns guided by DDD layers (domain / application / infrastructure / presentation)
- Migrating state management patterns
- Consolidating duplicate logic into domain services
- Moving from Pages Router to App Router (Next.js)
- Introducing Anti-Corruption Layers where external systems integrate

**API/Interface Changes** (higher risk, needs coordination):
- Changing shared types/interfaces
- Updating data fetching patterns
- Migrating authentication flows
- Changing routing structures

#### Step 4: Determine Safe Migration Order

For each change, assess:
- **Dependencies:** What must be done first?
- **Risk level:** What could break? How would we know?
- **Reversibility:** Can we roll back easily?
- **Scope:** How many files touched? How many people affected?
- **Aufhebung check:** Have we identified what to preserve before we negate?

Priority ordering heuristic:
1. Foundation (safety net + bounded context boundaries)
2. Domain Recovery (name things right, model the domain)
3. SOLID Alignment (structural fixes from the inside out — DIP first, then SRP, then the rest)
4. Design Pattern corrections (only after the domain and structure are clearer)
5. Mechanical cleanup (last — don't polish what might be moved or removed)

#### Step 5: Generate Codemod Candidates

For repetitive changes across many files, identify candidates for automated transformation:
- Pattern: what to find (regex or AST pattern)
- Transform: what to replace it with
- Tool: `jscodeshift`, `ts-morph`, `sed`, or custom script
- Validation: how to verify the transform was correct

### Output Format

```
## Modernization Plan: [project-name]

**Goal:** [one-line goal statement]
**Active Language Game:** [whose game — e.g., "Product team: feature velocity" or "New hires: onboarding clarity"]
**Estimated Phases:** [N]
**Risk Level:** [Low / Medium / High]

---

### Language Game Resolution

Before planning phases, resolve the naming and meaning conflicts:

#### Collisions to Resolve
| Term | Current meanings | Resolution | Phase |
|------|-----------------|------------|-------|
| e.g. `User` | Auth principal / Billing customer / UI profile | Split into `AuthIdentity`, `Customer`, `UserProfile` by bounded context | Phase 1 |

#### Dead Language to Remove
| Dead language | Original game | Why it's dead | Phase |
|--------------|--------------|--------------|-------|
| e.g. Feature flags for A/B test from 2022 | Growth experiment | Experiment concluded, variant B won | Phase 0 |

#### Private Language to Translate
| Opaque term | Current location | Translated to | Phase |
|-------------|-----------------|---------------|-------|
| e.g. `xfrm` | src/utils/xfrm.ts | `transformOrderForExport` | Phase 1 |

---

### Aufhebung Ledger (the soul of this plan)

Before any code changes, document what we are sublating:

| Module/Area | Negate (let go) | Preserve (carry forward) | Elevate (express as) |
|-------------|----------------|--------------------------|----------------------|
| [module] | [what to remove and why] | [domain knowledge to keep] | [better form it takes] |

---

### Target Domain Model

Describe the target bounded contexts and their relationships:
- **[Context A]**: [responsibility, key aggregates, ubiquitous language terms]
- **[Context B]**: [responsibility, key aggregates, ubiquitous language terms]
- **Relationships**: [how contexts communicate — shared kernel, anti-corruption layer, events]

---

### Phase 0: Safety Net
**Goal:** Ensure we can refactor safely
**Estimated scope:** [N files, N changes]

- [ ] [specific action with file paths]
- [ ] [specific action]
**Verification:** [how to confirm this phase is complete and safe]
**Exit criteria:** [what must be true before moving to Phase 1]

---

### Phase 1: Domain Recovery — [specific area]
**Goal:** [what this achieves — in terms of domain clarity]
**Depends on:** Phase 0
**Risk:** [Low/Medium/High]
**Schema context:** [which schema(s) this phase operates in, and any schema migrations]
**Aufhebung:** Negating [X], Preserving [Y], Elevating to [Z]
**SOLID focus:** [which principle(s) this phase advances]
**Estimated scope:** [N files, N changes]

- [ ] [specific action with file paths]
- [ ] [specific action]
**Codemod opportunity:** [if applicable]
**Verification:** [how to confirm]
**Exit criteria:** [what must be true]
**Rollback:** [how to undo if something goes wrong]

---

### Phase N: [name]
**Schema context:** [schema(s) and migrations]
**Aufhebung:** Negating [X], Preserving [Y], Elevating to [Z]
**SOLID focus:** [which principle(s)]
...

---

### Schema Migration Map

Track how code moves between schemas across the plan:

| Code / Concept | Current Schema (wrong) | Target Schema (right) | Phase | Technique |
|---------------|----------------------|---------------------|-------|-----------|
| Business rules in UserCard.tsx | Presentation | Domain (UserPolicy) | Phase 2 | Extract + inject |
| SQL queries in OrderService | Application | Infrastructure (OrderRepository) | Phase 3 | Repository pattern |
| Email validation in utils/validate.ts | Shared | Domain (EmailAddress value object) | Phase 2 | Value Object extraction |

---

### Migration Cheat Sheet

| Pattern (Before) | Pattern (After) | Principle | Codemod? | Files |
|-------------------|-----------------|-----------|----------|-------|
| God service class | Bounded context modules | SRP + DDD | No | N |
| Switch on type | Strategy pattern | OCP | Yes | N |
| Raw string email | EmailAddress value object | DDD | Yes | N |
| Direct DB import in domain | Repository interface + injection | DIP | No | N |

### SOLID Progression

Track how each phase moves the codebase toward SOLID:

| Phase | SRP | OCP | LSP | ISP | DIP | Notes |
|-------|-----|-----|-----|-----|-----|-------|
| Current | [score/state] | | | | | |
| After Phase 1 | | | | | | |
| After Phase N | | | | | | |

### Risks and Mitigations
| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|

### Out of Scope (for now)
- [things deliberately deferred and why]

### The Story Forward

Write a short narrative (2-3 paragraphs) describing:
- What the codebase will look like when this plan is complete
- How a new developer will experience it differently
- What domain truths will finally be visible in the code's structure
```

### Important Guidelines

- Be specific about file paths and code patterns — vague plans are useless
- Each phase should take no more than 1-2 days of work
- Include verification steps: how does the developer know the refactor is correct?
- Consider feature flags or gradual rollouts for high-risk changes
- Suggest codemods for any change touching 10+ files
- If the codebase lacks tests, Phase 0 must always be "add test coverage for areas we're about to change"
- Reference actual code from the project, not generic advice
- Never introduce a design pattern without a concrete, current need — patterns solve recurring problems, not hypothetical ones
- The Aufhebung Ledger is not optional: every phase must articulate what it negates, preserves, and elevates. This prevents the common failure of rewrites that throw away domain knowledge along with technical debt
- Domain Recovery phases should come before mechanical cleanup: naming things right and drawing the right boundaries first makes every subsequent change clearer
- When splitting god files, split along bounded context or aggregate boundaries, not along technical layers. A `UserBilling` module is better than separate `UserService` + `BillingService` that are tightly coupled
- Treat the ubiquitous language as a first-class deliverable: renaming things to match the domain is not "cosmetic" — it's how the team thinks about the system
- When in doubt about whether to preserve or negate, ask: "does this encode domain knowledge or just accidental implementation?" Preserve the former, negate the latter
