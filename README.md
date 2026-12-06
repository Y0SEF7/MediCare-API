# MediCare API

Clinic management and appointment booking system — ASP.NET Core Web API (.NET 8). Graduation project, DEPI R5.

Patients find doctors, book appointments, receive prescriptions and reminders, chat with their doctor and use limited AI features. Doctors manage their locations, shifts and visits. Admins approve doctors and manage the platform.

## Tech stack

| Part | Technology |
| --- | --- |
| API | ASP.NET Core Web API, .NET 8 |
| Data | Entity Framework Core 8 + SQL Server |
| Auth | ASP.NET Core Identity + JWT (refresh-token rotation), Sign in with Google |
| Real-time | SignalR (chat, support) |
| Docs | Swagger / OpenAPI |
| AI | Groq LLM + RAG knowledge base (separate `MediCareKnowledge` database) |
| Client | React (separate repository) |

All Microsoft.AspNetCore / EF Core NuGet packages stay on **8.0.x**.

## Solution structure

```
MediCare-API/
├── src/
│   ├── MediCare.Api/    Controllers (/api/v1), JWT, Swagger, SignalR hubs, background workers
│   ├── MediCare.BLL/    Interfaces, Services, DTOs — all business rules
│   └── MediCare.DAL/    Enums, Entities, Configurations, MediCareDbContext, Migrations
├── docs/                Specification, Database Schema, ERD rules, Architecture & AI plan
└── README.md
```

3-layer architecture: `Api → BLL → DAL`. Controllers stay thin; business rules live only in the BLL; services use the DbContext directly (no Repository pattern).

## Documentation

| Document | What it covers |
| --- | --- |
| [Project Specification](docs/MediCare_Project_Specification.docx) | Product, roles, modules and business rules |
| [Logical Database Schema](docs/MediCare_Logical_Database_Schema.docx) | The 41 tables: columns, keys, indexes, CHECKs — **source of truth for the database** |
| [ERD & Database Rules](docs/MediCare_ERD_and_Database_Rules.docx) | Full design document and database rules |
| [Architecture & AI (RAG) Plan](docs/Architecture_and_AI_RAG_Plan.md) | API design, packages, RAG pipeline, who does what |
| [Chen ERD (Eraser)](https://app.eraser.io/workspace/GmvynMgZuZWYCv6g5tgH) | 7 diagrams: 6 modules + AI knowledge base |

## Key rules

- Enums are stored as English strings.
- Time instants are UTC (`datetimeoffset`, names end with `Utc`); appointment dates and times use Cairo time.
- Money is `decimal(10,2)` in EGP.
- Files are stored as a `StorageKey`, never a public URL.
- REST routes under `/api/v1`; return DTOs, never entities; errors as ProblemDetails, localized by `Accept-Language` (`ar` / `en`).

## Getting started

Requirements: .NET 8 SDK, SQL Server (or LocalDB).

```bash
git clone https://github.com/Y0SEF7/MediCare-API.git
cd MediCare-API
```

Secrets (connection string, JWT key, Groq key, Google keys, SMTP) are kept in **User Secrets**, never committed:

```bash
cd src/MediCare.Api
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=(localdb)\\MSSQLLocalDB;Database=MediCareDb;Trusted_Connection=True;TrustServerCertificate=True"
```

More setup steps (migrations, seed Admin, run) will be added as the project grows.

## Team workflow

- Do not push to `main` directly: create a branch (`feature/...` or `fix/...`) and open a Pull Request.
- Check your code against the Logical Database Schema before opening a PR.
