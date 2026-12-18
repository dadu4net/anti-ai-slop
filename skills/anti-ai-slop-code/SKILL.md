---
name: anti-ai-slop-code
description: >-
  Code comment hygiene for AI coding agents: remove generic AI-slop comments (decorative
  separators, obvious restatements, workflow narration, empty labels, vague TODOs, and
  over-explained comment blocks), keep valuable non-obvious context, and never modify
  executable code. Use when writing, editing, or auditing code comments and docstrings.
---

# anti-ai-slop-code

> Applicability: **Code & Code Comments**. Part of the `anti-ai-slop` system. Load together with `anti-ai-slop` (core) when a task writes, edits, or audits code comments.

**Scope guardrail:** This skill only modifies comments and docstrings. Never modify executable code, identifiers, imports, formatting, indentation, whitespace, control flow, or logic. When in doubt, leave the code untouched.

---

## Comments That Add Nothing

### Decorative Separators
- **Tell:** Banner comments built from repeated characters, ALL CAPS labels, or box drawing around a section name: `// =======================` around `Authentication`, `// -------- WORKFLOW --------`, or `/* ---- ROUTES ---- */`.
- **Why:** The decoration is the message. Wrapping a label in `=` or `-` signals "AI made this" without adding information, and ALL CAPS reads as shouting.
- **Fix:** Replace with a single plain line, or remove entirely if the label adds nothing (`R-31`).

### Restating the Obvious
- **Tell:** A comment that repeats what the next line or declaration already shows: `// Initialize the variable` above `let count = 0`, `// User class` above `class User {}`, `// Validate user` above `function validateUser()`, or `const userAge = 25; // User age is 25`.
- **Why:** Doubles reading load without adding information.
- **Fix:** Remove and leave the line of code alone.

### Workflow Narration
- **Tell:** Step-by-step narration: `// Step 1: Validate input`, `// Step 2: Process request`, `// Step 3: Return response`, or `// First...`, `// Next...`, `// Finally...`.
- **Why:** Control flow is visible in the code itself. Numbering it reads as a checklist, not an explanation.
- **Fix:** Remove. If the flow is genuinely hard to follow, that is a structure problem, not a missing comment problem.

### Empty Labels
- **Tell:** Generic labels with no information behind them: `// Main logic`, `// Core logic`, `// Business logic`, `// Helper function`, `// Entry point`, `// Error handling`, or `// Note: This is important.`
- **Why:** Names a category, not a fact.
- **Fix:** Remove unless the label carries specific information (`// Note: retries happen only on 5xx` earns its place; `// Note: this is important` does not).

### Vague Placeholders
- **Tell:** Comments promising future work without saying what: `// TODO: Improve this`, `// Future improvements`, `// Additional optimization can be added here`.
- **Why:** Names a feeling instead of an actionable task.
- **Fix:** Remove. Keep a `TODO` only when it names a specific task with enough context to act on.

### Signature Echo
- **Tell:** JSDoc/docstrings that only repeat the signature (`@param price The price.`, `@returns Total price.`).
- **Why:** Adds length without understanding.
- **Fix:** Simplify or remove the echo. Keep documentation that explains business rules, edge cases, assumptions, algorithms, limitations, side effects, API behavior, or security implications. Never strip real documentation.

### Decorative Emoji
- **Tell:** Emoji used as decoration in comments (`// ✅ Validation`, `// 🚀 Performance`).
- **Why:** Visual noise and an AI default marker.
- **Fix:** Replace with plain English, or remove if the label adds nothing.

### End Markers
- **Tell:** Comments marking block endings (`} // end if`, `# End of function`, `// End processOrder`).
- **Why:** The closing brace or indentation already ends the block.
- **Fix:** Remove, unless a genuinely long or deeply nested block needs disambiguation.

---

## How Good Comments Read

### Avoid the Over-Explained Comment
- **Tell:** A multi-line block stacking reasons, issue numbers, and version history around a fact that fits in one line.
- **Why:** Padding a one-line constraint into a paragraph buries the rule that matters.
- **Fix:** Cut to the constraint alone: one line, two at most, never three. Keep the platform trap, silent failure, protocol rule, or performance cost; drop the version history and reasoning chain.

### Avoid Line-by-Line Narration
- **Tell:** A comment on every trivial statement (`// Initialize count`, `// Loop items`, `// Increment`, `// Return result`).
- **Why:** When every line is commented, none of the comments matter.
- **Fix:** Write one concise comment per logical block when needed, or none at all.

### Avoid Stiff or Loud Wording
- **Tell:** Formal or shouting prose: `// This function is responsible for validating whether the supplied credentials are valid...` or `// MAIN LOGIC`.
- **Fix:** Write short, sentence-case lines in a natural developer voice: `// Validate credentials before issuing a token.` Explain *why*, not *what*.

---

## Preserve These (Not a Ban)

Never remove comments that explain:
- Business logic and intent
- Architectural decisions and trade-offs
- Security considerations
- Performance trade-offs or concurrency behavior
- Protocol details, API contracts, workarounds
- Edge cases, assumptions, licensing, and legal notices

```js
// Stripe may retry webhook deliveries for up to three days.
// Ignore duplicate events using the event ID.
```

---

## Code Comment Checklist

Run alongside the core Delivery Gate when touching code comments:

- [ ] Every remaining comment adds information the code does not already show (`R-31`).
- [ ] No decorative separators, ALL CAPS banners, or box-drawn headers.
- [ ] No restating the obvious line, declaration, or signature.
- [ ] No step-by-step workflow narration or line-by-line narration.
- [ ] No empty labels or vague `TODO`s that name no task.
- [ ] No decorative emoji or unnecessary end markers.
- [ ] Comment density is at most one per logical block, 1-2 lines max.
- [ ] Remaining comments read short, natural, and in sentence case.
- [ ] Scope guardrail held: only comments changed, executable code untouched.
