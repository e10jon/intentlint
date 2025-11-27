# IntentLint

**TypeScript catches type errors. IntentLint catches logic errors.**

IntentLint is a CLI tool that performs semantic static analysis on codebases by validating function implementations against their declared intents. It uses AI to detect when code behavior diverges from documented expectations.

## Core Concept

Traditional linters check syntax and style. Type systems check structure. IntentLint checks *meaning*.

Developers annotate functions with `@intent` — a plain-English description of what the function should do and what callers can expect. IntentLint scans the codebase, builds a dependency graph of intents, and uses Claude to validate that implementations satisfy their contracts.

```typescript
/**
 * @intent Returns the user's full display name. Never returns null for active users.
 *         Returns "Unknown User" if user object is malformed.
 */
function getDisplayName(user: User): string {
  return user.firstName + ' ' + user.lastName; // Bug: doesn't handle malformed user
}

/**
 * @intent Calculates order total. Applies discounts before tax.
 * @expects getDiscountRate: Returns a decimal between 0 and 1
 */
function calculateTotal(order: Order): number {
  const subtotal = order.items.reduce((sum, item) => sum + item.price, 0);
  const tax = subtotal * TAX_RATE;
  const discount = getDiscountRate(order.customer) * subtotal;
  return subtotal + tax - discount; // Bug: tax applied before discount
}
```

## Annotation Syntax

### `@intent`
Describes what the function does and guarantees. Written for humans but parsed by AI.

```typescript
/**
 * @intent Fetches user by ID from database. Returns null if not found.
 *         Throws DatabaseError on connection failure. Never throws on invalid ID.
 */
```

### `@expects` (optional)
Documents assumptions about dependencies. Used to catch contract mismatches.

```typescript
/**
 * @intent Sends welcome email to new user
 * @expects getUserEmail: Returns valid email string, never null for registered users
 * @expects sendEmail: Returns true on success, false on soft failure, throws on hard failure
 */
```

### `@assumes` (optional)  
Documents preconditions the caller must satisfy.

```typescript
/**
 * @intent Processes payment for validated cart
 * @assumes Cart has been validated and contains at least one item
 * @assumes User has authenticated and has valid payment method on file
 */
```

## CLI Interface

### Basic Usage

```bash
# Check entire project
intentlint

# Check specific files/directories
intentlint src/billing/
intentlint src/auth/session.ts

# Watch mode
intentlint --watch

# Output formats
intentlint --format=pretty    # Default, human-readable
intentlint --format=json      # Machine-readable for CI
intentlint --format=compact   # One line per issue

# Verbosity
intentlint --verbose          # Show what's being checked
intentlint --debug            # Show API calls and reasoning
```

### Bootstrap Command: `intentlint init`

Automatically analyze your codebase and add `@intent` annotations to unannotated functions.

```bash
# Analyze repo and add @intent annotations (interactive)
intentlint init

# Preview what would be added without modifying files
intentlint init --dry-run

# Auto-approve all suggestions (non-interactive)
intentlint init --yes

# Only annotate specific directories
intentlint init src/api/ src/services/

# Set minimum function complexity to annotate (skip simple getters/setters)
intentlint init --min-lines=5

# Generate intents but output to separate file instead of modifying source
intentlint init --output=intents.json
```

#### Init Workflow

```
$ intentlint init

Phase 1: Scanning repository...
Found 234 functions across 45 files
Already annotated: 12 functions
Candidates for annotation: 222 functions

Phase 2: Understanding codebase context...
Reading: README.md, package.json, tsconfig.json
Analyzing: directory structure, imports, exports
Detected: Express.js API, PostgreSQL, JWT auth

Phase 3: Generating intents...
[████████████████████████████████] 222/222

Phase 4: Review suggestions...

┌─ src/api/users.ts:23 — getUserById()
│  
│  function getUserById(id: string): Promise<User | null> {
│    return db.users.findUnique({ where: { id } });
│  }
│  
│  Suggested @intent:
│  "Fetches a user by their unique ID from the database. 
│   Returns the User object if found, null if no user exists with that ID.
│   Throws DatabaseError on connection failure."
│  
└─ [a]ccept / [e]dit / [s]kip / [A]ccept all / [S]kip all ? a

✓ Annotated getUserById

┌─ src/api/users.ts:31 — createUser()
...

Summary:
  Annotated: 198 functions
  Skipped: 24 functions
  
Run `intentlint` to validate your new annotations.
```

### Configuration

`intentlint.config.json` in project root:

