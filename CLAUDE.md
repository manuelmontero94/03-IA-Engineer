# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## The guide

The deliverable is `guia/index.html`: a study guide in Spanish for an AI Engineer interview (SPEC 01). Open it with `xdg-open guia/index.html`. The repository has no application code and no build, lint or test commands; the code inside the guide is for the reader to write in a project of their own.

GitHub Pages publishes the root of `master` at https://manuelmontero94.github.io/03-IA-Engineer/. The root `index.html` only redirects to the guide; keep content in `guia/index.html`.

It is a single file with inline CSS, no scripts and no external assets, so it must keep working offline. Sections, in order:

- `#indice`, `#introduccion`, `#requisitos` (job requirements mapped to modules).
- `#modulo-01` to `#modulo-13`, each with the same seven numbered blocks (see "Modelo de datos" in SPEC 01).
- `#proyecto`: a support ticket platform built in stages `#etapa-1` to `#etapa-7`.
- `#plan`, `#entrevista`, `#glosario`.

When editing it:

- Keep the index, the requirements table, the module-per-stage table, the 7-day plan and the glossary consistent with the sections they point to.
- Say whether each piece of code was actually run (the "Estado" lines), and why when it wasn't. Test code in a temporary folder outside the repository.
- No mandatory exercise may require payment or an API key.
- At 375 px wide, only code blocks and tables may scroll horizontally.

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
