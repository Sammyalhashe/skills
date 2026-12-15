---
name: security-advisory
description: Triage an incoming security advisory, judge its severity and whether it needs a CVE. Run only when the user types /security-advisory.
disable-model-invocation: true
argument-hint: "[advisory text or link]"
---

I received a security advisory. Triage it.

- Verify it yourself. Don't trust the reporter's claims about impact or
  exploitability. Reproduce it from the code.
- Run it on a variety of systems and configurations (OS, architecture, build
  options) to find out where it applies.
- Judge the severity: what an attacker needs, what they gain, and what is
  affected. Give a CVSS-style rating with your reasoning.
- Say whether this warrants a CVE, and why or why not.
- List the affected versions and propose a fix plus any mitigation users can
  apply now.

Keep everything private: no public issues, commits, pushes or PRs.

Advisory: $ARGUMENTS
