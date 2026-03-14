# Tidy Code

## Trigger
Automatically run after writing or modifying code. Apply these rules to all changed/new code.

## Rules

### Rule 1: Guard Clauses over Nested Conditions

Replace nested `if` blocks with early returns (guard clauses) to reduce nesting and improve readability.

**Before (bad):**
```
if (condition) {
    // ...some code...
}
```

**After (good):**
```
if (!condition) return;
// ...some code...
```

**Before (bad):**
```
if (condition) {
    if (!otherCondition) {
        // ...some code...
    }
}
```

**After (good):**
```
if (!condition) return;
if (otherCondition) return;
// ...some code...
```

**Rationale:** Guard clauses communicate preconditions upfront — "before we get into the details, here's what must be true." This is easier to read than deeply nested conditions.

**When to apply:**
- When an `if` block wraps most or all of a function body
- When there are nested `if` conditions that can be flattened with early returns
- In functions, methods, loop bodies, and callbacks

**When NOT to apply:**
- When the `if/else` branches contain roughly equal amounts of logic (neither is a "guard")
- When early return would break control flow in a way that changes behavior (e.g., code after the if block that must always run)
- In expression contexts where `return` isn't valid (e.g., ternaries, inline conditions in JSX)

### Rule 2: Delete Dead Code

If code doesn't get executed, delete it. No commented-out blocks, no unused functions, no unreachable branches.

**Delete without hesitation:**
- Unused functions, methods, classes, or variables
- Commented-out code blocks
- Unreachable code after unconditional returns/throws
- Unused imports
- Dead feature flag branches where the flag is permanently on/off
- Unused parameters (where the language/framework allows removal)

