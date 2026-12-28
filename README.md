# TODO

[![Last commit](https://img.shields.io/github/last-commit/k4rpenko/TODO?logo=github)](https://github.com/k4rpenko/TODO/commits/main)

![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-512BD4)
![EF Core 8](https://img.shields.io/badge/EF%20Core-8-512BD4)
![Angular 21](https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-storage-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-cache-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white)
![Vitest](https://img.shields.io/badge/Tests-Vitest-6E9F18?logo=vitest&logoColor=white)

Full-stack task and card management application built with **Clean Architecture** on **ASP.NET Core 8** and an **Angular 21** frontend, backed by **PostgreSQL** and **Redis**.

## Features

- **User Authentication & Accounts** — registration, sign-in, cookie-based sessions, and password hashing (`Auth`, `User`, `Hash`).
- **Task Cards & Checklist Items** — organize work into structured `ToDoCard` boards and `ToDoItem` entries (`Card`, `CardItem`).
- **Validation & API Docs** — request validation via **FluentValidation** and interactive OpenAPI documentation via **Swagger / Swashbuckle**.
- **Caching & Persistence** — **PostgreSQL** with Entity Framework Core 8 (`DALPostgresSQL`) paired with **Redis** (`DALRedis`).
- **Responsive Angular 21 UI** — built with TypeScript, SCSS, Bootstrap 5.3, and Vitest unit tests.

## Architecture

```mermaid
flowchart LR
    UI["Angular 21 Client<br/>Bootstrap 5 · TypeScript"] -->|REST API| API["ASP.NET Core 8<br/>Auth · User · Card · CardItem"]
    API --> App["Applications Layer"]
    App --> Core["Core Models<br/>UserModel · ToDoCard · ToDoItem"]
    App --> PG[("PostgreSQL<br/>DALPostgresSQL")]
    App --> Redis[("Redis<br/>DALRedis")]
```

## Project Structure

```text
TODO/
├── Client/                      # Angular 21 frontend (Bootstrap 5.3, SCSS, Vitest)
└── Server/                      # .NET 8 solution (Server.slnx)
    ├── Server/                  # ASP.NET Core Web API (Auth, User, Card, CardItem controllers)
    ├── Applications/            # Application services & business logic
    ├── Core/                    # Domain models (UserModel, ToDoCard, ToDoItem) & requests
    ├── DALPostgresSQL/          # PostgreSQL + EF Core data access
    ├── DALRedis/                # Redis data access / caching
    ├── Hash/                    # Password & token hashing
    ├── Test/                    # Backend test project
    └── docker-compose.yml       # Docker Compose configuration
```

## Getting Started

### Backend (.NET 8 / Docker)

Configure PostgreSQL and Redis connection strings in `Server/Server/appsettings.Development.json`, then run:

```bash
cd Server
docker compose up --build
```

Or run directly with the .NET 8 SDK:

```bash
cd Server/Server
dotnet run
```

### Frontend (Angular 21)

```bash
cd Client
npm install
npm start
```

Run frontend tests:

```bash
npm test
```
