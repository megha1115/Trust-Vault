# TrustVault Features (`features.md`)

Complete inventory of features currently implemented in TrustVault across authentication, document security, previews, audit logging, UI/UX, and deployment infrastructure.

---

## 1. Authentication, Recovery & Session Security

- **Email-Verified Account Signup with 6-Digit OTP (`POST /api/auth/signup/request` & `/api/auth/signup/verify`):**
  - New users fill in their details (`name`, optional `organization`, optional `jobTitle`, `email`, `password` minimum 10 chars) and click **Create account**, which dispatches a single-use 6-digit OTP to their entered email (`SignupVerificationCode` table, `0009_signup_verification_codes`, `SIGNUP_VERIFICATION` outbox job).
  - Account creation (`UserRole.USER` enforced regardless of payload, Argon2id hashing `memoryCost: 19456`, `timeCost: 2`, `parallelism: 1`) and sign-in happen only after entering the 6-digit OTP (`Verify OTP & Sign in`), protected by salted SHA-256 `(email:code)` hashing, constant-time comparison, 5-attempt lockout, single-use atomic claim, session creation, and G5 `LOGIN_SUCCESS`/`LOGIN_FAILURE` audit logging. Outside test mode, unverified direct calls to `POST /api/auth/signup` without a valid OTP are rejected.
- **Password Login (`POST /api/auth/login`):**
  - Verifies email + password against PostgreSQL, using precomputed dummy Argon2id verification (`verifyDummyPassword`) on unknown emails to equalize timing.
  - Regenerates the session ID on authentication and writes a G5 `LOGIN_SUCCESS` (`SUCCESS`) or `LOGIN_FAILURE` (`DENIED`) audit log entry.
- **6-Digit Email Verification Code Recovery (`Forgot password?`):**
  - Inside **Forgot password?**, users can fall back to `Continue with 6-Digit Email Code` (`POST /api/auth/email-login/request` & `/verify`, `EmailLoginCode`, `0005_email_login_codes`) with anti-enumeration `200` responses, no code exposure in HTTP responses, 5-attempt lockout, single-use consumption, PostgreSQL session creation, and G5 `LOGIN_SUCCESS`/`LOGIN_FAILURE` audit logging.
- **Password Reset Links (`POST /api/auth/forgot-password`, `POST /api/auth/reset-password`):**
  - Issues cryptographically random 32-byte URL-safe tokens hashed with SHA-256 and a 15-minute TTL (`PasswordResetToken`, `0003_password_reset_tokens`), plus `/?resetToken=...` frontend deep-link loading.
  - Consumes reset tokens atomically single-use, re-hashes with Argon2id, and invalidates all active sessions for the user across devices.
- **Google Identity Sign-In API (`GET /api/auth/google/config`, `POST /api/auth/google`):**
  - Backend endpoint verifying RS256 Google ID tokens against Google's JWKS (`https://www.googleapis.com/oauth2/v3/certs`), matching active TrustVault accounts, creating standard `tv_sid` sessions, and writing `LOGIN_SUCCESS`/`LOGIN_FAILURE` audit rows (inactive unless `GOOGLE_CLIENT_ID` is configured; no Google button is currently rendered in `client/src/App.tsx`).
- **User Profile & Authenticated Password Change (`PATCH /api/auth/profile`, `POST /api/auth/change-password`):**
  - Read-only profile detail cards (`name`, `organization`, `jobTitle`, `phone`, `bio`) unlocked via explicit **Edit** toggle.
  - Collapsible **Change Password** panel requiring the current password, rotating the active session ID, and deleting all other device sessions.
- **Server-Side Sessions & Live Re-Verification (`src/middleware/requireAuth.ts`):**
  - PostgreSQL-backed sessions (`sessions` table via `connect-pg-simple`, `tv_sid` cookie with `HttpOnly`, `SameSite=Lax`, 8-hour TTL).
  - Reloads user existence and live database `role` from PostgreSQL on every authenticated request; deleted accounts lose access immediately.
- **PostgreSQL Distributed Rate Limiting (`src/middleware/rateLimit.ts`):**
  - Shared `rate_limits` bucket table (`0006_email_outbox_and_rate_limits`) enforcing `15` attempts / 15 min on authentication (`loginRateLimiter`), `30` / 15 min on uploads (`uploadRateLimiter`), and `10` / 15 min on password reset (`passwordResetRateLimiter`).

---

## 2. Email Delivery & Transactional Outbox

- **SMTP & Gmail Integration (`src/services/emailService.ts`):**
  - Pooled Nodemailer transport supporting explicit SMTP hosts or inferred `smtp.gmail.com:587` configuration, normalizing 16-character Gmail App Passwords, pre-warming IPv4 DNS lookups, and exposing `/api/auth/email/config` health checks.
  - Fail-closed behavior in production (`HTTP 503` if SMTP credentials are missing).