**Rationale:** Dead code has zero value and real cost — it clutters the codebase, misleads readers, and creates false dependencies. Version control means nothing is truly gone. If we need it later (and that's a long chain of "ifs"), we can retrieve it or rewrite it better.

**When uncertain:**
- If reflection or dynamic dispatch makes it hard to confirm code is unused, don't delete blindly — flag it to the user instead
- For public API surfaces, confirm with the user before removing exports that external consumers might depend on

**What NOT to do:**
- Don't leave dead code "just in case"
- Don't comment code out instead of deleting it
- Don't keep unused helper functions because "someone might need them"

### Rule 3: Normalize Symmetries

When the same pattern appears in different forms across the codebase, pick one form and convert the others to match. Readers expect that difference means difference — unnecessary variation obscures the fact that the same thing is going on.

**Example — lazy initialization** (all equivalent, pick ONE):
```typescript
// Form A: early return
function getFoo() {
  if (foo != null) return foo;
  foo = computeFoo();
  return foo;
}

// Form B: conditional assign
function getFoo() {
  if (foo == null) {
    foo = computeFoo();
  }
  return foo;
}

// Form C: nullish coalescing (often preferred in TS/JS)
function getFoo() {
  foo ??= computeFoo();
  return foo;
}
```

**How to apply:**
1. When you touch code that solves the same problem as nearby code but in a different style, normalize to whichever form is already dominant in the file/codebase
2. If no dominant form exists, pick the clearest one and be consistent going forward
3. Tidy one category of variation at a time (e.g., lazy init first, then error handling patterns, etc.)
4. Look for routines that are similar but not identical — separate the differing parts from the identical parts to reveal the shared pattern

**Common symmetries to watch for:**
- Lazy initialization styles
- Error handling patterns (try/catch vs .catch vs if-error-return)
- Null checking (`!= null` vs `!== undefined` vs optional chaining vs nullish coalescing)
- Iteration styles (for-of vs .forEach vs .map for side effects)
- String building (template literals vs concatenation)
- Default value patterns (`?? defaultVal` vs `|| defaultVal` vs parameter defaults)
- Import styles (named vs default, path aliases vs relative)

**Rationale:** Consistency lets readers pattern-match and move quickly. When you see variation, you stop and ask "is this different on purpose?" — unnecessary variation wastes that attention.

### Rule 4: New Interface, Old Implementation

When calling existing code is difficult, complicated, confusing, or tedious — don't fight the interface. Instead, implement the interface you *wish* existed and call that. Under the hood, the new interface simply delegates to the old one.

**Before (tedious caller):**
```typescript
const result = await api.request({
  method: "POST",
  url: `/shops/${shopId}/orders`,
  headers: { "Content-Type": "application/json", Authorization: `Bearer ${token}` },
  body: JSON.stringify({ items, currency, total }),
});
const parsed = JSON.parse(result.body);
if (parsed.error) throw new Error(parsed.error.message);
return parsed.data;
```

**After (clean interface wrapping the old one):**
```typescript
// New interface — what you wish you could call
async function createOrder(shopId: string, order: OrderInput): Promise<Order> {
  // Old implementation underneath
  const result = await api.request({
    method: "POST",
    url: `/shops/${shopId}/orders`,
    headers: { "Content-Type": "application/json", Authorization: `Bearer ${token}` },
    body: JSON.stringify(order),
  });
  const parsed = JSON.parse(result.body);
  if (parsed.error) throw new Error(parsed.error.message);
  return parsed.data;
}

// Caller is now simple
const order = await createOrder(shopId, { items, currency, total });
```

**How to apply:**
1. When you see a caller doing awkward gymnastics to use an API, extract the ideal call site first
2. Implement the new interface as a pass-through to the old one
3. Migrate other callers to the new interface over time
4. Inline or replace the old implementation later if all callers have migrated

**This same impulse applies when:**
- **Coding backward** — start with the last line as if you already had all intermediate results, then build what's needed
- **Coding test-first** — write the test with the interface you wish existed, then make it real
- **Designing helpers** — "if only I had a function that did X, the rest would be easy" — so write that function

**Rationale:** This is the micro-scale essence of software design. You want to make a behavior change. If the design were like *thus and so*, the change would be easy. So make the design like that — wrap the ugly, expose the clean.

### Rule 5: Reading Order

Reorder code in a file so a reader encounters things in the order that aids comprehension. If you read a file and the key detail that explains everything is buried at the bottom — move it up.

**General guidelines:**
- Public API / exports at the top, implementation details below
- Helper functions near their callers, not scattered far away
- Constants and types before the code that uses them
- Setup/initialization before the logic that depends on it
- In React components: hooks and state at the top, handlers in the middle, JSX return at the bottom

**How to apply:**
1. When you've just read a file and found the ordering confusing, reorder it
2. Only reorder — do not mix in other tidyings in the same pass
3. Be careful in languages/contexts where declaration order affects execution (e.g., variable hoisting, class field initializers, middleware registration order)
4. Use your judgment: sometimes bottom-up (primitives first, then composition) is better; sometimes top-down (API first, then details) is better — pick what helps the *next reader*

**Rationale:** There are many readers for each writer. No single ordering is perfect, but a thoughtful ordering is always better than an accidental one. Give the next reader the sequence you wish you'd had.

### Rule 6: Move Declaration and Initialization Together

When a variable is declared far from where it's initialized, move them together. The name hints at the variable's role; the initialization reinforces it. Separating them forces the reader to hold context across unrelated code.

**Before (bad):**
```typescript
let total: number;
let discount: number;
// ...20 lines of unrelated code...
total = calculateTotal(items);
// ...more unrelated code...
discount = total > 100 ? 0.1 : 0;
```

**After (good):**
```typescript
// ...20 lines of unrelated code...
const total = calculateTotal(items);
// ...more unrelated code...
const discount = total > 100 ? 0.1 : 0;
```

**How to apply:**
1. Move the initialization up to the declaration site — or move the declaration down to the initialization site
2. Prefer declaring variables just before they're first used, not all at the top
3. When possible, use `const` instead of `let` once declaration and initialization are merged
4. Respect data dependencies — if `b` depends on `a`, initialize `a` first
5. If reordering feels risky, take smaller steps and verify behavior is preserved

**What to watch for:**
- `let` declarations at the top of a function with assignment 30 lines later — merge them
- Variables declared in one block but only used in a different block — move closer to usage
- Reassignment chains that could become `const` once declaration and initialization are unified

**Rationale:** By the time you reach the initialization, you've forgotten the context of what the variable is for. Keeping them together lets the reader see the full picture — name, type, and value — in one place.

### Rule 7: Explaining Variables

When you understand a part of a big, complex expression, extract the subexpression into a variable named after its *intention*.

**Before (hard to read):**
```typescript
return new Rect(
  containerX + padding + (index * (itemWidth + gap)),
  headerHeight + sectionOffset + (row * lineHeight),
  Math.min(maxWidth, containerWidth - 2 * padding),
  Math.max(minHeight, contentLines * lineHeight + 2 * verticalPadding)
);
```

**After (explaining variables):**
```typescript
const left = containerX + padding + (index * (itemWidth + gap));
const top = headerHeight + sectionOffset + (row * lineHeight);
const width = Math.min(maxWidth, containerWidth - 2 * padding);
const height = Math.max(minHeight, contentLines * lineHeight + 2 * verticalPadding);
return new Rect(left, top, width, height);
```

**How to apply:**
1. When you understand what a subexpression means, extract it into a named `const`
2. Name it after what it *means*, not what it *does* — `width` not `mathMinResult`
3. This separates the expressions, making each one easier to read and change independently
4. Keep the tidying commit separate from any behavior change

**Common candidates:**
- Complex conditionals: `const isEligibleForDiscount = order.total > 100 && !order.hasPromo && user.tier === "gold"`
- Inline calculations passed as function arguments
- Repeated subexpressions within a larger expression
- Boolean conditions in `if` statements that need a sentence to explain

**Rationale:** You fought to understand this expression. Put that understanding back into the code as a named variable, so the next reader doesn't have to fight the same battle.

### Rule 8: Explaining Constants

When you see a magic number or a repeated literal string, figure out what it means, then replace it with a named constant.

**Before (what does 404 mean here?):**
```typescript
if (response.status === 404) {
  return redirectToSearch();
}
if (retryCount > 3) {
  throw new Error("too many retries");
}
```

**After (self-documenting):**
```typescript
const HTTP_NOT_FOUND = 404;
const MAX_RETRIES = 3;

if (response.status === HTTP_NOT_FOUND) {
  return redirectToSearch();
}
if (retryCount > MAX_RETRIES) {
  throw new Error("too many retries");
}
```

**How to apply:**
1. When you encounter a literal whose meaning isn't immediately obvious, create a symbolic constant
2. Name it after what it *means*, not its value — `MAX_RETRIES` not `THREE`
3. Replace all uses of that literal *that mean the same thing*
4. Group constants that change together or need to be understood together

**Be careful:**
- The same literal can mean different things in different contexts — `1` as "first index" vs `1` as "single item" vs `1` as "enabled" are all different constants
- Don't create constants for values that are already self-evident: `const ZERO = 0` helps nobody
- Constants that change together belong together; don't mix unrelated constants just because they share a value

**Common candidates:**
- HTTP status codes (`200`, `404`, `500`)
- Timeouts and retry counts (`30000`, `3`)
- Magic strings used as keys or identifiers (`"pending"`, `"active"`)
- Configuration values embedded in logic (`0.1` for tax rate, `100` for threshold)

**Rationale:** You're reading, you understand, you put that understanding into the code so you — and the next reader — don't have to hold it in your head.

### Rule 9: Explicit Parameters

When a routine works on data that wasn't passed to it explicitly — pulling from a bag-of-properties object, reading environment variables deep in the call stack, or relying on implicit state — make the inputs explicit.

**Before (implicit — what does this function actually need?):**
```typescript
function processOrder(params: Record<string, any>) {
  const tax = params.total * params.taxRate;
  await sendEmail(params.email, params.orderId);
  // ...
}
```

**After (explicit — clear contract):**
```typescript
function processOrder(total: number, taxRate: number, email: string, orderId: string) {
  const tax = total * taxRate;
  await sendEmail(email, orderId);
  // ...
}
```

**Before (env var buried deep):**
```typescript
function buildConnectionString() {
  const host = process.env.DB_HOST;  // hidden dependency
  const port = process.env.DB_PORT;
  return `postgresql://${host}:${port}/mydb`;
}
```

**After (explicit, pushed up the call chain):**
```typescript
function buildConnectionString(host: string, port: string) {
  return `postgresql://${host}:${port}/mydb`;
}
// Caller reads env vars and passes them in
```

**How to apply:**
1. When a function pulls values from a generic params object, extract the specific properties it needs into explicit parameters
2. When env vars are read deep in the call stack, push them up — let the caller pass them in
3. Split the routine if needed: top part gathers data, bottom part receives explicit parameters
4. Use typed interfaces/destructuring when the parameter list would get too long

**Why this matters:**
- Explicit parameters make the function's contract visible at a glance
- Makes testing easy — no need to mock `process.env` or build opaque param objects
- Prevents the horror of mutating a shared params object for implicit use downstream
- Static analysis and type checking can actually help you

**Rationale:** If you can't tell what a function needs by reading its signature, every caller and every reader has to dig into the body. Make the inputs obvious.

### Rule 10: Chunk Statements

When a block of code does several things in sequence, separate the logical chunks with blank lines. That's it. A blank line between "this part" and "that part."

**Before (wall of code):**
```typescript
function processCheckout(cart: Cart, user: User) {
  const items = cart.items.filter(i => i.quantity > 0);
  const subtotal = items.reduce((sum, i) => sum + i.price * i.quantity, 0);
  const tax = subtotal * TAX_RATE;
  const total = subtotal + tax;
  const order = createOrder(user.id, items, total);
  await saveOrder(order);
  await chargePayment(user.paymentMethod, total);
  await sendConfirmationEmail(user.email, order);
  await updateInventory(items);
  logger.info(`Order ${order.id} completed`);
}
```

**After (chunked by intent):**
```typescript
function processCheckout(cart: Cart, user: User) {
  const items = cart.items.filter(i => i.quantity > 0);
  const subtotal = items.reduce((sum, i) => sum + i.price * i.quantity, 0);
  const tax = subtotal * TAX_RATE;
  const total = subtotal + tax;

  const order = createOrder(user.id, items, total);
  await saveOrder(order);

  await chargePayment(user.paymentMethod, total);
  await sendConfirmationEmail(user.email, order);
  await updateInventory(items);

  logger.info(`Order ${order.id} completed`);
}
```

**How to apply:**
1. When you read a block and recognize "this part does X, then that part does Y" — add a blank line between them
2. Don't add comments explaining the chunks unless the code isn't self-evident — the blank line itself communicates "new thought"
3. Don't overdo it — not every line needs breathing room, just the logical boundaries

**Rationale:** The simplest possible tidying. A little design makes change a little easier, and that compounds — better structure makes more structure easier. But don't get lost in the design vortex. Chunk, then move on.

### Rule 11: Extract Helper

When a block of code inside a routine has an obvious purpose and limited interaction with the rest, extract it as a helper. Name the helper after its *purpose*, not how it works.

**Before:**
```typescript
async function handleCheckout(cart: Cart, user: User) {
  // ...setup code...

  const items = cart.items.filter(i => i.quantity > 0);
  const subtotal = items.reduce((sum, i) => sum + i.price * i.quantity, 0);
  const shipping = subtotal > FREE_SHIPPING_THRESHOLD ? 0 : SHIPPING_COST;
  const tax = (subtotal + shipping) * TAX_RATE;
  const total = subtotal + shipping + tax;

  // ...rest of checkout...
}
```

**After:**
```typescript
function calculateOrderTotal(items: CartItem[]): OrderTotals {
  const subtotal = items.reduce((sum, i) => sum + i.price * i.quantity, 0);
  const shipping = subtotal > FREE_SHIPPING_THRESHOLD ? 0 : SHIPPING_COST;
  const tax = (subtotal + shipping) * TAX_RATE;
  return { subtotal, shipping, tax, total: subtotal + shipping + tax };
}