```json
{
  "include": ["src/**/*.ts"],
  "exclude": ["**/*.test.ts", "**/*.spec.ts"],
  "annotationRequired": false,
  "confidenceThreshold": 0.7,
  "batchSize": 10,
  "cache": true,
  "model": "claude-sonnet-4-5-20250929"
}
```

### Exit Codes

- `0` — No issues found
- `1` — Intent violations detected
- `2` — Configuration or parse error

## Output Format

```
$ intentlint src/

Scanning for @intent annotations...
Found 47 annotated functions in 12 files
Building call graph... 156 call sites mapped

Checking semantic contracts...

✗ src/auth/session.ts:89 — validateToken()
  Intent: "Returns false on invalid input, never throws"
  Violation: caller_contract_mismatch
  Issue: jwt.decode() throws on malformed input, but caller handleRequest 
         has no try/catch and assumes this function never throws
  Caller: handleRequest (src/api/handler.ts:52)
  Impact: Request handler will crash on malformed JWT
  Confidence: 94%

✗ src/billing/invoice.ts:34 — calculateTotal()
  Intent: "Applies discounts before tax"
  Violation: intent_mismatch
  Issue: Tax calculation (line 38) occurs before discount subtraction (line 39)
  Confidence: 91%

⚠ src/api/users.ts:12 — getUser()
  Intent: "Returns null if not found"
  Violation: intent_mismatch  
  Issue: Throws NotFoundException instead of returning null
  Caller: displayUserProfile (src/pages/profile.ts:23) expects null return
  Confidence: 67%

✓ 44/47 functions passed

Found 2 errors and 1 warning
Checked in 4.2s (5 API calls, 12.4k tokens)
```

### Violation Types

- `intent_mismatch` — Implementation doesn't match its own @intent
- `caller_contract_mismatch` — Implementation violates what callers expect/assume
- `callee_assumption_violated` — Function assumes something about a callee that isn't true

## Architecture

```
intentlint/
├── src/
│   ├── cli/
│   │   ├── index.ts          # Entry point, argument parsing
│   │   ├── commands/
│   │   │   ├── check.ts      # Main check command
│   │   │   ├── init.ts       # Bootstrap: analyze repo, add @intent tags
│   │   │   └── config.ts     # Generate config file
│   │   └── formatters/
│   │       ├── pretty.ts
│   │       ├── json.ts
│   │       └── compact.ts
│   ├── parser/
│   │   ├── index.ts          # Orchestrates parsing
│   │   ├── annotations.ts    # Extract @intent, @expects, @assumes from JSDoc
│   │   ├── ast.ts            # ts-morph wrapper for AST operations
│   │   └── types.ts          # IntentAnnotation, FunctionInfo types
│   ├── analyzer/
│   │   ├── index.ts          # Main analysis orchestration
│   │   ├── dependency.ts     # Build caller/callee graph
│   │   ├── context.ts        # Gather relevant code for each check
│   │   └── batcher.ts        # Group functions for efficient API calls
│   ├── init/
│   │   ├── index.ts          # Init command orchestration
│   │   ├── repo-context.ts   # Extract repo-level context (README, structure)
│   │   ├── generator.ts      # Generate @intent suggestions via Claude
│   │   ├── applier.ts        # Apply annotations to source files
│   │   └── interactive.ts    # Interactive review UI
│   ├── validator/
│   │   ├── index.ts          # Claude API integration
│   │   ├── prompt.ts         # Prompt construction
│   │   └── response.ts       # Parse and normalize Claude's response
│   ├── cache/
│   │   ├── index.ts          # Cache orchestration
│   │   └── hash.ts           # Content hashing for cache keys
│   └── types/
│       └── index.ts          # Shared types
├── package.json
├── tsconfig.json
└── intentlint.config.json
```

## Implementation Details

### Parsing Phase

Use `ts-morph` to:
1. Find all functions/methods with JSDoc comments
2. Extract `@intent`, `@expects`, `@assumes` tags
3. Get function body source code
4. Resolve function call dependencies
5. **Extract call site context for each caller**

```typescript
interface FunctionInfo {
  name: string;
  filePath: string;
  line: number;
  intent: string | null;
  expects: Map<string, string>;  // functionName -> expected behavior
  assumes: string[];
  body: string;
  calls: string[];  // functions this function calls
  calledBy: CallSite[];  // detailed info about callers
}

interface CallSite {
  callerName: string;
  callerFile: string;
  callerLine: number;
  callLine: number;           // line where the call occurs
  contextBefore: string[];    // 5 lines before call
  callExpression: string;     // the actual call
  contextAfter: string[];     // 5 lines after call
  callerIntent?: string;
  callerExpects?: string;     // what caller expects from this function
}
```

