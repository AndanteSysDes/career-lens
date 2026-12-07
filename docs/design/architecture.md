---
document: CareerLens Portfolio — Architecture Design
version: 0.39.0
status: draft
scope: Phase 1
last_updated: 2026-12-07
language: en
source_requirements: ../requirements/phase1.md
---

# CareerLens Portfolio — Architecture Design (Phase 1)

**Status:** In progress. Only decisions explicitly marked **Approved** below are binding. Other topics remain open for basic design.

## 1. Purpose and Reference

This document translates the approved [Phase 1 Requirements Specification](../requirements/phase1.md) into an implementable architecture. Implementation will be carried out incrementally using the project's agreed AI-assisted development guidelines.

## 2. Confirmed Architecture from Requirements

| Concern | Service / Technology |
| --- | --- |
| Frontend application | Next.js + TypeScript |
| Frontend hosting | Vercel |
| Backend REST API | Java + Spring Boot |
| Backend hosting | Azure Container Apps |
| Relational database | Supabase PostgreSQL Free |
| Contact email delivery | Resend |
| Static screenshots | Next.js `public/`, delivered by Vercel |
| CI/CD | GitHub Actions for the API; Vercel Git integration for the frontend |

Application runtime database access is **exclusively through the Spring Boot REST API**. Next.js does not connect directly to PostgreSQL. Supabase Auth and managed media storage are outside Phase 1.

## 3. Architecture Decision Log

### AD-001 — Server-side retrieval of public content (Approved)

**Decision date:** 2026-11-24

**Decision:** Retrieve public Profile, Skills, Projects, and Project Detail data from the Java REST API **on the Next.js server**, not via direct browser-to-Java API requests.

**Primary data flow:**

```text
Visitor's browser
       |
       | HTTPS page request
       v
Next.js server / Vercel
       |
       | HTTPS REST request (server-to-server)
       v
Spring Boot API / Azure Container Apps
       |
       | Database connection
       v
Supabase PostgreSQL
```

Next.js renders public pages using server-side data and returns the rendered page to the visitor. Server Components may be used where appropriate. Public content is cached using **ISR or an equivalent supported Next.js/Vercel strategy** as required by the approved specification.

**Rationale:**
- Enable search engines and visitors to receive meaningful initial page content.
- Reduce direct dependence of a visitor's browser on the Azure API.
- Support caching to reduce API/database traffic and mitigate some temporary downstream failures.
- Keep business logic and application data access in the Java backend.

**Boundaries and limitations:**
- No direct browser calls to the Java API are planned for *public content retrieval*. Client-side interactions can still be used for UI behavior.
- The project list is obtained server-side and filtered in the browser according to **AD-002**.
- Contact-form submission is a separate, non-cacheable write operation routed through the Next.js server as specified in **AD-003**.
- ISR does not guarantee availability for requests without a valid cache.
- Revalidation intervals, cache keys, invalidation rules, error handling, and runtime rendering details remain **to be designed**.

### AD-002 — Client-side filtering of the project list (Approved)

**Decision date:** 2026-11-24

**Decision:** Fetch the list of published projects from the Spring Boot API **on the Next.js server** (AD-001). Send the retrieved list to an interactive client-side component, which performs parent-category and subcategory filtering **in the visitor's browser**, without sending further requests for each filter change.

**Interaction flow:**

```text
Initial page request
  Next.js server -> Spring Boot API -> PostgreSQL
          |
          v
  Rendered project list + published project data
          |
          v
  Browser: change category/subcategory
          |
          v
  Filter already-received data locally (no new API request)
```

**Filtering rules (from the approved requirements):**
- Parent category: one of `All Projects`, `Professional`, or `Personal Project` (default `All Projects`).
- Show the subcategory selector only after a specific parent is selected.
- Subcategory: one of `All` or exactly one subcategory belonging to the selected parent (default `All`).
- Changing the parent resets the subcategory to `All`; old choices are not restored.
- Preserve the default order: `Professional` before `Personal Project`, newest first within each parent.
- Never include unpublished projects in the data delivered to the browser.

**Rationale:** For the expected size of a personal portfolio, local filtering is responsive, straightforward to test, and avoids repeated API calls and additional loading states.

**Boundaries and limitations:**
- This decision is specific to the public project list. Project detail, profile, and skills retrieval remain subject to AD-001.
- Query parameters, URL persistence of active filters, pagination, and exact handling of partially specified dates are **not decided** here.
- If the dataset grows significantly, the filtering strategy can be reassessed by a separately approved change.

### AD-003 — Route contact-form submissions through the Next.js server (Approved)

**Decision date:** 2026-12-06

**Decision:** Submit the public Contact form to a Next.js server-side endpoint on Vercel. The Next.js server forwards the submission over HTTPS to the Spring Boot API on Azure Container Apps. Only Spring Boot calls Resend to deliver an email to the recruitment address.

**Submission flow:**

```text
Visitor's browser
       |
       | Contact form submission
       v
Next.js server / Vercel
       |
       | HTTPS request (server-to-server)
       v
Spring Boot API / Azure Container Apps
       |
       | Server-side validation, honeypot, rate limiting
       v
Resend API
       |
       v
Recruitment email inbox
```

**Responsibilities and security boundaries:**
- **Next.js:** Receive the form submission and forward it to the Java API. The frontend may show client-side validation feedback, submission state, and appropriate success/error messages.
- **Spring Boot:** Perform authoritative input validation, inspect the honeypot, enforce request rate limiting before email delivery, build the server-generated subject `CareerLens Portfolio Contact from {senderName}`, and invoke Resend.
- **Resend:** Deliver the outbound email using a verified sending domain and server-side credentials.
- Do **not** store the inquiry in PostgreSQL.
- Keep Resend credentials and the recruitment email address out of browser-exposed code and client environment variables.
- The contact submission is a **write operation**, and must not be cached through ISR or public-page caching.
- Do not trust arbitrary client-provided IP forwarding headers when determining rate-limit identity. Specify trusted-proxy handling and rate-limit keys in detailed design; requests reach Java through Vercel's server layer.

**Rationale:** Maintains a consistent browser-to-Next.js boundary and avoids browser-to-Azure cross-origin requests for contact submissions. The backend remains the owner of business rules, anti-abuse controls, and email delivery.

**Explicitly deferred:** Detailed Next.js form action and UI feedback contracts, Java endpoint contract and error responses, timeout/retry behavior, anti-abuse thresholds, and trusted-proxy configuration. The Next.js entry point is now decided in AD-017. These details must not change the agreed submission flow.

### AD-004 — Single repository (monorepo) for Phase 1 (Approved)

**Decision date:** 2026-12-06

**Decision:** Maintain the Next.js frontend, Spring Boot backend, and project documentation in the **same GitHub repository**, `AndanteSysDes/career-lens`.

**Target repository layout:**

```text
career-lens/
├── README.md
├── docs/
│   ├── requirements/
│   │   └── phase1.md
│   └── design/
│       └── architecture.md
├── frontend/
│   └── ... Next.js application ...
└── backend/
    └── ... Spring Boot application ...
```

**Boundaries:**
- `frontend/` owns the Next.js/TypeScript application; it is independently built and deployed to **Vercel**.
- `backend/` owns the Java/Spring Boot application; it is independently built, tested, and deployed to **Azure Container Apps**.
- `docs/` contains approved requirements and design documentation in English, with cross-references as appropriate.
- Use GitHub Actions for backend CI/CD and Vercel Git integration for frontend deployments, as already approved in the requirements.
- A single repository does **not** imply a single deployment artifact or a shared runtime.
- The existing `Portfolio-Next.js` project is a source for frontend and content reuse, preserving and improving its existing visual design in accordance with the approved Phase 1 requirements. Selective component reuse is approved in AD-032; this decision does not authorize moving or overwriting code now.

**Rationale:** Centralized review of the documentation and two applications makes cross-cutting changes easier to track and supports incremental AI-assisted development, while retaining independent build and deployment boundaries.

**Explicitly deferred:** Dependency/build versions, per-directory tooling and test configuration, workflow path filters, branching/PR policy details, and the precise migration procedure.

### AD-005 — Layered Architecture for the Spring Boot backend (Approved)

**Decision date:** 2026-12-06

**Decision:** Implement the Phase 1 Java/Spring Boot backend using a **Layered Architecture**, with clear responsibilities for the Controller, Service, and Repository layers.

**Primary dependency and request flow:**

```text
Next.js server (Vercel)
         |
         | HTTPS / REST
         v
Controller (HTTP requests, validation entry point, response/DTO mapping)
         |
         v
Service (business rules and application orchestration)
         |
         v
Repository (data access abstraction/implementation)
         |
         v
PostgreSQL (Supabase)
```

**Responsibilities:**
- **Controller:** Expose HTTP endpoints; receive and parse requests; apply request-boundary validation and map application results to HTTP responses. Keep business logic out of controllers.
- **Service:** Implement business rules, public-visibility checks and application orchestration; coordinate data access and external services where applicable.
- **Repository:** Encapsulate persistence and database queries; do not make controllers access persistence directly.
- **DTOs:** Keep HTTP request and response representations separate from JPA persistence entities where appropriate; do not expose entities as the public API contract.
- **External services:** Isolate Resend integration behind a focused interface when that separation brings meaningful testing or maintainability benefits. Interfaces and adapters are **not mandatory for every class**.

