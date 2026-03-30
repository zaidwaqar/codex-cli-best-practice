# Codex Project Instructions

How to write a strong `AGENTS.md` for Codex.

## What It Is

`AGENTS.md` is the main project instruction file for Codex.

It tells Codex how to work in your repository:

- what matters
- how to edit safely
- how to verify changes
- how to communicate
- what patterns the team expects

## Why It Matters

A good `AGENTS.md` improves consistency more than scattered prompt advice.

It helps Codex:

- understand your repo faster
- make fewer unsafe assumptions
- review code with the right standards
- avoid fighting your team's workflow

## Smallest Useful Version

A useful `AGENTS.md` does not need to be long.

At minimum, include:

1. what the repo is
2. how to search and edit safely
3. how to run verification
4. how to communicate findings
5. what not to do

## Strong Structure

Use this shape:

1. **Purpose**
   What this repository is and what Codex is helping with.

2. **Working rules**
   Search before editing, avoid destructive commands, respect existing changes.

3. **Editing rules**
   File style, comment style, refactor expectations, scope discipline.

4. **Verification**
   Which tests, checks, or manual reviews matter before finishing.

5. **Communication**
   How to present findings, risks, and summaries.

6. **Priorities**
   What to optimize for in this codebase.

## What Belongs In `AGENTS.md`

Good content:

- repo-specific rules
- workflow expectations
- testing expectations
- review style
- constraints that would be expensive to relearn every session

Bad content:

- giant architecture docs
- every coding convention in the company
- duplicate README content
- fast-changing release notes
- motivational prose with no operational value

## Keep It Short

Short instruction files age better.

If a section grows large, move details into a separate doc and link to it from `AGENTS.md`.

Use `AGENTS.md` for the durable contract, not the entire knowledge base.

## Common Mistakes

### 1. Turning it into a policy dump

If everything is critical, nothing is memorable.

### 2. Mixing stable rules with temporary preferences

Project instructions should outlast individual moods and experiments.

### 3. Being vague about verification

Telling Codex to "be careful" is weak. Telling it what to run and how to report risks is useful.

### 4. Duplicating docs that belong elsewhere

Keep the file focused on action, not encyclopedic coverage.

## Advanced Patterns

Once the basics are solid, `AGENTS.md` can define:

- review-first workflows
- delegation rules
- ownership boundaries
- repo-specific escalation rules
- automation output expectations

These should still be concise. If they need examples, link to deeper docs.

## Verification Checklist

Before considering `AGENTS.md` good enough, ask:

1. Can a new contributor understand the repo workflow in two minutes?
2. Does Codex know how to verify work here?
3. Are destructive actions clearly discouraged?
4. Are repo-specific priorities obvious?
5. Is anything in the file stale or overly personal?

## In This Repo

See:

- [AGENTS.md](../AGENTS.md)
