# TrustVault

TrustVault is a security-first document-sharing web application built with Node.js, Express, TypeScript, PostgreSQL, Prisma ORM, and a React + Vite frontend. Every authorization check is enforced server-side on fresh database state with immediate revocation, private file storage, and an append-only, SHA-256 hash-chained audit trail.

---

## Architecture

```text
prisma/
  schema.prisma                  # User, Document, DocumentAccess, AuditLog, Session models & enums
  migrations/
    0001_init/migration.sql             # Core tables + uq_document_access_active partial unique index
    0002_sessions/migration.sql         # PostgreSQL express-session backing table
    0003_password_reset_tokens/         # Hashed single-use password reset tokens (15m TTL)
src/
  config/env.ts                  # Startup Zod env validation (fails fast on weak/missing config)
  db/prisma.ts                   # Singleton pg.Pool + PrismaClient + graceful disconnect
  middleware/
    requireAuth.ts               # Verifies session & reloads live user/role from PostgreSQL
    errorHandler.ts              # Typed AppError classes & sanitized error responses
    rateLimit.ts                 # Rate limiters for login (15/15m) and upload (30/15m)
  services/
    authService.ts               # Argon2id signup/login & user lookup
    accessService.ts             # Central resolveDocumentAccess(userId, documentId)
    documentService.ts           # Upload, list, view, stream download, share, revoke, soft-delete
  audit/auditService.ts          # Advisory-locked SHA-256 hash-chain writer & global verifier
  storage/storageService.ts      # Private UUID storage + path-traversal containment guards
  routes/
    auth.routes.ts               # /api/auth/{signup,login,logout,me}
    document.routes.ts           # /api/documents/*
    audit.routes.ts              # /api/documents/:id/audit & /api/audit/verify
  utils/
    crypto.ts                    # Argon2id hashing + deterministic audit SHA-256 canonicalization
    validation.ts                # Zod schemas, filename sanitizer, magic-byte & OOXML validators
  tests/                         # Vitest + Supertest integration tests against real PostgreSQL
client/                          # Minimal React + Vite UI using cookie credentials (no localStorage JWTs)
```

---

## Security Design

1. **Centralized Server-Side Authorization (`resolveDocumentAccess`)**
   - Every document endpoint loads the target document and evaluates [`resolveDocumentAccess(userId, documentId)`](src/services/accessService.ts) directly against PostgreSQL with **zero caching**.
   - Returns `"none" | "view" | "download" | "owner"`.
   - Soft-deleted documents (`deleted_at IS NOT NULL`), deleted accounts, and revoked grants immediately resolve to `"none"`.
   - Client-supplied `ownerId`, `userId`, `permission`, or `role` parameters cannot escalate privileges.

2. **Immediate Revocation & Active-Grant Uniqueness**
   - Grants are stored in `document_access` with `revoked_at` initially `NULL`.
   - PostgreSQL partial unique index `uq_document_access_active` on `(document_id, user_id) WHERE revoked_at IS NULL` prevents duplicate active grants even under concurrent requests while preserving revoked grant rows for audit history and allowing later re-sharing.
   - Revoking sets `revoked_at = now()`, immediately blocking metadata views, downloads, and shared listings—even across existing sessions or re-logins.

3. **Authentication & Server-Side Sessions**
   - Passwords are hashed with **Argon2id** (`argon2`), with dummy hash verification on unknown emails to reduce timing side channels.
   - Sessions are stored in PostgreSQL (`sessions` via `connect-pg-simple`) using an `HttpOnly`, `SameSite=Lax` cookie (`Secure` in production).
   - `req.session.regenerate()` issues a fresh session ID on signup and login (preventing session fixation), and `logout` deletes the session row in PostgreSQL.
   - `requireAuth` reloads the active user from PostgreSQL on every request so role changes or account deletions take effect immediately.

4. **Private Document Storage & Upload Validation**
   - Uploads are capped at **20 MB** and validated against allowlisted extensions, MIME types, and **actual file content / magic bytes** (`%PDF-`, PNG, JPEG, strict UTF-8 plain text, and ZIP central-directory signatures `[Content_Types].xml` + `word/` or `xl/` for DOCX/XLSX).
   - Files are saved outside any web-served directory under a random `crypto.randomUUID()` `storage_key` with strict root-prefix path checks (`resolveSafeStoragePath`).
   - Downloads require `"download"` or `"owner"` access and stream with `Content-Disposition: attachment`, `X-Content-Type-Options: nosniff`, and `Cache-Control: no-store`.
   - `VIEW` permission exposes metadata (and a sanitized 2,000-character excerpt for `text/plain`), never raw binary files or rendered HTML/SVG.

5. **Append-Only, Tamper-Evident Audit Trail**
   - All 15 security actions (`LOGIN_SUCCESS`, `LOGIN_FAILURE`, `DOCUMENT_UPLOADED`, `DOCUMENT_SHARED`, `DOCUMENT_ACCESS_REVOKED`, `DOCUMENT_VIEWED`, `DOCUMENT_DOWNLOADED`, `DOCUMENT_VIEW_DENIED`, `DOCUMENT_DOWNLOAD_DENIED`, `DOCUMENT_SHARE_DENIED`, `DOCUMENT_REVOKE_DENIED`, `DOCUMENT_DELETE_DENIED`, `DOCUMENT_DELETED`, `AUDIT_VIEWED`, `AUDIT_VERIFIED`) write **exactly one** row per event with actor, action, document, target user, timestamp, result, IP, and user agent.
   - Concurrency is serialized via `pg_advisory_xact_lock(hashtext('trustvault_audit_chain'))`, computing:
     `SHA256(previousHash|actorId|action|documentId|targetUserId|result|ipAddress|userAgent|occurredAtIso)` (excluding `id` to avoid sequence circularity).
   - `GET /api/audit/verify?documentId=...` verifies the **entire global chain** (monotonic ID ordering, hash linkage, SHA-256 entry hashes, and trailing `audit_logs_id_seq` tip) so tampering or deletion anywhere in `audit_logs` is detected while allowing non-transactional PostgreSQL sequence jumps.

