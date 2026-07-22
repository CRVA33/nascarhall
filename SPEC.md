# NASCAR Hall of Fame — Ticketing Plugin Specification

> **How to use this file:** drop it in the repo root as `SPEC.md`, open a Claude Code
> session in the repo, and say *"Read SPEC.md and let's start on Stage 0."*
> Keep it current — when a decision changes, change it here first, then change the code.

---

## 0. Read this first (session primer)

**What we're building:** a WordPress plugin (`hall-ticketing`) that turns
nascarhall.com into the complete purchase path for NASCAR Hall of Fame tickets,
combos, tours, viewing parties, memberships and special events — backed by the
Tessitura REST API. Today those purchases hand off to TNEW at
`tickets.nascarhall.com`. That handoff is the problem we are removing.

**Hard constraints — do not violate these without an explicit decision recorded here:**

| # | Constraint | Why |
|---|---|---|
| C1 | **Read-only against Tessitura for box-office-owned data.** Never create/update performances, prices, seasons, or inventory. | Box office owns Tessitura. Writes are limited to cart/order/constituent operations that are inherently part of purchasing. |
| C2 | **PHP-first.** Server-render everything that can be server-rendered. JS only for genuine client interactivity. | The maintainer is a game developer, not a JS developer. |
| C3 | **Vanilla JS only.** No React, no Vue, no build step, no bundler, no npm in the deploy path. | Anything with a build step becomes unmaintainable for this team. |
| C4 | **No hardcoded URLs, prices, dates, IDs, or schedules anywhere.** Everything comes from the API or from plugin settings. | Season IDs roll every July 1; schedules change; prices change. |
| C5 | **Every buy link goes through one resolver function.** Never construct a checkout or TNEW URL inline. | The TNEW fallback switch depends on this. |
| C6 | **Card data never touches our server.** Use Tessitura's hosted payment component. | PCI scope. |
| C7 | **All logic lives in plugin files in git — never in Bricks templates or the WP database.** | Claude cannot read the database. If logic lives in Bricks JSON, it cannot be maintained by Claude. |
| C8 | **Comment for a non-JS reader.** Every JS function gets a plain-English comment explaining what it does and why. | Maintainability requirement. |

**Definition of done for the whole project:** a guest can complete every product
type end to end on nascarhall.com without ever seeing tickets.nascarhall.com,
*and* an admin can flip one switch to send all of them back to TNEW deep links.

---

## 1. Environment & stack

| Layer | What |
|---|---|
| Host | Kinsta (WordPress) |
| Builder | Bricks Builder |
| Custom fields | ACF |
| Ticketing system | Tessitura **v16** (`16.0.29.98353`), REST API `REST_v160` |
| Current purchase path | TNEW at `https://tickets.nascarhall.com` |
| Sister site (future reuse) | boplex.com — Bojangles Entertainment Complex / Ovens Auditorium |
| Existing in-house plugin (reference for style) | Ticketmaster sync plugin (same author) |

**TNEW URL patterns observed:**

```
https://tickets.nascarhall.com/{seasonId}/{performanceId}   → dated performance
https://tickets.nascarhall.com/packages/fixed/{packageId}   → fixed package (combos)
```

`{seasonId}` is the Tessitura **production season**, which corresponds to the
CRVA fiscal year and **rolls over every July 1**. Example seen in the wild:
`/42047/43570`. The plugin must **discover** the active season from the API on a
schedule — never store it as a constant.

Membership / gift certificate / donation TNEW URL patterns are **not yet
confirmed**. Until they are, those fall back via a manual mapping table in
settings (see §9.3).

---

## 2. The business — product model

This section is the ground truth for the funnel logic. Get this wrong and
everything downstream is wrong.

### 2.1 Products