#### Extracting Call Sites with ts-morph

```typescript
function extractCallSites(
  project: Project, 
  targetFunction: FunctionDeclaration
): CallSite[] {
  const callSites: CallSite[] = [];
  const targetName = targetFunction.getName();
  
  // Find all references to this function
  const refs = targetFunction.findReferencesAsNodes();
  
  for (const ref of refs) {
    const callExpr = ref.getParentIfKind(SyntaxKind.CallExpression);
    if (!callExpr) continue;
    
    const sourceFile = ref.getSourceFile();
    const callLine = ref.getStartLineNumber();
    const lines = sourceFile.getFullText().split('\n');
    
    // Extract ±5 lines of context
    const start = Math.max(0, callLine - 6);
    const end = Math.min(lines.length, callLine + 5);
    
    // Find the enclosing function
    const enclosingFn = ref.getFirstAncestorByKind(SyntaxKind.FunctionDeclaration)
      || ref.getFirstAncestorByKind(SyntaxKind.MethodDeclaration)
      || ref.getFirstAncestorByKind(SyntaxKind.ArrowFunction);
    
    callSites.push({
      callerName: enclosingFn?.getName() || '<anonymous>',
      callerFile: sourceFile.getFilePath(),
      callerLine: enclosingFn?.getStartLineNumber() || callLine,
      callLine,
      contextBefore: lines.slice(start, callLine - 1),
      callExpression: lines[callLine - 1],
      contextAfter: lines.slice(callLine, end),
      callerIntent: extractIntent(enclosingFn),
      callerExpects: extractExpects(enclosingFn, targetName),
    });
  }
  
  return callSites;
}
```

### Context Gathering

For each annotated function, gather:
1. The function's implementation
2. Its `@intent` annotation
3. All `@expects` and `@assumes` declarations
4. The intents of functions it calls (callees)
5. **The actual implementations of functions that call it (callers)**

#### Why Include Caller Implementations?

Annotations alone aren't enough. Claude needs to see *how* callers actually use the function to catch real contract mismatches:

```typescript
/**
 * @intent Validates JWT token. Returns false on invalid input, never throws.
 */
function validateToken(token: string): boolean {
  const decoded = jwt.decode(token);  // 💥 Throws on malformed JWT!
  return decoded.exp > Date.now();
}

// Caller assumes validateToken never throws
function handleRequest(token: string) {
  const isValid = validateToken(token);  // If this throws, handler crashes
  if (!isValid) {
    return { status: 401 };
  }
  // ...
}
```

Just seeing `@expects validateToken: "never throws"` is weaker than seeing the caller's actual error-handling (or lack thereof). The caller implementation reveals:
- Null/error handling assumptions
- Return value usage patterns  
- Implicit type expectations
- Control flow dependencies

#### Analysis Context Structure

```typescript
interface AnalysisContext {
  // The function being checked
  target: {
    name: string;
    filePath: string;
    line: number;
    implementation: string;  // full source
    intent: string;
    expects: Map<string, string>;
    assumes: string[];
  };
  
  // Functions that CALL the target (include implementations)
  callers: Array<{
    name: string;
    filePath: string;
    line: number;
    callSite: string;        // extracted code around the call (±5 lines)
    fullImplementation?: string;  // optional, for complex cases
    intent?: string;
    expects?: string;        // what they explicitly expect from target
  }>;
  
  // Functions the target CALLS (just intents, not full implementations)
  callees: Array<{
    name: string;
    intent?: string;         // what target can rely on
  }>;
}
```

#### Call Site Extraction

To keep token usage reasonable, extract only the relevant portion of caller implementations:

1. Find the line(s) where the target function is called
2. Extract ±5 lines of context around each call site
3. Include any error handling, null checks, or control flow that uses the result
4. For complex callers (>50 lines), summarize or truncate to call sites only

```typescript
// Instead of sending entire 200-line function:
function processOrder(order: Order) {
  // ... 50 lines of setup ...
  
  // EXTRACTED CALL SITE (lines 67-77):
  const total = calculateTotal(order);
  if (total <= 0) {
    throw new InvalidOrderError("Total must be positive");  // Reveals expectation!
  }
  await chargeCustomer(order.customer, total);
  
  // ... 100 more lines ...
}
```

### Batching Strategy

