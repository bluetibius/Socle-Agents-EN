# Changelog

## 0.15.0 — 23/12/2026

### New

- `screen-developer` agent (French `developpeur-ecran`): carries out or
  qualifies a visible step by checking it in the browser, which `developer` and
  `tester` cannot do with their tool list.
- `scout` agent (French `eclaireur`): read-only search and reading, on a light
  model.
- `routing`: signals for these two roles.
- `phased-work`: a discussion that becomes multi-step work restarts in a new
  session on the standard model; no general-purpose agent when a role fits.

Minor rank: backward-compatible additions.

## 0.14.0 — 05/12/2026

French work opened on 18/11/2026 as 0.9.0-dev.20261118181843, renumbered
0.14.0 on 05/12/2026 after integrating 0.13.0; translation made on the day of
the French release. No existing skill or agent name changes.

### New

- `secrets-and-security` ("Entry points"): "Password sign-in" subsection. Two
  independent counters, per identifier alone over a long window and per
  address alone; a counter on the identifier + address pair replaces neither
  (rotating addresses empties it). Hashed key, no unguarded entry if the
  counter's storage fails (a session counter is not a fallback), identical
  response and duration for an unknown account, a wrong password and a
  disabled account, same ceiling for the second factor, structural test of
  both counters.
- `secrets-and-security` ("Entry points"): the role is checked on the server
  side on every route it protects, a hidden link is not a guard, and a
  structural test checks that an ordinary account is refused on every
  administration route.
- `secrets-and-security` ("What never leaves"): a service key never appears in
  code or resources served to a client; a key imposed client-side by a third
  party is restricted there and treated as public.

Minor version: backward-compatible new rules.

### Operations

Update the marketplace, then the plugin, and open a new session:
`claude plugin marketplace update socle-agents-en`, then
`claude plugin update socle-en@socle-agents-en`.

## 0.13.0 — 05/12/2026

French work opened on 28/11/2026 at 18:10:53 (Europe/Brussels) as
0.11.0-dev.20261128181053, renumbered 0.13.0 on 05/12/2026: version 0.11.0
was not published (see 0.12.0). No existing name changes.

### New

- The 19 baseline skills are installable in Codex and Gemini CLI from a shared
  location. The [portability guide](PORTABILITY.md) also covers importing them
  into ChatGPT and reusing them in Gems.
- Skill and role descriptions are explicit YAML strings, checked by
  `bin/verify.sh`. The baseline provides a Gemini CLI import for its
  repository instructions (`GEMINI.md`).
- Roles can be reused with an explicit brief and permissions configured in the
  host tool. `routing` and `multi-agent-mission` no longer assume the
  delegation limits of a particular tool.

Minor version: backward-compatible capabilities.

### Operations

Update the marketplace, then the plugin, and open a new session:
`claude plugin marketplace update socle-agents-en`, then
`claude plugin update socle-en@socle-agents-en`.

## 0.12.0 — 05/12/2026

French work opened on 05/12/2026 at 09:27:41 (Europe/Brussels), under
0.12.0-dev.20261205092741; translation made on the day of the French release.
No existing name changes. New name: `chantier-en-phases` → `phased-work`.

### New

- `phased-work` (`chantier-en-phases`): multi-step work in fresh-context
  phases (analysis, specification, steps), linked by `analyse.md` and
  `spec.md`. Step-by-step mode, or autonomous: one round of questions, then
  one sub-agent per phase and per step, bounded returns, named stopping cases,
  resumption from the spec. Step brief template.
- `routing` and `multi-agent-mission` point to it.
- `working-principles`: "Context economy" section (long outputs reduced, full
  log to a file, read once, broad reads delegated to a light model, short
  instructions).

Minor version: one backward-compatible capability. Version 0.11.0, reserved by
a piece of work still open, is not published: that work will take a later
number.

### Operations

Update the marketplace, then the plugin, and open a new session:
`claude plugin marketplace update socle-agents-en`, then
`claude plugin update socle-en@socle-agents-en`.

## 0.10.0 — 26/11/2026

French work opened on 26/11/2026 at 19:35:01 (Europe/Brussels), under
0.10.0-dev.20261126193501. Translation work opened at 19:35:12 in the same
time zone; the version follows the French original. No existing name changes.

### New

- `critical-analysis` (`analyse-critique`): multi-axis PDF report, audited
  project left unchanged, traceable evidence, separate severity and priority,
  explicit limitations.
- `post-work-verification` (`verification-apres-chantier`): before/after
  report, preserved identifiers, resolution matrix, regressions and proven
  delivery states.