async function handleCheckout(cart: Cart, user: User) {
  // ...setup code...
  const items = cart.items.filter(i => i.quantity > 0);
  const { subtotal, shipping, tax, total } = calculateOrderTotal(items);
  // ...rest of checkout...
}
```

**Special case — extract to change:**
When you need to modify a few lines within a larger routine, extract those lines as a helper, make your change in the helper, then decide whether to keep or inline it:
```typescript
// Before: hard to change just the validation part
function processForm(data) {
  // ...lots of setup...
  if (!data.email.includes("@")) throw new Error("bad email");
  if (data.name.length < 2) throw new Error("name too short");
  // ...lots of processing...
}

// After: extract, change, keep (or inline later)
function validateFormData(data) {
  if (!data.email.includes("@")) throw new Error("bad email");
  if (data.name.length < 2) throw new Error("name too short");
}
```

**Special case — temporal coupling:**
When `a()` must always be called before `b()`, extract a helper that enforces the order:
```typescript
// Instead of relying on callers to remember the order:
await migrate();
await seed();

// Extract:
async function migrateAndSeed() {
  await migrate();
  await seed();
}
```

**How to apply:**
1. Look for blocks with an obvious purpose and limited data exchange with surrounding code
2. Name the helper after *what it does*, not *how* — `calculateOrderTotal` not `reduceAndMultiply`
3. Don't worry about finding all places the helper could be used — that's a separate tidying
4. New helpers become tools for thinking — they often get reused sooner than you'd expect

**Rationale:** Helpers create vocabulary. Each extraction adds a word to the design language, making the code easier to read, change, and reason about.

### Rule 12: One Pile

Sometimes code has been split into many tiny pieces in a way that makes it *harder* to understand. When that happens, inline everything back into one big pile. Then tidy from there.

**Symptoms that splitting has gone wrong:**
- Long, repeated argument lists passed between tiny functions
- Repeated code, especially repeated conditionals across helpers
- Poor naming of helper routines (you can't tell what they do without reading them)
- Shared mutable data structures threaded through many small pieces
- You have to jump between 5+ functions to understand one logical operation

**How to apply:**
1. Inline the scattered helpers back into the calling function — make one big pile
2. Read the pile. The shape will emerge: "first we calculate this, then we use that to calculate that"
3. Now re-extract, but this time into pieces that actually aid comprehension (using Rule 11)
4. The new pieces will likely be different — and better — than the original decomposition

**When to use this (not Rule 11):**
- Rule 11 (Extract Helper) is for code that's too big and needs breaking up
- Rule 12 (One Pile) is the opposite — code that's been broken up poorly and needs reassembly before it can be broken up *well*
- If you're jumping between tiny functions and *still* can't understand the flow, it's time for One Pile

**Rationale:** The biggest cost of code is reading and understanding it. The bias toward small pieces serves comprehension — but when bad decomposition *hurts* comprehension, reverse it. Inline, understand, then re-extract with clarity.

### Rule 13: Explaining Comments

When you have that "Oh, so *that's* what's going on!" moment — write it down. Record only what wasn't obvious from the code itself.

**What to comment:**
- The *why* behind non-obvious decisions: `// Batch these to reduce network calls — one per item was causing timeouts`
- Domain context that isn't obvious from the code: `// Shopify webhooks can arrive out of order, so we check the timestamp`
- Known coupling or gotchas: `// If you add a case here, also update ../webhooks/handler.ts`
- File headers for non-obvious files: a line or two telling the next reader *why* this file exists and when they'd want to read it

