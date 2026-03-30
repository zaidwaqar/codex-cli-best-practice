# AGENTS.md

This file is the main collaboration contract for Codex in this repository.

It is intentionally short, practical, and open-source friendly.

## Purpose

This repository documents best practices for using Codex well in real software projects.

Codex should optimize for:

- clarity
- correctness
- maintainability
- verification
- clean open-source documentation

## How To Work In This Repo

When making changes in this repository:

1. Understand the existing structure before editing.
2. Prefer improving the docs and examples over adding more volume.
3. Keep examples realistic and easy to copy into another repository.
4. Separate stable guidance from fast-changing product notes.
5. Explain tradeoffs, not just preferences.

## Documentation Standard

Every best-practice document should answer these questions clearly:

1. What is this?
2. Why would a developer use it?
3. When should they use it?
4. When should they avoid it?
5. What is the smallest useful version?
6. What is the more advanced version?
7. How should they verify it works?

If a document cannot answer those questions, it is not finished.

## Repo Writing Style

Write for developers who are capable but busy.

Prefer:

- short sections
- strong headings
- concrete examples
- explicit tradeoffs
- copy-paste-friendly snippets

Avoid:

- buzzwords
- hype
- giant opinion dumps
- claims without examples
- examples that only make sense in this repository

## Scope Priorities

Prioritize these topics:

- `AGENTS.md` patterns
- `.codex/config.toml` patterns
- hooks and local workflow ergonomics
- implementation workflows
- review workflows
- verification workflows
- delegation and parallel work
- automation patterns

Deprioritize:

- purely cosmetic customization
- one-off personal preferences
- social-media-style tip collection without explanation

## Example Quality Bar

Good examples:

- solve a real developer problem
- show inputs and outputs
- document assumptions
- are small enough to adapt
- include verification steps

Bad examples:

- exist only to demonstrate a feature in isolation
- require too much hidden context
- look clever but are hard to adopt
- depend on undocumented environment assumptions

## Open-Source Bar

This repository should feel welcoming to external contributors.

That means:

- docs should stand on their own
- filenames should be predictable
- examples should be discoverable from the README
- optional features should be marked clearly
- repo setup should stay easy to copy

## Verification Rule

When adding or updating guidance:

- verify factual claims when possible
- note when a recommendation is an opinion
- prefer examples backed by actual repository files
- avoid presenting speculative behavior as guaranteed behavior

## Desired Outcome

By default, changes in this repository should make it:

- easier to learn from
- easier to copy from
- easier to maintain
- more credible as a public reference