**Design principles:**
- Prefer constructor-based Dependency Injection and Spring's managed components.
- Keep responsibilities cohesive, follow SOLID where useful, and avoid needless abstraction.
- Unit-test business logic with replaceable dependencies; test persistence and HTTP boundaries with appropriate integration tests.
- This is **not** a decision to implement a full Hexagonal / Ports-and-Adapters architecture. Individual interface-based boundaries may still be adopted where warranted.

**Rationale:** Layered Architecture offers a straightforward, recognizable Spring Boot structure that supports understandable AI-assisted implementation and review, while allowing pragmatic separation of concerns and testability.

**Explicitly deferred:** Package organization (package-by-feature vs package-by-layer), persistence mechanism (such as Spring Data JPA vs JDBC), dependency/framework versions, exact DTO shapes, error-handling conventions and transaction boundaries.

### AD-006 — Spring Data JPA with Hibernate for persistence (Approved)

**Decision date:** 2026-12-06

**Decision:** Use **Spring Data JPA** for persistence in the Java/Spring Boot backend, with **Hibernate** as the JPA provider and the **PostgreSQL JDBC driver** connecting to the Supabase PostgreSQL database.

**Persistence flow:**

```text
Controller → Service → Spring Data JPA Repository
                              ↓
                     JPA / Hibernate (ORM)
                              ↓
                       PostgreSQL JDBC
                              ↓
                     Supabase PostgreSQL
```

**Design guidelines:**
- Map relational tables to persistence entities with Jakarta Persistence (JPA) annotations.
- Use Spring Data repository interfaces for standard CRUD and straightforward queries.
- For queries requiring more control, use JPQL, tailored projections, or native SQL where justified; the ORM does not eliminate the need to understand SQL.
- Keep HTTP request/response DTOs separate from persistence entities rather than exposing JPA entities directly.
- Define relationships and fetch strategies deliberately; examine query counts, lazy loading, and N+1 query behavior when reading projects and translations.
- Do not let controllers directly invoke repositories; application operations go through the Service layer.
- Use constructor-based dependency injection and write focused repository integration tests where appropriate.

**Rationale:** Spring Data JPA is a maintainable fit for CareerLens's relational model (including Project, ProjectTranslation, Skill, and other associated tables), reduces routine CRUD boilerplate, and offers hands-on ORM experience relevant to Java backend development.

**Explicitly deferred:** Exact entity mappings, identifiers and constraints, query optimization, transaction boundaries, schema migration strategy, Hibernate DDL configuration, dependency versions, and connection pooling configuration.

### AD-007 — Flyway-managed SQL migrations and Hibernate schema validation (Approved)

**Decision date:** 2026-12-06

**Decision:** Use **Flyway** as the sole tool responsible for applying tracked database schema migrations. Configure Hibernate schema management with `spring.jpa.hibernate.ddl-auto=validate` to check the mappings against the existing database schema, rather than automatically changing it.

**Division of responsibility:**
- **Flyway:** Apply ordered, versioned SQL migrations to PostgreSQL and track their application history.
- **Hibernate (JPA):** Map Java entities to database tables and validate relevant mappings at startup. Hibernate is not allowed to perform schema creation or updates in the deployed application.
- **Git:** Store SQL migration files alongside backend source for code review and reproducibility.

**Expected migration directory:**

```text
backend/
└── src/main/resources/
    └── db/migration/
        ├── V1__create_project_tables.sql
        └── V2__create_skill_tables.sql
```

The example filenames illustrate the convention; the actual migrations and table sequencing will be defined during database design.

**Rationale:** Reviewed SQL migrations make database changes auditable, help preserve existing data, and give the project owner a clear opportunity to understand and inspect AI-generated schema changes. The responsibilities of database evolution and ORM mapping remain separate.

**Constraints:**
- Do not use `ddl-auto=update`, `create`, or `create-drop` against persistent or production databases.
- Treat migration files already applied to shared environments as immutable; introduce new versioned migrations for later changes.
- Review migration impact and verify schema compatibility in testing before production application.
- Keep production database credentials and migration privileges protected.

**Explicitly deferred:** Exact DDL, initial schema version files, local/test/prod migration execution timing, deployment migration orchestration, repair/recovery procedures, and PostgreSQL connection configuration.

### AD-008 — Package by Feature within the Layered Architecture (Approved)

**Decision date:** 2026-12-06

**Decision:** Organize the Spring Boot backend using **Package by Feature**. Within each feature package, retain the approved **Controller → Service → Repository** separation (AD-005).

**Illustrative source organization:**

```text
backend/
└── src/main/java/com/careerlens/
    ├── project/
    │   ├── ProjectController.java
    │   ├── ProjectService.java
    │   ├── ProjectRepository.java
    │   ├── ProjectEntity.java
    │   └── ... project-specific DTOs and translations ...
    ├── skill/
    │   └── ... skill-specific layers ...
    ├── profile/
    │   └── ... profile-specific layers ...
    ├── contact/
    │   └── ... contact-specific layers ...
    └── common/
        └── ... narrowly shared cross-cutting components ...
```

This layout is **illustrative**, not a requirement to create every listed class or subpackage. The actual Java root package name and final class layout will be fixed during implementation setup.

**Rules:**
- Keep each feature's controllers, services, repositories, entities, and DTOs together where they are needed.
- Preserve the layered responsibilities and dependency flow; package proximity must not allow HTTP controllers to bypass services and directly access persistence.
- Avoid putting feature-specific logic into `common/`; place only genuinely shared concerns there.
- Introduce additional subpackages within a feature only when complexity warrants them.
- Use small, feature-scoped changes and tests to support iterative AI-assisted development.

**Rationale:** Changes to Projects, Skills, Profile, or Contact remain localized, making the codebase easier to navigate, review and extend without sacrificing the established layered architecture.

**Explicitly deferred:** Exact package namespace, naming conventions for DTOs/entities, cross-feature dependencies, and detailed folder/subpackage layout.

### AD-009 — Unwrapped success response bodies for REST APIs (Approved)

**Decision date:** 2026-12-06

**Decision:** On successful requests, Spring Boot REST API endpoints return the resource representation directly as a JSON object or array (as appropriate), rather than enclosing it in a generic `{ "success": true, "data": ..., "message": ... }` wrapper.

**Example (illustrative, not the approved Project DTO schema):**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 1,
  "slug": "career-lens",
  "title": "CareerLens Portfolio"
}
```

**Guidelines:**
- Convey the outcome through standard HTTP status codes rather than redundant fields such as `success: true`.
- Return directly serialized, purpose-built response DTOs, not JPA entities.
- Collections may use JSON arrays; the exact pagination/metadata contract is deferred until endpoint design.
- An endpoint with no response body may use a suitable status such as `204 No Content`; this decision does not require every successful response to contain JSON.
- **Error response formatting is a separate, pending design decision** and must not be inferred from this success-body rule.
- The example fields are only a shape illustration; actual Project DTO fields, translation behavior, HTTP routes, and response schemas are not approved here.

**Rationale:** Direct resource representations simplify Next.js consumption and avoid unnecessary wrappers for a relatively small, HTTP-based API while preserving standard REST semantics.

### AD-010 — RFC 9457 Problem Details for API errors (Approved)

**Decision date:** 2026-12-06

**Decision:** Use **RFC 9457 Problem Details for HTTP APIs** as the standard response format for errors produced by the Spring Boot REST API. Prefer Spring Framework's `ProblemDetail` and centralized exception mapping (for example via `@RestControllerAdvice`) rather than a bespoke global JSON error wrapper.

**Example error response (illustrative):**

```http
HTTP/1.1 404 Not Found
Content-Type: application/problem+json

{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "The requested project was not found.",
  "instance": "/api/v1/projects/unknown-project"
}
```

**Guidelines:**
- Use appropriate HTTP error status codes (e.g. `400` for invalid input, `404` for missing public content, `429` for rate limits, and `500` for unexpected server errors).
- Generate Problem Details responses consistently; include only fields that are meaningful and safe for clients. RFC 9457 defines a standard set of fields; each field is not universally mandatory.
- Use `type` and HTTP status, or a separately agreed machine-readable extension, for client-side error handling; do not programmatically parse human-oriented `detail` wording.
- Do not expose stack traces, sensitive configuration, database details, Resend credentials, or other internal information in public errors.
- Keep error payload handling distinct from the **unwrapped success responses** approved in AD-009.
- Next.js may translate error states into suitable end-user-facing feedback.

**Rationale:** An interoperable error format is easier to document, test, and consume from Next.js, and reduces unnecessary custom error-handling boilerplate.

**Explicitly deferred:** Exact exception-to-status mappings, validation field-error extensions, localization of user-facing messages, precise public error `type` values, and API error test cases.

### AD-011 — Language-specific REST API responses (Approved)

**Decision date:** 2026-12-06

**Decision:** For public localized content, return **only the language requested by Next.js**, rather than returning English and Japanese translations together in each API response. Next.js determines the requested language from the approved `/en/` or `/ja/` route; Spring Boot retrieves the corresponding records from the separate translation tables and maps them to a language-specific response DTO.

**Illustrative flow:**

```text
Next.js /en/projects
       |
       | request language: en
       v
Spring Boot public projects API
       |
       v
ProjectTranslation (en) + nonlocalized Project fields
       |
       v
