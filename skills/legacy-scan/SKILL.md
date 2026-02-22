---
name: legacy-scan
description: Scan a codebase for legacy code patterns, anti-patterns, deprecated APIs, dead code, missing types, SOLID violations, Design Pattern misuse, and DDD alignment. Applies deconstructive analysis to reveal hidden architectural assumptions. Use when analyzing technical debt or assessing codebase health.
argument-hint: [path-or-focus-area]
allowed-tools: Read, Grep, Glob, Bash(npx depcheck *), Bash(npx tsc --noEmit *), Bash(node -e *), Bash(git log *)
---

## Legacy Codebase Scanner

Perform a thorough scan of the codebase for legacy patterns and technical debt. If `$ARGUMENTS` is provided, focus the scan on that path or area. Otherwise, scan the entire project.

### Analytical Philosophy

This scanner operates at three levels:

1. **Surface**: Syntax, deprecated APIs, dead code (what is obviously old)
2. **Structural**: SOLID violations, Design Pattern misuse, coupling (what is quietly rotting)
3. **Deconstructive**: Hidden assumptions, false boundaries, unexamined hierarchies (what the codebase believes about itself that may not be true)

The goal is not merely to list problems but to *understand why the codebase became what it is* — what pressures shaped it, what assumptions calcified into architecture, and what domain truths are buried under accidental complexity.

### Schema Theory: The Context-Switching Engine

A codebase is not a uniform surface. Different regions demand different cognitive schemas — mental frameworks that organize how we read, evaluate, and judge code. Scanning a React component requires a different schema than scanning a domain service or a database migration.

**Use Schema Theory to navigate the codebase:**

1. **Schema Detection (top-down):** Before reading a file, infer its *claimed schema* from its name, path, and imports. A file at `src/components/UserCard.tsx` claims the "UI Presentation" schema. A file at `src/services/billing.ts` claims the "Business Logic" schema. A file at `src/lib/db.ts` claims the "Infrastructure" schema.

2. **Schema Activation:** Once you identify the claimed schema, activate the corresponding analytical lens:

   | Schema | What to look for | SOLID focus | DDD focus |
   |--------|-----------------|-------------|-----------|
   | **Presentation** (components, pages, layouts) | Mixed concerns, data fetching in render, business logic in JSX, prop drilling | SRP, ISP | Should only speak the language of the view, not the domain internals |
   | **Application** (services, handlers, use-cases) | Orchestration bloat, direct infra imports, missing error boundaries | SRP, DIP | Should map to use cases in ubiquitous language |
   | **Domain** (models, entities, value objects, rules) | Anemic models, infra leakage, missing invariants, primitive obsession | OCP, LSP | The heart — should be the purest expression of bounded context |
   | **Infrastructure** (DB, API clients, file I/O, auth providers) | Leaking into domain/application, missing abstractions, hardcoded config | DIP | Should be behind interfaces, swappable, invisible to domain |
   | **Shared/Cross-cutting** (utils, helpers, middleware, config) | Becoming a dumping ground, circular deps, hidden coupling | ISP | Often a sign of missing bounded contexts or missing domain concepts |

3. **Schema Violation Detection:** The most valuable findings come from *mismatches* between claimed schema and actual content:
   - A "component" that contains SQL queries → Presentation schema violated by Infrastructure
   - A "service" that renders HTML or manipulates DOM → Application schema violated by Presentation
   - A "model" that imports `fetch` or `axios` → Domain schema violated by Infrastructure
   - A "utility" that contains business rules → Shared schema concealing Domain logic
   - A "helper" file growing past 500 lines → missing schema entirely, needs decomposition

   These violations are among the highest-value findings because they reveal where the codebase's *conceptual model has collapsed* — where developers stopped thinking about what layer they were in and just put code wherever it fit.

4. **Schema Accommodation (Piaget):** When you encounter code that doesn't fit any expected schema, don't force it. Instead, note it as a *schema gap* — the codebase may have evolved a concept that your analytical framework doesn't yet cover. Ask: "what new schema would make this code make sense?" This often reveals emergent architectural patterns the team developed unconsciously.

