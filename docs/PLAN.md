# HomeSpace — Master Plan & Phased Architecture

Last updated: 2026-12-24
Location: Local / Home LAN (Low-RAM friendly)

## Vision
One free, **open-source**, self-hosted **House Management System** — built for a normal family home first, cleanly extensible for **elders' homes, children's homes, or charity trusts** — covering:
- Multiple households (`households`: `FAMILY` / `ELDERS_HOME` / `CHILDRENS_HOME`) & per-member **private encrypted vaults**
- **Interactive Family / Care Relationship Graph** (Canvas drag-and-drop nodes/edges for relatives, guardians, caregivers, hereditary health tracing)
- **Hospital visits, prescriptions, lab reports & bills**
- **Household expenses, recurring bills & maintenance**
- **Voice / photo → AI / MCP** commands (add expense, upload bill, query history — with safe confirmation before deletes)
- **Entertainment / Media** (integrated later as a clean link/module pointing to `PocketNAS`, NOT stuffed inside PostgreSQL)

## Tech Stack & Strict Boundaries
| Layer | Tech | Owns |
| :--- | :--- | :--- |
| **Database** | PostgreSQL + Flyway (+ `pgvector` later) | Source of truth, normalized relational schema, constraints, audit log, vector chunks |
| **Core Backend** | Java 21 + Spring Boot + Spring Data JPA + Spring Security (JWT) | Auth, RBAC/per-member vault isolation, CRUD, transactions, file metadata, encryption envelope, REST API, JUnit/Mockito tests |
| **Frontend** | Angular + TypeScript | Dashboards, forms, bill/vault viewer, voice/image upload, AI chat drawer, media tab |
| **AI / MCP Worker** | Python + FastAPI | Voice transcription (lightweight API or small Whisper), bill/receipt image OCR + structured JSON extraction, `pgvector` RAG, streaming SSE, **MCP Server** |
| **Media (Later)** | `PocketNAS` / separate HTTP Range server | Movie/video streaming (never store video blobs in Postgres!) |

> **Golden Rule (Low RAM):** Use lightweight cloud/free-tier LLM APIs (or optional tiny local models) for OCR/STT/RAG. Keep heavy models off the always-on server.

---

## Core Relational Schema (Target ~22 Normalized Tables)
Built gradually — **DO NOT create all tables on Day 1.**

1. **Identity, Multi-Home, Modularity & Privacy**
   - `households` (id, name, type: `FAMILY` / `ELDERS_HOME` / `CHILDRENS_HOME`, created_at)
   - `household_modules` (household_id, module_key: `HEALTH_HISTORY` / `MEDICINES` / `EXPENSES` / `INCOME` / `FAMILY_GRAPH` / `PRIVATE_VAULT`, enabled) — progressive disclosure: every module toggles independently per home in Settings
   - `members` (id, household_id, name, role: `ADMIN` / `MEMBER` / `CAREGIVER` / `RESIDENT`, auth hash NULL for non-login relatives/dependents)
   - `relationships` (id, household_id, from_member_id, to_member_id, relation_type: `PARENT_OF` / `SPOUSE_OF` / `GUARDIAN_OF` / `CAREGIVER_OF`, notes) — directed graph edge table (family tree + care network)
   - `vaults` (id, household_id, owner_member_id, name, visibility: `PRIVATE` / `FAMILY`)
   - `vault_access` (vault_id, member_id, permission: `READ` / `WRITE`)