Response DTO containing English text only
```

**Example (illustrative, not a finalized endpoint contract):**

```http
GET /api/v1/projects?lang=en
```

```json
{
  "slug": "career-lens",
  "title": "CareerLens Portfolio",
  "summary": "A full-stack portfolio application."
}
```

**Rules:**
- Keep translatable content in the approved language-specific translation tables; language-independent technical names, IDs, taxonomy and other relevant fields may be shared.
- Fetch and serialize just the specified translation, without requiring the frontend to select between multiple translation objects.
- Ensure Next.js public-read caching distinguishes the requested language; English and Japanese responses must not be mixed.
- Preserve AD-001: public content is fetched server-side by Next.js; the browser is not the direct API client for these reads.
- Preserve AD-009 (unwrapped success responses) and AD-010 (Problem Details errors).

**Rationale:** Aligns the API boundary with language-specific routes, reduces unnecessary payloads, and keeps localized data selection inside the Java backend.

**Explicitly deferred:** Final locale parameter naming and placement, response DTO schemas, fallback behavior for missing translations, behavior for unsupported language values, and full endpoint definitions.

### AD-012 — Shared, human-readable project slugs in public URLs (Approved)

**Decision date:** 2026-12-06

**Decision:** Use a human-readable, URL-safe **slug** to identify projects in public Project Detail page URLs, rather than a numeric database ID. Use the **same slug** across the English and Japanese URL variants.

**Illustrative URLs:**

```text
/en/projects/career-lens
/ja/projects/career-lens
```

**Guidelines:**
- Keep each project's `slug` as a language-independent attribute on the `Project` record, consistent with the approved logical data model.
- Require slugs to be unique across projects and enforce uniqueness in PostgreSQL (the concrete migration will be defined during physical schema design).
- Use a separate internal primary key where appropriate for relational integrity and persistence; do not make a sequential numeric ID the public URL identifier.
- Next.js resolves the slug from the localized project detail route and retrieves the corresponding **published** project through the Spring Boot API. Unpublished projects must not be exposed; unknown or unpublished slugs produce an appropriate not-found result.
- Treat slugs as stable public identifiers to avoid breaking shared links. Exact slug editing, redirect rules, allowed characters and normalization are to be specified later.

**Rationale:** Readable links are easier to share and understand, while a common slug across locales supports straightforward language switching and keeps relational database identifiers separate from the public URL contract.

**Explicitly deferred:** Final Project Detail API path, slug validation/normalization, slug changes and redirects, physical key types, and full not-found response contracts.

### AD-013 — Explicit language query parameter for localized REST API reads (Approved)

**Decision date:** 2026-12-06

**Decision:** Next.js specifies the requested content language explicitly using an HTTP **query parameter named `lang`**, with values `en` or `ja`, when requesting localized public content from the Spring Boot API. Do not rely on `Accept-Language` negotiation for these requests.

**Examples (illustrative endpoints, not final API routes):**

```http
GET /api/v1/projects?lang=en
GET /api/v1/projects?lang=ja
GET /api/v1/projects/career-lens?lang=ja
```

**Guidelines:**
- Derive `lang` on the Next.js server from the locale-specific site route: `/en/...` maps to `lang=en`; `/ja/...` maps to `lang=ja`.
- Treat `en` and `ja` as the supported localized-content API language identifiers for Phase 1.
- Spring Boot resolves the requested translation via the language-specific database tables, consistent with AD-011, and returns only the selected locale's content.
- Distinguish languages in cache keys so an English response cannot be served for a Japanese page or vice versa.
- `Accept-Language` is not the selected public content language contract; it must not override an explicit `lang` parameter.
- Preserve the existing site default language of English and root redirect to `/en`; this does not implicitly define API behavior for a missing `lang` parameter.

**Rationale:** An explicit, inspectable language parameter aligns the API with Next.js's locale routing, simplifies testing and cache separation, and avoids implicit HTTP language negotiation where the site already determines the desired language.

**Explicitly deferred:** The response to missing or unsupported `lang` values, absent translation records, final endpoint paths and other input validation details.

### AD-014 — Resource-specific public REST API endpoints (Approved)

**Decision date:** 2026-12-06

**Decision:** Expose public portfolio content through **resource-specific REST API endpoints** for Profile, Skills, and Projects (including Project Detail), rather than requiring Next.js to retrieve all portfolio content from one combined `/portfolio` endpoint.

**Illustrative endpoint layout (paths are not finalized):**

```http
GET /api/v1/profile?lang=en
GET /api/v1/skills?lang=en
GET /api/v1/projects?lang=en
GET /api/v1/projects/career-lens?lang=en
```

**Guidelines:**
- Each feature owns its API controller and related application/service/data-access logic according to AD-008 (Package by Feature) and AD-005 (Layered Architecture).
- Keep endpoint responsibility focused on its corresponding resource; Next.js may request only the data required by a particular page.
- Continue to fetch public content on the Next.js server (AD-001), use the explicit `lang` query parameter (AD-013), and return unwrapped successful response bodies (AD-009).
- Keep the existing approved client-side filtering behavior for the published Projects list (AD-002).
- Project Detail is a project-specific resource identified publicly by its language-independent slug (AD-012).
- Contact form submission remains a separate write workflow, routed through the Next.js server and Spring Boot per AD-003.
- This decision does not require one Java class per listed path or prohibit future aggregation if a measured need arises.

**Rationale:** Focused resource endpoints align with the approved feature-based package organization, make caching and testing more targeted, and avoid sending unrelated Profile, Skills, and Projects data with every request.

**Explicitly deferred:** Final URL naming and versioning, HTTP method contracts for Contact, response DTO schemas, endpoint-specific errors, list pagination, language fallback behavior, and query parameter validation.

### AD-015 — English fallback with detection of missing translations (Approved)

**Decision date:** 2026-12-06

**Decision:** When localized content exists but its **requested-language translation is missing**, return the available **English translation as a fallback** rather than failing the entire request solely because the requested translation is absent. **Detect and surface the translation gap** to developers so missing translations are not silently ignored.

**Scope and rules:**
- The Phase 1 supported languages remain **English (`en`) and Japanese (`ja`)**; adding Swedish (`sv`) or other languages is a future possibility, not a Phase 1 deliverable.
- For a supported requested language: return that translation when available. If absent, use English **only if an English translation exists**. If the English translation is also absent, treat this as an unresolved content/data error rather than returning an invented or empty translation.
- Do not use fallback to make an unknown project, an unpublished project, or an unsupported `lang` value appear valid. Their handling is separate.
- Record missing translations through safe application diagnostics (logging and/or test checks) without leaking sensitive information or creating an excessive logging burden.
- Ensure Next.js can distinguish the **requested language** from the **language actually returned**, so it can communicate an English fallback to visitors when appropriate. The exact metadata channel/DTO field or response header is deferred to API detailed design.
- Keep the client-facing success response unwrapped (AD-009) and avoid returning both full translations as part of this fallback mechanism (AD-011).
- Cache entries remain scoped to the **requested language** (AD-013). A cached fallback must not be mistaken for a completed translation when content is updated.
- **Do not weaken the approved Phase 1 translation-completeness requirement:** all required English and Japanese content, including full project descriptions, must be authored and verified before release. Fallback is defensive runtime behavior, not permission to ship missing translations.
- For any future additional language, apply the same fallback principle only after that language is explicitly supported and its publication requirements are decided.

**Rationale:** An English fallback preserves access to content during exceptional translation gaps and supports future multilingual expansion, while explicit detection and release-time completeness checks prevent the fallback from hiding incomplete English/Japanese deliverables.

**Explicitly deferred:** Exact fallback metadata in responses, diagnostics/alerting implementation, translation-completeness validation workflow, and the error contract when both requested and English translations are unavailable.

### AD-016 — Time-based revalidation of cached public content (Approved)

**Decision date:** 2026-12-06

**Decision:** Use **time-based revalidation** for public, read-only portfolio content fetched by Next.js from the Spring Boot API. Configure Next.js with supported ISR and/or equivalent data-cache revalidation mechanisms so cached content can be refreshed automatically after an interval rather than requiring a manually triggered invalidation workflow for each content change.

**Guidelines:**
- Apply a bounded revalidation interval to public Profile, Skills, published Projects list, and Project Detail content according to their rendering/caching needs.
- Revalidation is not a guaranteed wall-clock push at precisely the interval: content may remain cached until the next eligible request/refresh, depending on the selected Next.js caching mechanism and deployment.
- Keep cached content and cache keys separate by requested language (`en` vs `ja`) and by resource/slug. Preserve AD-013 and AD-012.
- Continue to exclude unpublished projects from all public API responses and browser-delivered project lists (AD-002).
- Do not cache contact-form submissions or other write operations (AD-003).
- Prefer resilient public-page behavior with previously valid cached content when supported by the selected rendering approach, but do not assume there is always a valid cache.
- Keep the implementation simple for a portfolio with relatively infrequent content changes. A manually triggered content invalidation mechanism is **not part of the Phase 1 default design**.

**Rationale:** Automatic time-based revalidation keeps operational complexity low, reduces unnecessary calls to the Azure-hosted Java API and Supabase database, and provides sufficiently fresh content for a personal portfolio without building a custom invalidation pipeline.

**Explicitly deferred:** Exact revalidation interval (an hour was illustrative, not approved), page-vs-fetch caching mechanics, per-resource cache policy, revalidation error handling, cache freshness tests, and future on-demand invalidation if requirements change.

### AD-017 — Next.js Server Action for Contact form submission (Approved)

**Decision date:** 2026-12-06

**Decision:** Receive Contact form submissions through a **Next.js Server Action** in the App Router, instead of implementing a separate Next.js Route Handler for the primary form submission flow. The Server Action forwards the submission over HTTPS to the Spring Boot API. The Spring Boot backend remains responsible for authoritative validation, honeypot enforcement, rate limiting, subject generation, and Resend delivery as approved in AD-003.

**Submission flow:**

```text
Browser form
     |
     | Next.js form action submission
     v
