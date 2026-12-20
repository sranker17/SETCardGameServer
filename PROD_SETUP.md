# Production Setup

This document explains how to run the SET Card Game Server in production mode.

## Production Docker Compose

There are two production compose files:

### `docker-compose.prod.yml` — external database
- **No MySQL container**: Assumes an external Aiven/MySQL database
- **Redis included**: For multiplayer game storage
- **Secrets from file**: loaded from `production.env`

### `docker-compose.prod-mysql.yml` — self-contained (recommended)
- **MySQL included**: `mysql:8.0`, database `setcardgame`, host port `3307`
- **Redis included**: host port `6380`
- **App image**: `sranker/set-card-game-server:latest` (pulled from Docker Hub, no local build)
- **Credentials**: all MySQL credentials come from `production.env`
- **Restart policy**: `unless-stopped` on every service

## Prerequisites (self-contained stack)

1. Docker Desktop / Docker Engine + Docker Compose
2. `production.env` created from `production.env.template`
3. No database backup file is needed at startup — the data lives in the Docker volume

## Configuration

### Setup Environment File
1. Copy the template file:
   ```bash
   cp production.env.template production.env
   ```

2. Fill in `production.env`:
   ```env
   # Docker MySQL
   SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/setcardgame?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true
   SPRING_DATASOURCE_USERNAME=setcardgame
   SPRING_DATASOURCE_PASSWORD=change-me-strong-password
   DOCKER_MYSQL_ROOT_PASSWORD=change-me-root-password

   # JWT Security
   JWT_SECRET=your-very-strong-jwt-secret-key
   JWT_EXPIRATION_TIME=3600000

   # Super Admin Credentials
   SUPER_ADMIN_USERNAME=admin
   SUPER_ADMIN_PASSWORD=your-super-admin-password

   # Swagger UI (disabled in production)
   SPRINGDOC_SWAGGER_UI_ENABLED=false
   ```

   - `SPRING_DATASOURCE_USERNAME` / `SPRING_DATASOURCE_PASSWORD` create the MySQL user on first start; `DOCKER_MYSQL_ROOT_PASSWORD` sets the MySQL root password.
   - **Important:** these values are applied only when the MySQL data volume is created for the first time. If you change them later, either reset the volume (`down -v`) or alter the user manually.
   - Keep `production.env` out of version control; it is listed in `.gitignore`.

## Running in Production

### Pull the app image
```bash
docker pull sranker/set-card-game-server:latest
```

### Start the stack:
```bash
docker compose -f docker-compose.prod-mysql.yml up -d
```

### Update to the latest image:
```bash
docker pull sranker/set-card-game-server:latest
docker compose -f docker-compose.prod-mysql.yml up -d --force-recreate app
```

### Rebuild the image locally (maintainers):
```bash
docker build -t sranker/set-card-game-server:latest .
docker push sranker/set-card-game-server:latest
```

### View logs:
```bash
docker compose -f docker-compose.prod-mysql.yml logs -f app
```

### Stop the application:
```bash
docker compose -f docker-compose.prod-mysql.yml down
```

### Full reset (deletes the database volume):
```bash
docker compose -f docker-compose.prod-mysql.yml down -v
```

## Database data import / backup

The MySQL container only reads `/docker-entrypoint-initdb.d` on a fresh volume, and no backup file is bind-mounted in production (a missing host path would prevent MySQL from starting). To load a backup manually:

```powershell
Get-Content backups\setcardgame_backup_YYYYMMDD_HHMMSS.sql |
  docker exec -i set-card-game-mysql-prod-mysql mysql -uroot -p$env:DOCKER_MYSQL_ROOT_PASSWORD setcardgame
```

The portable dump uses `utf8mb4_unicode_ci` (not the MySQL 8-only `utf8mb4_0900_ai_ci`), so it imports into MySQL 8 and MariaDB 10.4+.

## Autostart on Windows

Docker Desktop only starts after sign-in. To bring the stack up automatically:
1. Enable "Start Docker Desktop when you sign in" (Settings → General).
2. Create a Startup `.bat` (or a Task Scheduler task triggered "At log on" with a delay):
   ```bat
   @echo off
   timeout /t 30 /nobreak >nul
   cd /d "C:\path\to\SETCardGameServer"
   docker compose -f docker-compose.prod-mysql.yml up -d
   ```
Because `restart: unless-stopped` is set, running containers also come back once Docker Engine is ready.

## Security Notes

- `production.env` contains sensitive information and is ignored by git
- Use strong passwords and JWT secrets in production
- Never commit `production.env` to version control
- Swagger UI is disabled in production via `SPRINGDOC_SWAGGER_UI_ENABLED=false`; `/api-docs` still returns the OpenAPI JSON, `/swagger.html` returns 404
- `.dockerignore` keeps `production.env`, `backups/`, `.git`, `target/` out of the build context

## Ports

- **Application**: 8080
- **MySQL (host)**: 3307 → 3306
- **Redis (host)**: 6380 → 6379

## Health Check

- **Main Application**: http://your-server:8080
- **Swagger UI**: disabled in production (`/swagger.html` → 404)
- **OpenAPI JSON**: http://your-server:8080/api-docs
