# URL Shortener

A small ASP.NET Core 10 API to create short links and store them in Postgres.
A `GET /{code}` request redirects to the original URL and increments a click counter, so persistence is easy to see.

- Swagger UI at `/swagger`
- PostgreSQL via EF Core (with a checked-in migration)
- One entity, four link endpoints, one redirect endpoint
- Two Dockerfiles: a naively written one and an optimized one

## Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/links` | Create a short link |
| `GET` | `/api/links` | List all short links |
| `GET` | `/api/links/{code}` | Get one short link |
| `DELETE` | `/api/links/{code}` | Delete a short link |
| `GET` | `/{code}` | Redirect to the original URL (HTTP 302) |
| `GET` | `/healthz` | App + database health |

Two links are seeded on first start: `/dotnet` and `/docker`.

## Project layout

```text
url-shortener/
├── Program.cs                     # app setup, Swagger, startup migration + seed
├── Endpoints/LinkEndpoints.cs     # all endpoints
├── Models/ShortLink.cs
├── Contracts/LinkContracts.cs     # request/response records
├── Data/
│   ├── ShortLinkDbContext.cs
│   ├── ShortLinkDbContextFactory.cs  # for `dotnet ef`
│   └── Migrations/
└── .env.example
```

## Docker

| Datei | Zweck |
|---|---|
| `Dockerfile.inefficient` | Absichtlich schlechtes Image (Single-Stage SDK, schlechtes Caching, root, `dotnet run`) |
| `Dockerfile` | Optimiertes Multi-Stage-Image (Alpine-Runtime, Restore-Caching, Non-Root, Healthcheck) |
| `.dockerignore` | Hält `bin/`, `obj/`, `.env` usw. aus dem Build-Context |
| `compose.yaml` | Startet API + PostgreSQL 17 (mit Volume und Healthcheck) |
| `../../.github/workflows/docker-publish.yml` | Baut das optimierte Image und publiziert es nach `ghcr.io` |

```bash
# Beide Images bauen und Größen vergleichen
docker build -f Dockerfile.inefficient -t url-shortener:inefficient .
docker build -t url-shortener:optimized .
docker images url-shortener
# Gemessen: inefficient 2.02 GB  vs.  optimized 191 MB

# Gesamten Stack starten
docker compose up -d --build
curl http://localhost:8080/healthz
curl -i http://localhost:8080/dotnet      # 302-Redirect
docker compose down                       # Daten bleiben im Volume "pgdata"
```

## Requirements

Docker with Compose v2 (the `docker compose` command). To run the
API outside Docker you need the .NET 10 SDK and a PostgreSQL 17 instance.