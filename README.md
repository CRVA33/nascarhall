# nascarhall — hall-ticketing

WordPress plugin that turns **nascarhall.com** into the complete purchase path for
NASCAR Hall of Fame tickets, combos, tours, viewing parties, memberships, and
special events — backed by the **Tessitura REST API (v16)** — so purchases no
longer hand off to TNEW at `tickets.nascarhall.com`.

A single admin switch can send every product type back to TNEW deep links.

## Start here

1. Read **[SPEC.md](SPEC.md)** — it is the source of truth for constraints,
   product model, architecture, the fallback system, and the build stages.
2. Read **[CLAUDE.md](CLAUDE.md)** — the working rules for the repo.

## Current status: Stage 0 (Access) — blocking, no code

Per SPEC.md §11, nothing gets built until these are done:

- [x] Confirm Tessitura REST API licensing. **Confirmed by Tessitura Network:
      included for all members, no add-on cost.**
- [x] Document how to stand up the dedicated API user →
      [`docs/tessitura/security-configuration.md`](docs/tessitura/security-configuration.md).
- [ ] Box office runs that setup and hands over the API user credentials
      (User ID, Password, User Group ID, Machine Name) + the REST base URL from
      the Tessitura Self-Service Tool.
- [ ] Obtain the test-environment base URL.
- [ ] Download the OpenAPI spec + Postman collections into
      [`docs/tessitura/`](docs/tessitura/).

Once `docs/tessitura/` holds the spec, Stage 1 (foundation + the fallback system)
can begin.

## Non-negotiables (see SPEC.md §0)

- Read-only against Tessitura for box-office-owned data.
- PHP-first; vanilla JS only, no build step, no npm in the deploy path.
- No hardcoded URLs, prices, dates, IDs, or schedules — everything from the API or settings.
- Every buy link goes through `hall_buy_url()`.
- Card data never touches our server (Tessitura hosted payment component).
- All logic lives in plugin files in git — never in Bricks templates or the database.
