# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current state

There is no application code yet: no stack chosen, and no build, lint or test commands. When the first spec introduces them, add the commands (including how to run a single test) and the architecture here, and remove this section.

## Spec-driven workflow

Features are defined in `specs/NN-slug.md` before any code is written. Both commands are user-invoked only; suggest them, don't run them.

1. `/spec <description>` asks clarifying questions and saves a spec as `Draft`. It never writes code.
2. The user reviews the spec and changes its status to `Approved`. Never make that change yourself.
3. `/spec-impl NN-slug` refuses any spec that isn't approved. It works on branch `spec-NN-slug`, one plan step at a time, pausing for review after each.

While implementing, follow the spec as written. Stop and ask if it is ambiguous, and leave out-of-scope requests for a later spec.

`specs/.spec-config.yml` controls the git side: `AutoCreateBranch` (currently `true`) and `AutoCommitSteps` (currently `false`, so don't commit unless asked).

New specs must match the language, status words and headings of the existing ones. The section structure is in `.agents/skills/spec/template.md`.

## Skills layout

The `spec` and `spec-impl` skills are vendored from `Klerith/fernando-skills` and pinned by commit and hash in `skills-lock.json`. The real files are in `.agents/skills/`; `.claude/skills/` only has symlinks to them. Local edits will no longer match the recorded hash.
