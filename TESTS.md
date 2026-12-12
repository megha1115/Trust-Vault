# TrustVault — Ordered Tests & Verification Results

This file records all automated tests, static/build checks, and live endpoint checks executed for TrustVault, listed in exact execution order along with their verified results.

---

## Overall Verification Summary (2026-12-07)

| Category                       | Command / Scope                                                 | Result                                                   |
| ------------------------------ | --------------------------------------------------------------- | -------------------------------------------------------- |
| Code Formatting                | `npm run format:check` (`prettier --check .`)                   | Passed (`All matched files use Prettier code style!`)    |
| Static Linting                 | `npm run lint` (`eslint .`)                                     | Passed (`0` errors, `0` warnings)                        |
| Server TypeScript Build        | `npm run build` (`tsc -p tsconfig.json`)                        | Passed (`0` errors)                                      |
| Client Production Build        | `npm run client:build` (`tsc -b && vite build`)                 | Passed (`38` modules built into `client/dist`)           |
| Automated Integration/Unit     | `npx vitest run --reporter=verbose --no-file-parallelism`       | **Passed: 13 / 13 test files, 46 / 46 tests (`82.57s`)** |
| Live Web, API, DB & Gmail SMTP | Local/LAN URL probes + `/api/health` + `/api/auth/email/config` | **Passed: all 7 endpoints returned `HTTP 200`**          |

---

## 1. Static, Formatting & Build Pipeline (In Run Order)

| #   | Check                    | Command                | Result | Details                                                     |
| --- | ------------------------ | ---------------------- | ------ | ----------------------------------------------------------- |
| 1   | Prettier Formatting      | `npm run format`       | Passed | Formatted all workspace TypeScript, CSS, and Markdown files |
| 2   | Prettier Verification    | `npm run format:check` | Passed | `All matched files use Prettier code style!`                |
| 3   | ESLint Static Analysis   | `npm run lint`         | Passed | `eslint .` exited cleanly with code `0`                     |
| 4   | Backend TypeScript Build | `npm run build`        | Passed | `tsc -p tsconfig.json` compiled cleanly                     |
| 5   | Client TypeScript + Vite | `npm run client:build` | Passed | Built `dist/index.html`, CSS, and JS bundles in `2.75s`     |

---

## 2. Automated Test Suites & Test Cases (In Execution Order)

Executed sequentially against the Express HTTP app and isolated PostgreSQL test database (`TEST_DATABASE_URL`, `vitest.config.ts`).

### Suite 1 — `src/tests/documents.test.ts` (6 / 6 Passed)

Suite: **Share, view, download, revoke, and soft-delete workflows**

| Order | Test Case                                                                                                               | Result | Duration |
| ----- | ----------------------------------------------------------------------------------------------------------------------- | ------ | -------- |
| 1     | `supports owned/shared listing, bounded VIEW preview, and secure DOWNLOAD streaming`                                    | Passed | 1884 ms  |
| 2     | `enforces share uniqueness, immediate revocation, and safe soft-deletion`                                               | Passed | 923 ms   |
| 3     | `renders safe visual PNG pages from multi-page PDF for VIEW while blocking /file and unauthorized access`               | Passed | 1068 ms  |
| 4     | `renders canonical visual PNG preview for uploaded image with VIEW and enforces immediate revocation`                   | Passed | 745 ms   |
| 5     | `supports sharing a document with multiple people at once with per-recipient permissions and partial-failure reporting` | Passed | 1027 ms  |
| 6     | `caches rendered PDF previews safely and removes cached artifacts on soft-delete`                                       | Passed | 781 ms   |

### Suite 2 — `src/tests/g5-audit-trail.test.ts` (4 / 4 Passed)

Suite: **G5 — Complete and tamper-evident audit trail**

| Order | Test Case                                                                     | Result | Duration |
| ----- | ----------------------------------------------------------------------------- | ------ | -------- |
| 7     | `writes exactly one complete audit row per success and denied security event` | Passed | 2498 ms  |
| 8     | `blocks audit updates/deletes via API and keeps concurrent writes valid`      | Passed | 582 ms   |
| 9     | `detects modified action, actorId, or occurredAt in the test database`        | Passed | 673 ms   |
| 10    | `detects deleting a middle audit entry and deleting a trailing audit entry`   | Passed | 972 ms   |

