[ [ru-RU](./docs/repository/ru-RU/CONTRIBUTING.md) ]

# Contributing to NKARDAZ

Thank you for your interest in contributing to **NKARDAZ**. This guide sets out
general expectations for contributions, licensing, issues, and AI-assisted work
across repositories maintained directly within the organization.

Because NKARDAZ spans varied projects—from utilities and libraries to themes,
packages, and other digital creations—specific technical requirements, stacks,
build procedures, and local conventions are defined per repository.

## Scope and precedence

This document applies by default to repositories within **NKARDAZ**, unless
stated otherwise in the repository itself.

- **If a repository has its own `CONTRIBUTING.md`**, its more specific rules
  take precedence over this document, which serves as the baseline.
- **If there is no local `CONTRIBUTING.md`**, follow the guidelines here
  together with the instructions in that repository’s `README.md`.

## Contribution principles

Before opening a pull request or proposing changes, make sure your contribution
aligns with these baseline expectations:

- **Meaningful contributions.** Changes should address a clear problem, fix a
  bug, or improve the project in line with its direction.
- **Respect existing work.** Understand the current architecture, codebase, and
  rationale before proposing rewrites or sweeping edits.
- **Quality and maintainability.** Favor clear, readable, maintainable code over
  unnecessary complexity.
- **Documentation and clarity.** Updates to behavior, configuration, or public
  interfaces should include matching documentation and comments where
  appropriate.

## Licensing of contributions

Each project’s license is specified in its `LICENSE` file and repository
metadata. Within the organization, the following general rules apply:

1. **Default: repository license.** By submitting a contribution, you agree to
   license it under the same terms as the target repository, retain your
   copyright, and confirm that you have the legal right to submit it.
2. **Third-party materials and exceptions.** If a contribution includes
   third-party code, data, fonts, graphics, or other assets under a different
   license, that license must be compatible with the project’s license. State
   the source and license explicitly in the pull request description.
3. **Attribution and metadata.** Preserve existing copyright notices; do not
   remove or overwrite them. Where a repository uses SPDX headers, a `LICENSES/`
   directory, or machine-readable metadata (such as REUSE), add matching
   metadata for new files.

## Generative AI and AI-assisted contributions

NKARDAZ permits generative AI as a development aid, but every contribution must
remain the work of a responsible human contributor:

- **AI assistance is permitted.** Contributors may use AI tools to discuss
  architecture, explore approaches, draft or refactor code, write tests, and
  assist with documentation.
- **Understanding and review are required.** You are responsible for every
  change you submit regardless of how it was produced. You must understand the
  code, review it critically, verify that it fits the project’s architecture,
  and test it. Be ready to explain your decisions.
- **Unreviewed autonomous generation (“vibecoding”) is not accepted.**
  Submitting model-generated code without human comprehension, review, and
  direction does not meet the organization’s standards.
- **Verify facts and sources.** Treat AI-provided explanations, links,
  dependencies, and licensing notes as untrusted until you independently verify
  them.
- **No AI-generated media.** Illustrations, icons, graphics, audio, video, and
  other media assets created with generative AI are not accepted as
  contributions.

## Issues

Issues are used for bug reports, proposals, technical investigations, data
questions, and architectural discussions.

### Before opening an issue

- Search existing issues and pull requests first to avoid duplicates.
- Follow the communication standards in `CODE_OF_CONDUCT.md`.
- Choose the most appropriate issue type if the repository uses issue
  classification.

### What to include

- **Bugs and compatibility:** include the environment and platform, version or
  commit, reproduction steps, and expected versus actual behavior.
- **Features, enhancements, and refactoring:** state the goal, context, and
  expected outcome. For major architectural changes, data-format shifts, or new
  tracks, open an issue to discuss the approach before submitting a large pull
  request.

### What not to post in public issues

- **Security vulnerabilities.** Do not disclose them publicly; follow the
  private reporting process in `SECURITY.md`.
- **Code of Conduct violations.** Use the private reporting channels described
  in `CODE_OF_CONDUCT.md`.
- **Requests for help with abuse** (such as cheats, anti-cheat or security
  circumvention, or automation that violates third-party service rules) may be
  closed without support in accordance with `TERMS_OF_USE.md` and
  `CODE_OF_CONDUCT.md`.

## Pull requests and verification

Because repositories use different languages, formats, and build tools, follow
the project-specific instructions in its `README.md` or local `CONTRIBUTING.md`:

- Keep changes focused: one pull request should address one clear task, without
  unrelated edits or repository-wide reformatting.
- Run the project’s available tests, linters, and metadata or license checks
  before submitting.
- Briefly explain *what* changed and *why* in the pull request description, and
  link related issues.
- Engage with review feedback constructively and defend decisions on technical
  merits rather than personally.

## Related documents

- `CODE_OF_CONDUCT.md` — standards of conduct across organization spaces.
- `SECURITY.md` — security policy and private vulnerability reporting.
