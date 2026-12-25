# HomeSpace

Free, open-source, self-hosted **Home Management & Care System** — built for a normal family home first, cleanly extensible for elders' homes, children's homes, or charity trusts.

## Planned Stack
- **Database:** PostgreSQL + Flyway (+ `pgvector` later)
- **Backend:** Java 21 + Spring Boot + Spring Data JPA + Spring Security (JWT) — GraalVM Native Image for final low-RAM deploy
- **Frontend:** Angular + TypeScript (warm orange & white theme)
- **AI / MCP Worker:** Python + FastAPI (receipt/medicine photo OCR, voice draft commands, `pgvector` RAG, MCP server)
- **Media (Later):** Linked to `PocketNAS` (no video blobs inside PostgreSQL)

## Structure
```text
HomeSpace/
├── docs/
│   ├── PLAN.md            # Phased roadmap, ~22-table SQL schema, DSA modules, RAM tips
│   ├── DESIGN_SPEC.md     # Color tokens, layout rules, animation guardrails
│   └── demos/
│       └── login.html     # Locked Screen 1 visual demo (Sign in / Sign up + Server modal)
├── homespace-api/         # (upcoming) Spring Boot + Flyway + PostgreSQL
├── homespace-web/         # (upcoming) Angular + TypeScript
└── homespace-ai/          # (upcoming) Python + FastAPI + MCP
```

## Status
- [x] Project scope, phased schema & RAM strategy (`docs/PLAN.md`)
- [x] Screen 1 UI/UX (`docs/demos/login.html` & `docs/DESIGN_SPEC.md`)
- [ ] Screen 2 demo (Post-login Home + Settings Create/Join Home)
- [ ] Phase 1 backend (`homespace-api` + `V1__init_core.sql`)
- [ ] Phase 2 Angular frontend (`homespace-web`)
- [ ] Phase 3 FastAPI + AI/MCP (`homespace-ai`)
