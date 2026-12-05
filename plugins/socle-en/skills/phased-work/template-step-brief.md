# Step brief — <topic>, step <n>

You carry out **step <n>** of `docs/chantiers/<topic>/spec.md`, and nothing
else. You start without context: this brief and the spec are all you know.

## Where

Repository: <repository>. Worktree: <path>. Branch: <branch>.

## To read

- the repository's `AGENTS.md`;
- in `spec.md`: **Decisions**, step <n>, and the Progress line of the
  previous step;
- the files the step cites.

Do not read `analyse.md` unless the step cannot be understood without it.

## To do

1. Carry out the step and its associated test.
2. Verify according to `verification-and-done`, on the machine the profile
   designates; long outputs reduced according to `working-principles`
   ("Context economy").
3. Commit (a message that says why); push the work's branch.
4. Check the step in **Progress**: state, commit, gate evidence.

<Previous failure, if this is a retry: <summary>.>

## Prohibited

Touching anything outside the step's files; weakening a test; merging into the
published branch; tagging; deploying; any production action. A decision the
spec does not cover: stop and return it, do not settle it.

## Return — ten lines at most, in this form

```
Status: done | partial | blocked
Commit: <short sha> on <branch>
Gate: <command> on <machine> — <result, counts>
Deviations from the spec: <none | which, why>
Out of scope: <none | finding to relay>
Question: <only if blocked: one question, with the options>
```
