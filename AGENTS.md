# AGENTS.md (adaptive-guide)

## Scope

This repository provides the conceptual guide for writing priors,
structuring agent context, and evaluating agent output.
Changes must preserve:

- the role of the guide; it explains why, and the other repositories implement
- the framework of ACS, ATD, and AO, with domain context as a fourth layer where needed
- the non-goals stated in `GUIDE.md`

Do not add skill specifications, tool registries, team context documents,
or domain-specific logic to this repository.

## Requirements

This is a documentation repository.
It has no Python package and no test suite.
Commands and guidance must work on Windows, macOS, and Linux.

## Common Tasks

Lint and format Markdown:

```shell
npx markdownlint-cli2 --fix
```

Run all hooks:

```shell
uvx pre-commit run --all-files
```

## Formatting Conventions

Document titles use the filename and repo name in parentheses:
`# DECISIONS.md (adaptive-guide)`

Numbered decision sections use periods:
`## D-001. Purpose of this repository`

Avoid emdashes and endashes;
prefer semicolons, commas, or starting a new sentence.
Start each sentence on a new line to assist diffs.
Keep line length to 100 characters wherever possible.
Do not remove comments or annotations (e.g. WHY:).

## Agent Task Assignment

Before generating any content:

1. Read `SKILL.md`; it is the operating guide, not optional documentation.
2. Read `DECISIONS.md`; it explains why the project is the way it is.
