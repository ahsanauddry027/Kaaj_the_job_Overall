<div align="center">

<img src="assets/kaaj-banner.svg" alt="কাজ · Kaaj – The Job: a Bangla-first job platform for blue-collar workers in Bangladesh" width="100%"/>

<br/>

### Verified work nearby · Wages always shown · Job seekers never pay

**Kaaj** (কাজ, *"work"*) connects Bangladesh's blue-collar and first-time workers with **employers who have proved who they are**.<br/>
Workers prove what they can do, an admin team keeps the marketplace honest, and the whole app speaks **Bangla first**.

<br/>

![Java](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1-6DB33F?logo=springboot&logoColor=white)
![Spring Modulith](https://img.shields.io/badge/Spring_Modulith-modules-6DB33F?logo=spring&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18_%2B_PostGIS_%2B_pgvector-4169E1?logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-migrations-CC0200?logo=flyway&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
<br/>
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-7-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-OpenStreetMap-199900?logo=leaflet&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-2.5_Flash-8E75B2?logo=googlegemini&logoColor=white)
<br/>
![CSE471](https://img.shields.io/badge/CSE471-Group_08-2459A5)
![Module 1](https://img.shields.io/badge/Module_1-3%2F3_features_merged-16A34A)
![Tests](https://img.shields.io/badge/tests-100_backend_%C2%B7_101_web-16A34A)
![UI](https://img.shields.io/badge/UI-Bangla_%2B_English-0E7490)

[**What's here**](#-whats-in-this-repository) · [**Module 1**](#-module-1-delivered) · [**My part (M1-3)**](#-my-contribution-m1-3-employer-profile-and-verification) · [**Architecture**](#-architecture) · [**Run it**](#-run-it-locally) · [**Guides**](#-setup-guides) · [**Roadmap**](#-roadmap)

</div>

---

## 📦 What's in this repository

This is the umbrella repository for everything I built for **Kaaj – The Job**: the team's app, my own full-stack build of the same idea, and the step-by-step setup guides.

<table>
<tr>
<td width="50%" valign="top">

### 🤝 [`Kaaj/`](https://github.com/Aliimran402/Kaaj)
**The team app** · CSE471, Group 08

Spring Boot API + React web app, built feature by feature through pull requests. Module 1 is complete: sign-up and sign-in, **job seeker profiles**, **AI-checked skill documents** and **employer verification** (my feature).

<sub>Upstream: <code>Aliimran402/Kaaj</code> · pinned here at <code>35fe247</code> (PR #4 merged)</sub>

</td>
<td width="50%" valign="top">

### 📱 [`Kaaj-The-Job-Web-and-Mobile-App/`](https://github.com/ahsanauddry027/Kaaj-The-Job-Web-and-Mobile-App)
**My own full build** · web + Android

One Spring Boot backend serving a React web app **and** a Kotlin + Jetpack Compose Android app, covering every role: job posts, scam screening and moderation, an AI job-post assistant, search near me, one-tap apply and ranked applicants.

<sub>My repository · pinned here at <code>8264430</code></sub>

</td>
</tr>
</table>

| | Guide | Pages | What it covers |
|:-:|---|:-:|---|
| 🐳 | [**Setup guide: Docker**](Kaaj-Setup-Guide-Docker.pdf) | 24 | The team setup: PostgreSQL 18 + PostGIS + pgvector in a container, backend, web app, a manual test of employer verification, `psql`, tests, Git branch → PR |
| 🐘 | [**Setup guide: pgAdmin**](Kaaj-Setup-Guide-pgAdmin.pdf) | 25 | The same, on a locally installed PostgreSQL 18 managed with pgAdmin 4, including building pgvector on Windows |
| 🌅 | [**Daily start-up guide**](Kaaj-Daily-Startup-Guide.pdf) | 8 | Start everything each morning, work with the database safely, Docker from VS Code, troubleshooting, quick reference |

> [!NOTE]
> `Kaaj/` and `Kaaj-The-Job-Web-and-Mobile-App/` are stored here as pointers to commits in their own repositories, so GitHub shows them as folders you can't open.
> Clone them from the links above.

## 🎯 The idea

<table>
<tr>
<th width="25%">🏢 Verified employers</th>
<th width="25%">🪪 Verified skills</th>
<th width="25%">🗣 Bangla first</th>
<th width="25%">🔒 Private by design</th>
</tr>
<tr>
<td valign="top">

Employers upload a **trade licence or national ID**. An admin checks it, and approved businesses get a **Verified** badge.

</td>
<td valign="top">

Workers upload a **driving licence** or **trade certificate**. **Gemini reads it**, Java rules decide, and verified documents become skill badges.

</td>
<td valign="top">

Bangla is the default language. Numbers show and can be typed in **Bangla digits**, occupations are searchable in **Bangla, Banglish and English**, and every page works on a **360 px phone**.

</td>
<td valign="top">

An employer's phone and email never reach job posts. Uploaded images are **re-encoded to strip GPS data**, and only admins can open an employer's licence or NID.

</td>
</tr>
</table>

## ✅ Module 1, delivered

All four pieces are merged into the team's `main`:

| | Feature | Built by | Highlights | PR |
|:-:|---|---|---|:-:|
| 🔐 | **Project setup, sign-up and sign-in** | Md. Imran Ali | Email sign-up with a 6-digit code, Google sign-in, roles (`SEEKER` · `EMPLOYER` · `ADMIN`), session login with CSRF, bilingual layout | [#1](https://github.com/Aliimran402/Kaaj/pull/1) |
| 🏢 | **M1-3 · Employer profile and verification** | **Ahsan Habib** (Member-3) | Business profile with map pin, document upload, admin verification queue, Verified badge, audit log, **shared upload, paging and test building blocks** | [#2](https://github.com/Aliimran402/Kaaj/pull/2) |
| 👷 | **M1-2 · Job seeker profile** | Shafin Ahmed (Member-2) | Profile strength ring with "what's missing", skills with suggestions, work history, photo, 37 occupations searchable in Bangla, Banglish and English | [#3](https://github.com/Aliimran402/Kaaj/pull/3) |
| 🪪 | **M1-1 · Skill certificates and document verification** | Md. Imran Ali (Member-1) | Gemini reads licences, rule-based verifier (Bangla ↔ Latin name matching), admin review, daily expiry job | [#4](https://github.com/Aliimran402/Kaaj/pull/4) |

## 🏢 My contribution: M1-3 employer profile and verification

> **76 files · +4,259 lines · 9 API endpoints · 28 new backend tests · web tests 41 → 69**

Employers fill in a business profile and upload a trade licence or national ID. Admins work through a queue and approve or reject each one, and approved employers carry a **Verified** badge onto every job post.

### The verification flow

```mermaid
stateDiagram-v2
    direction LR
    [*] --> UNVERIFIED: employer signs up
    UNVERIFIED --> PENDING: uploads a trade licence or NID
    PENDING --> VERIFIED: admin approves
    PENDING --> REJECTED: admin rejects, with a reason
    VERIFIED --> PENDING: business name or document changes
    REJECTED --> PENDING: new details, new document or send again
```

The rules are enforced **by the database itself**: `CHECK` constraints on the `employer` table refuse a `VERIFIED` row without the approving admin and a `REJECTED` row without a reason, even for SQL typed by hand.

### What I built

<table>
<tr>
<th width="50%">⚙️ Backend</th>
<th width="50%">🌐 Web app</th>
</tr>
<tr>
<td valign="top">

- **Flyway `V130`**: the `employer` table with its verification `CHECK` rules
- **`employer` module** with a narrow public API (`EmployerDirectory`, `EmployerSummary`), so job posts can show the badge but never the phone or email
- **Admin queue**: oldest first, cursor paging, counts per tab; each decision **locks the row** and writes `audit_log` in the same transaction
- **Uploads**: PDF, JPG or PNG up to 3 MB, file type read from the **bytes** rather than the name, images re-encoded (drops GPS), images over 40 MP refused
- **Trust score**: 0.5, or 0.8 while verified

</td>
<td valign="top">

- **`/employer/profile`**: business form with Bangladeshi mobile validation (Bangla digits work), **Leaflet + OpenStreetMap pin** with "Use my location", upload by file **or camera**, and a live status panel with a badge preview
- **`/admin/verification`**: tabs with counts, an inline PDF or image preview, approve, reject with **ready-made reasons**, "Show more" paging
- Every word in **Bangla and English**, mobile-first with touch targets of at least 44 px

</td>
</tr>
</table>

### Foundations the team built on

M1-3 was the first feature merged after setup, so it introduced the shared pieces that **M1-1 and M1-2 reuse**:

| Building block | What it gives the team | Reused by |
|---|---|---|
| `FileStore` · `FileKind` · `DiskFileStore` | Safe uploads: type sniffing, size limits, image re-encoding | Seeker photos (M1-2), licences and certificates (M1-1) |
| `Cursor` · `CursorPage` | Cursor paging for every admin queue | Document review queue (M1-1) |
| `AuditLog` · `UserDirectory` | Every admin decision on record | `CREDENTIAL_VERIFIED` / `CREDENTIAL_REJECTED` (M1-1) |
| `ApiException.notFound` · `conflict` · `tooLarge` | Consistent 404 / 409 / 413 errors as bilingual `ProblemDetail` | Every module |
| `TestDatabase` (Testcontainers) | Flow tests against a real PostgreSQL 18 built from the project's Dockerfile | `CredentialFlowTests`, `SeekerProfileFlowTests` |
| `MvcLayersTest` · `ModularityTests` · `architecture.test.ts` | Architecture rules that **fail the build** when broken | The whole codebase |
| `FileUpload` · `MapPicker` · `VerificationBadges` | Ready-made web components | Seeker profile editor, documents page |

## 🧩 Architecture

```mermaid
flowchart LR
    U["📱 Browser<br/>phone-first, 360 px"] --> W["⚛️ React 19 + Vite<br/>localhost:5173"]
    W -- "/api · session cookie + CSRF" --> B
    subgraph B["☕ Spring Boot 4.1 · localhost:8080"]
        direction TB
        I["identity<br/>sign-up, roles, audit log"]
        S["shared<br/>files, paging, taxonomy, errors"]
        E["employer<br/>M1-3"]
        P["seeker<br/>M1-2"]
        C["credential<br/>M1-1"]
    end
    B -- "JDBC · Flyway" --> D[("🐘 PostgreSQL 18<br/>PostGIS · pgvector<br/>Docker, port 5433")]
    C -. "reads licence photos" .-> G["✨ Gemini 2.5 Flash<br/>optional"]
    style E fill:#2459A5,color:#ffffff,stroke:#16376B
```

- **Modules, not a tangle of packages.** Each module under `app.kaaj` exposes only its top-level package; `ModularityTests` (Spring Modulith) fails the build if one reaches into another's `internal/`.
- **MVC, checked by tests.** Controllers never touch repositories, SQL or files (`MvcLayersTest`). Web pages never call the server directly, only `features/*/api.ts` hooks do (`architecture.test.ts`).
- **One API style.** Everything lives under `/api/v1`, and errors are `ProblemDetail` with a `code`, in Bangla or English according to `Accept-Language`.
- **Translations can't go missing.** `bn.ts` defines the keys and `en.ts` is typed against it, so a missing English string fails the type check.
- **Migrations per feature.** Shared setup uses `V1–V9`; feature `MX-Y` owns `VXY0–VXY9`, so teammates never collide.

## 🧰 Tech stack

| Layer | Tools |
|---|---|
| **Backend** | Java 25 (Temurin) · Spring Boot 4.1 · Spring Modulith · Spring Security (session + CSRF, Google OAuth2) · Spring Data JPA · Flyway · springdoc OpenAPI |
| **AI** | Spring AI 2.0 with Gemini 2.5 Flash (structured JSON output) · Apache Commons Text (Jaro-Winkler name matching) |
| **Database** | PostgreSQL 18 with PostGIS, pgvector and pg_trgm, run with Docker Compose |
| **Web** | React 19 · TypeScript 7 · Vite 8 · Tailwind CSS 4 · React Router · TanStack Query · React Hook Form + Zod · i18next (bn/en) · Leaflet + OpenStreetMap |
| **Quality** | JUnit + MockMvc · Testcontainers · Vitest · oxlint · `tsc` type check |

## 🚀 Run it locally

> **You need:** JDK 25 · Node.js 24+ · Docker Desktop
> <sub>No Docker? Follow the [pgAdmin guide](Kaaj-Setup-Guide-pgAdmin.pdf) to use a local PostgreSQL 18 instead.</sub>

```powershell
git clone https://github.com/Aliimran402/Kaaj.git
cd Kaaj
Copy-Item .env.example .env        # fill in DB_PASSWORD, KAAJ_CODE_SECRET, KAAJ_ADMIN_EMAIL, KAAJ_ADMIN_PASSWORD

# Terminal 1 · backend on http://localhost:8080 (it also starts the database container)
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"

# Terminal 2 · web app on http://localhost:5173
cd web
npm ci
npm run dev
```

Open **<http://localhost:5173>**, then switch between বাংলা and English in the header.

- 📨 In dev, sign-up codes are printed in Terminal 1 as `[DEV EMAIL] code for …`
- 🛡 The first admin is created from `KAAJ_ADMIN_EMAIL` and `KAAJ_ADMIN_PASSWORD` in `.env`
- 📖 API docs: <http://localhost:8080/swagger-ui.html>

> [!TIP]
> **Optional AI.** Put a free `GEMINI_API_KEY` in `.env` and Gemini reads uploaded licences and certificates. Without a key the app still runs and every document waits for an admin.
> Upload **made-up sample documents only**, because the free tier may use what is sent.

> [!WARNING]
> **On Windows**, run `.\mvnw.cmd` and `npm` from **PowerShell**, not Git Bash. The team database uses port **5433**, so it doesn't clash with a local PostgreSQL on 5432.

## 🧪 Quality checks

```powershell
docker compose up -d
.\mvnw.cmd test                                   # backend: 18 flow tests start their own PostgreSQL via Testcontainers
cd web; npm test; npm run lint; npm run typecheck; npm run build
```

**Last full run (30 Nov 2026, with M1-1, M1-2 and M1-3 together):** all 100 backend tests pass, including the 18 Docker tests, except `KaajApplicationTests`, which needs the live dev database and wasn't run. In `web/`, all 101 Vitest tests pass, along with lint, the type check and the production build.

## 📚 Setup guides

Every command in these guides is explained line by line, with the expected output, for **Windows + PowerShell**:

<table>
<tr>
<td width="33%" valign="top" align="center">

### 🐳
[**Docker setup**](Kaaj-Setup-Guide-Docker.pdf)<br/>
<sub>24 pages</sub>

Install the tools · `.env` · database container · backend and web app · try employer verification · `psql` checks that prove the `CHECK` rules · automated tests · branch → push → pull request

</td>
<td width="33%" valign="top" align="center">

### 🐘
[**pgAdmin setup**](Kaaj-Setup-Guide-pgAdmin.pdf)<br/>
<sub>25 pages</sub>

The same journey on a local PostgreSQL 18: PostGIS with Stack Builder, **building pgvector** with Visual Studio Build Tools, the `kaaj` role and database in pgAdmin 4

</td>
<td width="33%" valign="top" align="center">

### 🌅
[**Daily start-up**](Kaaj-Daily-Startup-Guide.pdf)<br/>
<sub>8 pages</sub>

Start Docker → backend → frontend · check each connection · SQL in a safe practice database · Docker from VS Code · stop, reset and update · troubleshooting

</td>
</tr>
</table>

## 🔭 Roadmap

- [x] Shared setup: sign-up, sign-in, roles, bilingual layout
- [x] **M1-1** Skill certificates and document verification
- [x] **M1-2** Job seeker profile
- [x] **M1-3** Employer profile and verification
- [ ] Modules 2 and 3: job posts, applications and matching
- [ ] Build the web app into the Spring Boot jar, so it deploys as one app
- [ ] Playwright end-to-end tests for sign-up and sign-in
- [ ] A Gemini evaluation set (30 sample documents and an `ai-eval` test)
- [ ] Store module events in the database (`event_publication`)

## 👥 Team

<table>
<tr>
<td align="center" width="33%">
<b>Md. Imran Ali</b><br/>
<sub>Member-1 · project setup, sign-in, M1-1</sub><br/>
<a href="https://github.com/Aliimran402">github.com/Aliimran402</a>
</td>
<td align="center" width="33%">
<b>Shafin Ahmed</b><br/>
<sub>Member-2 · M1-2 job seeker profile</sub>
</td>
<td align="center" width="33%">
<b>Ahsan Habib</b><br/>
<sub>Member-3 · M1-3 employer verification</sub><br/>
<a href="https://github.com/ahsanauddry027">github.com/ahsanauddry027</a>
</td>
</tr>
</table>

<div align="center">

**Ahsan Habib** · BRAC University · [Portfolio](https://ahsanauddry027.github.io/AhsanHabib_portfolio_2026/)

<br/>

<sub>কাজ · Made in Bangladesh, for the people who keep it running.</sub>

</div>
