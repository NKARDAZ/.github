# Security Policy

## Supported versions

Repositories within **NKARDAZ** are at different stages of their lifecycle—from
active development to experimental prototypes and static assets. By default,
security fixes are applied to the main development branch and the latest builds
of the respective projects. Older versions may not receive security updates.

If an individual repository has its own `SECURITY.md`, its more specific terms
take precedence within that repository.

## Reporting a vulnerability

**Do not report security vulnerabilities in public issues, pull requests, or
discussions.** Public disclosure before a fix is available increases the risk of
exploitation.

When submitting a report, please include:

- a description of the vulnerability and its potential impact (such as privilege
  escalation, unauthorized data access, validation bypasses, or build/extension
  integrity issues);
- the affected components, platforms, versions, or commits;
- step-by-step reproduction instructions or a minimal reproducible example;
- any suggested mitigations or fixes, if available.

Because the organization’s projects are maintained solely by me, I aim to
acknowledge receipt as soon as possible, evaluate the issue, and coordinate a
fix and disclosure timeline. If a report is not confirmed or reflects intended
behavior or a known limitation, I will explain my findings.

## Areas of focus for NKARDAZ projects

Because the organization spans different kinds of work—from utilities and
libraries to themes and packages—key risk areas depend on the specific project:

- **System interaction and privileges:** isolation of platform-specific
  mechanisms, filesystem handling, access permissions, and external processes.
- **Parsing of data, schemas, and configurations:** resilience of format
  handlers, rules, and user profiles against malformed or untrusted inputs.
- **Extensions, themes, and user profiles:** trust boundaries for third-party
  configurations, scripts, and assets so they do not lead to unintended code
  execution or data leaks.
- **Supply chain and artifact integrity:** dependency auditing, build
  reproducibility, license metadata, SBOMs, and release signatures where used.

## What should not be reported as a security vulnerability

- Requests for assistance with abuse, malicious activity, circumvention of
  protective mechanisms, or violations of third-party service rules.
- False positives from antivirus or security software triggered by a utility’s
  normal behavior (such as system hooks or low-level operations)—these are
  better reported as compatibility issues with details about your environment
  and the target software’s rules.
- Violations of conduct rules in the organization’s spaces—use the private
  reporting channels described in [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
  instead.

## Related documents and licenses

The rights to use, modify, and distribute source code are governed by the
license of the relevant repository, and warranty disclaimers are set out in that
license and applicable law. See also [CONTRIBUTING.md](CONTRIBUTING.md) and
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
