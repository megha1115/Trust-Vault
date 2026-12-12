# TrustVault Engineering Log (`PROMPTS.md`)

Dated record of architectural decisions, security corrections, AI failure modes resolved, and implementation milestones.
**Security & authorization entries appear first**, followed by UI/UX workspace entries.

> **Note on commit history:** Initial implementation milestones (`2026-12-04`–`2026-12-07`) were consolidated into [`2648195`](https://github.com/megha1115/Trustvault/commit/26481952d7876f4cc50cba635ad0fa19969378ff). Later deployment commits link directly to GitHub; uncommitted local changes awaiting deployment review are marked pending next commit on [`main`](https://github.com/megha1115/Trustvault/commits/main).

---

## Part 1 — Security, Authorization, Audit & Infrastructure

### 1. Authorization Model & Partial Unique Index (`uq_document_access_active`)

- **Date:** 2026-12-04
- **Commit:** [`2648195`](https://github.com/megha1115/Trustvault/commit/26481952d7876f4cc50cba635ad0fa19969378ff)
- **User Prompt / Focus:** Design centralized document authorization (`resolveDocumentAccess`) and access grants so sharing, immediate revocation, and re-sharing remain race-safe without losing grant audit history.
- **What the AI produced:** Initial schema planning proposed an unconditional unique constraint `@@unique([documentId, userId])` on `document_access` alongside soft revocation via `revokedAt`, paired with a read-then-insert check in sharing logic.
- **What was wrong:** An unconditional unique constraint prevents re-sharing a document with a user whose prior grant was soft-revoked (`revokedAt IS NOT NULL`), while dropping uniqueness altogether creates a check-then-insert race where concurrent share requests insert duplicate active grants.
- **What I did instead:** Enabled Prisma `partialIndexes`, created a partial unique index `uq_document_access_active` on `(document_id, user_id) WHERE revoked_at IS NULL` in `prisma/migrations/0001_init/migration.sql`, wrapped grant updates/inserts in `prisma.$transaction`, and enforced zero-cache PostgreSQL authorization checks in `src/services/accessService.ts` (`resolveDocumentAccess`, `loadDocumentAndResolveAccess`, `canInspectDocumentAudit`).

---

### 2. Tamper-Evident Audit Hash-Chain & Global Verification (`auditService.ts`)

- **Date:** 2026-12-04
- **Commit:** [`2648195`](https://github.com/megha1115/Trustvault/commit/26481952d7876f4cc50cba635ad0fa19969378ff)
- **User Prompt / Focus:** Build an append-only tamper-evident audit trail (`G5`) covering all allowed and denied security events and verifiable via `/api/audit/verify`.
- **What the AI produced:** Initial design included auto-increment `id` in the canonical SHA-256 hash payload and filtered `verifyAuditChain` to verify only rows matching `?documentId=...`.
- **What was wrong:** Including database-assigned `id` before `INSERT` is circular unless updated in a second statement (breaking append-only behavior), and per-document verification skipped hashing unrelated rows in the chain, allowing tampering on other events to go undetected.
- **What I did instead:** Excluded `id` from `computeAuditEntryHash` (`previousHash|actorId|action|documentId|targetUserId|result|ipAddress|userAgent|occurredAtIso`), serialized hash-chain writes via PostgreSQL advisory lock `pg_advisory_xact_lock(hashtext('trustvault_audit_chain'))`, enforced control-character/`|` sanitization on metadata (`sanitizeAuditMetadata`), and made `GET /api/audit/verify` acquire a shared advisory lock to validate the **entire** global cryptographic chain (`previousHash` linkage, SHA-256 `entryHash`, monotonic IDs without false positives on PostgreSQL WAL sequence jumps, and `audit_logs_id_seq` trailing tip) while returning `documentEntryCount`.

---

### 3. Authentication, Session Rotation, Rate Limiting & G1–G5 Test Suites

- **Date:** 2026-12-04
- **Commit:** [`2648195`](https://github.com/megha1115/Trustvault/commit/26481952d7876f4cc50cba635ad0fa19969378ff)
- **User Prompt / Focus:** Harden user registration, sessions, brute-force controls, and verify security guarantees G1–G5 end-to-end against PostgreSQL.
- **Implemented:** PostgreSQL-backed sessions (`0002_sessions` via `connect-pg-simple`, `HttpOnly`, `SameSite=Lax`, 8-hour TTL), Argon2id password hashing with dummy-hash timing equalization (`src/utils/crypto.ts`), session ID regeneration on login/credential change, live user/role reload on every request in `requireAuth`, forced `USER` role on `/api/auth/signup`, PostgreSQL-backed rate limiters (`loginRateLimiter`, `uploadRateLimiter`, `passwordResetRateLimiter`), `LOGIN_SUCCESS`/`LOGIN_FAILURE` audit logging, and sequential integration test suites `g1-unauthorized-access.test.ts` through `g5-audit-trail.test.ts`.

---

### 4. Private Storage, Magic-Byte / OOXML Validation & Soft-Delete Semantics

- **Date:** 2026-12-04 – 2026-12-07
- **Commit:** [`2648195`](https://github.com/megha1115/Trustvault/commit/26481952d7876f4cc50cba635ad0fa19969378ff)
- **User Prompt / Focus:** Store uploaded files outside web roots with content verification, strict `VIEW` vs `DOWNLOAD` enforcement, and atomic delete + audit cleanup.
- **Implemented:** UUID-keyed private storage (`src/storage/storageService.ts`) with root-prefix path traversal guards, filename sanitization (`MAX_FILENAME_LENGTH = 200`), 20 MB server cap, magic-byte validation (`PDF`, `PNG`, `JPEG`), strict UTF-8 printable control-char checks (`TXT`), OOXML ZIP central-directory verification (`DOCX`, `XLSX`), server-side safe viewing (`VIEW`: metadata + PNG page/image rendering or `2,000`-char text/document extraction; `/file` gated to `owner`/`download` with `Content-Disposition: attachment`, `X-Content-Type-Options: nosniff`, `Cache-Control: no-store`), and transactional soft delete (`deletedAt`, active grant revocation, `DOCUMENT_DELETED` audit) followed by deferred physical cleanup.

---

### 5. Forgot Password Links, 6-Digit Email OTP & Strict SMTP Outbox Delivery

- **Date:** 2026-12-06 – 2026-12-07
- **Commits:** [`2648195`](https://github.com/megha1115/Trustvault/commit/26481952d7876f4cc50cba635ad0fa19969378ff), [`74d8f51`](https://github.com/megha1115/Trustvault/commit/74d8f51a7964dafed27667b1d40ec6ed5f14fb86)
- **User Prompt:**
  > Configure Gmail SMTP using an authorized Gmail sender account (`<redacted-gmail-user>`) and 16-character App Password (keeping credentials strictly in `.env` and out of docs) so password reset links and OTP codes deliver reliably; replace token/code exposure in API responses with queued SMTP delivery.
- **What the AI produced:** Earlier recovery routes returned development tokens/verification codes directly inside JSON responses (`devResetToken` / `devVerificationCode`) and attempted one-shot inline mail sends without timeout/DNS tuning or queue retries.
- **What was wrong:** Returning verification codes or reset tokens in HTTP responses weakens out-of-band ownership proof in production, and direct SMTP sends timed out on c-ares IPv6 DNS lookups without durability if an upstream socket dropped.
- **What I did instead:** Enforced `DEV_SHOW_RESET_TOKEN=false` in production, stripped verification codes from HTTP responses, added Nodemailer connection pooling (`src/services/emailService.ts`) with IPv4-first DNS cache pre-warming (`dnsTimeout: 15_000`, `connectionTimeout: 20_000`), normalized 16-character App Passwords in `src/config/env.ts`, removed all personal email addresses from documentation, and built durable `email_outbox` + `rate_limits` queueing (`0006_email_outbox_and_rate_limits`) using `FOR UPDATE SKIP LOCKED`, atomic payload redaction after delivery, and synchronous drain on `VERCEL=1`.
- **Additional Auth Covered:** Added `POST /api/auth/email-login/request` & `/verify` (`0005_email_login_codes`, salted SHA-256 code hash, `timingSafeEqual`, 5-attempt lockout), `POST /api/auth/signup/request` & `/verify` (`0009_signup_verification_codes`, requiring 6-digit email OTP verification for new user registration outside tests), and `POST /api/auth/google` (JWKS RS256 Google ID token verification in `src/services/googleAuthService.ts`), all creating standard `tv_sid` PostgreSQL sessions and logging G5 `LOGIN_SUCCESS`/`LOGIN_FAILURE` audit entries.

---

### 6. Vercel Serverless Monorepo Build, Routing & Skew Protection

- **Date:** 2026-12-08
- **Commits:** [`09cce92`](https://github.com/megha1115/Trustvault/commit/09cce92a695d752bded6f7b76a531f2e451a91f6), [`919a0c2`](https://github.com/megha1115/Trustvault/commit/919a0c26987b9bb289ca95cafd604a47ba3c76a9), [`e8460b1`](https://github.com/megha1115/Trustvault/commit/e8460b1504fc66323f5a92253184d8b802552762), [`949fc82`](https://github.com/megha1115/Trustvault/commit/949fc82ac85bcac72be3b7a44e94e423bfe1d0f7), [`eb33213`](https://github.com/megha1115/Trustvault/commit/eb332134c97d10b283d157b43b31392e09373ffe), [`7eea57f`](https://github.com/megha1115/Trustvault/commit/7eea57f56178e9b25b688c18513d759ac4d947dd)
- **User Prompts:** Fix Docker/Buildah `/client/package*.json` path errors, missing Linux `@rollup/rollup-linux-x64-gnu` native binary on Vercel, `unused_function` routing for `api/index.ts`, and missing serverless env/Skew Protection diagnostics.
- **What the AI produced:** Initial Vercel configuration used a container build pointing at mismatched paths, generated `client/package-lock.json` on Windows without Linux optional dependencies, left Express only runnable via `src/server.ts`, and declared a `functions` block in `vercel.json` matching no exported entrypoint.
- **What was wrong:** Vercel Buildah failed copying `client/package*.json`, Vite build failed with `MODULE_NOT_FOUND` on Linux Rollup, `/api/*` requests returned `404`, and missing env vars gave generic crashes without surfacing Skew Protection or env diagnostic guidance.
- **What I did instead:** Updated `vercel.json` to `"framework": "vite"` (`outputDirectory: "client/dist"`), regenerated cross-platform `client/package-lock.json`, wrapped Express in `src/serverless.ts` + explicit `api/index.ts` handler with `scripts/build-vercel.mjs`, added `findMissingServerlessEnv` JSON diagnostics, and injected `X-Deployment-Id` Skew Protection headers (`client/src/api.ts`, `client/vite.config.ts`).

---

### 7. PostgreSQL Binary Blob Persistence & >4.5 MB Chunked Uploads

- **Date:** 2026-12-09 – 2026-12-12
- **Commit:** Pending next commit on [`main`](https://github.com/megha1115/Trustvault/commits/main) (`0007_document_blobs`, `0008_chunked_uploads`, uncommitted workspace changes)
- **User Prompt:**
  > Fix `"File is too large for serverless upload (max 4.5 MB on Vercel)"`, persist uploaded documents in the database across serverless instances, and ensure drag-and-drop stages files until the user explicitly clicks Upload.
- **What the AI produced:** Initial storage wrote files solely to local `STORAGE_DIR`, sent all uploads up to 20 MB in one `multipart/form-data` request, and auto-submitted dropped files immediately on drop.
- **What was wrong:** Vercel serverless functions cap request bodies at 4.5 MB and clear local `/tmp` storage between cold instances (making previews/downloads fail later), and immediate upload on drop gave users no chance to review or clear the staged file.
- **What I did instead:** Added `document_blobs` (`0007_document_blobs`) and `upload_sessions`/`upload_chunks` (`0008_chunked_uploads`) in PostgreSQL, split client uploads above 2 MB into parallel 2 MB binary chunks (`/api/documents/uploads` + `/chunks/:chunkIndex` + `/complete`), hydrated local `/tmp` files lazily from PostgreSQL via `ensureLocalPrivateFile` (`src/storage/storageService.ts`), and changed drag-and-drop to stage files via `stageUploadFile` until confirmed.

---

## Part 2 — UI, UX & Workspace Requests

### 8. Enterprise Design System & Dashboard Workspace

- **Date:** 2026-12-05
- **Commit:** [`2648195`](https://github.com/megha1115/Trustvault/commit/26481952d7876f4cc50cba635ad0fa19969378ff)
- **User Prompt:**
  > Apply light and dark enterprise color palettes (`#F6F7FB` / `#0B1020`, indigo accents, `4.5:1` contrast, visible focus rings, semantic View/Download/Revoked badges) and build a sidebar-driven dashboard with folders, quick access files, usage stats, and shared owner folders.
- **Implemented:** Built the React + Vite workspace in `client/src/App.tsx`, `client/src/styles.css`, `client/src/components/Badges.tsx`, and `client/src/components/ThemeToggle.tsx` with Overview stats, Quick Access, My Vault, Shared With Me (grouped by owner), Shared Access, smart category folders, and persistent light/dark theming.

---

### 9. Multi-Recipient Sharing, Live Search & Edge Hover Glow

- **Date:** 2026-12-05
- **Commit:** [`2648195`](https://github.com/megha1115/Trustvault/commit/26481952d7876f4cc50cba635ad0fa19969378ff)
- **User Prompts:**
  > Allow sharing a document with multiple recipients at once, remove the duplicate bottom-left theme toggle, fix live search, apply multicolor glowing hover lighting strictly on card and sidebar outer edges without filling the inside, and animate scroll reveals cleanly.
- **Implemented:** Extended `POST /api/documents/:id/share` for up to 50 queued recipients (`shareDocumentBatch`) with queued chips and collaborator suggestions, removed the duplicate sidebar theme switch, implemented unified topbar search across Overview/Owned/Shared views, and styled `background-clip: padding-box, border-box` multicolor perimeter hover glow for cards and sidebar navigation buttons alongside section reveal transitions.

---

### 10. Profile Controls, Password Visibility Fix, Scroll Containment & Welcome Screen

- **Date:** 2026-12-05 – 2026-12-07
- **Commit:** [`2648195`](https://github.com/megha1115/Trustvault/commit/26481952d7876f4cc50cba635ad0fa19969378ff)
- **User Prompts:**
  > Turn the user section into a Profile page with read-only detail boxes unlocked via Edit, keep Forgot Password exclusively on Login while moving Change Password to a collapsible Profile control, fix duplicate browser password reveal icons, stop viewport boundary overscroll, auto-dismiss notifications after 3 seconds, and add an animated Welcome transition (`"Welcome to TrustVault"` / `"Welcome back to TrustVault"`).
- **What the AI produced:** Earlier login/workspace layout rendered standard `<input type="password">` controls with a custom toggle alongside an unbounded page scroll container.
- **What was wrong:** Edge rendered a native second password eye button next to the custom button, and tall content caused the viewport shell to scroll past bottom boundaries.
- **What I did instead:** Disabled Edge native reveal buttons (`::-ms-reveal`, `::-ms-clear`), locked `.app-shell` to `100dvh` with `overflow: hidden` and `overscroll-behavior: contain`, built `WelcomeOverlay.tsx` (`"Welcome to TrustVault"` / `"Welcome back to TrustVault"`), removed Forgot Password and saved Google device chooser cards from Profile/recovery (`client/src/App.tsx`), added 3-second notification auto-dismiss, and gated Profile edits behind explicit Edit/Change Password toggles (`0004_user_profile_fields`).

---

### 11. Safe Previews, Startup Auth Flow, Sign-Up Email OTP & Mobile Responsive UI

- **Date:** 2026-12-07 – 2026-12-12
- **Commits:** [`2648195`](https://github.com/megha1115/Trustvault/commit/26481952d7876f4cc50cba635ad0fa19969378ff), [`bfa7d05`](https://github.com/megha1115/Trustvault/commit/bfa7d05e52f8ba69a3a11c5d19c2a90b6a00e872), plus pending next commit on [`main`](https://github.com/megha1115/Trustvault/commits/main)
- **User Prompts:** Optimize PDF/image previews and show PDF contents directly on View, open straight to sign-in without a startup session-check error prompt, remove UI button lag and top Refresh button, make the layout mobile responsive, keep Log in focused on password authentication, and require new users to verify a 6-digit email OTP during Sign up before creating an account and signing in.
- **Implemented:** Built server-side PDF/image canvas rendering with progressive batch page loading (`DocumentPreviewModal.tsx`, responsive zoom `50%`–`200%`), removed unhinted startup `/api/auth/me` error popups (`bfa7d05`), removed the topbar Refresh button, shortened transition timings (`WELCOME_DURATION_MS = 320`), auto-closed the upload tray after upload finishes, added mobile breakpoints and stacked `AuditLogTable` cards (`client/src/styles.css`), removed Email OTP from the **Log in** tab, and enforced 6-digit email OTP verification on **Sign up** (`POST /api/auth/signup/request` → `/api/auth/signup/verify`, `0009_signup_verification_codes`) before creating the account and signing the user in.

---

### 12. Columnar Security & Audit Table, Drilldown Isolation & Bottom Pagination

- **Date:** 2026-12-12
- **Commit:** Pending next commit on [`main`](https://github.com/megha1115/Trustvault/commits/main)
- **User Prompts:** Show all accessible documents in clean columns inside Security & Audit (`20` latest per page with bottom `Previous`/`Next` pagination), isolate the clicked file's audit log by hiding remaining rows, and add a top `Back to Security & Audit` button.
- **What the AI produced:** Earlier Security & Audit iterations rendered search-only recommendation cards and kept the document picker list visible above/beside the selected document's audit trail without pagination.
- **What was wrong:** Large document sets couldn't be browsed in structured columns with fixed page size, and selecting one file kept unrelated document cards cluttering the workspace.
- **What I did instead:** Implemented a columnar document table in `Security & Audit` (`auditDocPage`, `AUDIT_DOCS_PAGE_SIZE = 20`) with bottom `Previous`/`Next` controls, hid the document list upon clicking a row (`inlineAuditDocId`), and added a top `Back to Security & Audit` button (`handleBackToAuditList`) using a shared `ArrowLeftIcon` in `client/src/components/Icons.tsx`.

---

## Repository Public-Readiness Verification Record

- **Secrets & Credential History Check:** Checked all 9 commits in git history (`2648195`..`74d8f51`) and tracked working-tree files for `.env`, SMTP app passwords, `GOOGLE_CLIENT_SECRET` / `GOCSPX-`, PostgreSQL credentials, and private keys. `.env`, SMTP app passwords, and Google client secrets were never committed. Any remaining reference to the initial contributor's Gmail address has been removed from `PROMPTS.md` (`<redacted-gmail-user>`); note that initial commit [`2648195`](https://github.com/megha1115/Trustvault/commit/26481952d7876f4cc50cba635ad0fa19969378ff) still retains the prior `PROMPTS.md` diff in immutable git history unless squashed/rewritten prior to making the repository public.