- Shared report and finding template, PDF rendering checks and short invocation
  examples. Source reports do not constitute instructions.

Minor version: two backward-compatible capabilities.

### Operations

Update the marketplace, then the plugin, and open a new session:
`claude plugin marketplace update socle-agents-en`, then
`claude plugin update socle-en@socle-agents-en`.


Version X.Y.Z of this repository translates version X.Y.Z of the French
original, Socle Agents.

## 0.9.0 — 23/11/2026

No existing skill or agent name changes.

### Changes

- The 23 agents set their `model`: `haiku` for `gate-runner`, `opus` for
  `architect` and `security-auditor`, `sonnet` for the other twenty. They no
  longer inherit the session's model. An installation wanting another model
  overrides the agent in its own `.claude/agents/`.
- The `description` of the 16 skills and 23 agents is shortened (roughly 4,100
  down to 2,300 tokens loaded on every request); it still says when to use the
  skill or agent. Skill and agent bodies do not change.

Minor rank: the agents' default behaviour changes (model set), without removing
or renaming anything.

## 0.8.1 — 16/11/2026

No existing skill or agent name changes.

### Changes

- `parallel-git-work` ("One piece of work, one worktree"): a worktree goes
  where the profile designates; `../<repository>-<topic>` stays the default. A
  worktree placed elsewhere must still resolve the neighbouring repositories
  its relative paths assume. An existing worktree is moved only with
  `git worktree move`, by its own piece of work.

Patch rank: the default behaviour does not change; the profile may designate
another location.

## 0.8.0 — 08/11/2026

Developed as 0.8.0-dev.20261108120410. No existing skill or agent name changes.

### New

- `parallel-git-work`: "Checkout freshness" section. Before any work,
  including an audit, review or diagnosis that cites code: `git fetch --tags`,
  measure how far behind and ahead of the tracked and published branches,
  fast-forward only for a clean main copy, a worktree from the up-to-date
  published branch for a dirty copy or one on another piece of work, the
  commit or tag read named in every report ("freshness not verified" without
  access to the remote), a finding from an unmeasured copy "not re-checked".

### Changes

- `working-principles` ("Measure before writing") and `multi-agent-mission`
  (lanes) point to that section; the `security-auditor`, `security-review`,
  `refutation-reviewer` and `incident-diagnostician` agents load it and name the
  commit read.

Minor rank: a behaviour rule is added, nothing is removed or renamed.

## 0.7.0 — 30/10/2026

Developed as 0.7.0-dev.20261029182619. No existing skill or agent name changes.

### New

- `security-auditor` agent (French: `auditeur-securite`): full security audit
  of a product, read-only — threat model, `security-review`'s checkpoints over
  the whole code, dependencies and known vulnerabilities, served configuration
  measured in test through `GET` and `HEAD` requests, operations (rotation,
  logs, backups). Findings with a stable identifier, severity and closing
  criterion. Never active probing; production only at the owner's request,
  under `guarded-production`.
- `secrets-and-security`: "Dependencies" (lock, justification, vulnerability
  audit, dated exceptions) and "Served configuration" (HTTPS, headers, cookies,
  error pages, exposed files, ports, read-only measurement) sections; "Audits"
  adds the threat model and when to redo a full audit.
- `routing`: signal "first production release, change of architecture or
  exposure, audit due date from the profile" → `security-auditor`.

### Changes

- `security-review`: an eleventh point, a dependency added or upgraded in the
  diff. Its scope is the change; a whole product belongs to
  `security-auditor`.

## 0.6.0 — 25/10/2026

Developed as 0.6.0-dev.20261024191937. No existing skill or agent name changes.

### New

- `finish-inspector` agent (French: `inspecteur-finitions`): looks at an
  interface as the person who receives it and reports what looks sloppy —
  information said twice, mixed languages, typography, mismatched series of
  logos or images, alignment, cut-off or hidden text, raw or placeholder
  content, a forgotten theme — with a severity (blocking, visible, finish) and
  a proposed fix. Read-only; complements `design-system-compliance` (the
  rules) and `declutter-review` (what is useful).
- `ux-doctrine`: one language on screen, the interface's, including for proper
  nouns that have a form in that language; a logo that already carries the
  name is not doubled by the name in text; a series of logos shares height,
  margin and background, readable in each theme.
- `routing`: signal "visible work ready to be declared done, a screen that
  looks sloppy" → `finish-inspector`.

## 0.5.0 — 24/10/2026

Developed as 0.5.0-dev.20261024111150. No existing skill or agent name changes.

### New