---

## Local Setup

### Prerequisites

- Node.js >= 20 LTS
- PostgreSQL >= 16

### 1. Configure Environment Variables

```powershell
Copy-Item .env.example .env
```

Edit `.env` with local PostgreSQL credentials and a strong random `SESSION_SECRET` (at least 32 characters).

| Variable               | Required                     | Description                                                     |
| ---------------------- | ---------------------------- | --------------------------------------------------------------- |
| `DATABASE_URL`         | Yes (dev/prod)               | Primary PostgreSQL connection URL                               |
| `TEST_DATABASE_URL`    | Yes (`test`)                 | Isolated PostgreSQL URL used when `NODE_ENV=test`               |
| `SESSION_SECRET`       | Yes                          | Cookie signing secret (minimum 32 chars)                        |
| `PORT`                 | No (default `3000`)          | HTTP listen port                                                |
| `NODE_ENV`             | No (`development`)           | `development`, `test`, or `production`                          |
| `STORAGE_DIR`          | No (`./private_uploads`)     | Private local upload directory                                  |
| `CORS_ORIGIN`          | No (`http://localhost:5173`) | Comma-separated explicit allowed origins (never `*`)            |
| `TRUST_PROXY`          | No (`1`)                     | Express `trust proxy` setting for reverse proxies               |
| `SERVE_STATIC_CLIENT`  | No (`false`)                 | Set `"true"` to serve compiled `client/dist` from Express       |
| `DEV_SHOW_RESET_TOKEN` | No (`false`)                 | Dev-only preview of reset tokens (hard-blocked in `production`) |

### 2. Create Databases & Install Dependencies

```powershell
psql -U postgres -c "CREATE DATABASE trustvault;"
psql -U postgres -c "CREATE DATABASE trustvault_test;"

npm install
npm run generate
npm run client:install
```

### 3. Run Migrations

```powershell
# Primary database
npm run migrate

# Isolated test database (PowerShell)
$env:DATABASE_URL="postgresql://user:password@localhost:5432/trustvault_test"
npm run migrate:deploy
Remove-Item Env:DATABASE_URL
```

### 4. Start Development Servers

```powershell
# Terminal 1: Backend API (http://localhost:3000)
npm run dev

# Terminal 2: React + Vite UI (http://localhost:5173, proxies /api to :3000)
npm run client:dev
```

---

## Running Tests & Quality Checks

All integration tests execute sequentially (`vitest.config.ts`) against the real Express HTTP app and `TEST_DATABASE_URL`:

```powershell
npm test
npm run lint
npm run format:check
npm run build
npm run client:build
```

Targeted security guarantee suites:

- `src/tests/g1-unauthorized-access.test.ts` — G1: No unauthorized access
- `src/tests/g2-immediate-revocation.test.ts` — G2: Immediate revocation
- `src/tests/g3-permission-levels.test.ts` — G3: Permission levels (`VIEW` vs `DOWNLOAD`)
- `src/tests/g4-owner-only-control.test.ts` — G4: Owner-only control
- `src/tests/g5-audit-trail.test.ts` — G5: Complete & tamper-evident audit trail

---

## Deployment

### Single-Container / Docker Compose

1. Create a production `.env` (never commit it) with `POSTGRES_PASSWORD`, a cryptographically random `SESSION_SECRET` (32+ characters), and your HTTPS `CORS_ORIGIN`.
2. Build and start PostgreSQL, migration runner, and TrustVault:

```bash
docker compose up --build -d
```

3. Terminate TLS at a reverse proxy (Nginx, Caddy, or Cloud Load Balancer) forwarding `X-Forwarded-Proto: https` and `X-Forwarded-For` with `TRUST_PROXY=1` so `Secure` cookies and audit IP logging function properly.

### GitHub Repository & Cloud Deployment

- **GitHub Repository:** `https://github.com/megha1115/Trustvault`
- **Unified Full-Stack Build:** `npm run build` generates the Prisma client, compiles TypeScript to `dist/`, installs frontend dependencies if missing, and builds the React SPA into `client/dist/`.
- **Express Production Static Hosting:** When `NODE_ENV=production` (or `SERVE_STATIC_CLIENT=true`), Express serves `client/dist/` directly with SPA fallback for all non-`/api/*` routes.
- **Included Platform Configs:**
  - **Render (`render.yaml`):** Full-stack Node web service + PostgreSQL database blueprint (`SERVE_STATIC_CLIENT=true`, health check `/api/health`).
  - **Railway (`railway.json`):** Builds and deploys the Node server + client (`npx prisma migrate deploy && npm start`, health check `/api/health`).
  - **Vercel (`vercel.json`) / Netlify (`netlify.toml`) / GitHub Pages (`.github/workflows/deploy-pages.yml`):** Serves the compiled React client SPA cleanly and supports `VITE_API_BASE_URL` when pointing to a separately hosted backend API (remember to include the frontend origin in backend `CORS_ORIGIN`).

### Recommended Production Database Hardening

After migrations complete via a privileged migration role, use a separate runtime DB user for `DATABASE_URL` with `UPDATE` and `DELETE` privileges revoked on `audit_logs`:

```sql
REVOKE UPDATE, DELETE ON TABLE audit_logs FROM trustvault_app_role;
```