| Product | Visit date | Grants building admission | Notes |
|---|---|---|---|
| **Daily Admission** | **Required** | Yes | Adult $27 / Senior 65+ $24 / Youth 4–12 $20. Ages 3 & under free, no ticket. **$2/ticket online discount.** Same-day re-entry. Modeled as one dated performance per open day. |
| **Combo 1** | **Required** | Yes | Admission + all-day Simulator Pass + Hall lanyard. Tessitura *fixed package*. |
| **Combo 2** | **Required** | Yes | Combo 1 + souvenir photo. **For visit dates on/after 2026-07-01 the photo is replaced by an exclusive Hall pennant.** |
| **Combo 3** | **Required** | Yes | Combo 2 + $10 Gear Shop voucher + Pit Stop Café meal (sandwich/chips/drink). One voucher per transaction, same-day, no cash value. |
| **Guided Tour** | **Required** | **No — must be bought WITH admission** | 1:00 PM, ~2 hours, **cap 24 per tour**, recommended ages 8+. Runs Mon & Wed; **extra dates added during Race Week**. |
| **Race Viewing Party** | Not required | **No — theater entry only** | ~6/year. High Octane Theater, 278 seats. $10 GA. **Members free (login-gated).** Postponement policy: if race delayed >2h or moved to next day, not shown; tickets exchangeable for a future party. |
| **Membership** | Not required | Yes (unlimited) | Online: **Supporter, Individual, Family, Champions Club**. **Pioneer is offline-only and currently full** — display as such, never sell. |
| **Induction & special events** | Not required | Usually included in ticket | Induction Ceremony (~$150, includes admission for Fri *or* Sat + class yearbook), Legends Brunch, Induction Dinner, Insider Experiences, fireside chats. Sell out; need clean sold-out / call-box-office states. |
| **Gift certificates** | N/A | N/A | Redeemable for admission, combos, guided tours only. |
| **Group sales (10+)** | N/A | N/A | **Out of scope** — offline, email, prepay 14 days out. |

> ⚠️ **Verify before launch:** combo prices used in mockups (~$36 / $41 / $49),
> the guided tour price, membership prices, and the transaction fee are
> **placeholders**. Pull real values from the API. Also confirm the tour day-of-week
> pattern — public site copy has said Mon/Fri, the maintainer says Mon/Wed. Either
> way the plugin reads actual performances and never assumes a pattern.

### 2.2 Calendar reality

- The Hall is **closed Tuesdays for roughly half the year and open Tuesdays the other half.**
  Do not model this. **If no Daily Admission performance exists for a date, that date is closed.**
- Race Week adds extra guided tours. Do not model this either — the box office
  creates the performances and the site discovers them.
- **Rule: the calendar is a rendering of what exists in Tessitura. It contains no schedule logic.**

### 2.3 The two funnel shapes

This is the core UX architecture.

**Path 1 — "Plan a visit" (date-first).**
For Daily Admission, Combos, Guided Tours. Guest picks a date first, then everything
else is scoped to that date.

```
Date → Guests (adult/senior/youth) → Ticket level (GA | Combo 1 | 2 | 3)
     → Extras (guided tour if offered that date, membership upsell, donation)
     → Cart → Checkout → Confirmation
```

Rules:
- Tour availability is per-date and capacity-limited (24). If the selected date has
  no tour performance, show the tour row in a disabled/explanatory state.
- **A guided tour can never be purchased without admission for the same date.**
  Adding a tour must force admission into the cart if not already present.
- Tour quantity cannot exceed admission quantity, nor remaining tour capacity.
- Combo choice applies to all guests in the order (matching how packages are sold).
- Simulator has a **54" height minimum** — disclose *before* purchase, at the combo step.
- Membership upsell appears after totals are known, showing the comparison math
  ("today's tickets cost $X; a Family membership is $Y for the year").

**Path 2 — "Buy a specific thing" (dateless).**
For Viewing Parties, Memberships, Induction/special events. **No calendar.**

```
Product → Quantity / level → (member sign-in where relevant) → Cart → Checkout → Confirmation
```

Rules:
- Viewing parties: the performance *is* the date. Members get free reservation —
  requires sign-in before pricing can be shown correctly.
- Memberships: level selection only. Pioneer shown as full/offline, not purchasable.
- Special events: some include admission on a choice of days — surface that as
  information, not as a calendar step.

**Both paths share one cart.** A guest can have a membership and a dated admission
in the same order.

---

## 3. Architecture