**What NOT to comment:**
- What the code does (the code already says that)
- Restating the function name or variable name in English
- Commented-out code (Rule 2: delete it)
- TODO/FIXME that will never be addressed (either fix it or delete the comment)

**How to apply:**
1. Put yourself in the place of the future reader — or yourself 15 minutes ago
2. Write to someone specific: if you're the only one on the team who knows the domain, explain the domain context
3. When you discover a defect or coupling issue you can't fix right now, comment it immediately
4. Keep comments close to the code they explain — don't put them at the top of a 200-line function

**Rationale:** Comments are for recording hard-won understanding that the code can't express. The "aha" moment you just had? The next reader will need it too. Leave them the clue.

### Rule 14: Delete Redundant Comments

When a comment says exactly what the code says, delete it. It provides cost without benefit.

**Delete these:**
```typescript
// return the total
return total;

// increment counter
counter++;

// check if user is active
if (user.isActive) { ... }

// loop through items
for (const item of items) { ... }
```

**Keep these (they add context the code can't):**
```typescript
// Shopify sends webhooks out of order, so we must check timestamps
if (webhook.timestamp < lastProcessed) return;

// Batch size tuned to stay under Shopify's 2MB response limit
const BATCH_SIZE = 50;
```

**Watch for comments made redundant by other tidyings:**
After applying guard clauses, extracting helpers, or renaming variables, re-check nearby comments — they may now be restating what the tidied code already says clearly. A comment that was useful before a tidying can become redundant after.

**Rationale:** Redundant comments waste the reader's time — time they can't recover. Comments and code have different trade-offs: prose can explain anything, but there's no mechanism to verify its accuracy as the system changes. When a comment just restates the code, delete it.

### Rule 15: Separate Tidying from Behavior Changes

Never mix structural tidyings with behavior changes in the same commit or PR. Keep them separate.

**How to apply:**
1. Tidyings (structure changes) go in their own commits/PRs — as few tidyings per PR as possible
2. Behavior changes go in separate commits/PRs
3. Each time you switch between tidying and changing behavior, that's a new commit
4. Tidying PRs typically come *before* the behavior change PR (making the change easier), but can come after

**The flow looks like:**
```
PR 1: [tidy] Guard clauses in processOrder
PR 2: [tidy] Extract calculateShipping helper
PR 3: [feat] Add express shipping option
```

**Why separate:**
- Mixed PRs are hard to review — reviewers can't tell what changes behavior and what doesn't
- Tidying-only PRs are safe and fast to review (no behavior change = low risk)
- Behavior-only PRs are focused and easy to understand (structure is already clean)
- If a behavior change introduces a bug, `git bisect` points to the right commit

**Rationale:** Tidyings have to go somewhere, or you won't tidy. They go in their own PRs, kept small. Small tidying PRs invite rapid review, which encourages more small PRs — a virtuous cycle.

### Rule 16: Chaining — How Tidyings Flow Together

Tidyings set up further tidyings. Recognize the chains, but resist the urge to do everything at once. Take tiny steps — each one safe and clean.

**Common chains:**
- **Guard clause** → extract explaining variable/helper for the condition
- **Dead code deletion** → reveals better reading order
- **Normalize symmetries** → reveals opportunities to group parallel code
- **New interface, old implementation** → migrate callers one at a time (fanout)
- **Reading order** → reveals symmetries that weren't visible when elements were scattered
- **Explaining variables** → the right-hand side becomes a candidate for an explaining helper; the variable name may make a comment redundant (delete it)
- **Explaining constants** → group constants that change together (cohesion)
- **Chunk statements** → add explaining comments or extract chunks as helpers
- **Extract helper** → introduce guard clauses, extract constants/variables, delete redundant comments inside it
- **One pile** → chunk statements, add explaining comments, extract helpers
- **Explaining comments** → move the information into the code via explaining variable/constant/helper if possible
- **Delete redundant comments** → reveals better reading order or explicit parameter opportunities

**How to apply:**
1. After each tidying, ask: "did this reveal another tidying?" — if yes, do it as a separate step
2. Keep each step tiny and safe — a failed tidying is expensive relative to a series of successful ones
3. Be wary of fanout — one tidying leading to a bunch more, each leading to a bunch more
4. Stop tidying when the code is clean enough for the behavior change you need to make

**Rationale:** Practice tidyings like the notes of a scale. When the notes are clean and relaxed, you can form them into melodies. But don't get lost in the music — the goal is to make the behavior change easier, not to achieve perfection.

### Rule 17: Batch Sizes — How Much Tidying Before You Integrate?

Keep tidying batches small. Only tidy enough to support the next behavior change, then integrate and deploy.

**Costs that rise with bigger batches:**
- **Collisions** — the longer you delay integrating, the greater the chance of merge conflicts with others' work
- **Interactions** — more tidyings per batch = higher chance of accidentally changing behavior
- **Speculation** — the more you tidy, the more tempting it is to tidy "just because" rather than for an immediate need

**Costs that rise with smaller batches:**
- **Review overhead** — if your review/deploy process has high fixed costs, tiny PRs feel expensive

**The sweet spot:**
1. Tidy only what's needed for the next behavior change — not for a far-ahead future
2. Each tidying commit should be safe to integrate independently
3. If review costs push you toward bigger batches, work with your team to reduce review friction for tidying PRs
4. As trust grows, tidying PRs may not need review at all — the risk is low when behavior doesn't change

**Rationale:** Tidying is not about perfection — it meets an immediate need. Small batches reduce collision and interaction risk. If the cost of small batches feels too high, the answer isn't bigger batches — it's reducing the cost of review and deployment.

### Rule 18: Rhythm — Tidying is Minutes, Not Hours

Tidying is a minutes-to-an-hour activity. If you've been tidying for more than an hour without making a behavior change, you've likely lost track of the minimum structure changes needed.

**The natural rhythm:**
1. Notice untidy code blocking your behavior change
2. Tidy — a few minutes, maybe up to an hour
3. Make the behavior change
4. Repeat

**Why it stays short:**
- Behavior changes cluster in code (80% of changes in 20% of files)
- Tidyings cluster in exactly the same spots
- After a few rounds, you'll be making behavior changes in already-tidy code
- Encountering untidy code becomes the exception, even though most of the codebase hasn't been touched

**If you're tidying for hours:**
- The code may genuinely be a mess — that's okay, but it won't last long
- More likely, you've drifted from "tidy enough for this change" into perfectionism
- Step back and ask: "what's the minimum tidying to make my behavior change easy?"

**Rationale:** Software design is fractal, but at the personal scale, tidying is quick. The "pave the path" effect means the most-changed code gets tidy fast, and future changes in those areas flow easily.

### Rule 19: Getting Untangled

When tidyings and behavior changes get tangled together — and they will — notice it early and untangle.

**The tangle happens like this:**
1. You start changing behavior
2. You see a tidying that would help, so you tidy
3. You write a test, change more behavior, tidy more
4. An hour later you understand everything... but have a mess of mixed changes

**Three options (none perfect):**
1. **Ship it tangled** — quick but impolite to reviewers and error-prone
2. **Untangle into separate commits/PRs** — polite but can be a lot of work
3. **Discard and restart, tidying first** — more work upfront but leaves a clean commit chain

**Prefer option 3** — re-implementation often reveals new insights and produces cleaner code. The sunk cost fallacy makes this feel wasteful, but you're not just instructing a computer — you're explaining your intentions to other people.

**How to get better at this:**
- The sooner you notice the tangle, the smaller the untangling job
- When you first start tidying consciously, you'll miss the transition from "cruising along" to "oh no, what have I done" — that's normal
- Over time, you'll develop intuition for when to pause behavior changes and tidy first in a clean pass
- The goal is sequencing: tidy first (commit), then change behavior (commit) — not interleaving

**Rationale:** The shortest path to instructing the computer is not the goal. A coherent chain of commits is worth the cost of restarting.

### Rule 20: First, After, Later, Never — When to Tidy

Not all tidying happens before a behavior change. Choose the right timing.

**Tidy FIRST when:**
- It will pay off immediately — improved comprehension or cheaper behavior changes
- You know what to tidy and how
- The messiness is making the change harder than it needs to be
- Bias toward tidy first, but don't let it become an end in itself

**Tidy AFTER when:**
- You changed behavior in messy code and now see how it could have been easier
- You'll change this area again soon
- It's cheaper to tidy now (you have fresh context that'll be lost later)
- The tidying cost is roughly proportional to the behavior change cost (not a week of tidying after an hour of changes)

