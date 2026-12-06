# MediCare — Web API Architecture & AI (RAG) Plan

Status: **Agreed — 6 December 2026.** Related: Project Specification v5.0 (§4, §14, §20), Logical Database Schema (41 tables) and the ERD.

## 1. Goal

MediCare is built as an **ASP.NET Core Web API** used by a separate **React** web client. The API covers every module in the Project Specification (accounts and doctor approval, locations and shifts, booking, prescriptions and medical profile, chat, notifications and support, AI). Ask AI on Medicine answers from a **RAG** knowledge base so that it never invents a medicine fact.

## 2. Architecture

**Pattern: 3-layer (N-tier) architecture.** Business rules live only in the business layer; controllers stay thin; services use the EF Core `DbContext` directly (no Repository pattern).

```
React client (web)
        |
   API layer        Controllers /api/v1, request/response models, JWT, Swagger, SignalR hubs
        |
   BLL              Services, Interfaces, DTOs, business rules, transactions, notifications, AI orchestration
        |
   DAL              Entities, Enums, EF Configurations (one file per entity), DbContext, Migrations
        |
   SQL Server       41 tables (Logical Database Schema)

   RAG library + Importer  -->  knowledge store (MediCareKnowledge DB)  +  Groq
```

| Layer | Responsibility |
| --- | --- |
| API | Controllers under `/api/v1/...`, request/response models, authorization policies, validation, ProblemDetails, Swagger, SignalR hubs, background workers host |
| BLL | All business rules, ownership checks, transactions, notification creation, AI orchestration |
| DAL | Entities, enums stored as English strings, EF configurations, `MediCareDbContext`, migrations |
| RAG library + Importer (console app) | Import and chunk drug data into the knowledge store; find medicines by name at question time |

### API design rules
- Controllers stay thin: read the user id from the JWT, call a BLL service, map the service result to an HTTP response (200/201/204, 400 ProblemDetails, 403, 404, 409).
- Return DTOs or response models, never EF entities.
- Routes by role: `/api/v1/patient/...`, `/api/v1/doctor/...`, `/api/v1/admin/...`, and public `/api/v1/doctors`, `/api/v1/specialties`, `/api/v1/auth/...`.
- Ownership checks live in the BLL (IDOR protection): every patient resource is checked against the caller, not only "is authenticated".
- Pagination with `page` and `pageSize` on large lists.
- **Localized messages:** the API returns error and validation messages in the user's language. The React client sends `Accept-Language: ar` or `en`; the API uses ASP.NET Core Request Localization (supported cultures `ar` and `en`, default `en`) and `.resx` resource files. The BLL returns stable English message keys; the API translates them with `IStringLocalizer` and puts the text in the ProblemDetails `title`/`detail` (and in validation `errors`). Enum values stay English strings in JSON; the client shows their labels.
- Time rules from the Schema: instants in UTC (`datetimeoffset`, `...Utc`), appointment dates/times in Cairo time; money `decimal(10,2)` EGP; files stored as a StorageKey and downloaded only through authorized endpoints.

## 3. Frameworks and packages

All Microsoft.AspNetCore / EF Core packages stay on **8.0.x**.

| Need | Choice |
| --- | --- |
| Web framework | ASP.NET Core Web API, .NET 8, controllers |
| Data | EF Core 8 + SQL Server |
| Users | ASP.NET Core Identity (one role per user: Patient, Doctor, Admin; Admin created by seed) |
| Auth | JWT Bearer: access token about 15 minutes; refresh token 7 days, stored as a hash in `RefreshTokens`, rotated on every refresh, all tokens revoked on reuse |
| Google sign-in | The React client gets a Google ID token (Google Identity Services) and sends it to `/api/v1/auth/google`; the API verifies it (`Google.Apis.Auth`) and links the account in `AspNetUserLogins` (Patients and Doctors only) |
| Email codes | 6-digit codes, hash stored in `AspNetUserTokens` |
| API docs | Swashbuckle (Swagger UI) with a JWT "Authorize" button |
| Real-time | SignalR hubs for chat and support; JWT read from the `access_token` query string |
| Validation | DataAnnotations on request models + `[ApiController]` automatic 400, with localized messages |
| Localization | Request Localization middleware (`ar`, `en`) + `IStringLocalizer` with `.resx` files, driven by the `Accept-Language` header |
| Errors | Global exception handler → ProblemDetails |
| Rate limiting | ASP.NET Core rate limiting for AI: 20 requests/hour per user (assistant), 30/hour (Emergency Assistant) |
| CORS | Allow only the React app origin(s) from configuration (the dev server origin and the deployed site); allow credentials for SignalR |
| Background workers | Hosted services for reminders, notification delivery, appointment Missed transition and prescription lifecycle; must be idempotent |
| Email / SMS | SMTP for email; SMS through a configurable provider (development sender logs SMS) |
| PDF reading | PdfPig (AI report explanation reads PDF text) |
| Tests | xUnit + API integration tests with `WebApplicationFactory` |

