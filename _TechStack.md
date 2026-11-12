## Tech Stack

This project is built on a modern, scalable, cloud-native architecture designed for enterprise HR operations, high data security, and automated background processing.

### Core Backend
* **Language:** Java 25 (LTS)
* **Framework:** Spring Boot 4.1+
* **Security & Auth:** Spring Security 6 + OAuth2 / OIDC (Keycloak or Okta) with Role-Based Access Control (RBAC) and Multi-Factor Authentication (MFA).
* **API Documentation:** SpringDoc OpenAPI 3 (Swagger UI).

### Data & Storage
* **Primary Database:** PostgreSQL 16+ (with Row-Level Security (RLS) for strict tenant data isolation).
* **Caching & Session Store:** Redis (for distributed caching, rate limiting, and session management).
* **Object Storage:** AWS S3 (for storing employee contracts, payslips, tax forms, and ID documents).

### Asynchronous Processing & Scheduling
* **Job Scheduler:** JobRunr or Quartz Scheduler (for recurring monthly payroll runs, and tax report generation).

### Document & Notification Engines
* **PDF & Report Generation:** OpenPDF (generating payslips, tax certificates, and employment letters).
* **Email & Alerts:** AWS SES (automated leave approvals, onboarding invites, and password resets).

### DevOps, Testing & Observability
* **Build Tool:** Maven
* **Containerization:** Docker & Docker Compose (for local development environments).
* **Orchestration:** Kubernetes (Kustomize for production deployment).
* **Testing:** JUnit 5, Mockito, Testcontainers (Spinning up real PostgreSQL, Redis).
* **Observability:** Prometheus and Grafana.
* **CI/CD:** GitHub Actions (automated testing, SonarQube static analysis, and Docker image builds).