```
Browser
  │  (vanilla JS, no build step)
  ▼
WordPress (Kinsta)
  ├─ Bricks Builder …………… all markup & styling, incl. custom plugin elements
  └─ hall-ticketing plugin
       ├─ Admin (settings, fallback switches, price refresh, logs)
       ├─ WP REST routes  /wp-json/hall/v1/*   ← the ONLY thing the browser talks to
       ├─ Tessitura client (server-side; credentials never leave PHP)
       ├─ Cache layer (transients)
       ├─ Session manager (Tessitura session key ↔ httponly cookie)
       ├─ Fallback / circuit breaker
       └─ Bricks integration (elements, query loops, dynamic tags)
  ▼
Tessitura REST API (v16)
```

**Non-negotiable:** the browser never calls Tessitura directly and never sees API
credentials. Every browser request goes to `/wp-json/hall/v1/*`.

### 3.1 File layout

```
hall-ticketing/
├── hall-ticketing.php              # bootstrap, constants, autoload, activation
├── SPEC.md                         # this document
├── CLAUDE.md                       # session rules (see §12)
├── CHANGELOG.md
├── includes/
│   ├── class-plugin.php            # singleton, hook wiring
│   ├── class-settings.php          # options schema + defaults
│   ├── class-logger.php            # structured logging to custom table
│   ├── api/
│   │   ├── class-tessitura-client.php    # low-level HTTP, auth, retries
│   │   ├── class-tessitura-session.php   # session key lifecycle
│   │   ├── class-catalog.php             # seasons, performances, packages, prices
│   │   ├── class-cart.php                # line items, totals
│   │   ├── class-checkout.php            # order completion, payment
│   │   └── class-constituent.php         # login, account, membership status
│   ├── rest/
│   │   ├── class-rest-catalog.php        # GET calendar, products, availability
│   │   ├── class-rest-cart.php           # POST add/update/remove
│   │   ├── class-rest-checkout.php       # POST complete order
│   │   └── class-rest-account.php        # POST login/logout, GET me
│   ├── fallback/
│   │   ├── class-fallback.php            # switch state, resolver
│   │   ├── class-circuit-breaker.php     # health tracking, auto-trip
│   │   └── class-tnew-urls.php           # deep link construction
│   ├── cache/
│   │   └── class-cache.php               # transient wrapper, refresh, purge
│   ├── bricks/
│   │   ├── class-bricks-elements.php     # registers custom elements
│   │   ├── class-bricks-queries.php      # custom query loop providers
│   │   ├── class-bricks-tags.php         # dynamic data tags
│   │   └── elements/
│   │       ├── element-calendar.php
│   │       ├── element-ticket-selector.php
│   │       ├── element-cart-summary.php
│   │       ├── element-checkout.php
│   │       └── element-buy-button.php
│   └── admin/
│       ├── class-admin-menu.php
│       ├── class-admin-settings-page.php
│       ├── class-admin-fallback-page.php
│       ├── class-admin-health-page.php
│       └── class-admin-tnew-map-page.php
├── assets/
│   ├── js/
│   │   ├── hall-cart.js            # cart state + API calls (heavily commented)
│   │   ├── hall-calendar.js        # calendar interaction
│   │   ├── hall-checkout.js        # checkout + payment component handshake
│   │   └── hall-utils.js
│   └── css/
│       └── hall-base.css           # structural only; Bricks owns visual styling
└── tests/
    └── manual-test-plan.md         # the QA matrix from §11
```

### 3.2 Naming conventions

- Prefix everything: `hall_` for functions, `Hall_` for classes, `HALL_` for constants,
  `hall/v1` for REST namespace, `hall_` for option keys and transients.
- One class per file, filename matches class name lowercased with dashes.
- Public functions in `includes/functions.php` are the theme-facing API.

---

## 4. Tessitura integration

> **Before writing any client code:** the Tessitura OpenAPI spec and Postman
> collections must be in the repo under `docs/tessitura/`. Download from the
> Tessitura docs portal (Libraries → OpenAPI/Swagger, and the Postman ZIP).
> The Postman **Cart and Checkout** collection is the authority on *call ordering*,
> which matters more than any individual endpoint's shape.

### 4.1 What we need to confirm from the spec (fill in as we learn)

