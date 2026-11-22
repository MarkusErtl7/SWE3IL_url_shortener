# SWE3IL – URL Shortener in Docker

[![Build and publish Docker image](https://github.com/MarkusErtl7/SWE3IL_url_shortener/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/MarkusErtl7/SWE3IL_url_shortener/actions/workflows/docker-publish.yml)

Containerisierung eines ASP.NET Core 10 URL-Shorteners (Postgres-Backend).
Details zur Anwendung: [url-shortener_vorlage/url-shortener/README.md](url-shortener_vorlage/url-shortener/README.md)

## Abgabe

| Datei | Beschreibung |
|---|---|
| [`Dockerfile.inefficient`](url-shortener_vorlage/url-shortener/Dockerfile.inefficient) | Absichtlich ineffizient: Single-Stage SDK, schlechtes Layer-Caching, root, `dotnet run` |
| [`Dockerfile`](url-shortener_vorlage/url-shortener/Dockerfile) | Optimiert: Multi-Stage, Alpine-Runtime, Restore-Caching, Non-Root, Healthcheck |
| [`compose.yaml`](url-shortener_vorlage/url-shortener/compose.yaml) | Startet url-shortener + PostgreSQL 17 |
| [`docker-publish.yml`](.github/workflows/docker-publish.yml) | Baut das Image und publiziert es nach `ghcr.io` |

**Image-Größe:** ineffizient **2,02 GB** → optimiert **191 MB**

## Schnellstart

```bash
cd url-shortener_vorlage/url-shortener
docker compose up -d --build
```

- API: http://localhost:8080
- Swagger: http://localhost:8080/swagger
- Beispiel-Redirect: http://localhost:8080/dotnet

Oder das fertige Image verwenden:

```bash
docker pull ghcr.io/markusertl7/swe3il_url_shortener:latest
```