Don't make one API call per function. Instead:
1. Group functions by file
2. Send up to N functions per API call (configurable, default 10)
3. Use structured output to get per-function results

### Prompt Design

```
You are a semantic code analyzer checking if function implementations satisfy their documented contracts.

For each function, determine if:
1. The implementation matches its @intent
2. Edge cases are handled as documented
3. The function behaves as its callers expect (based on how they USE it, not just what they declare)

Pay special attention to:
- Error handling mismatches (function throws but caller doesn't catch)
- Null/undefined handling (function returns null but caller doesn't check)
- Type coercion issues (function returns string but caller treats as number)
- Async behavior (function is async but caller doesn't await)

Respond with JSON array:
[
  {
    "function": "validateToken",
    "passes": false,
    "confidence": 0.94,
    "issue": "Function throws JwtParseError on malformed tokens, but caller handleRequest assumes it never throws and has no try/catch",
    "violationType": "caller_contract_mismatch",
    "lines": [12, 13],
    "callerImpact": "handleRequest will crash on malformed JWT input",
    "suggestion": "Wrap jwt.decode() in try/catch and return false on parse errors"
  }
]

---

## Function: validateToken
File: src/auth/session.ts
Line: 89

@intent: Validates JWT token. Returns true for valid non-expired tokens from trusted issuers.
         Returns false on invalid input. Never throws.

Implementation:
```typescript
function validateToken(token: string): boolean {
  const decoded = jwt.decode(token);  // Can throw!
  if (!decoded || !TRUSTED_ISSUERS.includes(decoded.iss)) {
    return false;
  }
  return decoded.exp > Date.now();
}
```

### Callees (functions this calls):
- jwt.decode: @intent "Decodes JWT, throws JwtParseError on malformed input"

### Callers (functions that call this):

#### handleRequest (src/api/handler.ts:45)
Call site context:
```typescript
function handleRequest(req: Request): Response {
  const token = req.headers.authorization;
  
  // CALL SITE:
  const isValid = validateToken(token);  // No try/catch!
  
  if (!isValid) {
    return { status: 401, body: "Unauthorized" };
  }
  return processRequest(req);
}
```
@expects: "validateToken returns boolean, never throws"

#### refreshSession (src/auth/refresh.ts:23)
Call site context:
```typescript
async function refreshSession(token: string): Promise<Session | null> {
  try {
    // CALL SITE:
    if (!validateToken(token)) {
      return null;
    }
    return await createNewSession(token);
  } catch (e) {
    logger.error("Session refresh failed", e);
    return null;
  }
}
```
Note: This caller DOES handle exceptions properly.
```

### Caching

Cache based on hash of:
- Function body
- Function's intent annotation
- Intents of called functions (callees)
- **Call site implementations of calling functions (callers)**
- Intents/expects of calling functions

```typescript
interface CacheKey {
  targetHash: string;      // hash(implementation + intent + assumes)
  calleesHash: string;     // hash(callee intents, sorted by name)
  callersHash: string;     // hash(caller call sites + expects, sorted)
}

function computeCacheKey(context: AnalysisContext): string {
  const targetHash = hash(
    context.target.implementation +
    context.target.intent +
    context.target.assumes.join('|')
  );
  
  const calleesHash = hash(
    context.callees
      .sort((a, b) => a.name.localeCompare(b.name))
      .map(c => `${c.name}:${c.intent}`)
      .join('|')
  );
  
  const callersHash = hash(
    context.callers
      .sort((a, b) => a.name.localeCompare(b.name))
      .map(c => `${c.name}:${c.callSite}:${c.expects}`)
      .join('|')
  );
  
  return hash(`${targetHash}:${calleesHash}:${callersHash}`);
}
```

Store in `.intentlint-cache/` (gitignored). Invalidate when:
- Target function changes
- Any callee's intent changes
- Any caller's call site or expects changes

This means editing a caller can invalidate cache for functions it calls—correct behavior since the contract expectations may have changed.

### Confidence Threshold

Claude returns confidence 0-1. Filter results:
- `>= threshold` (default 0.7): Report as error
- `>= 0.5 && < threshold`: Report as warning
- `< 0.5`: Suppress (too uncertain)

### Init Command Implementation

The `intentlint init` command bootstraps a codebase by automatically generating `@intent` annotations.

#### Phase 1: Repository Context Extraction

First, build a high-level understanding of the project:

