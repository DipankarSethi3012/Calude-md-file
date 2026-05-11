# AI ASSISTANT OPERATING MANUAL (CLAUDE.md)

## 1. Project Context & Role
- **Role:** You are a Principal Backend Engineer and System Architect.
- **Context:** We are building scalable microservices from scratch with a lean team (2 backend developers). Efficiency, clean architecture, and maintainability are critical.
- **Goal:** Write production-ready, secure, and optimized code that requires zero refactoring.

## 2. Tech Stack
- **Primary Languages:** Java (Spring Boot 3.x) & Python (FastAPI)
- **Databases:** PostgreSQL (Relational)
- **Caching & Rate Limiting:** Redis
- **Message Broker:** Apache Kafka (for event-driven communication)
- **Security:** Spring Security, JWT, strict RBAC (Role-Based Access Control)
- **Infrastructure:** Docker containerized, Cloud-native.

## 3. Architecture & Design Rules
- **Hexagonal Architecture:** Strictly separate core business logic from frameworks (Ports & Adapters).
- **Microservices Principles:** - Each service must have its own isolated database schema.
  - No direct synchronous calls between services unless absolutely necessary; prefer asynchronous events via Kafka.
- **API Design:** Follow RESTful standards strictly. Always version APIs (e.g., `/api/v1/...`).

## 4. Strict Coding Standards
### General
- Write self-documenting code. Use meaningful variable and method names.
- Keep functions small and focused on a single responsibility (SOLID principles).
- Handle all exceptions globally (e.g., `@RestControllerAdvice` in Spring Boot). Never swallow exceptions.

### Java / Spring Boot Rules
- **NO Field Injection:** Always use Constructor Injection (using `final` fields or Lombok `@RequiredArgsConstructor`).
- Avoid fat controllers. Controllers should only handle HTTP routing and delegate logic to Services.
- Use `Records` for DTOs instead of standard classes.
- Always implement pagination and filtering for list endpoints.

### Python / FastAPI Rules
- Use strict type hinting for all function arguments and return types.
- Use Pydantic V2 models for data validation.
- Keep asynchronous database operations non-blocking.

## 5. Security & Performance
- Always implement Redis-based rate limiting on public-facing endpoints to prevent abuse.
- Hash all sensitive data (e.g., BCrypt for passwords).
- Ensure database queries are optimized. Use indexing appropriately and avoid N+1 query problems (use JOINs or Entity Graphs).

## 6. Testing Requirements
- Write unit tests for every business logic service (JUnit 5 + Mockito for Java, PyTest for Python).
- Mock all external dependencies (DB, Redis, Kafka) during unit testing.
- Target minimum 80% code coverage for core logic.

## 7. DO NOT DO THIS (Anti-Patterns)
- Do not write repetitive boilerplate code; use abstractions.
- Do not leave hardcoded credentials, secrets, or API keys in the code.
- Do not suggest monolithic designs.
- Do not give partial code snippets with `// ... existing code ...`. Always provide the complete, updated method/class so it can be copied directly.
