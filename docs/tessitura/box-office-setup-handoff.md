# API User Setup — for the Box Office

**For:** whoever has the Tessitura **Security Application** (Brittany).
**Why:** the nascarhall.com website is getting a new, direct ticketing
connection to Tessitura. Like TNEW, it needs its **own dedicated API user** so
its activity is separate and identifiable. This is a one-time setup, ~15 minutes.
It only **adds** a new user — it changes nothing about how the box office or the
current website works.

Everything below happens in the **Security Application**, in **PROD** (the LIVE
system). Do it in Prod first; a live-to-test copy will carry it into Test later.
If you'd rather not enable it until the site is ready, you can leave the new user
set to **Inactive** at the end — it'll sit there harmless until we flip it on.

There are two easy-to-miss settings, called out with ⚠️. If you hit those two
right, the rest is routine.

---

## What to do

### 1. Organization (new entry)
Open the **Organization Names** table and add a **new** entry named
**`NASCAR Hall Web`**.
⚠️ Do **not** reuse the existing **Tessitura Web** entry — that one belongs to
the current website. This is a separate, brand-new organization.

### 2. Create the user — `File > Users > New`
| Field | What to enter |
|---|---|
| User Id | make one up, **8 characters max** (e.g. `HALLWEB`) — write it down |
| Last Name | `Hall Ticketing API` (just a label, ≤ 30 chars) |
| **Type** | ⚠️ **API** — not Service, not User. (This keeps the password from ever expiring and blocks this user from logging into the apps.) |
| Control Group | Default Control Group |
| Application Password | make a strong password — write it down |
| Location | any value |
| Locked Indicator | Normal |
| Status | Active (or **Inactive** if you want it off until launch) |

Leave everything else blank, and save.

> After saving, Tessitura shows an **Encrypted Service User Password** box — you
> can **ignore/close** it. The website needs the **plain** password you typed,
> not the encrypted one.

### 3. Create the user group — `File > Group > New`
| Field | What to enter |
|---|---|
| Group ID | 8 chars max, no symbols (e.g. `HALLWEB`) — write it down |
| Group | friendly name, e.g. `Hall Ticketing API` |
| Admin Group | ⚠️ leave **unchecked** |
| Organization | pick **NASCAR Hall Web** (from step 1) |
| Division | none |
| Access Rights | **uncheck everything** |

Save, then set this group as the **default group** for the user you made in
step 2. (Please don't put this user in any system-admin group.)

### 4. Machine name
In the **Workstation Setup** table, add an entry named **`hall-ticketing`**
(Location: Administration, or any available). Write the name down. This is just
a label that shows up in the audit log so our web traffic is identifiable.

### 5. Rights the group needs
Still on the group (`File > Group`, highlight the group, use the buttons):

**Data-object rights** — check the boxes for the things the website will sell:
- **Modes of sale** the website should use
- **Price types** it sells (the online adult/senior/youth rates, and the member rate)
- **Payment method(s)** used for online card payments
- **Batch type** (usually just the one)
- **Hold codes** it may sell through, if any

**Service-resource rights** (`File > Services`) — this is what lets the website
actually talk to the API. Grant these four:
- **Web** — full access (creating carts/checkouts)
- **Email** — Add / POST (send order confirmation emails)
- **TXN** — the transaction endpoints (looking up performances, packages, prices, availability)
- **CRM** — the constituent endpoints (member sign-in, membership status)

⚠️ Please **don't** use any "grant all service resources" shortcut — just those
four groups. We may come back once and ask for one or two specific endpoints as
we build; that's normal.

### 6. That's it
No other tables need changing. (If you already have a "web default channel" set
up and want web orders from this new source tagged separately in reporting, that
lives in **System Defaults** under the new org — but it's optional and we can
sort it later.)

---

## What to send back to Bryan

Four short values plus a URL:

| Item | Where it came from |
|---|---|
| **User ID** | step 2 |
| **User Group ID** | step 3 |
| **Machine Name** | step 4 |
| **REST API base URL** (Test + Prod if you have both) | Self-Service Tool → **URL Endpoints** page |
| **Password** | step 2 — see note below |

🔒 **The password:** please don't email it in plain text or put it in any shared
doc. Hand it to Bryan directly (in person / a call), or use Tessitura's
Encrypted password + Encryption Utility if that's easier. It goes straight into
a server config file and never gets written down in the project.

Also handy to know, if it's quick: are we **Hosting Services** (cloud) or
**locally hosted**? It decides whether the website's server IP needs to be added
to an allow-list.

Thank you! 🙏
