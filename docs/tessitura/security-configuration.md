# Tessitura API — Security Configuration (Stage 0)

Distilled from Tessitura's official help (**v16**): *Security Application →
Security Configuration for Custom Websites and API Integrations*, plus the
*Self-Service Tool URL Endpoints* page. Confirmed available to us by Tessitura
Network (Kathleen / James Powell, Engagement Manager) — the REST API is
included for **all members**, so licensing (SPEC §13 Q1) is **no longer an open
question**.

This is a **box-office task**, done inside the Tessitura security application.
It produces the four connection values the plugin needs (see the bottom of this
file). No plugin code depends on the *steps* here — only on the *values* they
produce.

> **Golden path from Tessitura:** configure everything in **production first**,
> then do a **live-to-test copy** to bring it into the test system, and develop
> against test. This avoids IDs/passwords being created differently between the
> two systems, which would otherwise mean changing web config per environment.
> If you like, leave the production user **inactive** until we're ready to go
> live.

---

## Principles (Tessitura's, and they match our SPEC)

- **A unique user *and* user group for this integration only.** Do not reuse the
  e-commerce site's credentials, a human's credentials, or another
  integration's. One integration, one identity.
- **User type must be `API`** (not `Service`, not `User`). API type = password
  never expires and the user cannot log into any Tessitura desktop/web app.
- **Least privilege.** Grant only the service resources and objects this
  integration actually uses. Never grant *all* service-resource rights. Never
  put an API user in a system-administrator group.

These line up directly with SPEC constraint **C1** (read-only against
box-office-owned data; writes limited to cart/order/constituent) and the
credential-handling rules in SPEC §4.2.

---

## The eight configuration steps

### 1. Organization
This is a **new integration**, not the main e-commerce site, so give it its own
organization entry (Organization Names table) named for the integration — e.g.
**`NASCAR Hall Web`** or **`hall-ticketing`**. Do **not** reuse `Tessitura Web`
(ID `-1`); that belongs to the existing TNEW e-commerce path we are eventually
replacing.

> Developer note (from Tessitura): when the plugin creates a session it should
> **not** explicitly set the `Organization` property in most cases — the
> organization is derived from the user-group configuration. Worth remembering
> when we build `class-tessitura-session.php`.

### 2. User (type = API)
File → Users → New:

| Field | Value |
|---|---|
| User Id | ≤ 8 chars; **write it down** → becomes `HALL_TESS_USER` |
| Last Name | descriptive, e.g. `Hall Ticketing API` (≤ 30 chars, internal only) |
| Type | **API** (critical) |
| Control Group | Default Control Group |
| Application Password | secure; **write it down** → becomes `HALL_TESS_PASS`. Use the **plain** password, **not** the Encrypted Service User Password. |
| Location | any value (not the machine name) |
| Locked Indicator | Normal |
| Status | Active (or Inactive in prod until launch) |

Everything else blank. Save.

### 3. User Group
File → Group → New:

| Field | Value |
|---|---|
| Group ID | ≤ 8 chars, no special characters; **write it down** → becomes `HALL_TESS_GROUP` |
| Group | friendly name |
| Admin Group | **unchecked** |
| Header Format | Default |
| Organization | the one from Step 1 |
| Division | none |
| Access Rights | **uncheck all** |

Then assign the Step 2 user to this group and set it as that user's **default**
user group. Do **not** attach the API user to any system-admin group.

### 4. Control Group rights
Only relevant if this Tessitura system uses control groups for data security
between orgs/departments. If it does, grant this user group access to whichever
control groups hold the seasons/performances we must read. If control groups
aren't in use, skip — and don't create new ones just to scope data.

### 5. Data-object rights
So the group can "see" the values needed to transact. Grant (via File → Group):

- **MOS** (mode(s) of sale) the integration may use. *(Default checkbox is
  ignored by the API — the default MOS comes from T_DEFAULTS; see Step 8.)*
- **Price Types** we sell — must cover the online-priced admission tiers and the
  member price type (SPEC §2.1: adult/senior/youth online, member-free viewing
  parties).
- **Hold Codes** we should be able to break through, if any.
- **Batch Type** — usually one. *(Default checkbox ignored by API — default
  batch type comes from System Default Settings; see Step 8.)*
- **Payment Methods** — the hosted-payment method used at checkout (SPEC C6).

### 6. Service-resource rights — *tailored to what hall-ticketing does*
File → Services. Our integration **creates orders (tickets, memberships,
contributions), reads catalog/availability, and reads/writes constituents for
sign-in and member pricing.** Per Tessitura's guidance that maps to:

| Resource | Rights | Why (our use) |
|---|---|---|
| **Web** | Full | Create/manage sessions & checkouts (SPEC §4.3 session model, §3 cart→checkout). |
| **Email** | Add (POST) | Send order confirmation emails after checkout. |
| **TXN** | Per-endpoint (see note) | Performances, packages, pricing, seating/availability, a constituent's past orders (SPEC §2 catalog + §11 calendar + order history). |
| **CRM** | Per-endpoint | Constituent login, account, membership status, member pricing (SPEC §2.1 memberships, Stage 4 accounts). |

> **Important verb gotcha (Tessitura):** some **read-only TXN endpoints use Add
> (POST) rights**, not View (GET), even though they don't modify data. Grant
> whatever verb the API documentation lists for each endpoint — the doc's verb
> is the source of truth, not the fact that the call "only reads."

Grant these endpoint-by-endpoint as we build, **starting empty and adding on
demand** — that's the least-privilege path and it's easiest to expand in test
first, then replicate to prod. **Do not** bulk-grant all service resources.

None of this contradicts SPEC C1 (read-only against *box-office-owned* data):
the writes we perform are session/cart/order/constituent operations that are
inherently part of purchasing, not edits to performances, prices, seasons, or
inventory.

### 7. Machine name
Workstation Setup table → add an entry named for the integration (e.g.
`hall-ticketing`), Location = Administration (or any available). **Write it
down** → becomes `HALL_TESS_MACHINE`. It appears in Tessitura's audit trail and
logs, so a distinct name makes our traffic identifiable. An existing machine
entry can be reused, but a dedicated one is cleaner.

### 8. Web defaults
System Defaults table. Entries under parent table **Tessitura Web** are the
fallback for *all* API integrations (including ours) unless we add entries for
**our** organization (Step 1). Where our defaults must differ from the
e-commerce site's — e.g. a distinct **Default Channel/source** so web orders
from this plugin are separable in reporting (SPEC §9.6 / §10 want this) — add an
entry keyed to our organization. Otherwise the Tessitura Web value applies.
**Do not** touch Custom System Default Settings, `VRS_CUSTOM_DEFAULTS`, or
`VRS_INTEGRATION_DEFAULTS` (those are Tessitura-owned).

---

## Connection values this produces

Four values are required to connect (per Tessitura's *API Connection Values*).
They map to the `wp-config.php` constants in SPEC §4.2 — stored in
`wp-config.php`, **never** the options table, **never** committed to git:

| Tessitura value | Constant | Comes from |
|---|---|---|
| User ID | `HALL_TESS_USER` | Step 2 |
| Password (plain, not encrypted) | `HALL_TESS_PASS` | Step 2 |
| User Group ID | `HALL_TESS_GROUP` | Step 3 |
| Machine Name | `HALL_TESS_MACHINE` | Step 7 |
| Base URL (test + prod) | `HALL_TESS_BASE_URL` | Self-Service Tool → **URL Endpoints** page (see below) |

> The exact authentication **header format** (how user/group/machine/password
> combine on the wire) is defined in the REST API reference, which is **not yet
> in this repo**. Do not guess it — it lands with the OpenAPI spec (see
> `README.md` in this folder). SPEC §4.1 stays partly `TBD` until then.

---

## URLs and API access

- **Where the URLs live:** Tessitura **Self-Service Tool → Manage Organization →
  URL Endpoints and IP Allowances** page lists our organization's endpoint URLs
  (Tessitura Web Application, Access Control, and the REST API base). We need the
  **REST API base URL** for both **test** and **production**.
- **Hosting Services orgs** (which we are, if Kinsta-adjacent hosting isn't the
  point — confirm) can make authenticated API calls **from any location**
  without IP allow-listing. **Locally hosted** orgs administer API access
  themselves (contact the system administrator). Confirm which we are so we know
  whether the Kinsta egress IP needs allow-listing.

---

## Where this leaves Stage 0

- [x] REST API licensing confirmed (included for all members).
- [x] Setup procedure for the dedicated API user documented (this file).
- [ ] Box office **executes** the steps above and hands us the five connection
      values (User ID, Password, Group ID, Machine Name, test base URL).
- [ ] **OpenAPI spec + Postman collections** downloaded into this folder — still
      the hard blocker before any client code (SPEC §4.1, CLAUDE.md).
- [ ] Confirm Hosting-Services vs locally-hosted (IP allow-list question).

Reference links from Tessitura (portal, may require login):
- Session Sharing documentation
- Tessitura API (REST) documentation → **source for the OpenAPI spec + Postman**
- Getting Started as a Developer / developers community