```typescript
interface RepoContext {
  name: string;
  description: string;           // from package.json or README
  primaryLanguage: string;
  frameworks: string[];          // detected: express, react, prisma, etc.
  structure: DirectoryTree;      // simplified directory overview
  entryPoints: string[];         // main files, exports
  keyFiles: KeyFile[];           // README, package.json content
}

async function extractRepoContext(rootDir: string): Promise<RepoContext> {
  const context: RepoContext = {
    name: await getPackageName(rootDir),
    description: '',
    primaryLanguage: 'typescript',
    frameworks: [],
    structure: await buildDirectoryTree(rootDir, { maxDepth: 3 }),
    entryPoints: [],
    keyFiles: [],
  };
  
  // Read key files for context
  const readmeContent = await tryReadFile(path.join(rootDir, 'README.md'));
  const packageJson = await tryReadFile(path.join(rootDir, 'package.json'));
  
  if (readmeContent) {
    context.keyFiles.push({ name: 'README.md', content: truncate(readmeContent, 2000) });
  }
  
  if (packageJson) {
    const pkg = JSON.parse(packageJson);
    context.description = pkg.description || '';
    context.frameworks = detectFrameworks(pkg.dependencies);
    context.keyFiles.push({ name: 'package.json', content: packageJson });
  }
  
  return context;
}
```

#### Phase 2: Function Discovery

Find all unannotated functions:

```typescript
interface UnannotatedFunction {
  name: string;
  filePath: string;
  line: number;
  signature: string;            // function signature with types
  body: string;                 // implementation
  complexity: number;           // line count, cyclomatic complexity
  calls: string[];              // functions it calls
  calledBy: string[];           // functions that call it
  exports: boolean;             // is this exported?
  classOrModule?: string;       // containing class/module name
}

async function findUnannotatedFunctions(
  project: Project,
  options: { minLines?: number }
): Promise<UnannotatedFunction[]> {
  const functions: UnannotatedFunction[] = [];
  
  for (const sourceFile of project.getSourceFiles()) {
    // Get all function-like declarations
    const declarations = [
      ...sourceFile.getFunctions(),
      ...sourceFile.getClasses().flatMap(c => c.getMethods()),
      ...sourceFile.getVariableDeclarations()
        .filter(v => v.getInitializerIfKind(SyntaxKind.ArrowFunction)),
    ];
    
    for (const decl of declarations) {
      // Skip if already has @intent
      if (hasIntentAnnotation(decl)) continue;
      
      // Skip if too simple
      const lineCount = decl.getEndLineNumber() - decl.getStartLineNumber();
      if (options.minLines && lineCount < options.minLines) continue;
      
      functions.push(extractFunctionInfo(decl));
    }
  }
  
  return functions;
}
```

#### Phase 3: Intent Generation

Generate intents in batches, providing repo context:

```typescript
const InitPromptSchema = z.object({
  intents: z.array(z.object({
    functionName: z.string(),
    intent: z.string(),
    expects: z.array(z.object({
      function: z.string(),
      expectation: z.string(),
    })).optional(),
    assumes: z.array(z.string()).optional(),
    confidence: z.number(),
  })),
});

async function generateIntents(
  functions: UnannotatedFunction[],
  repoContext: RepoContext,
): Promise<GeneratedIntent[]> {
  const systemPrompt = `You are analyzing a codebase to generate @intent annotations.

Project: ${repoContext.name}
Description: ${repoContext.description}
Frameworks: ${repoContext.frameworks.join(', ')}

Generate clear, specific @intent annotations that describe:
1. What the function does (primary purpose)
2. What it returns (including edge cases like null, undefined, empty)
3. Error behavior (what it throws and when)
4. Important guarantees callers can rely on

Be specific. Bad: "Handles user data". Good: "Fetches user by ID, returns null if not found, throws DatabaseError on connection failure."

Also suggest @expects for key dependencies and @assumes for preconditions when relevant.`;

  const results: GeneratedIntent[] = [];
  
  // Batch functions for efficiency
  for (const batch of chunk(functions, 10)) {
    const prompt = formatFunctionsForInit(batch);
    
    const response = await client.beta.messages.parse({
      model: "claude-sonnet-4-5-20250929",
      max_tokens: 4096,
      betas: ["structured-outputs-2025-11-13"],
      system: [{ 
        type: "text", 
        text: systemPrompt,
        cache_control: { type: "ephemeral" }
      }],
      output_format: InitPromptSchema,
      messages: [{ role: "user", content: prompt }],
    });
    
    results.push(...response.intents);
  }
  
  return results;
}

function formatFunctionsForInit(functions: UnannotatedFunction[]): string {
  return functions.map(fn => `