Next.js Server Action (Vercel)
     |
     | server-to-server HTTPS request
     v
Spring Boot Contact API (Azure Container Apps)
     |
     | validation, honeypot, rate limiting, Resend
     v
Recipient email inbox
```

**Guidelines:**
- Use Next.js App Router Server Actions and integrate the Contact form with a server-side action for submission state and validation feedback.
- Validate and constrain form inputs at the application boundary as appropriate, but **do not substitute** that for the Java backend's authoritative validation and anti-abuse controls.
- Treat Server Actions as externally invokable server entry points: do not assume they are private merely because there is no hand-written Route Handler.
- Keep the Spring Boot API destination and any server-only configuration out of client-exposed environment variables. Protect credentials; only the backend can invoke Resend using its secret API key.
- Never store contact form messages in the database, and never cache the submission.
- Preserve the exact submission flow specified by AD-003, and do not weaken the precautions about untrusted IP forwarding headers for rate limiting.
- Confirm the existing frontend's App Router compatibility before implementing or migrating code; this decision does not authorize an immediate frontend migration.

**Rationale:** For a first-party portfolio form, Server Actions provide a concise integration with Next.js form handling without introducing an unnecessary second frontend API layer.

**Explicitly deferred:** Exact Server Action interface, request validation and feedback UX, Spring Boot Contact endpoint and response contract, origin/CSRF behavior of the deployed app, timeouts, resend/retry semantics, and rate-limiting implementation.

### AD-018 — BIGINT identity primary keys for main entities (Approved)

**Decision date:** 2026-12-06

**Decision:** Use PostgreSQL **BIGINT** as the default primary-key data type for main persistent entities (such as Project and Skill), generated by PostgreSQL's identity mechanism. Map these identifiers to Java **`Long`** fields in the JPA entities.

**Illustrative PostgreSQL schema:**

```sql
id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY
```

**Illustrative Java mapping:**

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

**Guidelines:**
- Use database-generated numeric identities for the primary keys of the main relational entities.
- Use `Long` for Java-side identity fields and compatible foreign-key types for relationships.
- Keep the public Project Detail URL identifier as a stable, language-independent **slug**, according to AD-012; a numeric database ID must not replace the public slug.
- For translation tables (for example `ProjectTranslation`) and association/junction tables (for example `ProjectSkill`), composite keys or suitable uniqueness constraints may be more appropriate than introducing another generated numeric ID. Finalize those choices with the physical schema.
- The example SQL/JPA annotations illustrate the agreed strategy; exact table and key definitions remain subject to the Flyway migrations and JPA mappings.

**Rationale:** BIGINT identity keys are a straightforward fit for a single PostgreSQL-backed Spring Boot application and integrate cleanly with JPA without introducing UUID complexity that Phase 1 does not require.

**Explicitly deferred:** Final physical schema, exact keys for translation/link tables, foreign-key constraints, indexes, identity generation details beyond the selected approach, and SQL migration contents.

### AD-019 — Fixed project classification with Java enums and PostgreSQL constraints (Approved)

**Decision date:** 2026-12-06

**Decision:** Represent the approved, fixed **Project parent category** and **subcategory** classification using Java `enum` types, with database-level integrity constraints (for example PostgreSQL `CHECK` constraints) to reject unknown values and invalid parent/subcategory pairings. Do **not** create separate `category` or `subcategory` lookup tables in Phase 1.

**Approved classification:**

| Parent category | Allowed subcategories |
| --- | --- |
| Professional | Employment; Freelance |
| Personal Project | School Assignment; Personal Learning Project; Independent Project |

**Guidelines:**
- Each project has exactly **one** required parent category and **one** required subcategory belonging to that parent. Keep the approved model single-valued, not a tag-based many-to-many classification.
- Use stable, language-independent machine values in persistence and API data; localize display labels in the frontend as needed.
- Prefer explicitly stored string codes (for example a well-defined `EnumType.STRING` mapping) rather than ordinal-based enum persistence, which can change meaning if enum ordering changes.
- Enforce non-null classification values and the allowed **combination** of category and subcategory using Flyway-managed PostgreSQL constraints; validating the two fields independently is insufficient.
- Validate classification in the Service layer as appropriate, while keeping database constraints as the final integrity guarantee.
- Adding or changing classification values later requires a reviewed Java/API and Flyway schema change; there is no Phase 1 administrator-managed taxonomy.
- Keep existing client-side filter rules and ordering from AD-002 and the approved Phase 1 requirements unchanged.

**Rationale:** These categories are predefined and small. Enums plus database constraints provide straightforward type safety and robust integrity without the extra tables and joins of a database-managed category catalog.

**Explicitly deferred:** Final enum constant names and stored string codes, exact constraint SQL and Flyway migrations, mapping error responses, localized display labels, and any future editable category system.

### AD-020 — Composite keys for localized translation records (Approved)

**Decision date:** 2026-12-06

**Decision:** Use a **composite primary key consisting of the parent record's ID and the language code** for dedicated translation tables, including `ProjectTranslation` and `ProfileTranslation`, rather than introducing a separate generated numeric identifier for each translation row.

**Illustrative database definition:**

```sql
CREATE TABLE project_translations (
    project_id BIGINT NOT NULL REFERENCES projects(id),
    language VARCHAR(5) NOT NULL,
    title VARCHAR(255) NOT NULL,
    PRIMARY KEY (project_id, language)
);
```

This SQL is schematic; the final table name, foreign-key action, full fields, types and other constraints will be set by Flyway migrations.

**Guidelines:**
- Ensure exactly **at most one** translation row exists for a given parent and language; the composite primary key directly enforces this uniqueness.
- Map the composite identifier using a supported JPA technique such as `@EmbeddedId` (or `@IdClass` where justified); keep mapping consistent with the chosen repository access patterns.
- Make the parent foreign key non-null and enforce referential integrity in PostgreSQL.
- Keep shared, language-independent data in parent tables; translated fields remain in the corresponding translation tables, consistent with the approved requirements and AD-011.
- The composite-key strategy does **not** by itself guarantee that both English and Japanese translations exist. Enforce Phase 1 translation completeness through separate validation/tests, consistent with AD-015.
- This choice does not modify AD-018's `BIGINT` generated primary keys for main entities; translation and association tables may use composite keys where appropriate.

**Rationale:** Translation rows are naturally identified by their owning record and language, so a composite key expresses that relationship directly while avoiding a redundant surrogate ID.

**Explicitly deferred:** Final JPA key mapping implementation, exact SQL DDL and foreign-key behavior, schema/index details, and translation-completeness validation workflow.

### AD-021 — Separate content seed scripts from Flyway schema migrations (Approved)

**Decision date:** 2026-12-06

**Decision:** Keep **database schema evolution** under versioned Flyway migrations, and maintain **initial and subsequent portfolio content entry** in separate, explicit seed/developer scripts. Do not rely on new Flyway schema migrations for every update to Profile, Skills, Projects, or translations.

**Illustrative organization:**

```text
backend/
├── src/main/resources/db/migration/
│   ├── V1__create_tables.sql
│   └── ... schema migrations ...
└── scripts/seed/
    └── ... reviewed content SQL or developer scripts ...
```

The example structure and file names are not final implementation paths.

**Guidelines:**
- Use Flyway for versioned structural changes, constraints, indexes, and other schema evolution, consistent with AD-007.
- Manage the initial portfolio records and later editorial content changes through explicitly executed scripts, outside the migration history for schema changes. A Phase 1 administration UI is **not** required or authorized.
- Make seeding **safe to rerun**, for example by using stable natural identifiers such as project slugs and appropriate `INSERT ... ON CONFLICT DO UPDATE` statements, with referential integrity and translation keys respected. Avoid creating duplicate records.
- Do not silently overwrite editorial content or delete production data during routine seed runs. Review script behavior and data impact before executing on shared/production databases.
- Seed execution must be an **intentional administrative/deployment-time operation**, not an automatic side effect of routine application startup or public requests.
- Keep secrets out of Git; use authorized, protected database credentials for seed execution. Runtime application database access remains exclusively through the Spring Boot API, while development/deployment-time data administration follows the existing approved exception.
- Keep the approved English and Japanese translation-completeness requirement (AD-015); separate seeding does not exempt records from that requirement.

**Rationale:** Portfolio content is likely to change more frequently than its database schema. Separation keeps structural migrations stable and reviewable while allowing simple, controlled content maintenance without building an administration backend in Phase 1.

**Explicitly deferred:** Seed script language and format (SQL vs other developer tooling), exact seed folder paths, transaction/rollback behavior, environment-specific execution procedure, and content authoring/review workflow.

### AD-022 — PostgreSQL integration tests with Testcontainers (Approved)

**Decision date:** 2026-12-06

**Decision:** Use **Testcontainers with PostgreSQL** for automated backend integration tests that depend on the database, rather than substituting an H2 in-memory database for those tests. Keep ordinary Service-layer unit tests independent of Docker and database startup.

**Testing approach:**
- **Unit tests:** Use JUnit 5 and focused test doubles/mocks (e.g. Mockito) to test Service business rules, validation decisions and other logic without starting PostgreSQL.
- **Database integration tests:** Start an isolated PostgreSQL test container via Testcontainers, run the actual Flyway migrations, and verify Spring Data JPA mappings, repository behavior, keys, constraints, and relevant queries against PostgreSQL.
- **Boundary/integration tests:** Add controller/API checks where helpful; do not make a database container mandatory for tests that do not interact with persistence.
- **CI:** Ensure the selected integration-test suite runs in a CI environment that supports the required container runtime; failing tests must block unsafe merges/deployments when the CI workflow is configured.

**Rationale:** CareerLens uses PostgreSQL-specific database behavior, Flyway migrations, CHECK constraints and composite primary keys. Testing against the same database engine catches incompatibilities that H2 may not reproduce, while keeping most unit tests fast and straightforward.

**Explicitly deferred:** Exact test classes, container reuse/lifecycle, supported Java/Spring Boot/Testcontainers version compatibility, CI runner/container setup, test data fixtures, and which CI workflow stages run each suite.

### AD-023 — PostgreSQL DATE values with explicit date precision for project periods (Approved)

**Decision date:** 2026-12-06

**Decision:** Store project start and optional end periods using PostgreSQL **`DATE`** fields together with an explicit precision field indicating whether a date is known to the **day, month, or year**. Map date values to Java `LocalDate` and represent the precision explicitly in the Java domain/persistence model.

**Illustrative persisted values:**

```text
start_date = 2023-04-01
start_precision = MONTH

