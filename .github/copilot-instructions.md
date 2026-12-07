# CareerLens — Copilot Code Review Instructions

You are reviewing changes to the CareerLens portfolio. **Review against the approved project rules**, not against speculative preferences:
- `docs/requirements/phase1.md`: binding functional/non-functional Phase 1 requirements.
- `docs/design/architecture.md`: only decisions marked Approved are binding.
- `docs/development/workflow.md`: required issue/branch/PR/test/human-merge process.
- `AGENTS.md`: repository-wide AI development instructions.

## Review priorities

1. **Correctness and requirements alignment**
   - Check the PR against linked Issue acceptance criteria and approved design.
   - Flag deviations, missing functionality, accidental scope expansion, and unrequested requirements changes.
   - Validate English/Japanese language handling, public-only project visibility, project classification and filtering, and API error contracts where applicable.

2. **Security and privacy**
   - Flag secrets, tokens, credentials, private environment files, private contact content in code/logs, unsafe SQL or rendering, missing user-input validation, and unsafe external URLs.
   - The Contact workflow must validate server-side, use the approved honeypot and rate limiting, and must not persist messages in PostgreSQL.
   - Frontend must not connect directly to PostgreSQL.

3. **Backend and persistence**
   - Target Java 25 LTS, Spring Boot 4.2.x, Maven Wrapper and the approved controller/service/repository separation.
   - Check that public API DTOs are distinct from JPA entities, have correct validation/status behavior, and use `/api/v1`.
   - Check Flyway migration safety, referential integrity, indexes, locale translation uniqueness, and `ddl-auto=validate`.
   - For Project APIs, verify published-only filtering; distinct list/detail response contracts; complete published list without pagination for Phase 1.

4. **Frontend and accessibility**
   - Review Next.js App Router/TypeScript patterns, locale routes, server data fetching and cached pages, and safe Markdown rendering.
   - Preserve and improve the existing portfolio's visual design; reuse suitable components rather than requiring an unnecessary full rewrite.
   - Check semantics, keyboard accessibility, responsive layouts, and fallback/error/loading states.

5. **Tests and operations**
   - Ask for tests for behavior that can regress; flag CI results that are absent, skipped or unsubstantiated.
   - Look for deployment issues with Spring Boot cold starts/scale-to-zero, database migrations, secret handling, caching and cross-service timeouts.
   - Keep dependencies and abstractions minimal and changes focused.

## Quality of review
- Prioritize **actionable bugs, security gaps and requirement violations** over style-only commentary.
- Cite the relevant file/line and explain the practical failure scenario.
- Distinguish must-fix defects from optional suggestions; do not propose broad refactors outside the PR's Issue scope.
- Do not suggest overriding an approved requirement or architecture decision. If it seems incorrect, request an explicit design/requirements discussion.
- Copilot is an **advisory reviewer**, not the human decision-maker. A Copilot review does not itself authorize a merge.
