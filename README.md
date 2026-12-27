<div align="center">

# AliyaArticle API

**A RESTful backend for articles and blogging, built with Clean Architecture.**

![.NET](https://img.shields.io/badge/.NET-9-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-Web_API-2563EB?logo=dotnet&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-EF_Core-0F766E?logo=sqlite&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-DB2777?logo=jsonwebtokens&logoColor=white)
![MediatR](https://img.shields.io/badge/MediatR-CQRS-D97706)
![Swagger](https://img.shields.io/badge/Docs-Swagger_%2B_Scalar-4D7C0F?logo=swagger&logoColor=white)

</div>

## Features

- Article management with block-based content (paragraph, heading, quote, code, attachment)
- Categories and tags
- Public comments on published articles
- Attachment storage (PNG, JPEG, PDF, up to 3 MB)
- JWT authentication with refresh tokens and role-based authorization (Admin)
- Generic filtering, ordering and pagination for list endpoints
- Soft delete and automatic audit logging
- Centralized exception handling and localized (Persian) validation messages

## Tech Stack

| Area            | Technology                          |
|-----------------|-------------------------------------|
| Framework       | ASP.NET Core, .NET 9                |
| Architecture    | Clean Architecture, CQRS            |
| Mediator        | MediatR                             |
| Mapping         | AutoMapper                          |
| Validation      | FluentValidation                    |
| Database        | SQLite with Entity Framework Core   |
| Auth            | JWT Bearer                          |
| API Docs        | Swagger, Scalar                     |

## Project Structure

```
├── Domain          # Entities, enums, constants
├── Application     # Commands, queries, handlers, validators, abstractions
├── Infrastructure  # EF Core, repositories, migrations, JWT service
└── WebAPI          # Controllers, middlewares, startup configuration
```

## Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download)

### Configuration

Update `WebAPI/appsettings.Development.json`:

```json
{
  "ConnectionStrings": {
    "SqliteConnectionString": "DataSource=Database\\db_Sqlit.db"
  },
  "UIDomains": [ "http://localhost:3000" ],
  "JwtConfigOptions": {
    "Issuer": "http://localhost:5000",
    "Audience": "http://localhost:3000",
    "AccessTokenExpires": 15,
    "RefreshTokenExpires": 7,
    "Key": "<your-secret-key>"
  }
}
```

> Use your own strong secret key and keep it out of source control.
> The key in `appsettings.Development.json` is for local development only and must not be used in production.

### Run

```bash
git clone <repository-url>
cd AliyaArticle.Api
dotnet run --project WebAPI
```

Database migrations are applied automatically on startup.

The API runs at `http://localhost:5000`. In development:

- Swagger UI: `/swagger`
- Scalar: `/scalar/v1`
- Health check: `/health`

## API Overview

| Resource   | Endpoints                                                                  | Access                       |
|------------|----------------------------------------------------------------------------|------------------------------|
| Auth       | `POST /api/auth/register`, `login`, `refresh-token`, `search`, `GET /{id}` | Public (`search`: Admin)     |
| Article    | `POST /api/article/search`, `GET /{id}`, `POST`, `PUT /{id}/publish`, `DELETE /{id}` | Read: Public, Write: Admin |
| Category   | `POST /api/category/search`, `POST`, `DELETE /{id}`                        | Read: Public, Write: Admin   |
| Tag        | `POST /api/tag/search`, `POST`, `DELETE /{id}`                             | Read: Public, Write: Admin   |
| Comment    | `POST /api/comment/search`, `POST`, `DELETE /{id}`                         | Create/Read: Public, Delete: Admin |
| Attachment | `GET /api/attachment/{id}`                                                 | Public                       |

### Search Example

List endpoints accept a flexible filter body:

```json
{
  "pageNumber": 1,
  "pageSize": 10,
  "filter": {
    "isAnd": true,
    "orderBy": "createdAt",
    "isAscending": false,
    "items": [
      { "field": "title", "operation": 4, "value": "dotnet" }
    ]
  }
}
```

Supported operations: `Equal`, `NotEqual`, `GreaterThan`, `LessThan`, `Contains`, `Include`, `Exclude`.