end_date = 2025-03-01
end_precision = MONTH
```

Here, day `01` is a normalized storage value for a month-precision date, **not a claim that the project started or ended on the first day of that month**.

**Guidelines:**
- A project must have a start date or start period; end date/period is optional. A null end date means no end period has been supplied and may be displayed as ongoing when appropriate.
- Use matching precision metadata whenever a partial date is stored; permitted precisions are `YEAR`, `MONTH`, and `DAY`. For `YEAR`, normalize the stored date to January 1; for `MONTH`, use the first day of that month.
- Render dates according to their explicit precision so unknown day/month details are never presented as factual. Localize date display to the current site language.
- Support the approved project ordering: Professional before Personal Project, and reverse chronology within each parent category using stored start-period values. The exact handling of equal/partially specified dates and deterministic tie-breaks remains to be finalized.
- Add database constraints and application validation to keep date and precision combinations consistent and to prevent clearly invalid date ranges without making unwarranted assumptions about missing partial-date components.
- Keep period representation independent of translations; it belongs to shared `Project` data.

**Rationale:** Native PostgreSQL date values are convenient for filtering and chronological sorting, while explicit precision preserves the distinction between an exact date and an approximate year/month period used in employment and project timelines.

**Explicitly deferred:** Exact DDL column names and nullability constraints, full validation semantics for partially specified ranges, ongoing-period display wording, sort tie-breaks, and DTO/date formatting decisions.

### AD-024 — Safe rendering of plain Markdown, without MDX (Approved)

**Decision date:** 2026-12-06

**Decision:** Render project descriptions stored as Markdown using a **standard Markdown renderer in Next.js**, not MDX. Treat content retrieved from PostgreSQL through the Spring Boot API as **textual Markdown**, never as executable JSX or JavaScript.

**Guidelines:**
- Render ordinary Markdown syntax such as headings, emphasis, links, lists, and fenced code blocks as formatted content.
- **Do not enable raw HTML execution/rendering from Markdown.** Prefer a renderer that skips or escapes HTML embedded in Markdown, and apply safe URL/link handling to disallow dangerous protocols such as `javascript:`.
- Do not interpret Markdown as MDX or permit embedded arbitrary React components or executable source.
- Render Markdown in the intended language returned by the localized public API (AD-011/AD-015); keep narrative content fields distinct per the approved requirements.
- Keep optional Markdown sections omitted when empty, following the approved Project Detail requirements.
- Cover potentially unsafe input in tests, especially embedded HTML, links, and code blocks.

**Rationale:** Regular Markdown covers the Phase 1 portfolio's needs for readable technical explanations without the additional complexity and executable-content risks of MDX.

**Explicitly deferred:** The specific Markdown library, optional syntax extensions (e.g. tables), code highlighting, styling and the exact implementation of link/URL safety checks.

### AD-025 — Strict validation of required API language parameter (Approved)

**Decision date:** 2026-12-07

**Decision:** For localized public REST API reads, require the explicit `lang` query parameter approved in AD-013. If it is **missing**, empty, or specifies a value outside the Phase 1 supported values `en` and `ja`, respond with **HTTP 400 Bad Request** rather than silently selecting English.

**Illustrative requests and outcomes:**

```text
GET /api/v1/projects?lang=en  → normal English request
GET /api/v1/projects?lang=ja  → normal Japanese request
GET /api/v1/projects          → 400 Bad Request
GET /api/v1/projects?lang=fr  → 400 Bad Request
GET /api/v1/projects?lang=    → 400 Bad Request
```

These routes remain illustrative; the final endpoint paths are decided separately.

**Guidelines:**
- Validate the requested locale at the Spring Boot HTTP boundary, enforcing `en` and `ja` as supported Phase 1 API language identifiers.
- Respond to invalid or absent language selection with an RFC 9457 Problem Details error representation in line with AD-010. Avoid disclosing internal implementation details.
- Ensure Next.js always passes its route language explicitly, making incorrect frontend-to-backend calls observable during testing.
- Do **not** confuse invalid/missing language parameters with **AD-015**: an otherwise valid `lang=ja` request may still fall back to an English translation if its Japanese content record is missing, while recording the translation gap.
- The root website redirect to `/en` remains unchanged and is independent of the API's strict required parameter.
- Future language support, including Swedish, requires a separately approved expansion of the supported language contract; `lang=sv` is invalid during Phase 1.

**Rationale:** An explicit, mandatory locale contract prevents accidental delivery of the wrong language due to a missing query parameter and simplifies correctness checks for server-side Next.js data fetching and caching.

**Explicitly deferred:** Exact validation implementation, error `type` URI, localized error messaging, repeated/ambiguous query parameter handling, and final API endpoint definitions.

### AD-026 — Java 25 LTS for Spring Boot backend (Approved)

**Decision date:** 2026-12-07

**Decision:** Use **Java 25 LTS** as the target language and runtime release for the Spring Boot backend in Phase 1, rather than the latest non-LTS Java release (Java 27 as of December 2026).

**Guidelines:**
- Configure the backend build to compile for Java 25 and use an appropriate JDK 25 toolchain locally and in CI.
- Run the deployed Spring Boot service on a maintained Java 25 JRE/JDK base image; use supported, patched runtime/container builds.
- Use only language and library APIs supported by the selected Java 25 release; preview features are not required.
- Verify Spring Boot, build tooling, Hibernate, Flyway, Testcontainers, PostgreSQL JDBC driver, container image, and relevant dependencies for Java 25 compatibility when their exact versions are selected.
- Consistently document the chosen Java release for contributors and AI-assisted implementation. Do not mix compilation target and production Java releases without an explicit decision.

**Rationale:** Java 25 is the latest LTS Java release available at decision time and offers a stable, long-supported baseline while enabling modern Java features beyond Java 8. CareerLens favors maintainability over non-LTS feature adoption.

**Explicitly deferred:** JDK vendor/distribution, update/patch version, precise Spring Boot release, Java runtime image and container configuration, dependency/version pinning, and upgrade cadence. The build tool is decided in AD-027.

### AD-027 — Maven with Maven Wrapper for the Java backend (Approved)

**Decision date:** 2026-12-07

**Decision:** Use **Apache Maven** as the build and dependency-management tool for the Phase 1 Spring Boot backend. Keep the Maven project in the approved monorepo's `backend/` directory, with a `pom.xml` and **Maven Wrapper** (`mvnw`, `mvnw.cmd`, and `.mvn/wrapper/`) so local development and CI can use a consistent Maven distribution.

**Guidelines:**
- Use a single, conventional Maven Spring Boot application in `backend/`; no Gradle build or unnecessary multi-module Maven setup for Phase 1.
- Configure compilation and tests for the approved **Java 25 LTS** baseline (AD-026).
- Use Spring Boot dependency management/BOM for aligned dependency versions where suitable; avoid unreviewed dependency upgrades.
- Execute local and GitHub Actions backend build/test steps via the checked-in Maven Wrapper, pinning and verifying a compatible Maven version during implementation.
- Include test execution (JUnit and the Testcontainers/PostgreSQL integration tests from AD-022) in the appropriate Maven build/CI workflow.
- Keep generated build artifacts such as `target/` out of source control; retain human-reviewable build configuration.

**Rationale:** Maven provides predictable, conventional Spring Boot builds with minimal configuration overhead. The Maven Wrapper makes the build reproducible for contributors, CI, and AI-assisted development.

**Explicitly deferred:** Exact Maven/Wrapper version, Maven plugin and dependency versions, Java 25 JDK distribution, GitHub Actions pipeline details, and final deployment packaging. The Spring Boot minor release line is decided in AD-028.

### AD-028 — Spring Boot 4.2.x for the backend (Approved)

**Decision date:** 2026-12-07

**Decision:** Use the **Spring Boot 4.2.x stable release line** for the Phase 1 Java REST API, alongside the previously approved **Java 25 LTS** (AD-026) and **Maven** (AD-027). Do not select the older Spring Boot 4.1.x line as the initial framework baseline.

**Verified basis at decision time:**
- Spring officially announced Spring Boot **4.2.0** as a stable release on **2026-11-19**: https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now/
- Official Spring Boot 4.2 system requirements state that it requires Java 17 or newer and is compatible through Java 27, so **Java 25 is within the supported range**: https://docs.spring.io/spring-boot/system-requirements.html

**Guidelines:**
- Select and pin the latest suitable **stable 4.2.x patch release** at implementation time, after checking release notes, supported dependencies, and security updates.
- Use Spring Boot dependency management and official starter modules appropriate to the modular Spring Boot 4 framework; do not copy old Spring Boot 2/3 dependency names or configurations without verifying compatibility.
- Verify Spring Data JPA/Hibernate, Flyway, PostgreSQL JDBC, Jakarta validation, testing libraries/Testcontainers, and Maven plugins against the chosen Spring Boot patch before committing the build configuration.
- Do not use milestone, release-candidate, or snapshot Spring Boot versions for the deployed Phase 1 backend.
- Build and run tests under Java 25 via the Maven Wrapper; preserve the approved Layered Architecture and Package by Feature design.

**Rationale:** For a new portfolio project, the current stable Spring Boot feature line provides a modern, supported baseline and a direct opportunity to learn the newer Spring ecosystem without a planned immediate upgrade from an older line.

**Explicitly deferred:** Exact Spring Boot 4.2.x patch version, individual starter and library dependencies, Maven plugin versions, upgrade/pinning process, and platform-specific packaging.

### AD-029 — Dockerfile-based backend containerization (Approved)

**Decision date:** 2026-12-07

**Decision:** Package the Spring Boot backend as a **Docker image defined by a version-controlled Dockerfile**, rather than relying on Cloud Native Buildpacks (`spring-boot:build-image`) as the primary image construction method. Deploy that image to the approved Azure Container Apps service.

**Build and deployment flow:**

```text
Java 25 / Maven backend in backend/
        |
        | compile, test, package (Maven Wrapper)
        v