| Question | Answer | Source |
|---|---|---|
| Auth scheme (Basic? user:group:location format?) | Four connection values confirmed: **User ID, Password (plain, not encrypted), User Group ID, Machine Name**. Exact on-the-wire header format still _TBD_ — comes with the OpenAPI spec, do not guess. | Tessitura security-config guidance → `docs/tessitura/security-configuration.md` |
| Base URL for test / prod | _TBD_ — box office looks it up in the Tessitura **Self-Service Tool → URL Endpoints** page (one for test, one for prod). | Self-Service Tool |
| Session create endpoint + key lifetime | _TBD_ | |
| Production seasons endpoint | _TBD_ | |
| Performance search / list endpoint | _TBD_ | |
| Price / price-type endpoint | _TBD_ | |
| Package (combo) endpoint | _TBD_ | |
| Cart add / update / remove endpoints | _TBD_ | |
| Order completion + payment component | _TBD_ | |
| Constituent login endpoint | _TBD_ | |
| Membership levels + purchase | _TBD_ | |
| Rate limits | _TBD_ | |

**Do not guess at endpoint shapes.** If the spec isn't in the repo yet, stop and ask
for it rather than writing speculative code.

### 4.2 Client requirements

- Timeout: 8s connect / 15s total. Never let a hung API call hang a page render.
- Retry: 2 retries with backoff on 5xx and timeouts only. Never retry a cart write
  that may have succeeded — those are idempotency-sensitive.
- Every request and response logged (§10), with credentials and PII redacted.
- Every failure reports to the circuit breaker (§9.4).
- Credentials stored in `wp-config.php` constants, **not** in the options table:
  ```php
  define( 'HALL_TESS_BASE_URL', '...' );
  define( 'HALL_TESS_USER',     '...' );
  define( 'HALL_TESS_PASS',     '...' );
  ```

### 4.3 Session model

1. First cart action → server creates a Tessitura session, gets a session key.
2. Session key stored server-side (transient keyed by a random token); **the browser
   gets only the random token in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie.**
3. Every subsequent cart/checkout/account call resolves token → session key server-side.
4. Session shared across the whole site — the cart and sign-in state follow the guest
   onto marketing pages, not just checkout.
5. Handle expiry explicitly: expired session → clear token, tell the user plainly,
   offer to rebuild the cart. Never fail silently.

---

## 5. Caching & the price refresh button

Prices change **roughly once a year and are well communicated**. Availability changes
constantly. Cache accordingly:

| Data | TTL | Notes |
|---|---|---|
| Active production season | 24 h | Auto-refresh; also refresh on July 1 |
| Performance list (dates) | 1 h | Feeds the calendar |
| Prices / price types | 24 h | Rarely change |
| Package (combo) definitions | 24 h | |
| Per-performance availability | 2–5 min | Or skip cache for tours (cap 24) |
| Membership levels | 24 h | |

**Rules:**
- WordPress **never becomes the source of truth**. Cache is a copy with an expiry,
  not a record. There is no "prices" table.
- **Admin "Refresh now" button** purges catalog transients and re-fetches. This
  replaces the current manual updating of prices on the marketing site.
- **Price re-validation at add-to-cart:** the authoritative price is whatever
  Tessitura returns when the line item is created. If it differs from cached,
  use the API value and surface the difference. This is a required guard, not
  an optimization.
- Warm the cache on a cron so guests never pay the cold-fetch cost.

---

## 6. Bricks Builder integration

**Division of responsibility: Bricks owns every pixel. The plugin owns all behavior.**

### 6.1 Custom elements (the main bridge)

Register these so they appear in the Bricks element panel with native style controls:

| Element | Purpose | Key controls exposed in builder |
|---|---|---|
| `Hall: Calendar` | Date picker for Path 1 | Day cell colors/states (available, selected, closed, tour-day), month nav, weekday labels, mobile columns |
| `Hall: Ticket Selector` | Guest counts + level (GA/Combos) | Row layout, counter styling, selected state, perk list |
| `Hall: Cart Summary` | Line items + totals | Row typography, total emphasis, sticky behavior |
| `Hall: Checkout` | Buyer fields + payment container | Field styling, button, payment container spacing |
| `Hall: Buy Button` | Any CTA, anywhere | Product binding, label, fallback-mode label |
| `Hall: Product List` | Storefront listings | Uses query loop below |

The calendar is the highest-value element — it holds the most logic (closed days,
tour dots, availability, capacity, month navigation) and the most visual specificity.
Build it first among the elements.

