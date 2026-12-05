---
name: secrets-and-security
description: "Secrets and security: what never leaves, entry points, SSRF, redacted logs, privacy, dependencies, audits. Load before a report, commit or log that may contain a secret or personal data, before touching auth, permissions, outgoing requests, collection or dependencies, and for an audit."
---

# Secrets and security

## What never leaves

No secret, full token, cookie, session or personal data in: a repository, a
URL, a log, a report, an output, a commit message.

- We **count**, **mask** or **hash** instead of quoting.
- `.env.example` (or equivalent) keeps its secrets empty.
- Negative tests use artificial values.
- A service key (third-party API, storage, mail, maps) never appears in code or
  a resource served to the browser or to an installed application: it lives on
  the server side, and the client calls the server. If a third party imposes a
  client-side key, it is restricted (origin, quota, scope) at the third party
  and treated as public.
- No copy of production data on a development workstation.

## Surfaces

- Inventory critical API surfaces; authenticate and authorise what must be;
  restrict by network or IP where relevant.
- Preserve legitimate machine-to-machine flows with a dedicated identity or
  token.
- A public endpoint is not a vulnerability because it is public.
- Security invariants do not become freely editable through an administration
  interface.

## Entry points

Each kind of entry has **its** guard, and a structural test checks that every
route carries one:

| Entry | Guard |
|---|---|
| HTML page | session |
| read JSON | session, JSON response (no redirect) |
| write JSON | session + CSRF protection |
| scheduled task | service token or secret, **in a header**, never in the URL |
| command line | refused outside the CLI |

- Write actions in an administration console require a second-factor session;
  reading and machine paths do not depend on it.
- Access decided at two levels when the product provides for it: a right
  granted by the identity service **and** a local authorisation.
- The role is checked **on the server side, on every route** it protects:
  page, read JSON, write, export, task. Hiding a link or a button is not a
  guard. The structural test that lists the administration routes checks that
  an ordinary account is refused there, including on the route no link
  reaches.
- A public client (installed application, third-party integration) has no
  secret: a `client_secret` in its repository is a blocking defect.
- An OAuth redirect is exact and declared per environment; never a test address
  declared in production.
- A service does not read another's tables: it goes through its contract (OIDC,
  API, events).

### Password sign-in

An entry that checks a password limits failures, and the limit is measured on
**two independent counters**:

- **per identifier alone**, over a long window (around fifteen minutes or
  more): it sees a thousand passwords tried on one account, wherever they come
  from;
- **per address alone**: it sees one password tried on a thousand accounts.

A counter on the identifier + address **pair** is neither of the two: it
restarts from zero at every change of address, and rotating addresses is
enough to try passwords endlessly on the same account. It may be added to the
other two, never replace them.

- A counter's key does not contain the identifier in clear (hashed): the
  counter's storage is often a shared cache.
- A success resets the identifier's counter, not the address's.
- If the counter's storage is unavailable, the entry does not open unguarded:
  refuse, or fall back on a counter the client cannot empty. A counter kept in
  the client's session (which it discards by deleting its cookie) is not a
  fallback.
- The response is the same for an unknown account, a wrong password and a
  disabled account; so is the response time (check a dummy hash when the
  account does not exist).
- The same ceiling applies to the second factor and to any one-time code typed
  by the user.
- A test checks, for each entry of this kind, that both counters exist and that
  a change of address does not release the identifier's counter.

## Outgoing requests and local interfaces

- SSRF policy: any URL supplied by a caller is refused towards private and local
  ranges; do not weaken it. Never a host, command or URL coming from a caller:
  only a path under a declared target.
- A local interface (agent, workstation tool) listens on `127.0.0.1`, never
  `0.0.0.0`, and checks `Host`, `Origin`, `Sec-Fetch-Site` and `Content-Type`
  before any routing, without CORS.
- A client never executes what the server sends back.
- An automated agent never bypasses 2FA, CAPTCHA or a security check: it hands
  back to the human.
- Attachments and uploads: outside the web root, bounded types and sizes. The
  web root is strictly the public folder.

## Logs and storage

- The log goes through redaction: no cookie, token, password, raw HTML or
  personal identifier. A command written to the log never carries a secret.
- Tokens verified server-side are stored **hashed**; a workstation secret lives
  in the system keychain, not in a file.
- One secret per product and per environment; rotation with the previous secret
  accepted during the transition.
- Private logs (restricted permissions), rotated.

## Privacy

- Collect the minimum; no identifying data survives aggregation when it is not
  needed.
- Mobile: no device or subscriber identifier (IMEI, IMSI, phone number,
  advertising identifier…) read or sent; permissions requested at the moment of
  use, never in bulk; refusing breaks nothing; no background collection without
  an explicit session; private zones applied before writing to disk.
- Diagnostic exports and field logs: never in the repository, nor in a ticket
  without review.
- A development build that talks to production says so and uploads nothing
  from testing by accident.

## Dependencies

- Every dependency is declared with a versioned lock file; the gate's and the
  deployment's installation start from that lock.
- An added dependency is justified: a real need, a maintained project, a
  compatible licence, an official source. What a few lines do does not justify
  a dependency.
- Known vulnerabilities: the package manager's audit tool, or the one the
  profile names, on the lock. A vulnerability is ignored through a dated,
  reasoned and reviewed exception, never by raising a threshold.
- A vendored copy keeps its version and source; it is updated like a
  dependency.

## Served configuration

What the server returns is part of security, and is measured:

- HTTPS only, redirect from HTTP, `Strict-Transport-Security`;
- headers: a strict `Content-Security-Policy`, `X-Content-Type-Options:
  nosniff`, protection against framing (`frame-ancestors`),
  `Referrer-Policy`;
- session cookies `Secure`, `HttpOnly`, `SameSite`;
- error pages without a trace, framework version, path or query;
- nothing served outside the public folder: environment files, Git
  repository, backups, debugging or database administration tools;
- only the necessary ports exposed.

It is measured through read requests (`GET`, `HEAD`), on the test
environment. Production is measured the same way only if the owner asks, under
`guarded-production`. Never active probing (scanning, fuzzing, brute force,
load): it degrades a shared environment and is not an agent's job.

## Loosening a control

Any loosening of a security control is a **regression**: it requires a test
that justifies it and an entry in the version history. A behaviour change in a
security library is reported to every product that took it on.

## Audits

Current findings live in the security audit the profile designates, each with
a stable identifier, a severity and a closing criterion. Work that is not about
security does not restart an audit: it passes on what it sees.

A full audit starts from a short **threat model** — assets to protect, who
might want them, where one gets in, what protects each entry — and is redone
before a first production release, after a change of architecture or
exposure, and at the frequency the profile sets.

## Backups

The reference is the hosting provider's backup for what it hosts. Do not claim
a database is covered without having measured it. An HTTP 200 code is not proof
that a backup succeeded.