2. **Hospital, Medicines & Health Records**
   - `health_conditions` (id, member_id, condition_name, status: `ACTIVE` / `RESOLVED` / `CHRONIC`, is_hereditary, diagnosed_date NULL, notes) — family health history & current problems
   - `medical_visits` (id, member_id, hospital_name, doctor_name, visit_date, notes)
   - `medical_records` (id, visit_id, record_type: `PRESCRIPTION` / `LAB_REPORT` / `DISCHARGE`, document_id)
   - `medications` (id, member_id, visit_id NULL, brand_name, generic_name, strength, purpose_summary, prescribed_reason, side_effects_note, source_url NULL, stock_qty, expiry_date, active)
   - `medication_schedules` (id, medication_id, time_of_day, dosage, before_after_food, days_of_week, start_date, end_date NULL)
   - `medication_dose_logs` (id, schedule_id, scheduled_for, status: `TAKEN` / `SKIPPED` / `MISSED`, logged_at)
   - `events` (id, vault_id, member_id, title, event_type: `FAMILY` / `PRIVATE` / `BIRTHDAY` / `CHECKUP`, event_date, recurrence_rule NULL, remind_before_minutes)
   - `notifications` (id, member_id, entity_type: `MEDICATION` / `BILL` / `APPOINTMENT` / `EVENT` / `LOAN` / `MAINTENANCE` / `AI_TASK` / `AI_REPLY`, entity_id, title, fire_at, sent_at NULL, read_at NULL, status) — also alerts when slow background AI scans, heavy RAG searches, or AI replies complete (in-app inbox + optional PWA/browser push)
3. **Expenses, Income, Budgets, Bills & Loans (Double-Safety Ledger)**
   - `categories` (id, name, parent_id — supports hierarchy: Health → Medicine / Consultation / Lab)
   - `income_entries` (id, vault_id, member_id, source, amount `NUMERIC(12,2)`, received_at, notes, deleted_at NULL)
   - `budgets` (id, vault_id, member_id NULL, category_id, period_month, limit_amount `NUMERIC(12,2)`) — auto-calculated remaining vs `expenses`
   - `expenses` (id, vault_id, member_id, category_id, medical_visit_id NULL, amount `NUMERIC(12,2)`, currency, occurred_at, vendor, notes, deleted_at NULL)
   - `recurring_bills` (id, vault_id, name, category_id, amount_estimate, due_day, frequency, next_due_date, active)
   - `bill_payments` (id, recurring_bill_id, expense_id, paid_for_period, paid_at)
   - `loans` (id, vault_id, member_id, lender_name, loan_type: `TAKEN` / `GIVEN`, principal_amount `NUMERIC(12,2)`, interest_rate `NUMERIC(6,3)`, emi_amount `NUMERIC(12,2)` NULL, start_date, end_date NULL, status)
   - `loan_payments` (id, loan_id, expense_id NULL, principal_paid `NUMERIC(12,2)`, interest_paid `NUMERIC(12,2)`, paid_at, notes)
   - `cash_streams` (id, household_id, vault_id, name, direction: `IN` / `OUT`, stream_type: `RENT` / `DAIRY_MILK` / `SIDE_BUSINESS` / `OTHER`, counterparty_name NULL, default_unit NULL, default_rate `NUMERIC(10,2)` NULL, active) — covers rent paid, tenant rent received, cow/milk sales, or any tiny home business
   - `quantity_logs` (id, stream_id, logged_for_date, slot: `MORNING` / `EVENING` / `FULL`, quantity `NUMERIC(10,2)`, unit_rate `NUMERIC(10,2)`, total_amount `NUMERIC(12,2)` — computed, notes) — daily milk liters, water cans, tailoring pieces, auto-summed monthly per customer/stream
4. **Encrypted Documents, Private Notes & RAG**
   - `notes` (id, vault_id, member_id, title, ciphertext, encryption_iv, key_version, updated_at, deleted_at NULL) — each member's private encrypted notes
   - `documents` (id, vault_id, storage_key, original_name, mime_type, size_bytes, sha256_hash, encryption_iv, key_version, uploaded_by, deleted_at NULL)
   - `doc_chunks` (id, document_id, page_number, content_text, embedding `vector`)
5. **Assets & Maintenance (Phase 4)**
   - `assets` (id, name, category, purchase_date, warranty_expiry, document_id NULL)
   - `maintenance_logs` (id, asset_id, expense_id NULL, service_date, next_due_date, notes)