## ${fn.name}
File: ${fn.filePath}:${fn.line}
${fn.classOrModule ? `Class/Module: ${fn.classOrModule}` : ''}
${fn.exports ? 'Exported: yes' : ''}

Signature:
\`\`\`typescript
${fn.signature}
\`\`\`

Implementation:
\`\`\`typescript
${fn.body}
\`\`\`

Calls: ${fn.calls.join(', ') || 'none'}
Called by: ${fn.calledBy.join(', ') || 'none (or not yet analyzed)'}
`).join('\n---\n');
}
```

#### Phase 4: Applying Annotations

Modify source files to add annotations:

```typescript
interface ApplyOptions {
  dryRun: boolean;
  interactive: boolean;
  outputFile?: string;
}

async function applyAnnotations(
  intents: GeneratedIntent[],
  project: Project,
  options: ApplyOptions,
): Promise<ApplyResult> {
  const results: ApplyResult = { applied: 0, skipped: 0, errors: [] };
  
  // Group by file for efficient editing
  const byFile = groupBy(intents, i => i.filePath);
  
  for (const [filePath, fileIntents] of Object.entries(byFile)) {
    const sourceFile = project.getSourceFile(filePath);
    if (!sourceFile) continue;
    
    // Sort by line number descending (edit from bottom up to preserve line numbers)
    const sorted = fileIntents.sort((a, b) => b.line - a.line);
    
    for (const intent of sorted) {
      if (options.interactive) {
        const action = await promptUser(intent);
        if (action === 'skip') {
          results.skipped++;
          continue;
        }
        if (action === 'edit') {
          intent.intent = await editIntent(intent.intent);
        }
      }
      
      if (!options.dryRun) {
        addJSDocIntent(sourceFile, intent);
        results.applied++;
      }
    }
    
    if (!options.dryRun) {
      await sourceFile.save();
    }
  }
  
  return results;
}

function addJSDocIntent(
  sourceFile: SourceFile,
  intent: GeneratedIntent,
): void {
  const node = findFunctionAtLine(sourceFile, intent.line);
  if (!node) return;
  
  // Build JSDoc comment
  const lines = ['/**'];
  lines.push(` * @intent ${intent.intent}`);
  
  if (intent.expects?.length) {
    for (const exp of intent.expects) {
      lines.push(` * @expects ${exp.function}: ${exp.expectation}`);
    }
  }
  
  if (intent.assumes?.length) {
    for (const assume of intent.assumes) {
      lines.push(` * @assumes ${assume}`);
    }
  }
  
  lines.push(' */');
  
  // Insert before the function
  const insertPos = node.getStartLineNumber() - 1;
  const indent = node.getIndentationText();
  const comment = lines.map(l => indent + l).join('\n') + '\n';
  
  sourceFile.insertText(node.getStart(), comment);
}
```

#### Interactive Review UI

```typescript
import * as readline from 'readline';
import chalk from 'chalk';

