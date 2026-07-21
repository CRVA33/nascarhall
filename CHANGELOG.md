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

### Notes
- Project is at **Stage 0 (Access)**. No plugin code exists yet by design —
  see SPEC.md §11. Nothing starts until API licensing, a dedicated API user,
  a test environment URL, and the OpenAPI spec + Postman collections are obtained.
