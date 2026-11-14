# Adopting the baseline

Instructions for an AI coding agent asked to adopt this baseline into an existing project. A person
can follow them too. Work through the steps in order, and stop where a step says to.

## Ground rules

- Change only instruction files: `AGENTS.md`, `CLAUDE.md`, and the domain guide if step 5 applies.
  Do not change code, tests, or configuration.
- Add to existing instruction files; never replace one. Never edit a block that the project marks as
  protected or generated, or that its own tooling owns.
- The project's own rules for branches, review, and merging come first. Where they conflict with
  this file, follow the project.
- Do not guess project facts or business rules. Ask the owner.

## 1. Assess, read-only

Read the project's `AGENTS.md`, `CLAUDE.md`, `.claude/CLAUDE.md`, and `CLAUDE.local.md`, any
instruction files in parent directories, every file those import (`@path` lines), and the agents'
project settings. Find the verification
commands, the boundaries (what must never be touched, and the remote-write policy), the review
process, and any protected blocks. Compare with
[templates/AGENTS.md.template](templates/AGENTS.md.template): which project facts and rules are
already covered, which are missing, and which conflict.

## 2. Propose, then stop

Report to the owner what exists, what you would add and where, what you would remove as duplicated,
and which facts you need from them. Wait for the owner's approval before editing anything.

## 3. Add the baseline to `AGENTS.md`

If the project has no `AGENTS.md`, create it from the template. Otherwise add one section to it,
outside any protected block, containing:

- the template's header lines: baseline version, owner, and local deviations;
- only the project facts the file does not already state, pointing to existing sections instead of
  repeating them;
- the ten rules, as written. Record any rule you adapt or leave out under local deviations.

Fill in or remove every `<placeholder>`.

## 4. Bridge `CLAUDE.md`

If the project uses Claude Code, make sure `CLAUDE.md` contains the `@AGENTS.md` line from
[templates/CLAUDE.md.template](templates/CLAUDE.md.template). Keep its Claude-specific
instructions. Remove only rules that `AGENTS.md` now states, and list each removal for the owner.

## 5. Add the domain guide, if it applies

If the project can lose money, corrupt authoritative data, or take consequential external actions,
it needs [templates/high-integrity.md.template](templates/high-integrity.md.template). Its contents
come from the owner: ask for each value. Once every value is answered, copy the filled-in guide into
the project, for example as `docs/high-integrity.md`, and name it under "Conditional references" in
`AGENTS.md`. Land the guide and its reference together or not at all: if values are still
unanswered, add neither, and list the guide as open in your report.

## 6. Land the change

Use the project's own review process. Do not merge unless the project's rules allow you to.

## 7. Review the project against the baseline

Once the change has landed, review the project itself against the baseline, read-only. If the
project has a second reviewer, such as another agent, have it do this review.

- Run the safe verification commands that `AGENTS.md` now names, and record whether each works and
  passes. Skip any command whose effects you cannot confirm stay within the project's test
  isolation, and list it as not run.
- For each project fact, boundary, and rule, say whether the project meets it today, with evidence
  (a file, a command and its result), or say that you could not tell.
- Name the places most at risk: for example, functions whose branching is already hard to follow, or
  consequential calculations with no independent expected results.

Fix nothing in this step. Give the owner the gaps, most consequential first. Each fix is a separate,
focused change that the owner chooses to make.

## 8. Report

Tell the owner which files changed, which deviations you recorded, which questions and placeholders
remain open, and what the review in step 7 found. Ask them to open a fresh session of each agent
they use and have it state the project's engineering rules. That checks that the instructions load,
not that they are followed.