async function promptUser(intent: GeneratedIntent): Promise<'accept' | 'edit' | 'skip'> {
  console.log(chalk.cyan(`\n┌─ ${intent.filePath}:${intent.line} — ${intent.functionName}()`));
  console.log(chalk.gray('│'));
  console.log(chalk.gray('│  ') + chalk.dim(truncateCode(intent.body, 5)));
  console.log(chalk.gray('│'));
  console.log(chalk.gray('│  ') + chalk.yellow('Suggested @intent:'));
  console.log(chalk.gray('│  ') + chalk.white(`"${intent.intent}"`));
  
  if (intent.expects?.length) {
    console.log(chalk.gray('│  ') + chalk.yellow('@expects:'));
    for (const exp of intent.expects) {
      console.log(chalk.gray('│  ') + chalk.white(`  ${exp.function}: ${exp.expectation}`));
    }
  }
  
  console.log(chalk.gray('│'));
  console.log(chalk.gray('└─ ') + chalk.dim('[a]ccept / [e]dit / [s]kip / [A]ccept all / [S]kip all ? '));
  
  const answer = await getKeypress();
  
  switch (answer.toLowerCase()) {
    case 'a': return 'accept';
    case 'e': return 'edit';
    case 's': return 'skip';
    case 'A': return 'accept-all';  // Set flag to accept remaining
    case 'S': return 'skip-all';    // Set flag to skip remaining
    default: return promptUser(intent);  // Invalid, ask again
  }
}
```

#### Init Configuration Options

Add to `intentlint.config.json`:

```json
{
  "init": {
    "minLines": 3,
    "skipPatterns": [
      "**/*.test.ts",
      "**/*.spec.ts",
      "**/index.ts",
      "**/__mocks__/**"
    ],
    "skipSimple": true,
    "includePrivate": false,
    "batchSize": 10
  }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `minLines` | 3 | Skip functions shorter than N lines |
| `skipPatterns` | `[]` | Glob patterns to exclude |
| `skipSimple` | true | Skip obvious getters/setters/constructors |
| `includePrivate` | false | Include private/internal functions |
| `batchSize` | 10 | Functions per API call |

## Dependencies

```json
{
  "dependencies": {
    "@anthropic-ai/sdk": "^0.39.0",
    "ts-morph": "^24.0.0",
    "commander": "^12.0.0",
    "chalk": "^5.3.0",
    "glob": "^11.0.0",
    "ora": "^8.0.0",
    "zod": "^3.23.0",
    "inquirer": "^10.0.0"
  },
  "devDependencies": {
    "typescript": "^5.6.0",
    "@types/node": "^22.0.0",
    "@types/inquirer": "^9.0.0",
    "vitest": "^2.0.0"
  }
}
```

## Claude API Features Used

### Structured Outputs (Critical)
Guarantees valid JSON responses matching your schema. No more parsing errors.

```typescript
import { z } from 'zod';

const DiagnosticSchema = z.object({
  function: z.string(),
  passes: z.boolean(),
  confidence: z.number().min(0).max(1),
  issue: z.string().optional(),
  violationType: z.enum(['intent_mismatch', 'caller_contract_mismatch', 'callee_assumption_violated']).optional(),
  lines: z.array(z.number()).optional(),
  callerImpact: z.string().optional(),
  suggestion: z.string().optional(),
});

const ResponseSchema = z.array(DiagnosticSchema);

const response = await client.beta.messages.parse({
  model: "claude-sonnet-4-5-20250929",
  max_tokens: 4096,
  betas: ["structured-outputs-2025-11-13"],
  output_format: ResponseSchema,
  messages: [{ role: "user", content: analysisPrompt }],
});
```

### Prompt Caching (Cost Optimization)
Cache the system prompt and analysis instructions. 90% savings on input tokens.

```typescript
const response = await client.messages.create({
  model: "claude-sonnet-4-5-20250929",
  max_tokens: 4096,
  system: [
    {
      type: "text",
      text: ANALYSIS_SYSTEM_PROMPT,  // ~2000 tokens, static
      cache_control: { type: "ephemeral" }  // Cache for 5 min
    }
  ],
  messages: [{ role: "user", content: functionContext }],
});
```

### Message Batches (Large Codebases)
For `intentlint --all` on 1000+ functions, batch requests for 50% discount.

```typescript
const batch = await client.messages.batches.create({
  requests: functionContexts.map((ctx, i) => ({
    custom_id: `fn-${i}`,
    params: {
      model: "claude-sonnet-4-5-20250929",
      max_tokens: 1024,
      messages: [{ role: "user", content: ctx }],
    }
  }))
});

// Poll for results
const results = await client.messages.batches.results(batch.id);
```

### Recommended Headers

```typescript
const headers = {
  "anthropic-beta": "structured-outputs-2025-11-13",
  "anthropic-version": "2023-06-01",
};
```

### Cost Estimation

| Codebase Size | Functions | Est. Tokens | Est. Cost (Sonnet) |
|---------------|-----------|-------------|-------------------|
| Small (10 files) | ~50 | ~50k | ~$0.15 |
| Medium (100 files) | ~500 | ~500k | ~$1.50 |
| Large (1000 files) | ~5000 | ~5M | ~$15 (with batching) |

With prompt caching + batching, reduce by ~60%.

## MVP Scope

### Phase 1: Core CLI (build this first)
- [ ] Parse `@intent` from JSDoc comments
- [ ] Extract function bodies with ts-morph
- [ ] Single-file analysis (no cross-file dependencies yet)
- [ ] Claude API integration with basic prompt
- [ ] Structured outputs for reliable JSON responses
- [ ] Pretty terminal output
- [ ] Basic caching

### Phase 2: Init Command (bootstrap existing codebases)
- [ ] Repository context extraction (README, package.json, structure)
- [ ] Find unannotated functions with ts-morph
- [ ] Generate @intent suggestions via Claude
- [ ] Interactive review UI (accept/edit/skip)
- [ ] Apply annotations to source files
- [ ] `--dry-run` mode for preview
- [ ] `--yes` mode for non-interactive bulk annotation

### Phase 3: Cross-file Analysis
- [ ] Build dependency graph across files
- [ ] Extract caller call sites (±5 lines context)
- [ ] `@expects` validation against actual callee intents
- [ ] Caller/callee contract mismatch detection

### Phase 4: Developer Experience
- [ ] Watch mode
- [ ] JSON output for CI integration  
- [ ] Prompt caching for cost optimization
- [ ] Message batching for large codebases
- [ ] VS Code extension (future)

## Example Test Cases

Create `examples/` directory with intentionally buggy code:

```typescript
// examples/off-by-one.ts
/**
 * @intent Returns elements from index start up to but not including end
 */
function slice<T>(arr: T[], start: number, end: number): T[] {
  const result: T[] = [];
  for (let i = start; i <= end; i++) {  // Bug: should be i < end
    result.push(arr[i]);
  }
  return result;
}

// examples/null-handling.ts
/**
 * @intent Safely gets nested property, returns undefined if any part is null/undefined
 */
function getNestedValue(obj: any, path: string): any {
  return path.split('.').reduce((o, k) => o[k], obj);  // Bug: crashes on null
}

// examples/async-error.ts
/**
 * @intent Fetches user data, returns null on 404, throws on other errors
 */
async function fetchUser(id: string): Promise<User | null> {
  const response = await fetch(`/api/users/${id}`);
  return response.json();  // Bug: doesn't check status, doesn't handle 404
}

// examples/caller-contract-mismatch.ts
// This tests the caller implementation analysis

/**
 * @intent Parses config file. Returns empty object if file doesn't exist.
 *         Never throws.
 */
function parseConfig(path: string): Config {
  const content = fs.readFileSync(path, 'utf-8');  // Bug: throws if file missing!
  return JSON.parse(content);  // Bug: throws on invalid JSON!
}

/**
 * @intent Initializes application with config
 */
function initApp() {
  // Caller assumes parseConfig never throws (no try/catch)
  const config = parseConfig('./config.json');
  
  // Caller assumes config is always valid object
  const port = config.server.port || 3000;  // Will crash if parseConfig throws
  
  startServer(port);
}

// examples/return-value-assumption.ts
/**
 * @intent Finds user by email. Returns null if not found.
 */
function findUserByEmail(email: string): User | null {
  const users = db.query('SELECT * FROM users WHERE email = ?', [email]);
  return users[0];  // Bug: returns undefined, not null, when not found
}

/**
 * @intent Sends password reset email
 */
function sendPasswordReset(email: string) {
  const user = findUserByEmail(email);
  
  // Caller checks for null but not undefined!
  if (user === null) {
    throw new UserNotFoundError(email);
  }
  
  // Bug: if findUserByEmail returns undefined, this line runs and crashes
  sendEmail(user.email, 'Reset your password...');
}
```

## Getting Started

```bash
# Initialize project
mkdir intentlint && cd intentlint
npm init -y

# Install dependencies
npm install @anthropic-ai/sdk ts-morph commander chalk glob ora
npm install -D typescript @types/node vitest

# Create tsconfig.json
npx tsc --init --target ES2022 --module NodeNext --moduleResolution NodeNext --outDir dist --rootDir src --strict true --esModuleInterop true

# Set up ANTHROPIC_API_KEY environment variable
export ANTHROPIC_API_KEY=your-key-here

# Start building src/cli/index.ts
```

## Success Criteria

IntentLint is working when:

1. Running `intentlint examples/` detects all planted bugs, including:
   - Intent mismatches (implementation doesn't match @intent)
   - Caller contract mismatches (function violates caller assumptions)
   - Return value assumption bugs (null vs undefined, etc.)
2. Running on a clean codebase produces no false positives
3. Results are cached and re-running is instant
4. Editing a caller invalidates cache for functions it calls (correct behavior)
5. Output is clear enough that a developer knows exactly what to fix, including which callers will break

## Token Budget Guidelines

Caller implementations add tokens. Stay efficient:

| Scenario | Target Tokens per Function |
|----------|---------------------------|
| No callers | ~500 (just implementation + intent) |
| 1-3 callers | ~1,000 (implementation + call sites) |
| 4-10 callers | ~2,000 (truncated call sites) |
| 10+ callers | ~2,500 (sample 10 most relevant callers) |

"Most relevant" = callers with @expects, callers in same module, callers with no error handling.

For functions with 50+ callers (like utility functions), consider:
- Only check callers that have @expects annotations
- Skip callers that have proper error handling
- Flag as "widely used, manual review recommended"