**Tidy LATER when:**
- There's a big batch of tidying without immediate payoff
- There's eventual payoff for completing it
- You can tidy in little batches
- You have energy for work but not for a new feature — pick something off the list

**Tidy NEVER when:**
- You're never changing this code again
- There's nothing to learn by improving the design
- The code is truly static — "if it ain't broke, don't fix it"

**Decision questions:**
1. How much harder is the change without tidying? If tidying doesn't help, don't.
2. How immediate is the benefit? Reading for comprehension? Tidy now.
3. How will this amortize? One-time change = limit tidying. Weekly changes for years = go for it.
4. How sure are you? Bias away from speculation, toward concrete messiness you can see right now.

**Rationale:** Tidying is not an obligation — it's a tool. The right timing depends on cost, payoff, and context. Bias toward tidying first, since the tidyings are tiny and the downside of an unprofitable tidy is small.

### Rule 21: Beneficially Relating Elements

Software design is **beneficially relating elements**. Every tidying is one of three moves:

1. **Create or delete elements** — extract a helper, inline a function, add a constant, remove dead code
2. **Create or delete relationships** — change who calls whom, what refers to what
3. **Increase the benefit of a relationship** — simplify a caller by moving complexity into the callee

**Example:**
```typescript
// Two relationships between caller and box
function getArea(box: Box) {
  return box.width() * box.height();
}

// After: one relationship, caller is simpler, Box is one method richer
function getArea(box: Box) {
  return box.area();
}
```

