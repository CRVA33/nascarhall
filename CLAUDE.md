# Working on hall-ticketing

Read SPEC.md first. It is the source of truth for business rules.

## Who maintains this
A game developer who does not write JavaScript and finds traditional web code
challenging. Optimize every choice for "can this be understood and changed later
by describing the change in plain English."

## Rules
- PHP-first. Vanilla JS only — no React, no framework, no build step, no npm in deploy.
- Comment every JS function in plain English: what, why, expects, returns.
- Never hardcode prices, dates, IDs, season numbers, schedules, or URLs.
- All buy links go through hall_buy_url(). Never build a URL inline.
- Read-only against Tessitura for box-office-owned data.
- All logic in plugin files in git. Never in Bricks templates or the database.
- Bricks owns markup and styling. The plugin owns behavior.
- Small commits, one concern each.

## Before changing business logic
Update SPEC.md §2 first, then the code. The spec and the code must not disagree.

## Before writing Tessitura calls
Check docs/tessitura/ for the OpenAPI spec. Do not guess endpoint shapes —
if the spec isn't there, stop and ask.

## Testing
There is no automated test suite. tests/manual-test-plan.md is the QA matrix.
Run the relevant rows before saying something is done.
