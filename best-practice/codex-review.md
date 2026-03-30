# Codex Review Best Practice

How to use Codex for code review that developers actually trust.

## What Good Review Looks Like

A strong Codex review does not just summarize changes.

It should prioritize:

- bugs
- regressions
- unsafe assumptions
- missing verification
- weak edge-case handling

The default review mindset should be: find what could break.

## Ask For Findings, Not Praise

Weak review prompt:

```text
review these changes
```

Better review prompt:

```text
Review these changes like a strict senior engineer.
Focus on bugs, behavioral regressions, edge cases, and missing tests.
List findings first with file references.
Keep the summary short.
```

## Best Review Situations

Codex is especially useful for:

- pull request review
- implementation sanity checks
- pre-merge regression scans
- "what changed and what looks risky?" passes
- checking whether a plan matches the actual code

## Review Workflow

Use this sequence:

1. inspect the diff
2. inspect affected files
3. trace call sites and dependent code
4. look for behavior changes
5. look for missing tests or verification
6. report findings in severity order

## What To Include In Review Output

A good review output should include:

- finding title
- why it matters
- likely impact
- file reference
- confidence level when uncertainty matters

If there are no findings, say that clearly and still mention residual risk.

## Review Categories

Useful categories:

- correctness
- data flow
- state handling
- error handling
- race conditions
- security
- performance regressions
- missing tests
- documentation drift

## Common Review Mistakes

### 1. Repeating the diff

A change summary is not the same thing as a review.

### 2. Ignoring surrounding code

Many bugs come from interactions, not the edited lines alone.

### 3. Overstating confidence

If review depends on runtime behavior or unrun tests, say so.

### 4. Skipping verification gaps

Sometimes the biggest problem is not a visible bug but the lack of evidence the change works.

## Advanced Review Uses

Codex can also review:

- plans before implementation
- architecture changes before coding
- generated code for maintainability
- another modelâ€™s output as a second opinion

This is where Codex can become more valuable than a simple assistant: it can act as a dedicated adversarial reviewer.

## Verification Checklist

Before trusting a review flow, ask:

1. Does it produce findings before summaries?
2. Does it inspect affected files, not just the diff?
3. Does it mention missing verification?
4. Does it clearly say when no issues were found?
5. Does it avoid vague praise?

## In This Repo

Recommended related docs:

- [AGENTS.md](../AGENTS.md)

