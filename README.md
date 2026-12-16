# PartPing — Spare-Part SOS for Nagpur's industrial estates

A hackathon prototype plan for **Junction 2027 · Problem 2: The Missing Spare Part**.

> A line is down for a ₹300 bearing. The same bearing is sitting in a repair shop 4 km away.
> PartPing turns "does anyone nearby have this part?" into a 10-minute, verified answer.

---

## 1. The problem

A factory line can stop for one small part — a bearing, sensor, belt, valve. Every hour down costs money,
delays orders and idles workers. The same part often sits unused in a nearby factory's stores, with a local
dealer, or in a repair shop a few kilometres away. Neither side knows about the other.

| Who | Pain |
|---|---|
| Maintenance / procurement teams | Pressure to restart the line; no fast way to locate the part |
| SMEs in MIDC / MIHAN-type estates | Can't afford multi-day stoppages; stock on paper or Excel |
| Dealers, suppliers, repair shops | Usable stock is invisible to buyers; idle inventory |

**Nagpur geography that shapes the design** (approximate, unverified): Hingna MIDC ~15 km west of the city ·
Butibori MIDC ~25 km south · MIHAN ~20 km south-east · Kalmeshwar ~25 km north · Kamptee · city dealers at
Itwari/Gandhibagh. Estates are 20–40 km apart, so **same-estate is the only truly urgent radius**.

---

## 2. The approach: consent, not catalogue

Both council advisors rejected a browseable "spare-parts marketplace". The scarce good is not a catalogue
entry — it is a **10-minute human commitment that the part is actually on the shelf**.

PartPing is a **request-driven RFQ board with a yes/no response and an OTP handover**:

1. The requester broadcasts **one part need**.
2. Verified nearby stores are pinged **Yes / Checking / No**.
3. A **Yes + a photo of the part** creates a short hold.
4. A runner moves the part; **OTP at handover**.

Why this fits the constraints: nobody digitises a stockroom (the request is the verifier), there is no
browsing or negotiation (10-minute window is the product), competitors never see stock levels, and five
seeded stores in one estate make the board liquid.

---

## 3. MVP scope

**In**

- Request form: part number / free text, quantity, line-down flag.
- Part lookup: exact MPN or alias match against a seeded parts list (`6305 ≈ 6305ZZ ≈ 6305-2RS`, `NSK ≈ SKF`).
- RFQ ping to stores in one estate: top 3 with a 10-minute window; if no Yes, next 5 at a wider radius for a
  second 10 minutes.
- Supplier inbox (opens on any phone): `HAVE IT` / `CHECKING` / `NO`; optional shelf photo on `HAVE IT`.
- First `HAVE IT` creates a 60-minute hold; requester reserves it.
- Runner page: `Reserved → Packed → Picked up → At gate → Delivered` with a 4-digit OTP handover.
- Staleness badges on listings, seeded stores, a tiny "add stock" form, ops page with unmet requests.

**Out (deliberately cut)**

ERP/Tally sync · GST invoicing · escrow/real payments · ratings · OCR/ML image recognition · route
optimisation · maps/GPS · WhatsApp Cloud API (live) · multi-city · browseable stock catalogue · native apps.

---

## 4. Core loop

```
Requester
  │  part no. + qty + "line down"       (one page, no login)
  ▼
Part matched: exact MPN or alias ── not found? still broadcast free text
  │
  ▼
Wave 1: ping top 3 verified stores in the same estate ── 10-minute window
  │        HAVE IT / CHECKING / NO
  │
  ├─ first HAVE IT ──► 60-min hold; optional shelf photo
  │
  ├─ no Yes by 10 min ──► Wave 2: next 5 stores, wider radius, 10 more minutes
  │
  └─ no Yes after 20 min ──► "No local match": escalate to city dealers manually,
                              or log as unmet demand
  │
Requester taps Reserve ──► runner page gets the order
  │
  ▼
Reserved → Packed → Picked up → At gate → Delivered (OTP typed by runner)
```

**Inter-estate is not automatic.** There is no timer promising a part 35 km away. The requester can tap
*"Escalate to city dealers / other estates"*; the page shows the estimated cost and time next to the part
value. When nobody answers, the request stays visible as "no local match" — never silence, and the ops page
counts it as unmet demand.