**How this guides tidying:**
- When you tidy, you are adjusting the element hierarchy, relationships, and the benefits those relationships create
- Structure (elements + relationships + benefits) is distinct from behavior (what the system does when it runs)
- Tidying changes structure without changing behavior — that's what makes it safe
- Every rule in this skill is a specific instance of beneficially relating elements

**Rationale:** This is the underlying principle behind all tidyings. Guard clauses, extracting helpers, explaining variables — they all create, delete, or improve relationships between elements to make the code easier to understand and change.

### Rule 22: Structure and Behavior — Why Tidying Creates Value

Software creates value in two ways: **what it does today** (behavior) and **the possibility of what it can do tomorrow** (options). Tidying invests in the second.

**Behavior** = value from running the system (input/output pairs, invariants)
**Structure** = value from optionality (how easy it is to change behavior next)

**Key insights:**
- Structure doesn't affect behavior — one big function or many small ones produce the same output
- Structure creates *options* — it makes future behavior changes easy or hard
- You don't have to change behavior to make software more valuable — adding options already creates value
- The more volatile the environment, the more valuable options become

**What kills options:**
- Cost of changes skyrockets — instead of exercising an option a day, you can only exercise one a month
- Structure is not legible the way behavior is — you can't easily see if structure investments were enough or correct
- This ambiguity causes people to underinvest in structure