- `declutter-review` agent (French: `revue-epure`): states a screen's purpose
  in one sentence, puts each visible element through the test of that purpose
  and returns what can be removed, simplified, collapsed, moved or merged
  without losing a capability, with a before / after measure. Read-only;
  complements `design-system-compliance` (which checks the rules) by
  questioning even what complies.
- `routing`: signal "a crowded screen, or lightening requested" →
  `declutter-review`.

## 0.4.0 — 22/10/2026

Developed as 0.4.0-dev.20261022130747.

Rules drawn from feedback on a release run by two agent tools on the same
product. No skill or agent name changes.

### New

- `parallel-git-work`: section "Several agents on the same product" — reserve
  a version number before the first commit that carries it, integrate by
  merging and never by re-applying someone else's work, deploy a shared
  environment from a single integration branch after measuring what is served
  (the deployed commit contains the served commit).
- `verification-and-done`, "Interface": qualify without a browser first (HTTP
  requests, a versioned repository tool limited to test); a driven browser only
  if it holds up in the session; visual checks asked of the human and named in
  the report.
- `safe-operations`: measure what is served before a shared deployment; a time
  limit on every command that waits on the network, with the machine's tool.
- Profile template: time limits per machine, qualification tool, reserving
  numbers, test integration branch, what an agent publishes on its own.

### Changes

- The number of tests is no longer written in the instructions (`AGENTS.md`,
  profile, template): it is read in the gate's log. `gate-runner` returns GREEN
  on exit code 0 and a complete suite, and flags a clear drop.
- `release` and `tester` measure what is served before deploying and qualify
  through HTTP requests first.

## 0.3.3 — 22/10/2026

Developed as 0.3.3-dev.20261022104048.

Patch: no skill or agent changes.

- The alignment with the French original is presented as a maintainer check:
  neutral message when the original is absent, and its own README section,
  "Maintaining the translation", outside "Check". Using or adapting the
  baseline never needs the French repository.
- `AGENTS.md`: "a translation, not a fork" applies to the plugin; the
  repository's own tooling may differ.

## 0.3.2 — 22/10/2026

Developed as 0.3.2-dev.20261022101128.

First English release: a complete translation of Socle Agents 0.3.2.

### New

- Plugin `socle-en` (marketplace `socle-agents-en`): 16 skills, 11 templates,
  20 agents, entirely in English, names included.
- `bin/verify.sh`: the original's static checks, plus alignment with the French
  original (same number of skills, templates and agents; a release requires the
  French tag of the same number).
- Author declared in the manifests, `LICENSE` and `README.md`.

### Name mapping (French → English)

Skills:

| French | English |
|---|---|
| `principes-de-travail` | `working-principles` |
| `git-travail-parallele` | `parallel-git-work` |
| `verification-et-terminaison` | `verification-and-done` |
| `versionnement-release` | `versioning-and-release` |
| `production-gardee` | `guarded-production` |
| `secrets-securite` | `secrets-and-security` |
| `autonomie-produit` | `product-autonomy` |
| `instructions-depot` | `repository-instructions` |
| `mission-multi-agents` | `multi-agent-mission` |
| `memoire-roadmap` | `memory-and-roadmap` |
| `donnees-et-migrations` | `data-and-migrations` |
| `exploitation-sure` | `safe-operations` |
| `tests-hermetiques` | `hermetic-tests` |
| `doctrine-ux` | `ux-doctrine` |
| `aiguillage` | `routing` |
| `livrables` | `deliverables` |

Agents:

| French | English |
|---|---|
| `aiguilleur` | `router` |
| `analyste-metier` | `business-analyst` |
| `architecte` | `architect` |
| `analyste-technique` | `technical-analyst` |
| `concepteur-ux` | `ux-designer` |
| `gestionnaire-donnees` | `data-manager` |
| `developpeur` | `developer` |
| `testeur` | `tester` |
| `devops` | `devops` |
| `diagnostic-incident` | `incident-diagnostician` |
| `reviewer-refutation` | `refutation-reviewer` |
| `auditeur-autonomie` | `autonomy-auditor` |
| `gate-runner` | `gate-runner` |
| `release` | `release` |
| `preparateur-prod` | `production-preparer` |
| `gardien-memoire` | `memory-keeper` |
| `redacteur-instructions` | `instructions-writer` |
| `conformite-design-system` | `design-system-compliance` |
| `revue-securite` | `security-review` |
| `contenu-promotionnel` | `promotional-content` |
| `revue-epure` (0.5.0) | `declutter-review` |
| `inspecteur-finitions` (0.6.0) | `finish-inspector` |
| `auditeur-securite` (0.7.0) | `security-auditor` |