5. **Schema Conflict Detection:** Look for files or modules where *two schemas compete within the same unit*:
   - A React component that is half presentation, half data-fetching orchestration
   - A service that is half business logic, half database operations
   - A "shared" module that is half domain concepts, half utility functions

   These conflicts are the fracture lines along which the code should eventually be split.

**Use schemas to prioritize your scan:** Don't read every file linearly. Instead:
1. Map the directory structure to schemas (Phase 1)
2. Sample files from each schema zone
3. Focus deep analysis on zones where schema violations are densest
4. Use violation density as a proxy for technical debt concentration

### Language Games (Wittgenstein): Meaning Is Use

"The meaning of a word is its use in the language." — *Philosophical Investigations*, §43

Code is language. But unlike natural language, code participates in *multiple language games simultaneously*: the compiler's game (syntax), the team's game (conventions), the domain expert's game (business meaning), and the user's game (what the software actually does). Legacy codebases rot when these games diverge — when the same word means different things to different players, and no one notices.

**The key principle: the human actor defines the goal, and the goal determines which language game is being played.**

"Legacy" is itself a language game. Code is not inherently legacy — it becomes legacy *relative to a goal*. A codebase is legacy for feature velocity but not for stability. It's legacy for onboarding but not for the team that wrote it. Before scanning, the scanner must understand *whose game it is playing and toward what goal*.

**Apply Language Game analysis during the scan:**

1. **Identify the Active Language Games:**
   Every codebase hosts multiple overlapping language games. Map them:

   | Language Game | Players | What "good code" means | What "legacy" means |
   |--------------|---------|----------------------|-------------------|
   | **The Developer Game** | Engineers writing/reading code | Readable, testable, maintainable | Hard to change, hard to understand |
   | **The Domain Game** | Domain experts, product owners | Accurately models the business | No longer reflects how the business works |
   | **The Operations Game** | DevOps, SREs, infra team | Deployable, observable, recoverable | Fragile deploys, poor observability |
   | **The User Game** | End users | Functional, fast, reliable | Broken features, slow performance |
   | **The Onboarding Game** | New team members | Self-documenting, consistent patterns | Inexplicable conventions, tribal knowledge |

   The human actor requesting this scan is playing one or more of these games. **Ask early:** what is your goal? The answer determines what counts as a finding.

2. **Detect Language Game Collisions:**
   The most insidious legacy problem is when the same term plays different games in different parts of the codebase:
   - `User` in auth code (the security game) vs. `User` in billing code (the commerce game) vs. `User` in the UI (the presentation game) — three different concepts wearing the same name
   - `Order` in the domain (a business entity with lifecycle) vs. `order` in the UI (a sort direction) vs. `ORDER` in the database (a table with different columns than the domain model)
   - `handle`, `process`, `manage` — verbs so vague they can play any game, which means they play none meaningfully

   These collisions are where DDD's Ubiquitous Language breaks down. Flag them as **language game conflicts**.

3. **Detect Dead Language Games:**
   Code that plays a game nobody plays anymore:
   - Feature flags for experiments that concluded years ago
   - Internationalization infrastructure for markets that were never entered
   - Permission models for user roles that no longer exist
   - API endpoints for clients that were decommissioned
   - Error messages that reference processes the company abandoned

   These are not just dead code — they are *dead language*. They still communicate (misleadingly) to anyone reading them.

