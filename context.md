# CV context: Kaaj – The Job (web app + Android app)

> **What this file is for:** source material for a resume / CV builder. It describes two projects built on one product:
> a **team web app** (university group project) and a **solo Android app**. Facts were checked against the Git history, the code,
> the test files and the project documents on **1 December 2026**.
> **Read "Accuracy notes" (the last section) before writing any claim.**

---

## Candidate

| | |
|---|---|
| Name | Ahsan Habib |
| University | BRAC University, Bangladesh |
| GitHub | https://github.com/ahsanauddry027 |
| Portfolio | https://ahsanauddry027.github.io/AhsanHabib_portfolio_2026/ |

## The product (shared by both projects)

**Kaaj – The Job** (কাজ, "work") is a **Bangla-first job platform for Bangladesh** that connects blue-collar and first-time workers
with **verified employers**. Its three promises: *verified work nearby, wages always shown, job seekers never pay.*

- **Three roles:** job seeker, employer, admin.
- **One backend, two front ends:** a Spring Boot REST API (`/api/v1`) serves both the React web app and the Android app, with the same
  session cookie, CSRF protection and JSON.
- **Bilingual:** Bangla by default, English second. Bangla digits are supported, and search understands Bangla, Banglish (Bangla
  written in Latin letters) and English.

---

## Project 1: Kaaj web platform (team project)

### At a glance

| Field | Value |
|---|---|
| Project title | Kaaj – The Job: Bangla-first job platform (web) |
| Context | CSE471 System Analysis and Design, BRAC University, Fall 2026, Group 08 |
| Team | 3 students. The candidate is **Member-3** |
| Dates | October–December 2026 (own build 11–19 Nov 2026; first feature merged into the team codebase 29 Nov 2026) |
| Candidate's role | Full-stack developer: owner of 4 of the project's 12 features, plus shared infrastructure |
| Team repository | https://github.com/Aliimran402/Kaaj (public) |
| Candidate's full build | https://github.com/ahsanauddry027/Kaaj-The-Job-Web-and-Mobile-App |

### Tech stack

- **Backend:** Java 25, Spring Boot 4.1, Spring Modulith (modular monolith), Spring Security 7 (session + CSRF), Spring Data JPA,
  JdbcClient, Flyway, springdoc OpenAPI / Swagger UI, Apache Tika (file type detection), JUnit + MockMvc, Testcontainers
