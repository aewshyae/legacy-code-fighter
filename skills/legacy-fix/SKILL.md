---
name: legacy-fix
description: Execute a specific legacy code fix or refactoring task. Applies a single modernization step safely with before/after verification. Best used after /legacy-scan and /legacy-plan.
argument-hint: [pattern-or-task-description]
---

## Legacy Code Fixer

Execute a specific legacy code modernization task described by `$ARGUMENTS`. Apply the fix safely with verification before and after.

### Execution Protocol

#### Pre-Flight Checks

1. **Understand the scope:** Read all files that will be modified. Never edit code you haven't read.
2. **Check for tests:** Find existing tests for the code being changed.
   - If tests exist: run them first and confirm they pass.
   - If no tests exist: write focused tests for the current behavior BEFORE refactoring.
3. **Check git status:** Ensure the working tree is clean or changes are committed. Warn the user if there are uncommitted changes that could conflict.

#### Execution Rules

**For mechanical/pattern-based fixes (e.g., var->const, require->import):**
1. Identify ALL instances of the pattern across the codebase
2. Group by file and show the user a summary: "Found N instances in M files"
3. Apply the transformation systematically, file by file
4. After each file, verify no syntax errors were introduced
5. After all files, run the test suite

**For structural refactors (e.g., breaking up a god file, extracting components):**
1. Read the entire file(s) to understand the full context
2. Identify the logical boundaries for splitting
3. Plan the new file structure and show it to the user
4. Execute the refactor:
   a. Create new files with extracted code
   b. Update imports in all consuming files
   c. Update the original file
   d. Update any barrel/index files
5. Run the test suite
6. Verify no circular dependencies were introduced

**For API/pattern migrations (e.g., class->function components, connect->hooks):**
1. Read the component/module and all its tests
2. Identify the current patterns used:
   - State management (this.state vs useState)
   - Lifecycle methods and their hook equivalents
   - Props handling (propTypes, defaultProps)
   - Refs, context, error boundaries
3. Write the modernized version preserving exact behavior
4. Update tests to match new patterns
5. Run tests and verify
6. Update any parent/sibling components if interfaces changed

### Safety Guardrails

- **STOP and ask the user** if:
  - The change would affect more than 20 files
  - No tests exist and the code is complex (> 200 lines with branching logic)
  - You discover the "legacy" pattern is actually intentional (has a comment explaining why)
  - The refactor would change public API/exports consumed by other packages
  - You find the code is more tangled than expected (circular deps, global state mutations)

- **Always preserve:**
  - All existing functionality (no behavior changes unless explicitly requested)
  - Error handling (don't simplify catch blocks during refactors)
  - Comments that explain "why" (remove only "what" comments and dead comments)
  - Intentional patterns marked with comments like `// intentional`, `// legacy: kept because...`

- **Never:**
  - Change code formatting/style unless it's part of the specific fix
  - Add unrelated improvements while fixing a specific issue
  - Remove feature flags or backwards-compatibility code without asking
  - Skip running tests because "the change is small"

### Output Format

After completing the fix, provide:

```
## Fix Applied: [description]

### Changes Made
| File | Change | Lines |
|------|--------|-------|
| path/to/file.ts | description | +N / -N |

### Before/After Examples
**Before:**
\`\`\`
[representative sample of old code]
\`\`\`

**After:**
\`\`\`
[same code after modernization]
\`\`\`

### Verification
- [ ] Tests pass: [yes/no, with details]
- [ ] No new type errors: [yes/no]
- [ ] No behavior changes: [confirmed how]
- [ ] Import graph intact: [yes/no]

### Remaining Work
- [any follow-up items discovered during the fix]
```

### Common Fix Recipes

Use these as starting patterns when `$ARGUMENTS` matches:

**"var to const/let"** — Scan all `.js`/`.ts` files, change `var` to `const` (or `let` if reassigned). Check for hoisting-dependent code first.

**"require to import"** — Convert CommonJS to ESM. Check that the module system supports it (tsconfig module, package.json type). Handle `__dirname`, `__filename`, `require.resolve` specially.

**"class to function components"** — Convert React class components. Map lifecycle methods to hooks. Preserve ref forwarding. Handle error boundaries (keep as class — they have no hook equivalent).

**"remove dead code"** — Find unused exports via grep for import statements. Verify with TypeScript compiler. Remove commented-out blocks. Remove unreachable code. Do NOT remove code that's only used in tests.

**"add types"** — Add TypeScript types to untyped JS files. Rename `.js` -> `.ts`/`.tsx`. Start with `any` for complex types and refine. Fix resulting compiler errors.

**"fix any types"** — Find all `: any` and `as any` usage. Replace with proper types by reading the actual usage and data shapes. Use `unknown` + type guards for truly dynamic data.

**"modernize next.js"** — Migrate getInitialProps to getServerSideProps/getStaticProps. Convert Pages Router to App Router patterns. Update data fetching to use server components where appropriate.