### Suite 3 — `src/tests/g1-unauthorized-access.test.ts` (6 / 6 Passed)

Suite: **G1 — No unauthorized access**

| Order | Test Case                                                                        | Result | Duration |
| ----- | -------------------------------------------------------------------------------- | ------ | -------- |
| 11    | `denies unauthenticated users across all document and audit endpoints`           | Passed | 602 ms   |
| 12    | `blocks User B from viewing, downloading, or guessing User A document UUIDs`     | Passed | 891 ms   |
| 13    | `prevents access to a soft-deleted document for both recipients and non-owners`  | Passed | 703 ms   |
| 14    | `prevents client-supplied ownerId, role, or permission from granting privilege`  | Passed | 795 ms   |
| 15    | `revokes access on next request after account deletion or role downgrade`        | Passed | 1239 ms  |
| 16    | `rejects spoofed MIME uploads and sets strict no-store/nosniff download headers` | Passed | 448 ms   |

### Suite 4 — `src/tests/auth.test.ts` (6 / 6 Passed)

Suite: **Authentication and server-side sessions**

| Order | Test Case                                                                                                                | Result | Duration |
| ----- | ------------------------------------------------------------------------------------------------------------------------ | ------ | -------- |
| 17    | `registers USER role even if role=ADMIN is sent and sets HttpOnly cookie`                                                | Passed | 671 ms   |
| 18    | `rotates session ID on login, logs login outcomes, and invalidates on logout`                                            | Passed | 833 ms   |
| 19    | `reflects DB role changes immediately and revokes deleted user sessions`                                                 | Passed | 424 ms   |
| 20    | `supports signup with profile details, updating profile, and changing password with session invalidation`                | Passed | 940 ms   |
| 21    | `supports Continue with Email verification code login while enforcing anti-enumeration, single-use, and attempt lockout` | Passed | 943 ms   |
| 22    | `emails the 6-digit login code without exposing devVerificationCode in HTTP responses`                                   | Passed | 459 ms   |

### Suite 5 — `src/tests/password-reset.test.ts` (8 / 8 Passed)

Suite: **Forgot password and single-use password reset**

| Order | Test Case                                                                                                                             | Result | Duration |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------- | ------ | -------- |
| 23    | `returns uniform 200 for known and unknown emails without leaking token in test/prod`                                                 | Passed | 793 ms   |
| 24    | `dispatches password reset link emails safely to matched accounts and allows resetting via extracted link token`                      | Passed | 702 ms   |
| 25    | `exposes public email delivery status and infers Gmail SMTP configuration cleanly`                                                    | Passed | 356 ms   |
| 26    | `persists emails in outbox, retries transient failures, fails fast on 5xx, recovers crashed locks, and scrubs secrets after delivery` | Passed | 336 ms   |
| 27    | `supersedes stale pending outbox jobs and prunes expired tokens, codes, rate limits, and old outbox rows`                             | Passed | 641 ms   |
| 28    | `stores SHA-256 token hash, resets password once, and invalidates all active sessions`                                                | Passed | 918 ms   |
| 29    | `rejects expired and invalid reset tokens`                                                                                            | Passed | 404 ms   |
| 30    | `enforces PostgreSQL-backed distributed rate limits on password reset requests`                                                       | Passed | 417 ms   |

### Suite 6 — `src/tests/g4-owner-only-control.test.ts` (2 / 2 Passed)

Suite: **G4 — Owner-only control**

| Order | Test Case                                                                           | Result | Duration |
| ----- | ----------------------------------------------------------------------------------- | ------ | -------- |
| 31    | `denies non-owners (including DOWNLOAD recipients) all owner actions`               | Passed | 1363 ms  |
| 32    | `allows owner to perform all owner actions and admin to inspect/verify audit trail` | Passed | 1481 ms  |

### Suite 7 — `src/tests/g3-permission-levels.test.ts` (2 / 2 Passed)

Suite: **G3 — Permission levels**

| Order | Test Case                                                                       | Result | Duration |
| ----- | ------------------------------------------------------------------------------- | ------ | -------- |
| 33    | `enforces VIEW vs DOWNLOAD boundaries and blocks HTTP method/param tampering`   | Passed | 2125 ms  |
| 34    | `blocks concurrent duplicate grants, unknown targets, and sharing deleted docs` | Passed | 737 ms   |

### Suite 8 — `src/tests/upload.test.ts` (5 / 5 Passed)