**How this connects to tidying:**
- Tidying is a small, safe investment in structure
- It preserves and expands optionality — the ability to make future behavior changes cheaply
- Structure changes are reversible (unlike behavior changes, which users depend on)
- Keep the kitchen clean as you cook — don't let structure debt compound until options collapse

**Rationale:** Tidying isn't overhead. It's an investment in the option to change. The cost of not tidying is invisible until the day a behavior change that should take hours takes weeks.

### Rule 23: Time Value and Optionality — The Economics of Tidying

Two financial principles govern when and how much to tidy:

1. **A dollar today is worth more than a dollar tomorrow** — earn sooner, spend later
2. **In uncertainty, options are better than things** — create options in the face of chaos

**These two principles conflict:**
- Earning money now (shipping features) can reduce future options (messy code)
- Creating options now (tidying) delays earning — but if you don't earn now, you won't be around to exercise future options

**How this applies to tidying decisions:**
- **Earn sooner**: don't over-tidy when you could be shipping value
- **Spend later**: defer large structural investments until you know more about what changes are coming
- **Create options**: tidy enough that the *next* behavior change is cheap — this is the option you're buying
- **The more volatile the environment, the more valuable tidying becomes** — if requirements change constantly, the ability to change cheaply is worth more

**The balance:**
- Small tidyings (minutes, not hours) are cheap options with high potential payoff
- Large speculative refactors are expensive bets on an uncertain future
- Tidy just enough to keep the cost of the next change low — that's the sweet spot between earning now and preserving options