---

## 5. Delivery: who moves the part

Asset-light, **no owned fleet**; all times and prices are **unverified estimates** to be replaced by a real
rate card before any pilot promise.

| Mode | Distance | Time (est.) | Cost (est.) | Used for |
|---|---|---|---|---|
| Estate runner / factory's own boy | < 5 km | 30–60 min | ₹0–150 | Default for a line-stop in the estate |
| Bike courier (Rapido / Porter 2W) | 15–30 km | 60–120 min | ₹250–500 | Escalated inter-estate, urgent |
| Supplier's own delivery round | same estate | same day | free / negotiated | Non-urgent |
| Bus parcel | inter-city | 3–6 h | ₹50–150 | Later non-urgent tier, not MVP |

**In the prototype**: the "runner" is a team member's phone opening `/runner/<order_id>`; the delivery
*is* real for the in-estate demo (someone carries a part across the room or between two tables) and the
status taps and OTP are real app state. No GPS: status = truth. Payment is not integrated — the requester
page shows the supplier's UPI ID/QR text and the agreed amount. Cancelled/undelivered orders just close.

**Why the product does not promise cross-estate ETAs**: a ₹250–500 courier leg can cost more than a ₹150
bearing; it only pays when downtime cost dominates. That is why the request form has a `line_down` flag and
why inter-estate is an explicit escalation, labelled *transport not included*.

---

## 6. Working with paper, Excel and WhatsApp stock

| Lane | How it works | Effort |
|---|---|---|
| **Ops seeding** (first 5 stores) | Team types paper stock into the ops page or a CSV before/while visiting | ~15 min per store |
| **Store self-serve** | Owner opens `/store/<token>`, types MPN + qty → listing appears | ~10 s per part |
| **CSV import** | `seed.py --csv stock.csv` with tolerant columns (`Part No`, `Item`, `Make`, `Qty`, `Loc`) | Minutes |

**Staleness is first-class.** The UI never says "in stock". It says *"Last confirmed 3 days ago by Ramesh (WhatsApp)" 🟢*.

| Stored on listing | Badge (computed, never stored) |
|---|---|
| `source`: `wa` \| `excel` \| `paper` | 🟢 GREEN — human re-confirmed < 7 days |
| `last_confirmed_at` | 🟡 AMBER — 7–30 days, or paper-only even if recent |
| `qty`, `condition`, `price` (optional) | 🔴 RED — > 30 days, or never confirmed |

Every RFQ reply re-scores the listing and the store's answer rate. **MVP is RFQ-only**: requesters see
committed replies, not a stock catalogue. (Optional later: a coverage map with holder, estate and colour,
no qty/price.)

---

## 7. Matching, ranking and trust

**Matching is deliberately simple**: upper-case and strip the user's part number → exact match on `parts.mpn`
or `aliases.alias`; if nothing matches, the free-text request is still broadcast to all stores in the estate.

**Ranking offers**: distance rank in the estate → badge colour → price (if given) → store answer rate.

**Trust rules**

- Store identity: a secret token link (`/store/<token>`) plus phone number on file; no OTP sign-up for the
  prototype.
- `HAVE IT` is recorded with a timestamp and holds the listing for 60 minutes; a shelf photo is optional in
  the prototype but shown to the requester if uploaded.
- Dispatch photo optional; receiver has a 30-minute line-fit check at handover and can reject; store's
  accuracy score drops on a rejection.
- No escrow, no counterfeit guarantee. The platform introduces; the sale is between buyer and seller.
- Competitors never see each other's answers or stock — pings are per store.

---

## 8. Architecture: one app, one database file, three screens

The earlier five-component design (Next.js PWA + Supabase + worker + WhatsApp Cloud API + VLM) was **harder
than a hackathon needs**. This version removes every moving part that is not essential to the demo.

