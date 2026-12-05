---
description: Cross-stack infrastructure, environment topology, secrets management, database credential hardening, Docker security, and CLI execution invariants. Read before creating or modifying Dockerfiles, compose files, cloud manifests, environment configs, or deployment scripts.
---

# Infrastructure, Containers & Security

Durable standards for deployment topology, environment configuration, container hardening, and operational hygiene across local and cloud environments. Inspect the repository's existing `infra/` directory and `PRODUCT.md` **Deployment Target** before provisioning or modifying infrastructure.

---

## 1. Environment & Topology Discovery

- **Inspect Existing Topology First:** Before writing deployment configs, check `infra/`, compose files, cloud manifests (GCP Cloud Run/GKE, AWS ECS/EKS, Kubernetes), and `.env.example` to determine whether the project runs locally via Docker Compose, in a managed cloud runtime, or as a standalone binary.
- **Centralize Infra Files in `infra/`:** Keep Dockerfiles (when multi-service), Docker Compose manifests, reverse-proxy configs (Nginx/Caddy), and deployment definitions organized under `infra/` rather than scattered across the repository root.
- **1:1 Identifier Parity:** Use the exact same `<service>` identifier across container names, compose service keys, cloud service names, route prefixes (`/api/<service>/v1`), and telemetry tags.

---

## 2. Secrets & Environment Variable Handling

- **Never Commit Secrets:** Never hardcode API keys, tokens, signing secrets, or passwords in source code, Dockerfiles, compose files, or test fixtures.
- **Maintain `.env.example` & `.gitignore` from Day One:**
  - Every environment variable consumed by the application must be documented in `.env.example` with safe placeholder values.
  - Ensure `.gitignore` covers secrets, dependency trees, build outputs, and logs from the first commit:

| Stack / Scope | Mandatory `.gitignore` Entries |
| :--- | :--- |
| **General / Secrets** | `.env`, `*.env*.local`, `*.log`, `.DS_Store` |
| **Node / Frontend** | `node_modules/`, `dist/`, `.next/` |
| **Python** | `venv/`, `.venv/`, `__pycache__/`, `*.pyc` |
| **Rust / Go** | `target/`, `bin/` |

- **Environment-Calibrated Secret Sourcing:**
  - *Local / Dev:* Load secrets from gitignored `.env` files.
  - *Staging / Production:* Bind secrets via the target platform's secret manager (GCP Secret Manager, AWS Secrets Manager, Kubernetes Secrets)—never bake `.env` files into container images.

---

## 3. Database & Stateful Service Hardening

- **Zero Unauthenticated Instances:** Every database, cache, and vector store must require authentication—even on local Docker networks.
- **Explicit Auth on Default-Open Services:** Services that ship without authentication by default (such as **Redis** and **Qdrant**) must be explicitly configured with a password or API key in compose/config files.
- **Ban Default Credentials:** Never use default superuser credentials (`postgres`/`postgres`, `root`/`root`, `admin`/`admin`). Always provision a named application user with least-privilege permissions and a strong password:
  - *Dev / Local:* Strong, project-themed passwords stored in `.env` (e.g., `@ProjectName2026!`).
  - *Production:* High-entropy generated secrets injected via managed secret stores.

---

## 4. Container & Docker Hardening

- **Multi-Stage Builds:** Always separate build/compile stages (SDKs, compilers, package managers) from the final runtime stage.
- **Minimal Runtime & Non-Root User:**
  - Use minimal runtime base images (distroless, slim, or Alpine where compatible) with zero build tools or dev dependencies in the final layer.
  - Create and switch to a dedicated non-root `USER` before `ENTRYPOINT` / `CMD`.
- **Verify Base Image Tags Live (Never Guess `FROM`):** AI training data contains outdated image tags with known CVEs. Always look up the current stable/LTS tag from the official registry before writing any `FROM` line in a `Dockerfile` or compose manifest.

---

## 5. Package Managers & CLI Execution Discipline

- **Canonical Toolchain Hygiene:**
  - Use `pnpm` (never `npm` or `yarn`) for Node/TypeScript projects.
  - Use an isolated `venv` / `uv` environment (never global `pip`) for Python projects.
  - Never install global packages or add new third-party dependencies without explicit approval.
- **Persistent Output & Background Process Tracking:**
  - Pipe long-running builds, migrations, or test runs so output remains visible and persisted: `cmd 2>&1 | tee process.log`.
  - Capture the PID immediately when starting background processes: `cmd > process.log 2>&1 & echo $!`.
  - Use explicit exit-code checks rather than blind `&&` chains when an intermediate step may fail silently.