- **Durable Email Outbox (`src/services/emailQueueService.ts`):**
  - Persists reset-link and OTP email jobs in `email_outbox` (`FOR UPDATE SKIP LOCKED` locking, retry backoff, stale processing lock recovery), redacts raw tokens/codes at rest after completion, and drains inline inside requests when `VERCEL=1`.

---

## 3. Private Document Upload, Validation & Persistent Storage

- **Dual Upload Paths (Direct Multipart & Chunked Upload):**
  - Direct `multipart/form-data` uploads (`POST /api/documents`) for files up to `2 MB` client threshold (max `4.5 MB` Vercel serverless payload).
  - Automatic **2 MB parallel chunked upload** pipeline (`POST /api/documents/uploads`, `PUT /api/documents/uploads/:uploadId/chunks/:chunkIndex` with retry, `POST /api/documents/uploads/:uploadId/complete`, `DELETE /api/documents/uploads/:uploadId`) supporting files up to **20 MB** (`MAX_FILE_SIZE_BYTES`) across serverless environments (`upload_sessions`, `upload_chunks`, `0008_chunked_uploads`).
- **Staged Drag-and-Drop & Explicit Upload Confirmation:**
  - Dedicated upload dropzone and workspace-wide drag-and-drop overlay (`workspaceDragOver`) with flicker-free nested drag tracking and client-side type/size validation.
  - Staged files wait for the user to click **Upload** before transferring, display live upload progress percentage, and auto-close the upload tray on completion.
- **Strict File Type, Magic-Byte & Traversal Checks (`src/utils/validation.ts`):**
  - Supports **6 formats**: `PDF` (`%PDF-`), `PNG` (8-byte magic header), `JPEG` (`FF D8 FF`), `TXT` (UTF-8 printable characters without NUL/control bytes), `DOCX` (ZIP EOCD/central-directory `[Content_Types].xml` + `word/`), and `XLSX` (`[Content_Types].xml` + `xl/`).
  - Normalizes backslashes/path separators to sanitize filenames (`MAX_FILENAME_LENGTH = 200`) and stores files under generated UUID storage keys.
- **Persistent PostgreSQL Blob Storage (`src/storage/storageService.ts`):**
  - Persists full uploaded binary bytes in PostgreSQL `document_blobs` (`0007_document_blobs`) and rehydrates local/ephemeral files cleanly via `ensureLocalPrivateFile` across cold starts.
  - Transactional soft-delete (`documents.deletedAt`, active grant revocation, `DOCUMENT_DELETED` audit) followed by deferred physical and preview-cache cleanup.

---

## 4. Access Control & Document Sharing (Guarantees G1–G4)

- **Central Zero-Cache Authorization (`src/services/accessService.ts`):**
  - `resolveDocumentAccess` and `loadDocumentAndResolveAccess` read fresh user, document (`deletedAt IS NULL`), ownership, `ADMIN` role, and active `document_access` rows from PostgreSQL on every request with zero authorization caching.
- **Single & Batch Sharing (`POST /api/documents/:id/share`):**
  - Share with one recipient or up to **50** queued recipients at once with per-recipient `VIEW` or `DOWNLOAD` permissions and partial-failure status feedback.
  - Workspace collaborator quick-add email chips and queued recipient pills in `client/src/App.tsx`.
  - Database-enforced **partial unique index** (`uq_document_access_active` on `(document_id, user_id) WHERE revoked_at IS NULL`) preventing concurrent duplicate active grants while preserving revoked historical rows.
- **Instantaneous Revocation (`DELETE /api/documents/:id/access/:userId`):**
  - Marks active grants `revokedAt = now()` inside PostgreSQL transactions so metadata, preview, download, and audit requests from revoked users immediately return `403`.
- **Owner-Only Governance (`G4`):**
  - Only the document owner (or an `ADMIN`) can share, revoke access, view/verify document audit logs, or soft-delete a document (`DELETE /api/documents/:id`).

---

## 5. Safe Document Viewing & Permission-Gated Downloads