4. **Detect Private Language (Wittgenstein's Private Language Argument):**
   Wittgenstein argued that a purely private language is impossible — meaning requires shared use. In codebases, "private languages" are:
   - Variable names only one developer understood (and they left)
   - Abbreviations and acronyms with no documentation or consistent usage
   - "Clever" code that optimizes for writer convenience over reader comprehension
   - Comments that explain the code to the author's past self but communicate nothing to others
   - Magic numbers and strings with meaning that exists only in someone's head

   Private language in code is a maintenance crisis waiting to happen. Flag it.

5. **Assess Family Resemblance:**
   Wittgenstein showed that many concepts (like "game") have no single defining feature — only overlapping similarities. In codebases:
   - Look for types/interfaces that try to define a strict category but have many optional fields → the concept is actually a family resemblance, not a crisp type
   - Look for switch statements and type unions that keep growing → the "cases" share family resemblance but resist unified modeling
   - Look for naming inconsistencies across similar modules → the team senses a family resemblance but hasn't formalized it

   Family resemblance is not a defect — it's a signal. Sometimes the right response is to embrace polymorphism rather than force a unified abstraction.

### Scan Procedure

#### Phase 1: Project Discovery

1. Read the project root: `package.json`, `tsconfig.json`, `.nvmrc`, `next.config.*`, or equivalent config files for the detected language/framework
2. Identify the language, framework, runtime version, and build tooling
3. Note the project structure (monorepo vs single package, src layout)

#### Phase 2: Dependency Health (quick pass)

1. Check for outdated major versions in package.json (or equivalent manifest)
2. Flag known deprecated packages (e.g., `request`, `moment`, `enzyme`, `tslint`, `babel-eslint`)
3. Check Node/runtime version against current LTS
4. Look for duplicate purpose libraries (e.g., both `axios` and `node-fetch`, both `lodash` and `underscore`)

#### Phase 3: Code Pattern Analysis (deep pass)

Scan source files for these categories:

**Deprecated / Outdated Patterns:**
- `var` declarations instead of `const`/`let`
- CommonJS `require()` / `module.exports` in projects that support ESM
- Callback-based async patterns where promises/async-await should be used
- Class components in React (when function components are the standard)
- `getInitialProps` in Next.js (should be `getServerSideProps`/`getStaticProps` or App Router)
- Next.js Pages Router usage when App Router is available (if Next.js 13+)
- Legacy lifecycle methods (`componentWillMount`, `componentWillReceiveProps`, `componentWillUpdate`)
- `defaultProps` on function components (use default parameters instead)
- `PropTypes` runtime checking (use TypeScript instead)
- String refs and callback refs where `useRef` fits
- `React.FC` / `React.FunctionComponent` (generally unnecessary)
- Old-style Redux with `connect()` / `mapStateToProps` (should use hooks)
- Legacy context API (`contextTypes`, `childContextTypes`)

**Anti-Patterns:**
- God files (files > 500 lines)
- Deep nesting (> 4 levels of indentation)
- Magic numbers and strings without constants
- Copy-paste duplication (near-identical blocks across files)
- `any` type usage in TypeScript (grep for `: any`, `as any`)
- Type assertions that bypass safety (`as unknown as X`)
- Disabled linting rules via inline comments (`eslint-disable`, `@ts-ignore`, `@ts-nocheck`)
- Barrel files re-exporting everything (`index.ts` with many re-exports)
- Circular dependencies (look for import cycles)
- Mixed concerns in single files (API calls, UI, business logic together)

**Dead Code Indicators:**
- Unused exports (functions/components/types exported but never imported elsewhere)
- Commented-out code blocks (> 3 lines)
- TODO/FIXME/HACK comments older than 6 months (check git blame)
- Unreachable code after return/throw
- Empty catch blocks
- Unused variables/parameters (check for `_` prefixed vars that are actually dead)

**Missing Type Safety (TypeScript projects):**
- Files still in `.js`/`.jsx` that should be `.ts`/`.tsx`
- Functions without return type annotations on exported APIs
- `Object`, `Function`, `{}` as types
- Liberal use of non-null assertions (`!`)
- Missing generic constraints

#### Phase 4: SOLID Principle Violations

Analyze the codebase through each SOLID lens:

**Single Responsibility Principle (SRP):**
- Classes/modules with multiple reasons to change (e.g., a `UserService` that handles auth, profile updates, email sending, and logging)
- React components that fetch data, transform it, manage local state, and render — all in one file
- Utility files that are catch-all dumping grounds (`utils.ts`, `helpers.ts`, `common.ts`)
- Route handlers that contain business logic, validation, serialization, and DB queries inline
- Identify: for each module, ask "who would request a change to this?" If the answer is multiple stakeholders, SRP is violated

**Open/Closed Principle (OCP):**
- Long `if/else` or `switch` chains that grow with every new case (especially for type/status handling)
- Functions that are frequently modified to add new behavior rather than extended
- Hard-coded strategies where a plugin/strategy pattern would allow extension without modification
- Look for git blame: files modified in many unrelated PRs are likely OCP violations

**Liskov Substitution Principle (LSP):**
- Subclasses or interface implementations that throw `NotImplementedError` or silently no-op
- Type unions where consumers need type-narrowing `if` checks for every variant
- Overridden methods that change the contract (different error behavior, different return shapes)
- Components that accept props they ignore or that behave differently from their "base" component

**Interface Segregation Principle (ISP):**
- Large prop interfaces where most consumers only use a fraction of the properties
- "God" context objects that bundle unrelated state (everything in one React Context)
- Service classes with many methods where callers only ever use one or two
- Config objects where most fields are optional because different consumers need different subsets

**Dependency Inversion Principle (DIP):**
- Direct imports of concrete implementations (e.g., importing a specific DB client deep in business logic)
- Modules that directly instantiate their dependencies instead of receiving them
- Tight coupling to infrastructure: business logic files that import from `prisma`, `aws-sdk`, `nodemailer`, etc. directly
- Lack of abstraction boundaries: UI components importing from data layer, services importing from UI

#### Phase 5: Design Pattern Analysis

Examine how design patterns are used — or conspicuously absent:

**Misapplied Patterns (over-engineering):**
- Singleton pattern where a plain module export suffices (especially in JS/TS where modules are already singletons)
- Factory classes that create only one type and will never create others
- Observer/EventEmitter for simple parent-child communication (when a callback prop would do)
- Abstract classes with a single implementation
- Strategy pattern with a single strategy
- Builder pattern for objects with 2-3 fields
- Identify the smell: if a pattern adds indirection but no actual flexibility that's *used*, it's cargo cult

**Missing Patterns (under-engineering):**
- Repeated conditional logic → needs Strategy or State pattern
- Manual object construction spread across files → needs Factory or Builder
- Unconstrained object creation in a domain → needs Factory to enforce invariants
- Direct cross-cutting concern handling (logging, caching, retry in business code) → needs Decorator or Middleware
- Complex conditional rendering → needs Composite pattern
- Multiple similar data transformations → needs Pipeline/Chain of Responsibility
- Shared mutable state accessed from many places → needs Mediator or proper state management

**Pattern Drift:**
- Same problem solved with different patterns in different parts of the codebase
- Partially applied patterns (e.g., Repository pattern used for some entities but raw queries for others)
- Patterns started but abandoned (abstract interfaces with no concrete swapping ever happening)

#### Phase 6: Domain-Driven Design Alignment

Analyze the codebase through DDD principles. This reveals whether the code reflects the *actual business domain* or has drifted into a technical artifact that no longer maps to reality.

**Ubiquitous Language:**
- Do code names (classes, functions, variables) match the business domain vocabulary?
- Are there synonyms for the same concept? (e.g., `user`, `account`, `profile`, `member` all meaning the same thing)
- Are there homonyms? (e.g., `Order` meaning both a purchase order and a sort order)
- Do function names describe business operations or technical operations? (e.g., `processUser` vs `approveApplication`)
- Check: could a domain expert read the top-level module/function names and understand what the system does?

**Bounded Contexts:**
- Are there clear boundaries between distinct business domains? (e.g., billing vs inventory vs user management)
- Or is everything entangled in a single shared model? (e.g., one `User` type that carries billing info, preferences, auth tokens, and social connections)
- Do modules respect their boundaries, or do they reach across contexts? (e.g., checkout code directly querying the recommendations table)
- Is there an Anti-Corruption Layer where external systems or legacy subsystems integrate, or do foreign concepts leak in?

**Aggregates and Entities:**
- Are business objects modeled with clear identity and lifecycle? Or are they just bags of data (anemic domain model)?
- Are invariants enforced in the domain model, or scattered across service layers and UI validation?
- Can you identify natural aggregate roots, or is everything a flat collection of records?

**Value Objects:**
- Are concepts like Money, Email, Address, DateRange modeled as distinct types, or are they raw primitives (string, number) everywhere?
- Primitive obsession: how many business concepts are just `string` or `number` with validation scattered across the codebase?

**Domain Events:**
- When something important happens in the business domain, is it modeled explicitly (event objects, event handlers)?
- Or is it buried in procedural code (save user, then send email, then update analytics, all in one function)?

#### Phase 7: Deconstructive Analysis

Apply deconstructive reading to the codebase's architecture. The goal is to surface *what the code takes for granted* — the invisible assumptions that constrain how the system can evolve.

**Question the Binary Oppositions:**
Every architecture encodes oppositions it treats as natural. Identify and question them:
- frontend / backend — is the boundary where it should be? Has BFF (backend-for-frontend) logic leaked into the client? Is the server doing rendering that belongs to the client, or vice versa?
- model / view — is the separation clean, or is business logic in templates and display logic in models?
- sync / async — are operations that should be async forced into sync patterns (or vice versa) because of an early architectural decision?
- internal / external — is the "internal" API actually serving external-like consumers (other teams, other services)?

**Reveal the Supplement:**
What was added later that the original architecture didn't anticipate? These supplements reveal the original design's blind spots:
- Middleware stacks that grew to handle what the core couldn't
- Utility files and helpers that paper over architectural gaps
- Adapter layers between parts of the system that shouldn't need adapting
- "Special case" handling that has become the norm rather than the exception

**Trace the Differance:**
Where has meaning drifted over time?
- Module names that no longer describe what they actually contain
- Abstractions that promised generality but serve only one case
- Types/interfaces that grew far beyond their original intent
- Config files that accumulated options for features long removed

**Identify Architectural Hauntology:**
What patterns from previous architectures still haunt the current one?
- Remnants of a previous framework's conventions (e.g., Angular-style services in a React codebase)
- Database schema that reflects a data model three rewrites ago
- Folder structures that imply a pattern no longer followed
- Environment variables and config keys for systems no longer connected

#### Phase 8: Structural Issues

1. Check for missing or sparse test coverage alongside source files
2. Look for configuration drift (inconsistent tsconfig, eslint configs across packages)
3. Check for hardcoded environment values that should be env vars
4. Look for large utility/helper files that should be split

### Output Format

Produce a structured report with this format:

```
## Legacy Scan Report: [project-name]

**Stack:** [detected stack]
**Scanned:** [number] files across [number] directories
**Overall Health:** [Critical / Needs Work / Fair / Good]

---

### 0. Schema Map

Before detailed findings, present the cognitive map of the codebase:

#### Directory → Schema Mapping
| Path | Claimed Schema | Actual Schema | Violation? |
|------|---------------|---------------|------------|
| src/components/ | Presentation | Presentation + Application (data fetching) | Yes — mixed |
| src/services/ | Application | Application + Infrastructure (direct DB) | Yes — DIP |
| src/models/ | Domain | Anemic (data bags, no invariants) | Yes — missing domain logic |
| src/utils/ | Shared | Shared + hidden Domain logic | Yes — concealed business rules |
| ... | ... | ... | ... |

#### Schema Violation Hotspots
List the top files/areas where schema violations are densest — these are where refactoring will have the highest impact:
1. [file/area]: [claimed schema] contaminated by [violating schema] — [consequence]
2. ...

#### Schema Gaps (Accommodation)
Concepts the codebase has evolved that don't fit standard schemas:
- [concept]: [what it is, why it exists, what schema it needs]

---

### I. Surface Layer: Syntax & API Debt

#### Critical Issues (fix first)
| Issue | Location | Pattern | Impact |
|-------|----------|---------|--------|
| ...   | file:line | category | why it matters |

#### High Priority
| Issue | Location | Pattern | Impact |
|-------|----------|---------|--------|

#### Medium / Low Priority
| Issue | Location | Pattern | Impact |
|-------|----------|---------|--------|

---

### II. Structural Layer: Principles & Patterns

#### SOLID Violations
| Principle | Violation | Location | Severity | Consequence |
|-----------|-----------|----------|----------|-------------|
| SRP | UserService handles auth + email + logging | src/services/user.ts | High | Every change risks unrelated breakage |
| DIP | Business logic imports Prisma directly | src/domain/*.ts | Medium | Cannot test without DB, cannot swap storage |
| ... | ... | ... | ... | ... |

#### Design Pattern Issues
| Finding | Type | Location | Recommendation |
|---------|------|----------|----------------|
| Switch on user.role in 8 places | Missing Strategy | src/handlers/*.ts | Extract RoleStrategy |
| AbstractBaseFactory with 1 impl | Over-engineered | src/factories/ | Collapse to direct construction |
| ... | ... | ... | ... |

#### DDD Alignment
| Finding | Category | Impact |
|---------|----------|--------|
| `User` type carries billing, auth, and social data | Missing Bounded Contexts | Changes to billing break auth tests |
| `processData()`, `handleStuff()` | Lost Ubiquitous Language | New devs cannot understand domain intent |
| Money stored as raw `number` | Primitive Obsession | Currency bugs, rounding errors scattered |
| ... | ... | ... |

---

### III. Language Game Analysis

#### Active Language Games
Who are the players, and what does "legacy" mean to each?
| Language Game | Players | What they need from this codebase | What "legacy" means to them |
|--------------|---------|----------------------------------|---------------------------|
| [game] | [who] | [goal] | [pain] |

#### Language Game Collisions
Same word, different games — where meaning fractures:
| Term | Game A (meaning) | Game B (meaning) | Location | Impact |
|------|-----------------|-----------------|----------|--------|
| e.g. `User` | Auth (security principal) | Billing (paying customer) | src/types/user.ts | Single type forces unrelated concerns together |

#### Dead Language
Games nobody plays anymore — code that still speaks but no one listens:
- [dead language]: [which game ended], [what remains]

#### Private Language
Meaning that exists only in someone's head:
- [instance]: [why it's opaque], [location]

#### Family Resemblances
Concepts that resist strict definition — shared similarity without shared essence:
- [concept]: [why a single type/interface doesn't capture it], [current workaround]

---

### IV. Deconstructive Layer: Hidden Assumptions

#### Unexamined Oppositions
Describe the binary oppositions the architecture assumes as natural, and whether they still hold:
- [opposition]: [analysis of whether boundary is in the right place]

#### The Supplements (what was patched on)
- [what was added] — reveals [what the original design couldn't handle]

#### Semantic Drift (Differance)
- [name/abstraction] — originally meant [X], now actually does [Y]

#### Architectural Hauntology (ghosts of past designs)
- [remnant] — from [previous era], still haunts [current area]

---

### Summary Statistics
- Deprecated patterns: N
- Anti-patterns: N
- Dead code indicators: N
- Type safety gaps: N
- SOLID violations: N (by principle: S=n, O=n, L=n, I=n, D=n)
- Design pattern issues: N (over-engineered=n, missing=n, drifted=n)
- DDD gaps: N (language=n, boundaries=n, modeling=n)
- Language game issues: N (collisions=n, dead language=n, private language=n, family resemblances=n)
- Schema violations: N (by schema: Presentation=n, Application=n, Domain=n, Infrastructure=n, Shared=n)
- Hidden assumptions surfaced: N
- Files needing modernization: N / total

### Diagnosis

Write a short narrative (3-5 paragraphs) that tells the *story* of this codebase:
- How did it get here? What pressures shaped it?
- What does it believe about itself that is no longer true?
- What domain knowledge is trapped inside the accidental complexity?
- What is worth preserving (aufheben) vs. what should be let go?
- What language games are the current actors playing, and does the code speak their language?

### Recommended Next Steps
1. [highest impact action]
2. [second priority]
3. [third priority]
```

### Important Guidelines

- Be specific: always include file paths and line numbers
- Be practical: prioritize by impact, not by count
- Be honest: if the codebase is in good shape, say so
- Distinguish between "should fix" and "nice to have"
- Consider the project's framework version when judging patterns (don't flag Pages Router as legacy in a Next.js 12 project)
- Sample large codebases rather than reading every file — scan directory structure first, then deep-dive into representative files
- Use `git log` dates to assess staleness of TODOs and commented code