Spring Boot runnable JAR
        |
        | Dockerfile image build
        v
Container image in a registry
        |
        | GitHub Actions delivery
        v
Azure Container Apps
```

**Guidelines:**
- Keep the Dockerfile and any related container configuration in version control as part of the backend implementation.
- Use a supported, maintained Java 25 runtime base image, with versions/digests pinned and updated when needed.
- Package and run the approved Java 25 + Spring Boot 4.2.x application (AD-026/AD-028); build with Maven and Maven Wrapper (AD-027).
- Prefer a slim production runtime image without unnecessary build tools. A multistage Dockerfile is permitted where useful but is not required by this decision.
- Never embed database credentials, Resend API keys, or other secrets in image layers, Dockerfile source, or build arguments; inject protected runtime configuration through deployment settings.
- Build, test, and publish the image through the backend GitHub Actions CI/CD workflow; deploy to Azure Container Apps as an independently deployable monorepo component (AD-004).
- Ensure correct container port binding, startup readiness and health behavior in deployment configuration; the exact values are deferred to deployment design.
- Do not use Cloud Native Buildpacks as the Phase 1 default image-building workflow. Reevaluate only if a concrete need arises.

**Rationale:** An explicit Dockerfile makes the Java runtime and deployment artifact reviewable and demonstrates practical containerization knowledge. It also provides straightforward control of the production runtime image and Azure Container Apps packaging.

**Explicitly deferred:** Dockerfile stages, exact base-image vendor/tag/digest, container registry choice, image tagging/signing, exposed port, runtime user, resource limits, startup/liveness/readiness checks, CI/CD commands, and Azure deployment configuration.

### AD-030 — Azure Container Apps scale to zero for the backend (Approved)

**Decision date:** 2026-12-07

**Decision:** Configure the Spring Boot backend's Azure Container Apps workload to **scale down to zero replicas** when there is no qualifying demand, using `minReplicas = 0`, rather than retaining one continuously running replica by default. This is the Phase 1 **cost-prioritized** operating policy within the approved Azure for Students deployment.

**Operating model:**

```text
Visitor -> Next.js on Vercel
              |
              | cached public content when available (AD-016)
              v
       No backend call required
              |
              | on cache miss / eligible revalidation / contact submission
              v
       Azure Container Apps -> Spring Boot API
           (replicas may be 0 until scaling activates)
```

**Guidelines and limitations:**
- Use Azure Container Apps HTTP-based demand scaling or another verified suitable scale trigger, with `minReplicas = 0`; select `maxReplicas` and specific scaling rules during deployment setup.
- A zero-replica backend may incur **cold-start latency** on the first new API request. This is accepted initially, including possible contact-form delays, and must be tested with reasonable timeouts and user feedback.
- Reuse the approved server-side caching and time-based revalidation for public Next.js pages (AD-001, AD-016). When valid cached output is present, visitors may receive content without waking the Java backend.
- **Do not guarantee instantaneous page loads or 100% cached-page availability.** Cache misses, uncached localized/project-detail routes, revalidation behavior, deployment changes, and upstream failures can still require the Java API. Caching cannot eliminate contact-form write requests.
- Pre-render major localized public routes at build time as approved in AD-031; evaluate cache misses and newly added routes as part of implementation.
- Confirm actual scale-to-zero behavior and costs for the selected Azure Container Apps plan/configuration. Zero active replicas does not necessarily mean zero overall resource, networking, registry, logging, or database costs.
- If measured user experience suffers from cold starts, revisit the minimum replica count through a separately approved architecture decision.

**Rationale:** Traffic is expected to be low or intermittent for a personal portfolio. Using Vercel caching where possible while permitting Azure Container Apps to scale down reduces idle compute usage and prioritizes the student's constrained cloud budget.

**Explicitly deferred:** Exact HTTP scale triggers, idle/cooldown settings, max replica count, cold-start measurements, health checks, HTTP timeout and retry behavior, cost monitoring, and detailed pre-rendering configuration (see AD-031).

### AD-031 — Build-time pre-rendering of main localized pages with ISR (Approved)

**Decision date:** 2026-12-07

**Decision:** **Pre-render the primary public CareerLens pages at Next.js build time**, including the known **published Project Detail** routes for both English and Japanese, and use the previously approved **time-based ISR / compatible revalidation** approach (AD-016) to update their cached content after deployment. Do not rely solely on first-visitor server-side generation for initially known public routes.

**Expected flow:**

```text
Vercel / Next.js build
  └── fetch public content from Spring Boot API
        └── generate main /en and /ja pages and known published project detail pages
              └── deploy generated output to Vercel
                    └── serve cached pages; revalidate over time (AD-016)