- **Safe Preview Modal (`DocumentPreviewModal.tsx`, `GET /api/documents/:id` & `GET /api/documents/:id/preview`):**
  - Renders document contents server-side so uploaded raw bytes never execute directly inside the browser (`X-Content-Type-Options: nosniff`, `Cache-Control: no-store`).
  - **PDF:** Renders pages as PNG images via `pdf-parse` + `@napi-rs/canvas` (with optional inline page-1 data URL when within size cap, `50%`–`200%` zoom controls, progressive page unlocking, and local/ephemeral `.previews/<storageKey>/` page caching).
  - **Images (`PNG`/`JPEG`):** Safe re-rendered canvas preview bounded to `1440px` (`MAX_IMAGE_PREVIEW_DIM`) with zoom controls.
  - **Text (`TXT`), Word (`DOCX`), Excel (`XLSX`):** Extracted plain-text/worksheet snippet sanitized and capped at `2,000` characters (`Truncated excerpt` indicator when shortened).
  - Clear missing-legacy-blob fallback notice (`fileAvailable: false`) if an older pre-blob document lacks persisted binary data.
- **Download Streaming (`GET /api/documents/:id/file`):**
  - Accessible exclusively to `owner` and `download` permission holders (`VIEW`-only recipients are blocked with `403` and logged as `DOCUMENT_DOWNLOAD_DENIED`).
  - Streams bytes with `Content-Disposition: attachment` and strict `nosniff`/`no-store` headers.

---

## 6. Tamper-Evident Audit Trail & Security & Audit Workspace (Guarantee G5)

- **Cryptographic SHA-256 Hash Chain (`src/audit/auditService.ts`):**
  - Records append-only entries for `LOGIN_SUCCESS`, `LOGIN_FAILURE`, `DOCUMENT_UPLOADED`, `DOCUMENT_SHARED`, `DOCUMENT_ACCESS_REVOKED`, `DOCUMENT_VIEWED`, `DOCUMENT_DOWNLOADED`, `DOCUMENT_VIEW_DENIED`, `DOCUMENT_DOWNLOAD_DENIED`, `DOCUMENT_SHARE_DENIED`, `DOCUMENT_REVOKE_DENIED`, `DOCUMENT_DELETE_DENIED`, `DOCUMENT_DELETED`, `AUDIT_VIEWED`, and `AUDIT_VERIFIED`.
  - Serializes chain writes under PostgreSQL `pg_advisory_xact_lock(hashtext('trustvault_audit_chain'))` and sanitizes pipe delimiters/control characters in IP and User-Agent metadata.
- **Global & Document-Scoped Integrity Verification (`GET /api/audit/verify`):**
  - Shared advisory lock prevents mid-verification writes while checking genesis `previous_hash === NULL`, every link hash (`previousHash === prevRow.entryHash`), every canonical SHA-256 entry hash, monotonic ordering (resilient to PostgreSQL WAL/rollback sequence ID jumps), and trailing `audit_logs_id_seq` deletions.
- **Security & Audit UI (`client/src/App.tsx`, `client/src/components/AuditLogTable.tsx`):**
  - Displays all accessible documents in a multi-column table sorted with the newest documents first.
  - Bottom pagination showing **20 documents per page** with **Previous** / **Next** navigation buttons (`AUDIT_DOCS_PAGE_SIZE = 20`).
  - Single-file drilldown: clicking a document opens its audit trail and hides all remaining document rows, paired with a top **Back to Security & Audit** button (`handleBackToAuditList`) and live **Verify Audit Integrity** status check.
  - Document-row quick Audit modal (`auditModalDocId`) and live filename/type filtering inside Security & Audit.

---

## 7. Workspace Navigation, UI Polish & Multi-Target Deployment

- **Structured Vault Views:**
  - **Overview** (storage usage metrics, active grant stats, recent quick-access documents, live search results), **My Vault**, **Shared With Me** (grouped by owner folder), **Shared Access** (summary of outbound active grants), smart type folders (**PDF & Reports**, **Office & Spreadsheets**, **Images**, **Text Notes**), and **Profile**.
- **Interactive UI & Accessibility:**
  - Light & dark enterprise themes (`ThemeToggle`), GPU-composited `WelcomeOverlay` transition, multicolor perimeter hover lighting on cards/navigation items, collapsible Profile editors, confirmation dialogs (`ConfirmModal`), 3-second auto-dismissing notifications, action-level loading spinners, and mobile-responsive layouts (`@media` breakpoints and card-stacked audit rows).
- **Platform & Deployment Targets:**
  - Node Express + optional static SPA serving (`npm run build && npm start`).
  - **Vercel** (`vercel.json`, `api/index.ts`, `src/serverless.ts`, `scripts/build-vercel.mjs`) with Vite static frontend, `/api` serverless function, and `X-Deployment-Id` Skew Protection headers.
  - **Docker / Compose** (`Dockerfile`, `docker-compose.yml` with isolated Prisma migrate gate), `railway.json`, `render.yaml`, `netlify.toml`, `GET /api/health` readiness endpoint, and automated expired-token/outbox/rate-limit cleanup (`maintenanceService.ts`).
