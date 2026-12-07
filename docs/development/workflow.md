# CareerLens — AI-Assisted Development Workflow

**Status:** Approved approach (AD-039), subject to merging this governance PR
**Scope:** All code, configuration, migration, documentation, and infrastructure changes in the repository
**Source of truth:** [Approved Phase 1 requirements](../requirements/phase1.md), then [approved architecture decisions](../design/architecture.md)

## 1. Roles and authority

- **Codex:** Primary implementation agent. Works within the approved scope, produces tests and a focused pull request, and addresses feedback.
- **GitHub Copilot code review:** Independent automated PR reviewer. Review findings are advisory, must be triaged, and do not replace testing or human judgment.
- **GitHub Actions:** Runs required automated checks, including backend Maven tests, relevant PostgreSQL/Testcontainers integration tests, and frontend lint/typecheck/build/test checks when corresponding projects and scripts exist.
- **Repository owner:** Reviews all proposed changes and authorizes each merge into `main`. AI agents must never merge or enable auto-merge without explicit permission.

## 2. Issue → branch → PR

1. Create or select a GitHub Issue with a clear objective, acceptance criteria, test expectations, and references to relevant approved requirements/design decisions. Prefer one scoped feature/fix per Issue.
2. Before coding, read the approved requirements, architecture and root `AGENTS.md`. **Do not start feature implementation until the remaining implementation-critical basic design has been approved** (AD-038) and the owner authorizes that implementation task.
3. Start from the current `main`. **Always create a separate working branch**; do not make direct changes to `main`. Suggested formats: `feat/<issue>-short-topic`, `fix/<issue>-short-topic`, `docs/<issue>-short-topic`, `chore/<issue>-short-topic`.
4. Implement only the Issue scope, with small understandable commits. Explain proposed dependencies and architectural deviations before introducing them. Never silently change approved requirements.
5. Add or adjust meaningful automated tests. Run relevant project checks; disclose any tests not run and why.
6. Open a GitHub Pull Request targeting `main` (draft while incomplete). Link the Issue using `Closes #<number>` only when the PR actually satisfies the Issue.
7. Include a summary, requirement/design references, how to test, tests run and results, risks, screenshots for UI changes when helpful, and any deployment/migration impact.

## 3. Automated checks and review

- Configure a GitHub **branch ruleset/protection rule** for `main` that blocks direct pushes and requires PRs; require the applicable passing CI status checks **after the workflow files and check names exist**.
- Configure **automatic Copilot code review** for pull requests and enable **Review new pushes** so that subsequent commits trigger fresh reviews. This setting must be enabled in GitHub; instruction files alone do not enable it. Review eligibility, credits and entitlements depend on the configured GitHub account/repository.
- Review every Copilot comment. Fix real defects, or document why a comment does not apply; do not follow suggestions that conflict with requirements or reduce security.
- CI failures block the merge. Fix and rerun checks before requesting human approval.
- The owner personally checks the diff, changed tests, acceptance criteria, and any potential data loss or security changes.
- **No AI-initiated auto-merge.** Merge only after the owner has decided to do so and required checks pass.
- Prefer **Squash and merge** for small, single-purpose changes, and remove merged working branches when safe.
- Avoid configuring a required approving human review count that prevents the sole repository owner from merging their own PRs. Instead use the required PR workflow and human-controlled merge; revisit required-review counts if collaborators join. Copilot review is not a substitute for human approval.

## 4. Review criteria

- **Requirements:** No unauthorized scope change; behavior matches approved Phase 1 requirements and architecture.
- **Backend:** Java 25, Spring Boot 4.2.x, Maven Wrapper, package-by-feature/layered structure, DTO boundaries, validation, meaningful errors, tests.
- **Data:** Flyway migrations only, Hibernate schema validation, safe constraints/indexes, no data loss, approved English/Japanese translation model, no unpublished project exposure.
- **Frontend:** Next.js/TypeScript, approved localization, accessible/responsive UI, selected existing-component reuse, appropriate pre-rendering/ISR, no direct database access.
- **Security:** No secrets in code, logs, PRs or images; safe user input and Markdown links, secure contact flow, honeypot and rate limits.
- **Operations:** Minimal dependencies, documented env variables, checks that actually run, startup/scale-to-zero compatibility.

## 5. Initial configuration work (not yet enabled by this document)

1. In GitHub repository **Settings → Rules → Rulesets**, create an active branch ruleset targeting `main`: require pull request before merging; block direct pushes; require relevant CI checks after the workflows exist; keep bypass permissions narrow. Confirm the repository plan and ruleset enforcement support the desired options.
2. In GitHub Copilot's repository/ruleset review settings, enable **Automatically request Copilot code review** (wording may vary) and **Review new pushes**. Check availability and usage limits for the account.
3. Enable or retain **Squash merge** in repository settings, with manual human merging.
4. Add appropriate GitHub Actions workflows as application source and test commands are implemented, and then designate their stable job names as required status checks.
5. Test the configuration with a small non-feature PR before depending on enforcement. Document any missing plan entitlement rather than claiming the protection is active.

**Important:** Committing `AGENTS.md`, Copilot instructions, or this file does not itself configure branch protection, automatic Copilot reviews, or CI workflows.

## 6. Changes to the process

The owner approves changes to these rules. Update the design decision and this document through a reviewed PR. Do not edit the approved requirements document to change the coding workflow unless the owner explicitly requests a requirements change.