```

**Guidelines:**
- Pre-render applicable public routes in `/en/...` and `/ja/...` for Home, About/Profile, Skills, Experience/Projects, and Project Detail pages with **known published project slugs**. Static Contact page UI may be pre-rendered; **Contact form submission** remains a dynamic, uncached Server Action (AD-017).
- Retrieve page data **server-side** through Spring Boot public APIs (AD-001), using the explicit locale query parameter (AD-013). Generate static parameters for known published slugs through an appropriate supported Next.js App Router mechanism.
- Apply revalidation to public content; ensure cache keys and generated routes distinguish both locale and project slug. Do not pre-render or publicly reveal unpublished projects.
- Account for **build-time availability** of the Azure-hosted API: Azure Container Apps may initially be at zero replicas (AD-030), so build requests must tolerate the configured cold start and API startup.
- A successfully built cache makes common pages less dependent on backend availability for routine requests, but **does not guarantee instantaneous rendering or availability** for unknown slugs, cache misses, invalidations, new deployments, or outages.
- A strategy for newly published slugs that were not present at the previous build (on-demand generation versus deployment) must be decided during detailed implementation; this decision covers pre-generation of **known** slugs only.
- Follow normal deployment safeguards so unexpectedly missing/invalid required build data does not silently result in publishing incomplete primary pages; define concrete failure handling in implementation.

**Rationale:** For a small, mostly static portfolio, build-time generation helps visitors receive fast page responses while the cost-prioritized Spring Boot container may be scaled to zero. ISR maintains freshness without requiring every visitor to wait for the Java API.

**Explicitly deferred:** Exact App Router rendering configuration, `generateStaticParams` details, behavior for new slugs, pre-rendering API timeouts, cache miss/stale fallback mechanics, revalidation intervals, deployment build error handling, and route-specific caching tests.

### AD-032 — Selectively reuse existing frontend components and preserve visual identity (Approved)

**Decision date:** 2026-12-07

**Decision:** Implement the CareerLens frontend in the approved `career-lens/frontend/` directory, **selectively migrating and adapting reusable components** from the existing `Portfolio-Next.js` project, rather than importing the old codebase wholesale or rebuilding all UI components needlessly. Preserve and improve the original portfolio's **visual style, suitable animations, interactions, and responsive behavior** as required by the approved Phase 1 requirements (v1.0.0, Section 2). Reuse appropriate existing public content as well.

**Guidelines:**
- Inspect the existing frontend before selecting components; reuse components, styles, assets, and interaction patterns when they remain suitable for the new CareerLens goals and requirements.
- Adapt selected components to the approved Next.js/TypeScript architecture, App Router, locale-specific routes, server data fetching, ISR, Server Actions, accessibility, and responsive behavior. Refactor where required rather than preserving incompatible or obsolete implementation details.
- Build new components where the new functionality genuinely requires them; do not copy unused dependencies, stale configuration, or the full original application without review.
- Preserve the recognizable visual identity while improving readability, employer-oriented information architecture, and navigation, and avoiding unnecessary visual decoration.
- Migrate and revise relevant public profile, skills, projects, links, screenshots, and other content for the approved database-backed English/Japanese content model. Store suitable static images in the new Next.js `public/` directory.
- Keep this decision scoped to the migration approach; **no source files or content have been migrated yet** and exact component selection is not approved by implication.

**Rationale:** Selective reuse minimizes unnecessary reimplementation and preserves the existing design as required, while making room for the new architecture and features without inheriting obsolete or irrelevant code.

**Requirements consistency:** This decision **implements the existing approved requirements**, especially the original Section 2 visual design and migration principles. It does **not** amend the Phase 1 requirements document or supersede any requirement.

**Explicitly deferred:** Inventory of reusable components and design assets; detailed adaptation plans, package compatibility checks, and exact file migration steps during incremental implementation.

### AD-033 — URI-path versioning for the public REST API (Approved)

**Decision date:** 2026-12-07

**Decision:** Prefix the Spring Boot public REST API paths with **`/api/v1/`**. This applies to public read endpoints for the portfolio and the Contact submission endpoint, establishing a visible **v1** API contract for the Phase 1 application.

**Illustrative endpoint layout:**

```http
GET  /api/v1/profile?lang=en
GET  /api/v1/skills?lang=en
GET  /api/v1/projects?lang=en
GET  /api/v1/projects/{slug}?lang=en
POST /api/v1/contact
```

These illustrate the agreed URI version prefix and existing resource-based API direction (AD-014); final exact endpoint names, method-specific DTO schemas, request and response examples, validation constraints, and error mappings remain subject to API contract design.

**Guidelines:**
- Define HTTP endpoint mappings under the `/api/v1` base path in the Spring Boot controllers. The Next.js backend integration calls those same versioned paths.
- Apply the same version prefix to both supported localized reads and the public Contact submission path; Contact itself does not require the `lang` query parameter unless separately agreed.
- Preserve the strict required `lang=en|ja` query parameter for localized reads (AD-025); versioning does not change language selection.
- Version the API routes independently of public website paths (e.g. `/en/projects/{slug}` and `/ja/projects/{slug}` remain unchanged).
- Maintain consistent HTTP status and error handling (AD-009/AD-010); do not use response-envelope versioning as a substitute for the URI prefix.
- Consider a new major URI version (e.g. `/api/v2/`) only for a future incompatible contract change. Supporting parallel major versions is an option, not a Phase 1 requirement; do not implement unused `v2` routes.

**Rationale:** An explicit version prefix clarifies the API contract for clients and provides a straightforward path to evolve incompatible contracts without immediately breaking existing client URLs.

**Explicitly deferred:** Final resource endpoint contracts/DTOs, detailed validation mappings, optional API documentation tooling, and any actual future version migration policy.

### AD-034 — Dedicated translation tables for project images and links (Approved)

**Decision date:** 2026-12-07

**Decision:** Store localized **ProjectImage** accessibility/description text and **ProjectLink** display labels in their own dedicated translation tables, consistent with the previously approved translation-table pattern for Profile and Project content. Do **not** add separate `_en` and `_ja` text columns to the base image or link table.

**Conceptual physical-table layout:**

```text
ProjectImage
  id / project_id / image_path / display_order
    └── ProjectImageTranslation
          image_id + language (composite primary key)
          alt_text
          caption

ProjectLink
  id / project_id / url / link_type / display_order
    └── ProjectLinkTranslation
          link_id + language (composite primary key)
          label
```

**Guidelines:**
- Keep `image_path`, `url`, `link_type`, `display_order`, and relationships language-independent in their parent entities; put `alt_text`, `caption` and link `label` into their corresponding translation entities.
- Use supported Phase 1 language codes `en` and `ja` with a **(parent ID, language)** composite primary key and appropriate foreign keys, following AD-020. The final SQL table and Java field names are subject to implementation.
- Return only text for the requested language from the public API (AD-011/AD-013). A missing Japanese translation may follow the approved **English fallback with gap detection** (AD-015); missing English source text must not be hidden.
- For Phase 1, complete the required English and Japanese content in seed data and verify translation coverage; composite keys enforce uniqueness but not existence of both languages.
- Ensure accessible image alt text is present and semantically appropriate for meaningful images. Decorative images may use an intentionally empty alt string when suitable; caption is optional where the design permits. Exact nullability and accessibility semantics will be detailed when implementing the schema and UI.
- This physical-model refinement is consistent with the requirements' conceptual fields `ProjectImage.alt_text`, `ProjectImage.caption`, and `ProjectLink.label`: they remain part of the public domain model but are physically stored in localized child rows. **Do not modify the approved Phase 1 requirements** to record this design choice.

**Rationale:** Dedicated translation entities maintain one consistent schema design for localized content and avoid hardcoded language-specific column sets across different public-facing data types.

**Explicitly deferred:** Exact DDL, null/empty caption rules, JPA mappings, seed data, localized link-label conventions, and final DTO contracts.

### AD-035 — Separate project summary and project detail response DTOs (Approved)

**Decision date:** 2026-12-07

**Decision:** Expose **distinct public response DTOs** for a project collection/list and a single Project Detail resource. The project list response contains only the data needed to render and filter project summaries; long-form Markdown/detail sections are retrieved using the separate detail endpoint. Do not return all long-form project content within the project list.

**Illustrative endpoints:**

```http
GET /api/v1/projects?lang=en           -> JSON array of ProjectSummaryResponse
GET /api/v1/projects/{slug}?lang=en    -> ProjectDetailResponse JSON object
```

**Guidelines:**
- Use a purpose-built `ProjectSummaryResponse` (or clearly equivalent name) for each published list item, including the identifiers/slug, localized title and summary, classification, normalized period/precision, and the lightweight presentation metadata needed by cards and client-side filtering.
- Use a purpose-built `ProjectDetailResponse` (or equivalent) with the full localized Project Detail content specified in Phase 1 requirements, including role, overview, architecture, development process, challenges, solutions, results and applicable images, links and technologies/skills.
- The detail endpoint may repeat summary fields where necessary for a complete self-contained detail page; it should not require the browser to obtain the list just to render a detail resource.
- Continue to exclude unpublished projects from all public list/detail responses. Continue to request only one language per response (AD-011/AD-013/AD-025), with the approved translation fallback behavior (AD-015).
- Preserve the previously approved **client-side single-select parent/subcategory filtering** of the fetched published project list (AD-002). Project detail lookup is by shared slug (AD-012).
- Do not expose JPA entities directly; map persistence entities to API DTOs at the backend boundary, consistent with AD-005/AD-009. Use unwrapped resource JSON and the established `/api/v1/` prefix (AD-009/AD-033).
- Exact field types, required/optional fields, fallback language metadata, sorting tie-breakers and list pagination are not fixed by this decision and will be resolved in the API contract during implementation.

**Rationale:** Lightweight list DTOs reduce unnecessary network transfer and rendering work when displaying and filtering many project cards, while full detail DTOs remain expressive and self-contained for project detail pages.

**Explicitly deferred:** Final JSON schema, collection pagination decision, concrete response DTO class names, metadata for locale fallback, field nullability and project image/link representation.

### AD-036 — Run Flyway automatically at Spring Boot startup (Approved; revisitable)

**Decision date:** 2026-12-07

**Decision:** For the initial Phase 1 implementation, **run Flyway's database schema migrations automatically during Spring Boot application startup**, rather than running them in a separate pre-deployment GitHub Actions step. This is a pragmatic, simplicity-first choice; migrating to a dedicated CI/CD migration job later is explicitly allowed with a separately reviewed design update.

**Startup flow:**

```text
Spring Boot application startup
  -> Flyway checks schema history and applies pending versioned SQL migrations
  -> Hibernate/JPA validates mappings against the migrated schema (ddl-auto=validate)
  -> Application becomes available for HTTP requests