**Client:** a React web app (bilingual Arabic RTL / English LTR) that calls the API with the JWT in the `Authorization` header, refreshes it through `/api/v1/auth/refresh`, and connects to the SignalR hubs with `@microsoft/signalr`.

## 4. AI with RAG

### 4.1 Why
The Specification (§11.2) says Ask AI on Medicine must not invent a medicine fact. With RAG, the model answers only from text retrieved from trusted data, names the source, and says "I can't confirm" when nothing is found. Egyptian trade names (Arabic and local brands) are covered, which a general model often gets wrong.

### 4.2 Data sources

| Source | What it gives | Format | Notes |
| --- | --- | --- | --- |
| [mahmoudfalous/eg-drugs](https://github.com/mahmoudfalous/eg-drugs) | About 26,562 drugs sold in Egypt: Arabic/English names, active ingredients, company, price, uses, uses summary (AR/EN), 7 warning flags (blood pressure, diabetes, pregnancy, lactation, kidney, liver, heart) and warning summaries | CSV and JSON | README says personal/educational/non-commercial use, while the repo shows MIT: fine for a graduation project, check before any commercial use |
| [karem505/egyptian-drug-database](https://github.com/karem505/egyptian-drug-database) | About 25,000 rows: English trade name, Arabic alias, scientific name, manufacturer, drug class, route, price in EGP | CSV and JSON | CC0 (public domain). Arabic names are transliterations |
| [openFDA drug label API](https://open.fda.gov/apis/drug/label/) | Official US label sections (indications, warnings, adverse reactions, etc.) for prescription and OTC drugs, updated weekly | JSON API | Matched by active ingredient. English only. Read the openFDA terms and limits; use an API key |
| [NIH ODS API](https://ods.od.nih.gov/api/) | Dietary supplement fact sheets (vitamins, minerals, herbs), consumer and professional levels | XML / HTML, one fact sheet per request | For supplement questions only |

### 4.3 Pipeline

**A. Import (offline Importer, run once and when data changes)**
1. Load the two Egyptian files; merge rows by normalized trade name + active ingredient; keep Arabic and English names as search aliases.
2. For each active ingredient, fetch the openFDA label once and keep the useful sections (indications, warnings, adverse reactions, pregnancy, interactions).
3. Fetch the ODS fact sheets for common supplements.
4. Make **chunks**: one chunk per drug card (names, ingredient, class, route, uses, warning flags) and one chunk per label section. Each chunk keeps its source name and link.
5. Save drugs, search names (trade name AR/EN, alias, active ingredient, each with a normalized form) and chunks in the knowledge base.

**B. Question time (inside the BLL AI service)**
1. **Find the medicine** (see 4.5): from the "Ask AI" action beside a prescribed medicine the name comes from the prescription; for a typed question, Groq first extracts the medicine name, then the name search finds it even with spelling mistakes.
2. **Retrieve:** load that medicine's drug card and label sections from the knowledge base by its id.
3. **Prompt Groq:** system rules from Specification §11 + the retrieved chunks + the question. Answer in the patient's language, only from the given text, with the source name.
4. **No match:** say the answer can't be confirmed and suggest a doctor or pharmacist. No guessing.
5. **Store nothing:** no question, answer or chunk ids are saved (Specification §11.1). The Emergency Assistant keeps its own rules (§11.4) and does not depend on RAG.

### 4.4 RAG technical choices

| Part | Choice |
| --- | --- |
| Retrieval | **Search by medicine name, no embeddings.** Questions are about a named medicine, so finding the right drug by name is faster and more exact than semantic search. Embeddings are an optional later addition for general questions without a medicine name |
| Knowledge store | **SQL Server**, in a separate database `MediCareKnowledge` (or, if the hosting allows only one database, a separate schema `kb`). It has its own small `KnowledgeDbContext`; it is not part of `MediCareDbContext` and not part of the 41-table schema |
| Tables (knowledge store) | `Drugs` (one row per medicine: names, active ingredient, class, route, warning flags), `DrugNames` (every searchable name with its normalized form, indexed), `DrugChunks` (text of the drug card and label sections with source name and link) |
| Name search | Normalized names are loaded once into memory at start-up (about 50,000 short strings, a few MB) for fast fuzzy matching; full records are then read from SQL Server by id. No dependency on SQL Server Full-Text Search |
| Timeout | Groq calls use a timeout (about 20 seconds); on timeout or error the API returns a localized "service not available right now" message, so the page never hangs |
| AI code | A small `IKnowledgeSearch` interface beside the Groq AI service in the BLL |

### 4.5 Finding a medicine when the name is misspelled

1. **Normalize** the question and the stored names the same way. Arabic: أ/إ/آ → ا, ة → ه, ى → ي, remove diacritics (tashkeel) and extra spaces. English: lower case, remove symbols.
2. **Exact match** on the normalized name (trade name AR/EN, alias or active ingredient).
3. **Fuzzy match** if there is no exact match: compare with trigrams (3-letter pieces) and rank by edit distance (number of letters to change). Matching by active ingredient also works.
4. **Decide:**
   - one clearly closest match → answer about it and name it in the reply ("Information about Panadol");
   - several close matches → the API returns the top 3 names and the React client shows them as buttons ("Did you mean…?"); the patient picks one;
   - no close match → "This medicine was not found. Check the name or ask a pharmacist." No guessing.
5. From the "Ask AI" action beside a prescribed medicine, the name comes from the prescription, so spelling is not an issue there.

The knowledge data stays **outside the MediCare database schema**, so the 41-table schema does not change.

### 4.6 Who does what (AI part)

The AI member works in **Python**; the backend member works in **C#**. Python runs offline to prepare the data; at question time everything runs inside the .NET API, so there is no second server to host.

| Work | Owner |
| --- | --- |
| `KnowledgeDbContext`, the tables `Drugs`, `DrugNames`, `DrugChunks` and their migration in `MediCareKnowledge` | Backend (C#) |
| Share the table schema (column names and types) with the AI member before the import is written | Backend (C#) |
| Importer: download the sources, clean and merge them, split them into chunks | AI (Python) |
| Write the data into the knowledge tables on SQL Server (`pyodbc` or `SQLAlchemy`) | AI (Python) |
| Name normalization rules (Arabic + English), written in a short file with examples; fill the normalized form of every name in `DrugNames` | AI (Python) |
| The same normalization in C#, matching the AI member's rules exactly | Backend (C#) |
| Name search in C# (`IKnowledgeSearch`): exact match, fuzzy match, "Did you mean…?" | Backend (C#) |
| System prompts for Ask AI on Medicine, report explanation and Emergency Assistant, tested against Specification §11 | AI (Python) |
| Groq calls at question time, using the agreed prompts | Backend (C#) |
| AI endpoints, authorization (the medicine or report belongs to the patient), rate limiting, localization, timeout | Backend (C#) |
| AI screens in React ("Ask AI", "Did you mean…?" buttons, Emergency Assistant), sending `Accept-Language` | Frontend (React) |
| Test questions with expected answers (correct names, misspelled names, unknown medicines) | AI + Backend |

## 5. Work order and split (proposal)

| Step | Work |
| --- | --- |
| 1 | Solution with API, BLL, DAL projects; Enums → Entities → DbContext + Configurations → Migration (Schema is the source of truth) |
| 2 | Identity, JWT login/refresh/logout, email/phone verification, Admin seed, Swagger |
| 3 | Module endpoints split by member: Accounts & approval · Locations & shifts · Booking & reviews · Prescriptions & medical profile · Chat, notifications & support |
| 4 | Background workers and SignalR hubs |
| 5 | AI endpoints + RAG importer, knowledge store and name search (separate task, outside the split) |
| 6 | Integration tests, Swagger review, deployment |