### 6.2 Query loop providers

Register Bricks query types so query loops can iterate plugin data with full builder
control over markup:

- `hall_performances` — args: product type, date range, limit
- `hall_packages` — the combos
- `hall_events` — viewing parties / special events
- `hall_memberships` — purchasable levels

### 6.3 Dynamic data tags

`{hall_ga_price}`, `{hall_ga_price_online}`, `{hall_next_tour_date}`,
`{hall_next_viewing_party}`, `{hall_season_id}`, `{hall_is_open_today}`,
`{hall_buy_url:PRODUCT}`, `{hall_fallback_active}`

`{hall_fallback_active}` exists specifically so Bricks **display conditions** can
show/hide elements based on fallback state without any code.

### 6.4 Caching gotcha

**Exclude cart, checkout, and account pages from Kinsta full-page cache and
Cloudflare.** Failing to do this leaks cart state between visitors. Add a note to
the deploy checklist and verify it explicitly in staging.

---

## 7. Front-end JS rules

Because the maintainer does not write JS, the JS must be unusually disciplined:

- Plain ES6, no framework, no build step, no npm dependency in the deploy path.
- One file per concern, each under ~400 lines. If a file grows past that, split it.
- Every function opens with a comment: *what it does, what it expects, what it returns,
  in plain English.*
- All state in a single `HallCart` object with named methods — no scattered globals.
- All API calls through one `hallFetch()` wrapper with unified error handling.
- Never manipulate Bricks-generated markup structurally; only toggle classes and
  fill designated `data-hall-*` slots. This is what lets Bricks own the design.
- Every user-visible error string in one `HALL_STRINGS` object, so wording changes
  don't require reading logic.

---

## 8. Admin screens

**Hall Ticketing** top-level menu:

1. **Dashboard** — connection status, active season (auto-discovered, with the July 1
   rollover date shown), cache ages, recent errors, today's order count.
2. **Settings** — environment (test/prod), cache TTLs, feature toggles, contact email
   for alerts.
3. **Fallback** — the switches (§9). Most important screen in the plugin.
4. **TNEW URL Map** — manual URL entries for products whose TNEW URLs can't be derived
   (memberships, gift certificates, donations). Small table, set once.
5. **Health & Logs** — API call log, error log, fallback event history with reasons
   and durations.
6. **Price Refresh** — the "Refresh now" button, showing when each cache group was
   last refreshed.

---

## 9. The fallback system

This is a **Stage 1 deliverable, built before the checkout itself.** It is the reason
leadership can approve this project.

### 9.1 Central resolver — the whole design rests on this

```php
/**
 * The ONLY way any buy link is produced anywhere in the plugin or theme.
 * Returns either the custom checkout URL or a TNEW deep link,
 * depending on the fallback state for this product type.
 */
function hall_buy_url( array $product ): string;
```

Nothing else constructs a purchase URL. Ever. Grep for `tickets.nascarhall.com`
in a review — it should appear only inside `class-tnew-urls.php`.

### 9.2 Switch granularity

- One **master** switch.
- One switch **per product type**: admission, combos, tours, viewing parties,
  induction/special events, memberships.
- **Admin preview mode:** logged-in admins can view the opposite state from the
  public, so both paths can be tested on production without a maintenance window.

### 9.3 TNEW URL construction

| Product | Derivable? | Method |
|---|---|---|
| Dated performances (admission, tours, viewing parties, events) | Yes | `/{seasonId}/{performanceId}` from API data |
| Fixed packages (combos) | Yes | `/packages/fixed/{packageId}` |
| Memberships, gift certificates, donations | **No — not yet confirmed** | Manual entries in the TNEW URL Map admin screen |

Deep links, always — never the TNEW home page. Sending someone to a generic landing
page when they had a date and a quantity selected is the bounce we're trying to prevent.

**Verify early:** whether membership TNEW URLs contain IDs that change at season
rollover. If they do, the manual map becomes an annual chore and we need a different
approach for those.

### 9.4 Circuit breaker

- Track API success/failure in a rolling window.
- Trip to fallback automatically when failures exceed threshold (start: 5 failures
  or 3 timeouts in 2 minutes). Tune with real data.
