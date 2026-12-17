# Security Policy

<!--
  SECURITY.md goes in the repository root, .github/ or docs/. GitHub links it
  from the Security tab and shows it to anyone about to open a public issue
  about a vulnerability, which is the whole point. Without this file, the
  first report you get will be a public issue describing how to exploit you.
-->

## Reporting a vulnerability

Please **do not open a public issue**.

Email **vpbodi@proton.me** with:

- what the issue is, and what an attacker could do with it
- the smallest steps that reproduce it
- the version or commit you tested
- whether it is already public anywhere

<!--
  GitHub's private vulnerability reporting is the better route if the
  repository has it enabled: Settings > Code security > Private vulnerability
  reporting. It gives the reporter a tracked, private thread and a draft
  advisory, with no shared inbox to secure. If you enable it, say so here and
  keep the email as a fallback.
-->

You can also report privately through the repository's **Security** tab, under
*Report a vulnerability*.

## What happens next

| When | What |
| :--- | :--- |
| Within 3 working days | We acknowledge the report |
| Within 10 working days | We confirm the issue and give a rough timeline |
| On release | We publish a fix and credit you, unless you prefer otherwise |

If a report goes unacknowledged past that first window, send a follow-up: it
means the mail went astray, not that it was ignored.

## Supported versions

<!-- Be honest here. "Latest only" is a perfectly good answer and far better
     than a table implying support you will not provide. -->

| Version | Supported |
| :--- | :--- |
| 2.x | Yes |
| 1.x | Security fixes until 2027-01-01 |
| < 1.0 | No |

## Scope

In scope: the code in this repository, and its published packages.

Out of scope:

- Anything in a dependency: report those upstream, and tell us if we should
  pin or patch in the meantime
- Findings from automated scanners with no demonstrated impact
- Missing hardening headers on the project website, absent an actual attack
- Social engineering, physical access, and denial of service by brute volume

## Disclosure

We aim to release a fix before any public detail. If you plan to publish,
please give us **90 days**, or less by agreement if the fix ships sooner. We
will credit you in the advisory and the changelog unless you would rather stay
anonymous.

We do not run a paid bug bounty.