6. **AI Safety & Audit**
   - `audit_logs` (id, actor_member_id, source: `WEB` / `MCP_VOICE` / `MCP_IMAGE`, action, entity_type, entity_id, payload_json, created_at)
   - `pending_actions` (id, member_id, source, action_type, target_entity, draft_payload_json, status: `PENDING` / `CONFIRMED` / `CANCELLED`, expires_at)

---

## Non-Negotiable Safety Rules (Great Interview Points!)
1. **Never store raw files in Postgres** — store encrypted blobs on disk (`AES-256-GCM`), metadata + `sha256_hash` + `iv` in Postgres.
2. **Per-member encryption / vault isolation** — enforce ownership in Spring Security + query filters (`WHERE vault_id = :vaultId`), never trust frontend IDs.
3. **Soft delete (`deleted_at`)** — hospital bills & expenses are never hard-deleted by voice/AI.
4. **Human-in-the-loop for MCP mutations** — voice/image AI drafts go to `pending_actions` (especially `DELETE` or high-value edits) and require confirmation before committing.
5. **Exact money types** — always `NUMERIC(12,2)` in Postgres and `BigDecimal` in Java (never `float`/`double`).
6. **Medicine info safety** — always store **brand + generic name** + source citation (e.g., official label / OpenFDA / verified leaflet) and display a clear note: informational only, always verify dosage/uses with a doctor or pharmacist. AI never changes prescribed dosage.

---

## Phased Build Order (One Slice at a Time!)

### Phase 1 — Core SQL + Spring Boot Backend (Weeks 1–3)
- [ ] Postgres + Flyway setup (`docker-compose.yml` or local Postgres)
- [ ] `members`, `vaults`, `categories`, `expenses` tables + constraints & indexes
- [ ] `medical_visits` + link `expenses.medical_visit_id`
- [ ] Spring Boot REST API (DTOs, validation, pagination, global exception handler)
- [ ] Soft delete + `audit_logs`
- [ ] Monthly/category aggregation SQL queries + JUnit/Mockito tests

### Phase 2 — Auth, Private Vaults & Encrypted Documents (Weeks 4–5)
- [ ] Spring Security + JWT login (`members` + `vault_access` isolation)
- [ ] File upload/download with `AES-256-GCM` encryption on local disk
- [ ] `documents` + `medical_records` + SHA-256 duplicate detection
- [ ] `recurring_bills` + `bill_payments`

### Phase 3 — Angular + TypeScript Frontend (Weeks 6–8)
- [ ] Auth guard, typed API services, vault switcher (Private vs Family)
- [ ] Expense & Hospital Visits pages (filters, search, pagination, monthly chart)
- [ ] Encrypted PDF/image upload & secure preview modal
- [ ] Recurring bills due-date board

### Phase 4 — Python + FastAPI + LLM + MCP (Weeks 9–11)
- [ ] FastAPI service calling Spring Boot APIs (never bypassing Spring Security!)
- [ ] **Bill/Receipt Image → Structured JSON** (vendor, date, total, hospital, line items) → saves draft to `pending_actions`
- [ ] **Voice Command → STT → Intent/Tool Calling** (*"Add ₹650 Apollo pharmacy bill under Dad's visit"*)
- [ ] **`pgvector` RAG** over uploaded PDFs/lab reports with page citations
- [ ] **MCP Server** exposing:
  - Read: `get_monthly_spend`, `search_medical_records`, `list_due_bills`, `query_vault_docs`, `lookup_medication_info` (brand → generic + cited uses)
  - Draft/Confirm: `draft_add_expense`, `draft_add_medication_from_photo`, `draft_delete_expense`, `confirm_pending_action`
  - Notifications: Spring Boot `@Scheduled` worker creating due `notifications` for doses, refills, expiry dates, and bills (web push / Telegram / local desktop alert later)

