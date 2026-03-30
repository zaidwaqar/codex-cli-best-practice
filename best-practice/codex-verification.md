# Codex Verification Best Practice

How to reduce false confidence when using Codex.

## The Main Rule

Never treat implementation as proof.

A change is not done because it looks correct. A change is done when it has been verified appropriately for its risk.

## Verification Ladder

Use the lightest verification that still matches the risk.

1. **Read-through**
   Good for tiny doc changes and obvious text edits.

2. **Targeted command**
   Good for one function, one file, one script, or one failing test.

3. **Focused test run**
   Good for code changes with clear local coverage.

4. **Broader project checks**
   Good when cross-cutting behavior may have changed.

5. **Manual scenario validation**
   Good when user-visible behavior matters.

6. **Independent review pass**
   Good for risky or high-impact changes.

## What Codex Should Verify

Depending on the task, Codex should verify:

- the diff
- affected files
- tests
- linting or static checks
- runtime behavior
- edge cases
- user-visible output

## Report Verification Honestly

A good completion message should say:

- what was verified
- what was not verified
- what remains risky

Bad:

```text
everything should work now
```

Better:

```text
Updated the parsing logic and ran the targeted test file successfully.
I did not run the full integration suite, so broader API compatibility is still unverified.
```

## Match Verification To Risk

Low-risk examples:

- README cleanup
- comment updates
- typo fixes

Higher-risk examples:

- data migrations
- auth changes
- concurrency changes
- caching changes
- deletion logic
- deployment scripts

The higher the risk, the less acceptable it is to stop at static inspection.

## Common Verification Mistakes

### 1. Running nothing

This creates the highest chance of confident but wrong output.

### 2. Running the wrong thing

A green unrelated test run is not meaningful verification.

### 3. Hiding gaps

If something could not be run, say so directly.

### 4. Trusting generated tests too much

Generated tests help, but they can also reinforce the same mistaken assumptions as the implementation.

## Advanced Verification Pattern

For important changes, use a two-pass approach:

1. Codex implements and runs the most relevant checks.
2. Codex then performs a separate review pass focused on regressions and untested assumptions.

That second pass often catches issues the implementation pass normalized away.

## Verification Checklist

Before declaring work complete:

1. Was the most relevant check run?
2. Was the scope of verification stated clearly?
3. Are known gaps called out?
4. Does the level of verification match the level of risk?
5. Would another developer trust the evidence presented?

## In This Repo

Recommended related docs:

- [AGENTS.md](../AGENTS.md)
- [best-practice/codex-review.md](codex-review.md)