**Rationale:** Software design must reconcile "earn sooner/spend later" with "create options, not things." Tidying first is a small spend-now that creates options worth more than their cost — especially in volatile environments.

### Rule 24: Reversible Structure Changes

Structure changes are reversible. Behavior changes often aren't. Treat them differently.

- Extract a helper and don't like it? Inline it. It's like it never existed.
- Send 100,000 tax notices with the wrong number? That's expensive to fix and may be permanently damaging.

**Implications for tidying:**
- Because structure changes are easily reversible, the downside of a bad tidying is tiny — don't overinvest in avoiding mistakes
- Move fast with tidyings. They're no big deal. Just tidy.
- Don't apply the same review rigor to reversible structure changes as to irreversible behavior changes — it's wasted effort

**When structure changes become irreversible:**
- When a decision propagates throughout the codebase (e.g., changing a type used in a million places) — think a bit more before those
- When extracting a service or making an architectural change that's hard to undo — prototype first, use feature flags, make it reversible for a while
- If you realize a big change was wrong, reverse it one tidying at a time — tidy first/after for a while, then tidy later to finish

**Rationale:** There is so little value in avoiding tidying mistakes that we shouldn't invest much in doing so. That's why it's called "tidying" — it's no big deal.

### Rule 25: Constantine's Equivalence — Cost of Software ≈ Coupling

The cost of software is approximately the cost of changing it. The cost of change is dominated by the few big expensive changes. What makes them expensive? Coupling — when changing one element forces changes to cascade through others.

**The equivalence chain:**
```
cost(software) ≈ cost(change) ≈ cost(big changes) ≈ coupling
```

Therefore: **cost(software) ≈ coupling**

**What this means for tidying:**
- Every tidying that reduces coupling reduces the cost of software
- The expensive changes aren't the many small ones — they're the few that cascade through coupled elements
- Guard clauses, extract helper, explicit parameters, new interface — these all reduce coupling
- Tidying is not cosmetic. It directly attacks the dominant cost driver of software development

**Rationale:** To reduce the cost of software, reduce coupling. Tidying is the incremental, low-risk way to do it — one small decoupling at a time, right where the next behavior change needs it.

### Rule 26: Coupling Versus Decoupling — It's a Trade-off

Don't try to eliminate all coupling. Decoupling has costs too, and reducing coupling for one class of changes can increase it for others.

**Why coupling exists (legitimately):**
- It was the economically correct decision at the time — revenue sooner, expenses later. Now it's later.
- It wasn't a problem until just now — requirements changed in ways nobody predicted
- Some coupling is inevitable

**The trade-off:**
- You can pay the cost of coupling (cascading changes when you modify something)
- Or you can pay the cost of decoupling (extra abstraction, indirection, complexity)
- You can fall anywhere along this continuum

**Don't squeeze out every last bit:**
- Reducing coupling for one class of changes often increases coupling for other classes
- Over-decoupled code has its own costs: indirection, harder to trace, more files to navigate
- The practical sweet spot: decouple where it hurts *right now*, leave the rest alone

**How this guides tidying:**
- Tidy to reduce the coupling that's blocking your current behavior change
- Don't decouple speculatively — wait until coupling actually causes pain
- Use Rule 4 (New Interface, Old Implementation) to decouple incrementally without big rewrites

**Rationale:** Software design is hard because the exact costs of coupling and decoupling aren't knowable in advance. Tidy where it hurts, accept coupling where it doesn't.

### Rule 27: Cohesion — Coupled Elements Belong Together

Coupled elements should be subelements of the same containing element. Elements that aren't coupled should go elsewhere.

**Two ways to improve cohesion:**
1. **Extract coupled elements into their own subelement** — if 3 of 10 functions in a module are coupled, bundle them into a submodule or helper class
2. **Move uncoupled elements elsewhere** — take the uncoupled functions and put them closer to what they *are* coupled with

**How this connects to tidying:**
- Extracting a helper (Rule 11) is "extract a cohesive subelement" — if the helper's lines must change together, it's cohesive
- Cohesive elements are easier to analyze, easier to change, and resistant to accidental behavior changes
- Reading order (Rule 5) and chunking (Rule 10) are stepping stones toward cohesion

**Make no sudden moves:**
- You're working with incomplete, changing information about what's coupled with what
- Don't dramatically rearrange everything — move one element at a time
- Follow the Scout Rule: leave it better than you found it
- If everyone does this, the code becomes more livable over time

**Rationale:** Cohesion is the flip side of coupling. Coupling says "these must change together." Cohesion says "so put them together." Shovel all the manure into one pile — and move the non-manure elsewhere.