```
┌────────────────────────  ONE Flask app (app.py)  ─────────────────────────┐
│  Server-rendered Jinja pages + tiny JS polling every 2 s                │
│                                                                           │
│  /              Requester: form → status page → offers → runner link      │
│  /store/<tok>   Supplier inbox: pings, HAVE IT / CHECKING / NO, add stock │
│  /runner/<id>   Runner: order steps + OTP entry                           │
│  /ops           Unmet requests, all orders, CSV seeding                   │
│                                                                           │
│  Business logic in plain Python functions:                               │
│    match_part()  rank_offers()  badge()  advance_waves()  reserve()      │
└───────────────────────────────────┬───────────────────────────────────────┘
                                    │ sqlite3 (stdlib)
                           ┌────────▼────────┐
                           │  partping.db    │  one file, copied with the demo
                           └─────────────────┘
```

**Stack**: Python 3 + Flask + Jinja + SQLite (stdlib `sqlite3`), no build step, no frontend framework, no
auth service, no external API keys. Run locally with `python app.py`; for a second phone, expose the local
port with `cloudflared tunnel --url http://localhost:5000` (or ngrok), or deploy the same app to Render free
tier. (Node + Express + better-sqlite3 + server-rendered HTML is the equivalent alternative.)

**No background jobs, no websockets, no cron.** Two tricks replace them:

- **Waves are computed lazily.** Every page load or poll calls `advance_waves()`: if a request is still open
  after 10 minutes and wave 1 got no `HAVE IT`, create wave-2 pings; after 20 minutes, mark `no_match`.
- **Everything refreshes by polling.** A 5-line `setInterval(fetch('/api/state/...'))` on each page.

### Data model (7 tiny tables)

```sql
stores(id, name, estate, kind, phone, token, answer_rate)
parts(id, mpn, name, brand)
aliases(part_id, alias)                       -- '6305ZZ', 'SKF 6305'
listings(id, store_id, part_id, qty, condition, price, source, last_confirmed_at)
requests(id, raw_text, part_id, qty, line_down, status, wave, created_at)
pings(id, request_id, store_id, wave, answer, answered_at, hold_expires_at, photo_path)
orders(id, request_id, ping_id, status, mode, otp, created_at, delivered_at)
```

Request status: `open → reserved → delivered` or `no_match`. Order status: `reserved → packed → picked_up
→ at_gate → delivered`. Pings are created unanswered, so the supplier inbox is just `SELECT * FROM pings
WHERE store_id = ? AND answer IS NULL`.

### What replaces each earlier component

| Earlier plan | Simplified replacement |
|---|---|
| Next.js PWA + build tooling | Server-rendered pages from Flask + plain JS polling |
| Supabase Postgres/Storage/Realtime | SQLite file; photos saved to `uploads/` |
| Orchestrator worker / wave timers | `advance_waves()` called on read |
| WhatsApp Cloud API + adapter | In-app supplier inbox, opened as a link on a second phone |
| LLM/VLM part parsing and OCR | Exact MPN + alias lookup; optional 1-call LLM auto-fill later |
| Maps API + haversine | Hard-coded estate list and a seeded `distance_rank` per store |
| OTP via SMS | 4-digit OTP generated on reserve, shown on requester page, typed by runner |
| Payment capture / UPI collect | UPI ID/amount displayed on the order page |
| Courier GPS / mock delivery adapter | Runner status page; status = truth |
| CSV/photo onboarding pipeline | Ops "add stock" form + one CSV import script |

**Upgrade path, in value order** (only if the core loop demo is already solid): ① one LLM call to turn free
text/photo into a part number ② a "Send on WhatsApp" `wa.me` deep link per ping ③ real WhatsApp Cloud API
webhook ④ coverage map ⑤ UPI payment link.

---

## 9. Demo script (3 minutes)

1. **0:00** — Open `/ops`: 5 seeded Hingna stores, ~40 listings on real coordinates with green/amber/red badges.
2. **0:20** — Judge types `6305` on the requester page → part card (bearing, 25×62×17) → submit with "line down".
3. **0:50** — Three store phones buzz (or three tabs refresh). A stale listing taps **No, sold last week** →
   badge drops to red.
4. **1:20** — A repair shop taps **Have it** → 60-min hold appears on the requester page.
5. **1:50** — Requester taps **Reserve** → runner page opens with order and OTP on the requester's page.
6. **2:20** — Runner taps Picked up → At gate → asks for the OTP → types it → Delivered.
7. **2:50** — Ops page shows the unmet-demand list and the metric (median request → part).