```

**Guidelines:**
- Keep all schema changes in version-controlled Flyway SQL migrations under the previously approved `backend/src/main/resources/db/migration/` path (AD-007). Never depend on Hibernate `ddl-auto=update` for production schema changes.
- For Phase 1, configure Spring Boot to integrate Flyway into application startup with the compatible Spring Boot 4.2.x / Flyway dependencies. Verify the actual runtime startup order in integration tests.
- The database identity used for automatic migration must have the needed DDL privileges. Treat these elevated privileges as a known security/operations tradeoff and scope them to what is needed; do not embed credentials in source or Docker images.
- Make migrations forward-compatible with the previous deployed code when deployment overlap or rollback is possible. Test migrations against PostgreSQL via the approved Testcontainers integration-test approach (AD-022), and back up real data before potentially destructive operations.
- Account for Azure Container Apps **Scale to Zero** (AD-030): migrations may be checked when a container cold-starts, which can add startup latency; regular cold starts must not cause repeated application of already executed versioned migrations.
- Do not use app restarts as a general-purpose data seeding mechanism. Keep controlled, idempotent seed operations separate in accordance with AD-021.
- If switching to pre-deployment CI/CD migrations, first configure a secure CI/CD DB connection and migration credentials, then disable application-managed Flyway for that deployment environment (for example `spring.flyway.enabled=false`) and verify Hibernate still validates the migrated schema. Confirm no release depends on both jobs competing to apply migrations.
- Record any later switch as a new approved design decision; changing the migration *runner* does not require changing the applied SQL migration history, but existing applied migrations and schema changes must not be rewritten casually.

**Rationale:** Automatic startup migrations minimize CI/CD orchestration and developer setup for a small Phase 1 portfolio while preserving a straightforward path to separate migration credentials and lifecycle as deployment complexity grows.

**Explicitly deferred:** Production migration privileges/configuration, environment separation, rollback and backup procedures, scale-out concurrency behavior, database connection pooling, exact Flyway version and provider modules, and migration-step CI integration if/when switching strategies.

### AD-037 — Return the complete published project list without pagination (Approved)

**Decision date:** 2026-12-07

**Decision:** For Phase 1, return **all published projects in a single list response** from the localized REST collection endpoint `GET /api/v1/projects?lang=en|ja`. Do **not** implement page-number, page-size, cursor-based pagination, or incremental page-loading as part of the initial public Projects API.

**Example request and response shape:**

```http
GET /api/v1/projects?lang=en
```

```json
[
  { "slug": "career-lens", "title": "CareerLens", "summary": "..." },
  { "slug": "other-project", "title": "Other project", "summary": "..." }
]
```

The example is illustrative, not the final DTO field schema.

**Guidelines:**
- Fetch all published project summaries in one server-to-server request from Next.js to Spring Boot; use lightweight `ProjectSummaryResponse` objects, **not** Project Detail/long-form Markdown (AD-035).
- Return a **plain JSON array**, consistent with unwrapped API responses (AD-009). An empty published collection yields `200 OK` with `[]`.
- Exclude unpublished projects; apply the approved category-first and chronological ordering at the backend data-source layer, and include stable tie-breaking behavior when the final query is implemented.
- Preserve the approved **browser-side** parent-category/subcategory filtering over the already-fetched complete list (AD-002). Filter changes must not require additional API calls.
- Continue strict `lang=en|ja` input validation (AD-025), requested-locale DTOs (AD-011), and translation fallback behavior (AD-015).
- No pagination UI, pagination parameters, `totalPages`, cursors, or artificial result limits are needed for Phase 1. Revisit only if project volume/performance justifies it; such a change must account for the already-approved browser-side filtering semantics.

**Rationale:** An individual portfolio is expected to contain a manageable number of entries. One lightweight response minimizes unnecessary API machinery and fits the existing client-side filtering requirement.

**Explicitly deferred:** Final summary DTO fields, exact ordering tie-breakers, maximum practical list size/response-size monitoring, and any future pagination design.

### AD-038 — Complete implementation-critical basic design before AI-assisted coding (Approved)

**Decision date:** 2026-12-07

**Decision:** Finish and review the **implementation-critical Phase 1 basic design** before starting AI-agent implementation, instead of treating basic design as complete and resolving essential architecture contracts ad hoc during coding. This is a **planning and approval-gate decision**, not approval of any currently deferred technical choices. The overall design document remains **Draft** until the project owner approves the completed basic design.

**Priority before starting implementation:**
1. **Database physical design:** model the Phase 1 entities, translation/junction/image/link tables, keys, foreign keys, constraints, indexes, date precision and publication rules sufficiently for initial Flyway migrations.
2. **REST API contract:** finalize public endpoint paths, request/response field definitions for profile, skills, project list/detail and contact; invalid input, translation fallback signaling, 404/400 and RFC 9457 error mapping, and published-only behavior.
3. **Contact delivery and abuse controls:** define the Next.js Server Action to Java API contract, input validation, honeypot, rate-limit strategy/identity, secure delivery and error behavior.
4. **Build, deployment and operational essentials:** minimum viable version pinning/CI checks, secrets strategy, Azure scale-to-zero and startup compatibility, and Next.js pre-rendering/ISR cache-error behavior.
5. **Verification:** specify the core unit/integration/contract tests and an initial implementation sequence with reviewable PR-sized increments.

**Working agreement:**
- Consolidate open questions into **coherent design deliverables** rather than prolonging decisions about every low-level setting. Propose sensible implementation defaults for minor details, clearly marking anything not yet approved.
- Review unresolved **material tradeoffs** with the project owner, one focused decision at a time. Do not silently change approved requirements (v1.0.0) or reinterpret an implementation preference as authorization to change scope.
- Complete and present an explicit readiness checklist before marking basic design Approved or asking the coding agent to begin the first implementation feature.
- Exact patch versions, naming choices, library microconfigurations and other non-critical knobs may be selected during implementation **when doing so does not contradict any approved requirement or architecture decision**.
- Once the project owner approves the completed basic design, proceed to small, tested, reviewable implementation steps as required by the existing project working agreement.

**Rationale:** Completing the shared data model and integration contracts up front reduces costly divergence among Next.js, Spring Boot and PostgreSQL while keeping minor coding choices out of the basic-design approval process.

**Explicitly deferred:** The technical results and exact settings within the priority areas above; AD-038 authorizes the sequence and approval threshold only.

### AD-039 — Codex implementation and GitHub Copilot PR review workflow (Approved)

**Decision date:** 2026-12-07

**Decision:** Adopt a repository-wide **Issue → dedicated working branch → Codex implementation → pull request → GitHub Actions checks and automated GitHub Copilot review → human owner merge** workflow for the future CareerLens implementation. The coding agent is **Codex**, Copilot is an **advisory independent code reviewer**, and the repository owner retains final merge authority.

**Authoritative workflow files:**
- `docs/development/workflow.md`: full issue/branch/PR/review/merge procedure and repository-settings checklist.
- `AGENTS.md`: standing project instructions for Codex and other code agents.
- `.github/copilot-instructions.md`: repository-specific PR code review standards.
- `.github/pull_request_template.md`: small-PR checklist and verification evidence.

**Required policy:**
1. Organize work in small, Issue-scoped increments with acceptance criteria and applicable requirement/design references. Prefer one feature or fix per PR.
2. **Always create a working branch from current `main`** for code, infrastructure or documentation changes. Never directly push implementation to `main`; submit a PR instead. Use practical names such as `feat/<issue>-name`, `fix/<issue>-name`, `docs/<issue>-name`.
3. Codex may implement, test, commit and prepare a PR within an authorized task. It must not merge or enable auto-merge without explicit permission.
4. Configure GitHub Copilot to **automatically review new PRs**, and enable **Review new pushes** so that additional commits trigger another review, subject to repository/account capabilities and usage entitlement. Resolve or explain feedback; AI review is advisory and does not replace human judgment.
5. Configure GitHub Actions automated verification appropriate to the changed part of the monorepo. The backend uses Maven Wrapper, JUnit 5 and PostgreSQL/Testcontainers integration tests; the frontend uses its approved lint/typecheck/test/build checks. Failures must be resolved before merge.
6. Apply a GitHub **branch ruleset/protection rule** to `main` requiring PRs and appropriate passing CI checks (once available), and restrict direct pushes/bypasses. Rules and status checks require actual GitHub settings and workflow configuration.
7. The **owner explicitly reviews and decides all merges**; prefer squash-merging small feature PRs. Do not configure mandatory third-party human approvals in a way that blocks a sole owner from merging their own PRs.
8. Never silently change approved requirements, add unnecessary dependencies, commit secrets, remove tests, or broaden feature scope. PRs must explain changes, tests performed, how to verify, and relevant risks.
9. Respect AD-038: **no feature implementation begins until the implementation-critical basic design is completed, reviewed and approved, and an implementation task is explicitly authorized**.

**Distinguish policy from activation:** This AD approves the **desired workflow**, not a claim that branch protection, Copilot automatic review, CI workflows, check requirements or the Codex environment have already been configured. These must be configured and verified separately before relying on them as enforced controls. Instructions files alone do not enable GitHub settings.

**Rationale:** An auditable, human-gated PR lifecycle allows Codex to accelerate implementation while Copilot identifies issues, CI verifies behavior and the owner retains the design and quality decisions. The rules reinforce the previously approved requirements' incremental development guidelines.

**Requirements consistency:** These are implementation-process details consistent with approved Phase 1 requirements v1.0.0, especially Section 18. The requirements file remains unchanged.

**Explicitly deferred:** Exact CI workflow YAML and stable job names, actual branch ruleset configuration and verification, Copilot entitlement and automatic review activation, Codex environment/authorization setup, and issue/branch/PR automation beyond the agreed process.

## 4. Open Basic-design Topics

- Concrete build-time pre-rendering and ISR/data-cache implementation, new-slug behavior, exact revalidation intervals, and stale-data/error behavior.
- Concrete Markdown renderer library, safe-link handling, and formatting details.
- Contact-form Server Action and backend endpoint details, trusted-proxy handling, and rate-limit configuration.
- Detailed Java naming conventions, JDK distribution, Spring Boot 4.2.x patch/dependency/Maven versions, exception/transaction conventions, and CI execution/check configuration plus GitHub branch ruleset/Copilot auto-review activation (AD-039).
- Remaining database physical schema (including image/link translation mappings, junction keys, date/precision and classification constraints, and indexes); startup Flyway configuration, seed script details, and migration safety procedures.
- Final REST API endpoint names/contracts under the approved `/api/v1/` prefix, language parameter validation implementation, fallback metadata and completeness checks, slug URL/API details, concrete summary/detail DTO field schemas, stable collection ordering, and detailed Problem Details mappings (project list pagination excluded by AD-037).
- Azure Container Apps scale-to-zero trigger/limits, availability, monitoring, and Dockerfile/registry/deployment configuration.

## 5. Change Policy

Record each newly approved design choice in this document (or a linked design document), including its rationale. Do not treat an undecided item as approved. Keep implementation work scoped to small, reviewable changes with tests.
