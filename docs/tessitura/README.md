# docs/tessitura

This directory is the **Stage 0 blocker**. Client code is not written until the
Tessitura API documentation lives here (see SPEC.md §4 and §11, and CLAUDE.md
"Before writing Tessitura calls").

## Status (updated 2026-07-22)

- ✅ **Licensing confirmed.** Tessitura Network confirmed the REST API is
  included for **all members** — no add-on cost (answers SPEC §13 Q1).
- ✅ **API-user setup documented** → [`security-configuration.md`](security-configuration.md),
  distilled from Tessitura's official v16 security-configuration guidance. This
  is the box-office task that produces our connection credentials.
- ⏳ **Still blocking:** the OpenAPI spec + Postman collections below, plus the
  actual credentials/URLs the box office produces by following that doc.

## What must land here

Download from the Tessitura docs portal:

- **OpenAPI / Swagger spec** for `REST_v160` (Libraries → OpenAPI/Swagger).
- **Postman collections** (the Postman ZIP). The **Cart and Checkout** collection
  is the authority on *call ordering*, which matters more than any individual
  endpoint's shape.

Suggested layout once obtained:

```
docs/tessitura/
├── openapi/            # the OpenAPI/Swagger JSON or YAML
└── postman/            # the exported Postman collection(s)
```

## Why

> **Do not guess at endpoint shapes.** If the spec isn't in the repo yet, stop and
> ask for it rather than writing speculative code. — SPEC.md §4.1

Target system: Tessitura **v16** (`16.0.29.98353`), REST API `REST_v160`.