Suite: **Private document uploads**

| Order | Test Case                                                                          | Result | Duration |
| ----- | ---------------------------------------------------------------------------------- | ------ | -------- |
| 35    | `rejects unauthenticated uploads with 401`                                         | Passed | 376 ms   |
| 36    | `stores files privately under UUID storageKey, ignores ownerId, and audits upload` | Passed | 1604 ms  |
| 37    | `accepts all remaining allowed types (PNG, JPEG, TXT, DOCX, XLSX)`                 | Passed | 741 ms   |
| 38    | `rejects files whose magic bytes do not match their declared MIME type`            | Passed | 422 ms   |
| 39    | `rejects empty files and files exceeding 20 MB`                                    | Passed | 793 ms   |

### Suite 9 — `src/tests/g2-immediate-revocation.test.ts` (1 / 1 Passed)

Suite: **G2 — Immediate revocation**

| Order | Test Case                                                                 | Result | Duration |
| ----- | ------------------------------------------------------------------------- | ------ | -------- |
| 40    | `revokes view and download immediately, across old requests and re-login` | Passed | 2568 ms  |

### Suite 10 — `src/tests/audit.test.ts` (2 / 2 Passed)

Suite: **Audit trail inspection and global hash-chain verification**

| Order | Test Case                                                                 | Result | Duration |
| ----- | ------------------------------------------------------------------------- | ------ | -------- |
| 41    | `allows owner/admin to view & verify audit history and denies non-owners` | Passed | 1580 ms  |
| 42    | `serializes concurrent writes and detects global chain tampering`         | Passed | 781 ms   |

### Suite 11 — `src/tests/google-auth.test.ts` (2 / 2 Passed)

Suite: **Google Identity Services ID token verification and login**

| Order | Test Case                                                                                                   | Result | Duration |
| ----- | ----------------------------------------------------------------------------------------------------------- | ------ | -------- |
| 43    | `verifies valid RS256 Google ID tokens and rejects tampered, expired, unverified, or wrong-audience tokens` | Passed | 389 ms   |
| 44    | `exposes config state and logs into matched TrustVault account when verified via Google ID token`           | Passed | 736 ms   |

### Suite 12 — `src/tests/access.test.ts` (1 / 1 Passed)

Suite: **Central authorization service (resolveDocumentAccess)**

| Order | Test Case                                                              | Result | Duration |
| ----- | ---------------------------------------------------------------------- | ------ | -------- |
| 45    | `enforces owner, admin, VIEW/DOWNLOAD, revocation, and deletion rules` | Passed | 592 ms   |

### Suite 13 — `src/tests/health.test.ts` (1 / 1 Passed)

Suite: **GET /api/health**

| Order | Test Case                                         | Result | Duration |
| ----- | ------------------------------------------------- | ------ | -------- |
| 46    | `returns HTTP 200 with connected database status` | Passed | 204 ms   |

---

## 3. Live Runtime & Endpoint Verification (In Check Order)

| Order | Check / Endpoint                                  | Result     | Response Summary                                                                                           |
| ----- | ------------------------------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------- |
| 1     | `http://localhost:5173/`                          | `HTTP 200` | Serves Vite React client HTML (`TrustVault — Secure Document Sharing`)                                     |
| 2     | `http://127.0.0.1:5173/`                          | `HTTP 200` | Serves Vite React client HTML (`TrustVault — Secure Document Sharing`)                                     |
| 3     | `http://10.109.205.153:5173/`                     | `HTTP 200` | Serves LAN-accessible Vite React client HTML                                                               |
| 4     | `http://localhost:3000/`                          | `HTTP 200` | Serves compiled `client/dist/index.html` via Express (`SERVE_STATIC_CLIENT=true`)                          |
| 5     | `GET http://localhost:3000/api/health`            | `HTTP 200` | `{"status":"ok","database":"connected"}`                                                                   |
| 6     | `GET http://localhost:3000/api/auth/email/config` | `HTTP 200` | `{"smtpConfigured":true,"smtpHealthy":true,"providerLabel":"Gmail SMTP"}`                                  |
| 7     | `GET http://localhost:5173/api/auth/email/config` | `HTTP 200` | Proxied through Vite to backend: `{"smtpConfigured":true,"smtpHealthy":true,"providerLabel":"Gmail SMTP"}` |