**Fallbacks already built in**: everything works without internet beyond the local server; seeded listings;
a recorded 3-minute video; a second browser tab is the "supplier phone".

---

## 10. Pilot and growth

**Start: Hingna MIDC** (chosen over Butibori by both council advisors). ~15 km from the city dealer cluster
(Itwari/Gandhibagh), tight radius, cheap for the team to visit. *Conditional on the team having no warm
Butibori contacts — if they do, flip to Butibori; the product is estate-agnostic.*

**The first five stores** (supply first — liquidity beats features): 3 engineering/fabrication/auto-component
SMEs + 1 bearing/power-transmission dealer + 1 motor-rewinding/repair shop, plus 1–2 city dealers as backstop.

**Seeding**: one shared WhatsApp group *"Hingna Spares SOS"*, free listing, per-estate champion (a factory
owner or association contact), ops makes the calls when stores don't answer.

**Gate to expand**: ≥ 1 successful match per week and median request → part under 3 hours.

**Growth path**: Hingna 5 → 25 factories → replicate estate-by-estate with 3 local anchors (supply seeded
before demand) → Butibori, MIHAN → Kalmeshwar, Kamptee → city dealers as the long-tail backstop.

**Metrics**: time to first Yes · % filled within 2 h · median request → part · % listings GREEN · unmet demand.

---

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Suppliers don't answer in 10 minutes → empty board | Supply-first seeding; ops calls; estate champion |
| Wrong part reaches a stopped line | Shelf photo, 30-min line-fit check, accuracy score gates visibility |
| Courier costs more than the part | Single-estate SLA; inter-estate is opt-in with cost shown |
| Supplier fear of exposing stock | Request-driven visibility; no browseable qty/price; no peer replies |
| Demo dependence on external APIs | None in the simplified build — SQLite + Flask run offline |
| Cold-start churn after 1–2 unanswered requests | "No local match" card + ops follow-up; unmet-demand log |

---

## 12. Council record and open decisions

The plan came from a two-pass council of `oracle` (forked, context-aware) and `reviewer`
(runtime-default-unknown); no `council-*` profiles were installed, so two builtin fallbacks were used, and
both advisors agreed on the architecture being simplified away from the first draft. Full memo:
[`docs/council-memo.md`](docs/council-memo.md).

**Decided (both advisors)**: RFQ-first product, not a catalogue · Hingna first, conditional on no warm
Butibori contacts · single-estate SLA, inter-estate opt-in · 3-badge staleness from `source` +
`last_confirmed_at` · two-tier ping with a 10-minute window · hold with shelf photo and auto-release · no
escrow, UPI/COD, introducer-only liability · no browseable catalogue in the MVP.

**Open decisions for you**

1. Browse visibility: RFQ-only (default) vs optional coverage map without qty/price.
2. Confirm the simplified stack (Flask + SQLite) or use Node/Express — same schema.
3. Hingna vs Butibori: settle with a 2-hour phone audit (who answers a test RFQ in 10 min; road time to
   3 nearest dealers); flip if you have warm Butibori contacts.
4. Demo payment: show UPI ID/QR only (default) vs real collect.
5. Pilot charging: free (recommended) vs listing fee.
6. Courier rate card before any pilot delivery promise.

**Confidence**: high on demo feasibility with the simplified architecture; medium on pilot economics — all
Nagpur distances, courier prices/times and dealer answer rates are unverified estimates.

---

## 13. Build order (one day)

| Block | Work |
|---|---|
| H0–2 | `schema.sql` + `seed.py` (5 stores, 40 listings, 10 parts + aliases); Flask skeleton; requester form + part match |
| H2–4 | Supplier inbox page with HAVE IT/CHECKING/NO; `pings` creation; `advance_waves()`; polling |
| H4–6 | Offers list, `Reserve` → order + OTP; runner page with status buttons and OTP entry |
| H6–8 | Ops page (unmet requests, all orders), add-stock form, badge helper, CSV import, UPI display |
| H8–10 | Polish, seed demo story, rehearse 3-minute script, record video, deploy or tunnel |

**Team split (3–4 people):** backend/data (`app.py`, schema, advance/reserve logic) · requester + offers pages ·
supplier + ops pages · runner/OTP flow, seed data, demo script and video.
