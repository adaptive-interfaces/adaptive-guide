# DECISIONS.md (adaptive-guide)

Design rationale for this repository.

These decisions were collected in December 2026, before archiving,
from `GUIDE.md`, `README.md`, and `MANIFEST.toml`.
Each one names its source.

## D-001. Purpose of this repository

The guide explains how to write priors, structure agent context, and evaluate agent output.
The guide defines the discipline; other repositories implement the skills.

Source: [README.md](./README.md), Manifest; [MANIFEST.toml](./MANIFEST.toml), `[scope]`.

## D-002. Treat context as configuration

When output does not match the team, the guide treats it as a configuration failure,
not a model failure.
The fix is engineering, not prompting.

Source: [GUIDE.md](./GUIDE.md), section 2.1.

## D-003. Separate behavior, tools, and team conventions

Each layer answers a different question:

- ACS: how should the agent behave?
- ATD: what tools does the team use?
- AO: how does the team work?

Domain context is a fourth layer
when domain correctness cannot be inferred from code or tools alone.

Source: [GUIDE.md](./GUIDE.md), Part 3.

## D-004. Prefer skill specifications to prompt templates

A prompt template produces consistent phrasing.
A skill specification produces consistent reasoning, including in novel situations.

Source: [GUIDE.md](./GUIDE.md), section 4.1.

## D-005. Mark priors as confirmed or not confirmed

Confirmed entries are accepted without inferring them again.
Entries that are not confirmed are verified against observed patterns.

Source: [GUIDE.md](./GUIDE.md), section 4.3.

## D-006. Leave the best practices stance to the team

When team conventions diverge from community practice, the team declares what to do.
Making it explicit prevents silent conformance or silent override.

Source: [GUIDE.md](./GUIDE.md), section 4.4.

## D-007. Offer the skills as starting points

ACS, ATD, and AO may be forked and tuned.
The six-step workflow, the evidence-first principle, and the explicit gap recording stay.

Source: [GUIDE.md](./GUIDE.md), section 4.6.
