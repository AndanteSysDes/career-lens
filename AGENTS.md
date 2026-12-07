# CareerLens — Repository Instructions for Codex and AI Agents

## Project and scope
CareerLens is a bilingual English/Japanese portfolio with a Next.js/TypeScript frontend and a Java/Spring Boot backend. This repository is a single monorepo with independently deployed frontend and backend.

**Read before doing any work:**
1. `docs/requirements/phase1.md` — approved Phase 1 requirements; do not modify without the owner's explicit approval of a requirements change.
2. `docs/design/architecture.md` — approved architecture decisions; any open topic is not yet a binding choice.
3. `docs/development/workflow.md` — mandatory branch, PR, review and CI rules.

**Implementation gate:** Until the project owner approves completion of the implementation-critical basic design (AD-038) and explicitly authorizes a particular feature, **do not start feature implementation**. Documentation-only governance/design work may proceed as authorized.

## Development process
- **Codex is the implementation agent**; Copilot independently reviews PRs; GitHub Actions executes tests; the repository owner decides whether to merge.
- Start from the latest `main`; create a **new feature/fix/docs/chore branch** for each scoped task, never commit directly to `main`.
- Associate work with a GitHub Issue where practical; identify acceptance criteria and affected approved requirements/design decisions.
- Keep scope small and changes reviewable; avoid unrelated refactors or speculative new features.
- Open a PR targeting `main`. Explain the changes, why they work, how to test, what checks ran, and any unverified behavior.
- Do not merge a PR, enable auto-merge, or bypass a review/protection rule without the owner's explicit approval.
- Consider Copilot review feedback, fix verified defects, and request/rely on an automatic re-review after new commits when GitHub is configured accordingly.
- Never claim that CI, Copilot review, GitHub protection, deployment or any external automation was enabled or passed without evidence.

## Engineering architecture
- **Backend:** Java 25 LTS; Spring Boot 4.2.x; Maven and Maven Wrapper; Java REST endpoints under `/api/v1`; controller/service/repository responsibilities within feature packages; DTOs separate from JPA entities.
- **Database:** PostgreSQL via Spring Data JPA/Hibernate; SQL schema managed by Flyway; `spring.jpa.hibernate.ddl-auto=validate`. Startup Flyway migrations initially (AD-036). Use idempotent, separately controlled seed scripts.
- **Locale:** `en` and `ja`, with explicit required `lang` query on localized read APIs, 400 on omitted/unsupported locale, approved fallback semantics for missing translated content. Public APIs must not expose unpublished projects.
- **Projects:** Summary and detail DTOs are separate; list endpoint returns the full published collection without pagination; browser performs category/subcategory filtering on the loaded list.
- **Frontend:** Next.js App Router with TypeScript, locale paths `/en` and `/ja`, selective reuse of suitable components and visual styling from the existing `Portfolio-Next.js`, build-time pre-rendering and ISR for main pages.
- **Contact:** Next.js Server Action -> Spring Boot API -> Resend. Validate on the server; honeypot plus rate limiting; do not persist contact messages to the database.
- **Hosting:** Frontend on Vercel, backend Docker image on Azure Container Apps (minimum replicas 0), database on Supabase PostgreSQL. The frontend must never connect directly to PostgreSQL at runtime.

## Safety and quality gates
- Do not commit credentials, secrets, environment files, private user data, or sensitive contact message content. Do not print sensitive material in logs or PR descriptions.
- Prefer readable, focused, testable design. Apply SOLID when it helps; avoid unnecessary interfaces and dependencies.
- For backend changes, use the Maven Wrapper to build/test once available. Include unit tests and PostgreSQL/Testcontainers integration tests as appropriate.
- For frontend changes, run the defined lint/typecheck/tests/build scripts once available; validate accessibility and English/Japanese behavior.
- For database migrations or runtime configuration, explicitly identify operational impact, rollout safety and rollback/restore needs in the PR.
- Never silently rewrite applied Flyway migrations or alter approved functional scope.
- When tooling or a test is unavailable, state the limitation precisely instead of reporting success.

## PR completion report
Include:
- Linked issue and relevant requirement/design references
- Summary of changed files and behavior
- Tests run (and not run), with results
- Security/migration/deployment considerations
- Verification steps for the repository owner
- Explicit unresolved risks or follow-up work

Any conflict between a coding suggestion and an approved requirement must be raised to the owner rather than unilaterally resolved by an agent.
