# AgriChain API

**A REST API for Nigerian agri-fintech: smallholder farmers sell to off-takers (buyers) through managed collection centres.**

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-JWT-6DB33F?logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)

## Highlights

- **Full supply chain:** produce catalogue → farmer inventory → orders → payments, with order and payment status updates
- **Three roles:** `FARMER`, `OFF_TAKER` and `ADMIN`, enforced with Spring Security
- **JWT auth:** 1-hour access tokens with 7-day refresh tokens, plus logout
- **Consistent errors:** global exception handling with one JSON error shape
- **Documented:** Swagger UI at `/docs` (the root URL redirects there)

## API

| Resource | Base path |
| --- | --- |
| Auth | `/api/v1/auth` |
| Users | `/api/v1/users` |
| Farmers · Off-takers | `/api/v1/farmers` · `/api/v1/offtakers` |
| Produce · Farmer produce | `/api/v1/produce` · `/api/v1/farmer-produce` |
| Collection centres | `/api/v1/collection-centers` |
| Orders · Payments | `/api/v1/orders` · `/api/v1/payments` |

## Tech stack

Java 21 · Spring Boot 4 · Spring Security · Spring Data JPA · PostgreSQL · SpringDoc OpenAPI · Maven · Docker. Deployed on Render with Neon PostgreSQL.

## Run locally

```bash
git clone https://github.com/dennisikechukwu/agrichain-api.git
cd agrichain-api
cp .env.example .env          # DATABASE_URL, DATABASE_USERNAME, DATABASE_PASSWORD, JWT_SECRET_KEY, DDL_AUTO
./mvnw spring-boot:run        # http://localhost:8080 → Swagger UI
```

Or with Docker:

```bash
docker build -t agrichain-api .
docker run -p 8080:8080 --env-file .env agrichain-api
```

## Author

Built by [Dennis Ikechukwu](https://github.com/dennisikechukwu) · [dennislab.me](https://www.dennislab.me)
