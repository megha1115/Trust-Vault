# TrustVault Threat Model (`THREATS.md`)

This document identifies the primary security threats against TrustVault and maps each to enforced server-side controls, verification tests, and operational residual risks.

---

## 1. Broken Object-Level Authorization (IDOR / Forced Browsing)

- **Threat:** An authenticated user alters a document UUID in URLs (`GET /api/documents/:id`, `GET /api/documents/:id/file`, `POST /api/documents/:id/share`, `DELETE /api/documents/:id/access/:userId`, `DELETE /api/documents/:id`, `GET /api/documents/:id/audit`) to read, download, modify, or audit another user's private document.
- **Mitigation:**
  - Every route runs `requireAuth` and delegates to `loadDocumentAndResolveAccess` -> `resolveDocumentAccess(req.user.id, documentId)` in `src/services/accessService.ts`.
  - Non-owners and users without active grants receive a uniform `403 Access denied` response (never revealing whether a private document is shared, revoked, or soft-deleted).
  - All denied attempts are logged as `DOCUMENT_*_DENIED` / `AUDIT_*` (`DENIED`) in `audit_logs`.
- **Verified By:** `g1-unauthorized-access.test.ts`, `g4-owner-only-control.test.ts`.

---

## 2. Stale Authorization After Revocation, Soft-Delete, Role Change, or Account Deletion

- **Threat:** A previously authorized user continues accessing a document after revocation, document deletion, role downgrade (`ADMIN` -> `USER`), or account deletion using cached permissions, stale JWT claims, or existing HTTP cookies.
- **Mitigation:**
  - Zero authorization caching (`resolveDocumentAccess` queries PostgreSQL fresh on every request).
  - `requireAuth` reloads the user record from PostgreSQL on every request (immediately picking up `role` changes and destroying sessions of deleted accounts).
  - `Cache-Control: no-store` is set on metadata, file download, list, and audit responses.
  - Soft-deleted documents (`deleted_at IS NOT NULL`) evaluate to `"none"` in `resolveDocumentAccess`, and active grants are stamped `revoked_at` transactionally.
- **Verified By:** `g1-unauthorized-access.test.ts`, `g2-immediate-revocation.test.ts`.

---

## 3. Privilege Escalation & Mass Assignment

- **Threat:** An attacker injects `role: "ADMIN"`, `ownerId`, `userId`, or `permission: "DOWNLOAD"` in signup payloads, upload multipart fields, query parameters, or request bodies.
- **Mitigation:**
  - Zod schemas (`signupSchema`, `shareDocumentSchema`) validate explicit fields only.
  - `signupUser` forces `role: UserRole.USER`.
  - `uploadDocument` derives `ownerId` solely from `req.user.id` (verified server-side session).
  - `GET /api/documents/:id/file` ignores query/body parameters and mounts `GET` only; `VIEW` users receive `403` regardless of HTTP method or body overrides.
- **Verified By:** `g1-unauthorized-access.test.ts`, `g3-permission-levels.test.ts`.

---

## 4. Session Fixation, XSS Token Theft & CSRF

- **Threat:** Attacker steals tokens from `localStorage`, pre-sets a victim's session ID, or triggers cross-site state-changing requests.
- **Mitigation:**
  - No JWTs or credentials are stored in `localStorage`. Sessions live in PostgreSQL (`sessions` via `connect-pg-simple`).
  - `req.session.regenerate()` issues a brand-new `sid` upon signup and login; `logout` destroys the DB row.
  - Cookie attributes: `HttpOnly`, `SameSite=Lax`, `Secure` in production (`NODE_ENV=production`), non-default name `tv_sid`.
  - Explicit `CORS_ORIGIN` allowlist (never `*` with `credentials: true`), plus Helmet headers.
- **Verified By:** `auth.test.ts`, `g2-immediate-revocation.test.ts`.

---

## 5. Concurrent Duplicate Share Race Condition

