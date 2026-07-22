# Changelog

All notable changes to the `hall-ticketing` plugin are recorded here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added
- `SPEC.md` — the project bible: constraints, product model, architecture,
  fallback system, build stages, and QA matrix. Source of truth for all
  business rules.
- `CLAUDE.md` — session rules for anyone (human or Claude) working in the repo.
- `docs/tessitura/` — placeholder for the Tessitura OpenAPI spec and Postman
  collections. **Stage 0 blocker:** no client code is written until these land here.
- `docs/tessitura/security-configuration.md` — the box-office procedure for
  standing up the dedicated API user (user, user group, least-privilege service
  resources, machine name, web defaults), distilled from Tessitura's official
  v16 security-configuration guidance and tailored to hall-ticketing's needs.
  Documents the four connection values that become the `HALL_TESS_*` constants.

### Changed
- **Stage 0 progress.** Tessitura Network confirmed the REST API is included for
  all members (no add-on cost), answering SPEC §13 Q1. Updated `README.md`,
  `docs/tessitura/README.md`, and SPEC §4.1/§13 to record the confirmed
  licensing, the known connection values, and where the base URLs come from.

### Notes
- Project is still at **Stage 0 (Access)**. No plugin code exists yet by design —
  see SPEC.md §11. Remaining blockers: the box office running the setup and
  handing over credentials + the test base URL, and the OpenAPI spec + Postman
  collections landing in `docs/tessitura/`.