- On trip: email/alert staff, log reason and timestamp.
- Auto-recover only after a sustained healthy period, and never flap — require
  N consecutive successes plus a cooldown.
- **Manual override always beats automatic state**, in both directions.

### 9.5 Draining active carts

When the switch flips (manually or automatically), guests mid-purchase must not hit
a dead end. Show a clear message with a deep link to the equivalent TNEW product,
carrying whatever selections can be carried. Design this in — it is not bolt-on-able.

### 9.6 Logging

Every fallback event: timestamp, trigger (manual/automatic), reason, scope, duration,
who flipped it. After six months this log answers "is the custom path actually
reliable?" — a question leadership will ask, and should.

---

## 10. Logging & monitoring

- Custom table `{prefix}hall_log`: timestamp, level, channel (api/cart/checkout/fallback),
  message, context JSON, session token hash.
- **Redact** credentials and PII (names, emails, card data) before writing.
- Log every checkout attempt and outcome — this is the audit trail when someone says
  "I was charged and got no ticket."
- Retention: 90 days, pruned by cron.
- Alert on: checkout failure rate above threshold, circuit breaker trips, session
  creation failures, price mismatch at add-to-cart.

---

## 11. Build stages & QA

### Stage 0 — Access (blocking, no code)
Confirm REST API licensing, obtain dedicated API user with cart/checkout permissions,
obtain test environment URL, download OpenAPI spec + Postman collections into
`docs/tessitura/`. **Nothing else starts until this is done.**

### Stage 1 — Foundation + fallback
Plugin skeleton, settings, logger, Tessitura client, session manager, cache layer,
**the fallback system end to end**, catalog reads (seasons/performances/prices/packages),
`hall_buy_url()`, Bricks query loops and dynamic tags.
**Exit gate:** fallback switch demonstrated working, catalog data rendering in Bricks.

### Stage 2 — Path 1 (visit)
Calendar element, ticket selector, tour logic (incl. admission coupling and capacity),
cart, checkout, payment component.
**Exit gate:** full test purchases of admission, each combo, and admission+tour in test env.

### Stage 3 — Path 2 (dateless funnels)
Viewing parties, memberships, induction/special events.
**Exit gate:** every product type purchasable end to end.

### Stage 4 — Accounts
Member sign-in, member pricing site-wide, free viewing-party reservations, order history.
**Exit gate:** member scenarios verified with box office.

### Stage 5 — Proving
Box office walkthrough, load testing, deliberate failure injection, fallback drills,
cache-exclusion verification, mobile testing.

### Stage 6 — Launch
Soft launch one product line → monitor → full cutover. Verify the fallback switch
**in production** before relying on it.

### QA matrix (the real cost — budget for it)

Every product type × { custom path, fallback path } = 12 core flows, plus:
- member vs non-member
- mobile vs desktop
- sold-out states, capacity-limit states, closed-date states
- session expiry mid-cart
- switch flipped mid-cart
- price changed between page load and add-to-cart
- July 1 season rollover behaviour

---

## 12. `CLAUDE.md` — put this in the repo root

```markdown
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
```

---

## 13. Open questions

1. ~~**Tessitura REST API licensing** — included in our agreement, or an add-on cost?~~
   **Answered (2026-07-22):** included for all members, no add-on cost (Tessitura Network).
2. **Test environment** — does one exist, and can we get API access to it?
   Path is known: Tessitura recommends configuring the API user in **production
   first**, then a **live-to-test copy** to bring it into test, and developing
   against test. Still need the test base URL and confirmation the copy is done.
   See `docs/tessitura/security-configuration.md`.
3. **Guided tour days** — Mon/Wed or Mon/Fri? (Doesn't affect the code, which reads
   actual performances, but affects marketing copy.)
4. **Real prices** for combos, tours, memberships, and the transaction fee.
5. **Membership TNEW URL patterns** — and whether they survive season rollover.
6. **Does the box office want visibility** into web orders/errors, or is that ours alone?
7. **Do we mirror this to boplex.com later?** If yes, keep venue-specific values in
   settings from day one rather than retrofitting.

---

## 14. Explicitly out of scope

Replacing or migrating Tessitura · group sales (10+) · door scanning and access
control · Pioneer memberships · retail (Muzemerch) · hotel packages · summer camp
and education registration, unless separately specified.
