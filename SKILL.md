---
name: adaptive-guide
description: >
  Use to write, structure, and evaluate the context an agent needs
  to produce team-conforming output.
  Activate when agent output is technically correct
  but does not match team conventions,
  or when writing or reviewing priors for an agent.
---

# Adaptive Guide (operating guide)

This file tells an agent how to use this repository.
The guide itself is [GUIDE.md](./GUIDE.md).

## 1. Scope

Use the guide to:

- explain why output is correct but not team-conforming
- write priors an agent can act on
- evaluate agent output against team conventions

Do not use it as:

- a skill specification; ACS, ATD, and AO define the skills
- a step-by-step process; `adaptive-playbook` defines the process
- a prompt engineering reference

## 2. Loading Order

1. ACS, for foundational behavior
2. ATD registry, for tool capabilities
3. AO context, for team conventions
4. Domain context, for what correct means in the problem space
5. The task

## 3. Writing a Prior

- Make it specific enough that a violation is detectable.
- Distinguish confirmed facts from inferred patterns.
- Record where the convention came from.
- Note when team practice diverges from best practice, and the team's stance.

Leave `best_practices_stance` to the team.
It is a team decision, not an agent decision.

## 4. Evaluating Output

Ask whether the output:

- matches naming and structure conventions
- has functions of the right size and complexity
- follows the team docstring style
- would pass code review without style corrections
- can be used without human interpretation to resolve ambiguity

If any answer is no, the problem is in the priors.
Update them and run the task again.

## 5. Stopping Conditions

- Stop when evidence is insufficient; do not guess.
- Record the gap explicitly.
