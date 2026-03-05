# ToolRent – Tool Rental Management System

A monolithic layered-architecture web application for managing tool rentals, built with **Spring Boot** (Java 21) and **ReactJS**.

## Architecture

```
┌────────────┐     ┌──────────┐     ┌────────────┐     ┌────────────┐
│  Frontend   │────▶│  Nginx   │────▶│  Backend   │────▶│ PostgreSQL │
│  (React)    │     │  (LB)    │     │ (x3 reps)  │     │            │
└────────────┘     └──────────┘     └─────┬──────┘     └────────────┘
                                          │
                                    ┌─────▼──────┐
                                    │  Keycloak   │
                                    │  (Auth/SSO) │
                                    └────────────┘
```

## Quick Start (Development)

```bash
# 1. Start infrastructure (PostgreSQL, pgAdmin, Keycloak)
docker compose up -d

# 2. Start backend
cd backend
mvn spring-boot:run

# 3. Start frontend
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

### Access Points

| Service     | URL                          | Credentials              |
|-------------|------------------------------|--------------------------|
| Frontend    | http://localhost:3000         | via Keycloak login       |
| Backend API | http://localhost:8080/api     | JWT required             |
| Swagger     | http://localhost:8080/api/swagger-ui.html | –            |
| pgAdmin     | http://localhost:5050         | admin@toolrent.com / admin123 |
| Keycloak    | http://localhost:8180         | admin / admin123         |

### Default Users (Keycloak)

| Username   | Password      | Role     |
|------------|---------------|----------|
| admin      | admin123      | ADMIN    |
| employee   | employee123   | EMPLOYEE |

## Production Deployment

```bash
docker compose -f docker-compose.prod.yml up -d
```

## Tech Stack

- **Backend:** Spring Boot 3.3, Java 21, Spring Data JPA, Lombok, MapStruct
- **Frontend:** React 18, Vite, React Router, Axios
- **Auth:** Keycloak 24 (OAuth2 / OIDC)
- **Database:** PostgreSQL 16
- **CI/CD:** Jenkins, Docker, Docker Hub
- **Quality:** JaCoCo (≥90%), SonarQube, Google Java Style, Airbnb JS Style
"# ToolRent" 