- **Database:** PostgreSQL (18 in the team repo, with PostGIS and pgvector in Docker; 14+ in the candidate's build), `pg_trgm` fuzzy search
- **Frontend:** React 19, TypeScript 7, Vite 8, Tailwind CSS 4, React Router, TanStack Query, React Hook Form + Zod, i18next (bn/en),
  Leaflet + OpenStreetMap, Vitest + Testing Library, oxlint
- **AI:** Google Gemini 2.5 Flash, then Groq as a fallback, both through their OpenAI-compatible chat APIs with Spring `RestClient`.
  The AI is optional, and the app falls back to rules and templates when there is no key.
- **Tooling:** Docker Compose, Maven wrapper, Postman (a 53-request collection), Git feature branches and pull requests

### The candidate's four features

**1. M1-3 · Employer profile and verification: merged into the team codebase (PR #2)**
- Employers create a business profile (business type, address with a **map pin**, contact person, Bangladeshi mobile number) and upload
  a **trade licence or national ID** (PDF, JPG or PNG).
- Admins work through a **verification queue**: they preview the document inline, then approve it, or reject it with a reason
  (ready-made reasons are offered). Approved employers get a **"Verified" badge** on their job posts.
- Status flow: `UNVERIFIED → PENDING → VERIFIED / REJECTED`. Changing the business name or document after approval sends the profile
  back for review, and a rejected employer can fix it and resubmit.
- Size: 76 files changed (+4,259 / −37 lines), 9 REST endpoints, 28 new backend tests, web tests raised from 41 to 69.

**2. M1-4 · Post and manage jobs: built in the candidate's repo, team PR pending**
- A 4-step job form (details → wage and hours → location → requirements). The **wage range is required**, Bangla digits are
  accepted, and a live preview card shows the post.
- Job lifecycle: draft, in review, published, paused, closed, blocked; employers can repost. Posts **auto-expire 30 days** after
  first publication (an hourly scheduled job).
- An unverified employer's post waits as a draft and is **submitted automatically once the employer is verified**.
- Employer dashboard with posts per status; My Jobs page with filters, search and an actions menu. Job creation takes an
  **Idempotency-Key**.

**3. M2-4 · Scam screening and moderation: built in the candidate's repo, team PR pending**
- Every submitted job post is screened **before it goes live**, in **Bangla, Banglish and English** (text is NFC-normalised and
  Bangla digits are handled):
  - posts that ask job seekers for money (registration fees, deposits, bKash payment before joining) are **blocked**;
  - phone numbers, "WhatsApp only", easy-money promises, or an overseas job without a recruiting licence are **held for review**;
  - an optional LLM check can add a review flag, but it **never publishes a post on its own**.
- Signed-in users can **report** posts (one report per post, 10 a day); **3 reports hide a post** until an admin decides.
- **Moderation queue** for admins: suspicious phrases are highlighted (without splitting a Bangla letter from its vowel sign), shown
  alongside the rule and AI findings and the reports. Admins remove the post, **suspend the employer** (whose session ends on their
  next request), or dismiss. A note is required, and every decision goes to the audit log.
- Employers can see **why** their post is in review or blocked.

**4. M3-4 · AI job-post assistant: built in the candidate's repo, team PR pending**
- "Write it for me": an employer types one informal sentence, for example
  `2 jon pickup driver lagbe, Tongi, beton 16-20 hajar, sokal 8ta theke sondha 6ta`
  ("need 2 pickup drivers, Tongi, wage 16–20 thousand, 8 am to 6 pm").
- The assistant returns a **title and description in both Bangla and English** and extracts the openings (2), monthly wage
  (Tk 16,000–20,000), hours (08:00–18:00) and place (Tongi). It also asks about missing details (overtime, weekly holiday, licence
  type) and flags red flags with the **same scam rules** used in screening.
- It works **without an AI key** (rule-based sentence parsing and templates); with a free Gemini or Groq key it uses the LLM.
- Safeguards: **phone numbers are stripped before any text is sent to an AI**, there is a limit of 20 drafts per employer per day,
  and nothing is saved until the employer publishes.

### Shared infrastructure the candidate contributed

**In the team codebase (merged with M1-3) and reused by both teammates' features:**
- **Safe file storage** (`FileStore`): file type detected from the bytes rather than the name, 3 MB limit, images **re-encoded to
  strip hidden metadata such as GPS**, images over 40 megapixels refused. Reused for seeker photos and for licence and certificate uploads.
- **Cursor pagination** (`Cursor`, `CursorPage`), reused in every admin queue.
- **Audit log** and a user directory, reused for the document-review decisions.
- **Error helpers** (404 / 409 / 413) returned as bilingual RFC 9457 `ProblemDetail`, used by every module.
- **Testcontainers harness** (`TestDatabase`): end-to-end tests against a real PostgreSQL 18 built from the project's Dockerfile,
  reused by both teammates' flow tests.
- **Architecture tests** that fail the build when a rule is broken: `ModularityTests` (module boundaries), `MvcLayersTest`
  (controllers never touch the database) and `architecture.test.ts` (web pages never call the server directly).
- **Reusable web components:** `FileUpload` (file or camera), `MapPicker` (Leaflet with "use my location") and the verification badges.

**In the candidate's own full build:** the Spring Boot project skeleton, roles and session sign-in, CSRF, the first admin account,
bilingual API messages, occupation and skill search (Bangla/Banglish/English), and the web layout, components and translations.

### Engineering highlights (interview talking points)

- **Rules enforced in the database itself:** PostgreSQL `CHECK` constraints mean a verified employer row must name the approving
  admin and a rejected row must carry a reason, even when SQL is written by hand.
- **Atomic admin decisions:** each decision locks the row and writes the audit log in the same transaction.
- **Modular monolith for a 3-person team:** Spring Modulith modules with `internal` packages, boundaries checked by tests, and
  per-feature Flyway migration number ranges so teammates never collide.
- **API design:** everything under `/api/v1`, cursor paging, `Idempotency-Key` on creates, UUIDv7 IDs, and errors in the request's
  language (`Accept-Language: bn|en`).
- **Privacy by design:** the employer summary that job posts read has no phone or email; only admins can open identity documents; GPS
  metadata is stripped from uploads.
- **Mobile-first web:** every page works at 360 px wide with touch targets of at least 44 px. Every UI string exists in both
  languages, and a missing English key fails the TypeScript type check.

### Verified results

- **Team codebase, 30 Nov 2026, with all three Module 1 features merged:** 100 backend tests pass, including 18 Testcontainers flow
  tests (`KaajApplicationTests`, which needs the live dev database, was not run). All 101 web tests pass, along with lint, the type
  check and the production build.
- **Candidate's full build (web):** the production build and Vitest suite (9 test files) pass; every page was clicked through against
  a mock API, with 33 screenshots captured.

### Resume bullets: web project

*Merged and verified:*
- Delivered employer verification for a Bangla-first job platform (Spring Boot 4, React 19, PostgreSQL): business profiles with a
  map pin, licence/NID upload, an admin review queue and a "Verified" badge, merged into a 3-person team codebase with 28 new backend
  and 28 new web tests.
- Enforced verification rules at the database level with PostgreSQL CHECK constraints, and made each admin decision atomic (row lock
  plus audit log in one transaction).
- Built shared infrastructure adopted by both teammates' features: secure file storage (byte-level type detection, GPS-stripping
  image re-encoding), cursor pagination, audit logging and a Testcontainers test harness.
- Kept a multi-developer codebase modular by enforcing Spring Modulith boundaries and MVC layering with automated backend and
  frontend architecture tests.

*Built in own repository (team integration pending; see Accuracy notes):*
- Built multilingual scam screening for job posts (Bangla, Banglish, English): rules block posts that ask workers for fees, hold
  suspicious ones for review, and add an optional LLM check (Gemini/Groq). Paired with a moderation queue that highlights red flags
  and supports post removal and employer suspension.
- Built an AI job-post assistant that turns one informal Banglish sentence into a bilingual job post, extracting wage, hours,
  openings and location. It falls back to templates without an API key and strips phone numbers before any AI call.
- Implemented the full job-post lifecycle: a 4-step form with a required wage range, draft/review/publish/pause/close/repost states,
  automatic 30-day expiry and idempotent creation.

---

## Project 2: Kaaj Android app (solo project)

### At a glance

| Field | Value |
|---|---|
| Project title | Kaaj – The Job: Android app |
| Context | Kotlin / Android course project, BRAC University, Fall 2026 |
| Team | **Solo**: the candidate is the only developer |
| Dates | November–December 2026. Milestone 1 (ERD + wireframe) submitted; Milestone 2 due 5 Dec 2026; Final due 12 Dec 2026 |
| Candidate's role | Sole developer: Android app, the backend extensions it needs, diagrams and documentation |
| Repository | https://github.com/ahsanauddry027/Kaaj-The-Job-Web-and-Mobile-App (`android/` folder) |

### Tech stack

Kotlin 2.4 · Jetpack Compose + Material 3 · Navigation Compose (type-safe `@Serializable` routes) · ViewModel + Kotlin coroutines ·
Retrofit 3 + kotlinx.serialization · OkHttp 4 (custom interceptors, MockWebServer) · osmdroid (OpenStreetMap, no API key) ·
Android `PdfRenderer` · AppCompat per-app language · Android Gradle Plugin 9.4, compileSdk 37, minSdk 26 · JUnit 4.
Backend: the same Spring Boot 4.1 / Java 25 / PostgreSQL API as the web app.

### What the app does, by role

- **Everyone:** sign in and register; Settings with the server address, language switch (বাংলা / English) and sign-out.
- **Employer:** dashboard; business profile with an osmdroid map pin and document upload (camera, gallery or PDF); the 4-step job
  form; My Jobs with filters and actions; job details; **applicants ranked by match score**, with reasons and gaps; shortlist,
  interview, hire or decline.
- **Admin:** verification queue with counts; employer review with the document rendered in the app (`PdfRenderer` / `BitmapFactory`);
  approve, or reject with a reason.
- **Job seeker:** a bottom-bar app with **Find jobs** (keyword; distance from current location or home; wage, type and shift filters;
  sort by newest, nearest or best wage; pull to refresh), **Saved**, **Applications** (status timeline, withdraw) and **Profile**
  (completeness meter, home location); a job page with one-tap apply.
- About **18 screens** across three roles; 38 Kotlin source files.

### Backend features built for the Android app (solo work)

- **Job search:** spelling-tolerant keyword search across Bangla, Banglish and English (`pg_trgm`), distance filtering with
  **Haversine in SQL**, wage, type and shift filters, three sort orders, cursor paging.
- **Saved jobs**, **one-tap apply** with an `Idempotency-Key`, an **application timeline** (applied → viewed → shortlisted →
  interview → hired / declined) and withdraw.
- **Rule-based applicant match score** (0–1), weighted: occupation 0.35, skills 0.25, experience 0.15, required documents 0.15,
  distance 0.10. Each applicant comes with reasons and gaps.
- **Privacy defaults:** a seeker's phone number is shown to an employer only after shortlisting, and home locations are rounded to
  about 500 m.
- New `seeker` and `application` modules with Flyway migrations V150 and V160.

### Engineering highlights (interview talking points)

- **Browser-style security on a phone:** the app uses the same session cookie + CSRF scheme as the web app. A persistent OkHttp
  `CookieJar` keeps the session, and a `CsrfInterceptor` copies the token into a header on every write, fetching a token first if
  needed and retrying once after a 403. A 401 returns the user to sign-in.
- **Simple, explainable architecture:** a single activity, Compose screens backed by ViewModels, repositories over Retrofit, and a
  hand-written dependency container (no DI library).
- **Testable domain layer:** form rules, validation and formatting (Bangla digits, lakh grouping, taka) live in plain Kotlin with
  unit tests; the HTTP layer is tested against MockWebServer (22 unit tests).
- **Real-world uploads:** picked photos are rotated upright and shrunk below 3 MB on the device before upload.
- **Full localisation:** 302 strings in each of English and Bangla, with the language switched in the app.
- **Works on an emulator or a real phone:** a configurable server address (`10.0.2.2` on the emulator, LAN IP on a phone) and
  cleartext HTTP allowed in debug builds only.

### Resume bullets: Android project

- Built a solo Android app in Kotlin and Jetpack Compose (Material 3) for a Bangla-first job platform, covering job seekers,
  employers and admins across ~18 screens on a shared Spring Boot REST API.
- Implemented session-cookie + CSRF authentication on Android with OkHttp interceptors (persistent cookie jar, automatic token fetch,
  retry on 403, session-expiry handling), reusing the web app's security model.
- Extended the backend for mobile job seekers: spelling-tolerant multilingual job search with distance filtering (pg_trgm and
  Haversine SQL), saved jobs, idempotent one-tap apply and an application timeline.
- Designed a rule-based applicant match score (occupation, skills, experience, documents, distance) that explains its reasons and
  gaps to employers, with privacy defaults that hide seekers' phone numbers until they are shortlisted.
- Delivered full Bangla/English localisation (300+ strings per language) with in-app language switching, plus an OpenStreetMap
  location picker and on-device document rendering (camera, gallery, PDF).

---

## Supporting work (optional CV material)

- **Documentation:** step-by-step Windows setup guides (Docker, 24 pages; pgAdmin, 25 pages; daily start-up, 8 pages) and seven
  project guides (one backend for two apps, GitHub milestone workflow, business model, running everything, files per module, MVC
  architecture, pushing two apps separately).
- **Product thinking:** a business model guide covering a Business Model Canvas, customer segments, pricing, unit economics,
  go-to-market, KPIs and risks.
- **Design artefacts:** database ERD and Android wireframe (draw.io, Milestone 1), and an as-built schema diagram (15 tables).
- **Team workflow:** feature branches and pull requests on a shared GitHub repository; a Postman collection of 53 API requests.

## Skills and keywords (for ATS matching)

**Languages:** Java, Kotlin, TypeScript, SQL
**Backend:** Spring Boot, Spring Security, Spring Data JPA, Spring Modulith, REST API design, Flyway, OpenAPI/Swagger, JUnit,
MockMvc, Testcontainers
**Frontend:** React, Vite, Tailwind CSS, TanStack Query, React Hook Form, Zod, i18next, Leaflet, Vitest, Testing Library
**Android:** Jetpack Compose, Material 3, Navigation Compose, ViewModel, Kotlin coroutines, Retrofit, OkHttp, kotlinx.serialization,
osmdroid
**Data:** PostgreSQL, pg_trgm fuzzy search, Haversine distance queries, schema design, CHECK constraints, transactions, database migrations
**AI:** LLM integration (Google Gemini, Groq), prompt-based extraction with rule-based fallbacks
**Practices:** modular monolith, MVC, architecture tests, CSRF/session security, idempotency, cursor pagination,
internationalisation (Bangla/English), privacy by design, Docker Compose, Git/GitHub pull requests, technical writing

---

## Accuracy notes (read before writing claims)

1. **What is merged vs. built.** Only **M1-3 (employer verification)** is merged into the team codebase and covered by the full test
   run. **M1-4, M2-4 and M3-4** are built in the candidate's own repository: the web app passes its build and tests against a **mock
   API**, but the team pull requests are still to come. In that repository, the backend tests had not yet been run at the last
   recorded check (18 Nov 2026).
2. **Android status.** At the last recorded check, every planned screen was written but the app **had not yet been compiled or run
   on a device**, and there is no build output on the development PC as of 1 Dec 2026. Do not claim "tested on devices",
   "published", "Play Store" or an APK until this changes. Update this note once the app has been built and run.
3. **AI-assisted development.** Most of the code, tests and documentation in both projects were generated with an AI coding
   assistant (Claude, by Anthropic). This is declared publicly in the repository's `Doc/AI_Declaration.md`. The candidate set the
   requirements and feature rules, made the design choices, integrated the work into the team repository and set up and ran the
   environment. Describe features and outcomes ("built", "delivered", "designed"). Do not present line counts as hand-written
   code, and do not contradict the public declaration.
4. **No production claims.** Nothing is deployed and there are no real users, traffic or business metrics. Do not invent any.
5. **No ML training.** The AI features call hosted LLMs (Gemini/Groq) and are optional. The applicant match score is
   **rule-based**, not machine learning.
6. **Team credit.** Sign-up/sign-in and skill-certificate verification (M1-1) were built by teammate **Md. Imran Ali**, and the job
   seeker profile (M1-2) by teammate **Shafin Ahmed**. Do not attribute these to the candidate.
7. **Dates** are in 2026, and the course term is Fall 2026.