### Phase 5 — Extras (Later, Only After Phases 1–4 Ship)
- [ ] **GPay / UPI Expense Ingestion:** GPay/PhonePe don't offer public personal APIs — ingest via exported PDF/CSV statement parser, screenshot OCR share sheet, or optional local Android notification listener (never scrape/hack banking credentials).
- [ ] **Frequent Hospital Visit Alerts:** Flag recurring visits/patterns for a member (e.g., ≥ 3 visits for same condition in 30 days) as an informational reminder inside `notifications` + `pending_actions` (human confirms before updating `health_conditions`).
- [ ] **Patient Meal / Diet Tracking:** `meal_logs` (id, member_id, meal_type, logged_at, description, photo_doc_id NULL, estimated_calories NULL, macros_json NULL, condition_notes) with AI photo/voice logging & gentle dietary notes (informational only — follow doctor/dietitian plan).
- [ ] **Movie / Series Screenshot Progress Tracker:** Upload a frame/screenshot → vision/OCR detects title + episode + approximate timestamp and saves resume point.
- [ ] `assets` + `maintenance_logs` (AC, RO, bike service reminders)
- [ ] **Entertainment Tab:** link/embed `PocketNAS` API for movie streaming (keep video streaming out of Spring Boot/Postgres)
- [ ] Scheduled backup of Postgres dump + encrypted vault folder

---

## Embedded Real-World DSA Modules (Pure Java + JUnit, Learned Slowly)
1. **Graph (DFS Cycle Detection + BFS Shortest Path + SQL `WITH RECURSIVE`):** `relationships` table — prevent impossible ancestor cycles (`A → B → A`), find how any two relatives/caregivers connect, and trace hereditary health history across generations. Rendered later via Angular + HTML5 Canvas 2D drag-and-drop.
2. **Tree (DFS / Recursive Rollup):** Nested expense `categories` (`Health → Medicine → Lab`) & private note folders.
3. **Min-Heap (`PriorityQueue`):** Unified `notifications` scheduler — pop next due medicine dose, expiry, or bill in `O(log n)`.
4. **Trie (Prefix Tree) + HashMap:** Fast medicine brand/generic autocomplete + `O(1)` SHA-256 duplicate bill/document detection.
5. **Sliding Window & Interval Merge:** Rolling 30-day frequent-hospital-visit detection (`≥ 3 visits`) + overlapping medicine/appointment schedule conflicts.

---

## Deployment & RAM Dev Tips (Low-RAM Home Server)
- **Develop & debug on normal HotSpot JVM** — fast builds, full stack traces, normal profiling.
- **Final deploy for HomeSpace:** compile **GraalVM Native Image** (~30–60 MB RSS, instant startup, standalone OS binary — no JVM running). Build it on **GitHub Actions** (since native compile temporarily needs 4–8 GB RAM) and download the binary to the laptop.
- **Keep Spring dependencies standard** (Spring Web, JPA, Postgres, Flyway, Security, Jackson) so AOT/native compilation stays clean without exotic reflection hints.
- **Native vs JVM rule of thumb:** GraalVM Native for home servers, CLIs, and serverless; normal HotSpot JVM for high-traffic enterprise services (JIT peak throughput + full profiler/agent ecosystem).
- **Postgres (native, no Docker):** `sudo apt install postgresql`, tuned with `shared_buffers = 32MB` and `max_connections = 10` (~40–60 MB idle RAM).
- **FastAPI:** stays ~35–60 MB idle as long as heavy PyTorch/LLM weights stay out of the always-on process (use lightweight API or on-demand worker).

---

## Locked v1 Focus Order
1. **Medical history + Hospital visits + Medications** (dose times + notifications + photo → AI looks up cited medicine uses)
2. **Expense tracker** (manual/receipt first; GPay/UPI import later)
3. **Encrypted private notes + Family public events/notes notifications**

## Day 1 — Start Here (Ignore Phases 2–5!)
1. Create project `homespace-api` (Java 21, Maven: `Spring Web`, `Spring Data JPA`, `PostgreSQL Driver`, `Flyway Migration`, `Validation`).
2. Write **`V1__init_core.sql`** with just 4 tables: `members`, `vaults`, `categories`, `expenses`.
3. Remember: use `NUMERIC(12,2)` for money, `TIMESTAMPTZ` for timestamps, `deleted_at` for soft delete, and proper foreign keys + indexes.
