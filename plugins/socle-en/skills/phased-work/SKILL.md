---
name: phased-work
description: "Run a multi-step piece of work in fresh-context phases (analysis, specification, steps) linked by handoff files, step by step or autonomously after a single round of questions. Load it to carry a multi-step piece of work from start to finish, or to resume one."
---

# Phased work

A multi-step piece of work wears out a single context fast: every read piles
up in it and is paid for again on every request. It is split into
**fresh-context phases**, linked only by short **handoff files**. Whatever is
not written in a handoff file does not exist for the next phase.

## Handoff files

Kept in `docs/chantiers/<topic>/` (skill `deliverables`, unless the repository
declares another location):

| File | Written by | Content |
|---|---|---|
| `analyse.md` | analysis phase | requirements record (`deliverables` template): measured problem, code concerned (paths), constraints, **open questions** |
| `spec.md` | specification phase | technical plan (`deliverables` template), plus two sections: **Decisions** (the owner's answers and the defaults retained, dated) and **Progress** (one line per step: state, commit, gate evidence) |

`spec.md` is the **state** of the work: the first unchecked step is the next
one. Any resumption, after an interruption or in another session, starts from
it and from nothing else.

Each step of the spec is **executable on its own**: files, change, associated
test, completion criterion. An agent that has read only the spec and the
step's files must be able to carry it out.

## Two modes

- **Step by step**: one phase per session; the context is reset between two
  phases with the tool's command, and the owner starts the next one. For work
  the owner wants to steer closely.
- **Autonomous**: a single session orchestrates; each phase and each step is
  handed to a **sub-agent**, which starts without context, as after a reset.
  The owner steps in only once, on the questions, then at the end. Default
  mode when nothing else is asked.

Both modes produce the same files; one can switch from one to the other at any
step.

## From discussion to work

When a discussion (need, architecture) leads to several steps to carry out, the
session does not chain them in the same conversation: it writes the handoff
files and proposes to resume in a new session, on the standard model, with this
skill.

## Autonomous mode

0. **Opening** (session): `routing` for the roles; checkout freshness,
   worktree, number reservation (`parallel-git-work`,
   `versioning-and-release`); memory and roadmap read if the profile designates
   them (`memory-and-roadmap`).
1. **Analysis**: a sub-agent (`business-analyst` for a need, otherwise a
   agent on a light model) writes `analyse.md` and returns only the
   list of open questions.
2. **Questions, in a single round**: the session asks the owner **all** the
   decisive questions at once (scope, contract, data, visible behaviour,
   version rank). For the rest it proposes a reasonable, reversible default,
   recorded in **Decisions** as "default". The answers are the go-ahead for
   what follows, unless the owner says otherwise.
3. **Specification**: a sub-agent (`technical-analyst`, preceded by the design
   roles that routing retains) writes `spec.md`.
4. **Steps**: one step = one fresh sub-agent (`developer`,
   `screen-developer` if the evidence requires seeing the interface, or the role
   the step calls for; no general-purpose agent when a role fits), briefed with [template-step-brief.md](template-step-brief.md).
   Steps run one after another in the work's worktree, in the order of the
   spec. Steps the spec declares independent may become parallel lanes
   (`multi-agent-mission`).
5. **Verification**: full gate on the final commit (`verification-and-done`);
   `refutation-reviewer` on the declared result; the checks routing retained.
6. **Closing**: delivery only if it has been decided (`versioning-and-release`);
   memory (`memory-and-roadmap`); final report (`multi-agent-mission`, § 8).

## Context economy

The general rules are those of `working-principles` ("Context economy").
Autonomous mode costs hardly more than step by step if the orchestrator also
stays **thin**:

- it reads no code, no diff, no raw log: only the returns;
- each return is **bounded** (brief template format, ten lines at most); a
  return that is too long is a flaw in the brief, not information to keep;
- a sub-agent reads the spec and its step's files, not the analysis, unless
  blocked;
- the orchestrator checks a step through short evidence (Progress line,
  `git log -1`), not by re-reading the work: re-reading happens once, at the
  end, by the `refutation-reviewer`;
- light model to read and run a gate, standard to implement, strong only for
  an architecture decision (model set by each agent).

## Stopping cases

The orchestrator carries on without asking, except in these cases, where it
stops, writes the state into `spec.md` and asks a single question:

- a decision that **Decisions** does not cover and that changes the scope, a
  contract, real data or what the user sees;
- a step that failed twice (one retry, with the failure in the brief, before
  stopping);
- a production, destructive or irreversible action, or one visible outside
  the repository (`guarded-production`, `safe-operations`);
- a contradiction between sources that cannot be resolved
  (`working-principles`).

A minor deviation from the spec does not stop it: it is recorded in
**Progress** and carried into the final report.
