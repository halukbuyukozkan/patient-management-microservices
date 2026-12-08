# Patient Management – Microservices

A patient management system built with **Java 21 & Spring Boot**, split into independent microservices.

| Service | Responsibility | Communication |
|---|---|---|
| api-gateway | Single entry point, JWT validation | REST (Spring Cloud Gateway) |
| auth-service | Login, JWT issuing & validation | REST, PostgreSQL |
| patient-service | Patient CRUD | REST, PostgreSQL |
| billing-service | Creates billing accounts | gRPC |
| analytics-service | Consumes patient events | Kafka |

**Tech:** Spring Boot, Spring Cloud Gateway, Spring Security, JWT, gRPC, Kafka, PostgreSQL, Docker, REST Assured

## Run

```bash
docker compose up --build
```

API is served at `http://localhost:4004`.

## Try it

```bash
# 1. Login (seeded user)
curl -X POST http://localhost:4004/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"testuser@test.com","password":"password123"}'

# 2. Use the returned token
curl http://localhost:4004/api/patients -H "Authorization: Bearer <token>"
```

Ready-made requests are in `api-requests/` and `grpc-requests/`. API docs: `http://localhost:4004/api-docs/patients`

## Integration tests

With the stack running:

```bash
cd integration-tests && mvn test
```