- **Threat:** Concurrent share requests create multiple active `document_access` rows for the same `(document_id, user_id)`, causing partial revocation to leave an active grant behind.
- **Mitigation:**
  - Database-level partial unique index `uq_document_access_active` on `document_access(document_id, user_id) WHERE revoked_at IS NULL`.
  - Duplicate concurrent inserts fail cleanly (`P2002` / `23505` -> `409 Conflict`).
- **Verified By:** `documents.test.ts`, `g3-permission-levels.test.ts`.

---

## 6. Path Traversal, Spoofed File Uploads & Stored XSS

- **Threat:** Attacker uploads disguised HTML/SVG/executables labeled as PDF/PNG/TXT, submits `../../` filenames, or tricks browsers into rendering uploaded files inline.
- **Mitigation:**
  - Files are validated for size (<= 20 MB), allowlisted extension-to-MIME pairing, and content/magic bytes (`%PDF-`, PNG, JPEG, strict UTF-8 plain text, OOXML `[Content_Types].xml` + `word/` or `xl/` central directory inspection).
  - Storage paths use server-generated `crypto.randomUUID()` keys inside private `STORAGE_DIR`, validated with root-prefix containment (`resolveSafeStoragePath`), never served via `express.static`.
  - Downloads force `Content-Disposition: attachment` (sanitized RFC 5987 filename), `X-Content-Type-Options: nosniff`, and `Cache-Control: no-store`.
  - `VIEW` renders non-text files as metadata only and `text/plain` as JSON text inside React `<pre>` (no HTML/SVG/Markdown execution).
- **Verified By:** `upload.test.ts`, `documents.test.ts`, `g1-unauthorized-access.test.ts`.

---

## 7. Audit Log Tampering, Deletion & Race Forks

- **Threat:** A malicious actor or compromised operator modifies or deletes rows in `audit_logs` to erase traces of unauthorized access, or concurrent requests fork the hash chain.
- **Mitigation:**
  - Application code exposes zero `UPDATE`/`DELETE` endpoints or service methods for `audit_logs`.
  - Concurrent audit writes are serialized with `pg_advisory_xact_lock(hashtext('trustvault_audit_chain'))`.
  - Each entry stores `entry_hash = SHA256(previousHash|actorId|action|documentId|targetUserId|result|ipAddress|userAgent|occurredAtIso)` (excluding `id`).
  - `GET /api/audit/verify` performs global verification (monotonic ordering, hash linkage, SHA-256 entry hashes, and trailing `audit_logs_id_seq` tip) even when filtered by `?documentId=`.
- **Verified By:** `audit.test.ts`, `g5-audit-trail.test.ts`.

---

## 8. Brute-Force & Denial-of-Service Abuse

- **Threat:** Credential stuffing against `/api/auth/login`, upload flooding, or oversized JSON bodies.
- **Mitigation:**
  - `loginRateLimiter` (`15` requests / `15` min per IP) and `uploadRateLimiter` (`30` uploads / `15` min per IP).
  - JSON/URL-encoded request body cap (`64kb`) and Multer upload cap (`20 MB`, `files: 1`).
  - Sanitized error responses preventing stack-trace or SQL-error disclosure.

---

## Residual Risks & Operational Controls

- **Privileged DB Compromises:** If an attacker has superuser DB access, they could rewrite the entire hash chain from genesis and reset `audit_logs_id_seq`. Mitigate operationally by running the app under a non-owner DB role with `REVOKE UPDATE, DELETE ON audit_logs` and shipping periodic external chain-tip checkpoints/backups.
- **Plain-Text Size & In-Memory Buffering:** Multer buffers uploads up to 20 MB in RAM before magic-byte verification; production autoscaling should size memory accordingly.
- **Deferred Blob Cleanup:** Soft-deleted files are removed asynchronously via `setImmediate`; a scheduled cleanup sweep should reconcile orphaned blobs if the process crashes mid-cleanup.
