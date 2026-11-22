# syntax=docker/dockerfile:1
# =============================================================================
# OPTIMIERTES Dockerfile
#
# Build: docker build -t url-shortener:optimized .
#
# Optimierungen:
#  1. Multi-Stage-Build: SDK nur zum Bauen, zur Laufzeit nur die kleine
#     ASP.NET-Runtime auf Alpine-Basis.
#  2. Layer-Caching: Zuerst nur Projektdatei kopieren + restore, dann Quellcode.
#     Codeänderungen lösen keinen neuen NuGet-Download aus.
#  3. BuildKit-Cache-Mount für den NuGet-Cache (auch bei geänderter .csproj).
#  4. Release-Publish, ohne AppHost -> nur die nötigen DLLs im Image.
#  5. .dockerignore hält bin/, obj/, .env usw. aus dem Build-Context.
#  6. Läuft als Non-Root-User, mit HEALTHCHECK.
# =============================================================================

# ---------- Build-Stage ----------
FROM mcr.microsoft.com/dotnet/sdk:10.0-alpine AS build
WORKDIR /src

# Nur die Dateien kopieren, die für restore nötig sind (gute Cache-Nutzung)
COPY global.json UrlShortener.csproj ./
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet restore UrlShortener.csproj

# Jetzt erst den restlichen Quellcode
COPY . .
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet publish UrlShortener.csproj \
        -c Release \
        --no-restore \
        -o /app/publish \
        /p:UseAppHost=false

# ---------- Runtime-Stage ----------
FROM mcr.microsoft.com/dotnet/aspnet:10.0-alpine AS runtime
WORKDIR /app

ENV ASPNETCORE_HTTP_PORTS=8080 \
    DOTNET_RUNNING_IN_CONTAINER=true

COPY --from=build --chown=$APP_UID /app/publish .

# Non-Root-User, der in den offiziellen .NET-Images bereits existiert
USER $APP_UID

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
    CMD wget -qO- http://localhost:8080/healthz || exit 1

ENTRYPOINT ["dotnet", "UrlShortener.dll"]
