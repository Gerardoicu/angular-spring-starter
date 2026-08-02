# Angular Spring PostgreSQL Foundation

Reusable starter for a standalone Angular application, a Spring Boot backend,
and local PostgreSQL.

## Prerequisites

- Node.js `>=24.15.0 <25`
- npm from the same Node installation
- JDK 25
- Docker Desktop or Docker Engine with Docker Compose
- Git

Use the Maven Wrapper in `backend/`; no separate Maven installation is required.

## Setup

Windows PowerShell:

```powershell
$env:Path = 'C:\Program Files\nodejs;' + $env:Path
$env:JAVA_HOME = '<path-to-jdk-25>'
$env:Path = "$env:JAVA_HOME\bin;" + $env:Path
cd frontend
npm.cmd install
cd ..
```

macOS/Linux:

```sh
export JAVA_HOME=<path-to-jdk-25>
export PATH="$JAVA_HOME/bin:$PATH"
cd frontend
npm install
cd ..
```

Optional local environment:

```sh
cp .env.example .env
```

## Run

Start PostgreSQL:

```sh
docker compose up -d db
```

Start the backend.

Windows:

```powershell
$env:JAVA_HOME = '<path-to-jdk-25>'
$env:Path = "$env:JAVA_HOME\bin;" + $env:Path
Set-Location backend
.\mvnw.cmd spring-boot:run
Set-Location ..
```

macOS/Linux:

```sh
export JAVA_HOME=<path-to-jdk-25>
export PATH="$JAVA_HOME/bin:$PATH"
cd backend
./mvnw spring-boot:run
cd ..
```

Start the frontend.

Windows:

```powershell
cd frontend
npm.cmd start
```

macOS/Linux:

```sh
cd frontend
npm start
```

Frontend: `http://localhost:4200`

Backend health: `http://localhost:8080/api/v1/health`

## Test

Frontend unit tests.

Windows:

```powershell
cd frontend
npm.cmd test
```

macOS/Linux:

```sh
cd frontend
npm test
```

Frontend production build.

Windows:

```powershell
cd frontend
npm.cmd run build
```

macOS/Linux:

```sh
cd frontend
npm run build
```

Backend tests.

Windows:

```powershell
Set-Location backend
.\mvnw.cmd test
Set-Location ..
```

macOS/Linux:

```sh
cd backend
./mvnw test
cd ..
```

Stop local PostgreSQL without deleting the named volume:

```sh
docker compose down
```

## Create a project from this template

When creating an application from this foundation, rename these identifiers:

- Repository/application name: `angular-spring-postgresql-foundation`
- Java group/package: `com.example.foundation`
- Maven artifact: `backend`
- Frontend title: `Application Foundation`
- Local database name: `app_foundation`

Keep Flyway as the only schema-change authority. Add business tables through new
versioned migrations under `backend/src/main/resources/db/migration/`.
