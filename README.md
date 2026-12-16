# PartPing — Spare-Part SOS for Nagpur's industrial estates

A hackathon prototype plan for **Junction 2027 · Problem 2: The Missing Spare Part**.

> A line is down for a ₹300 bearing. The same bearing is sitting in a repair shop 4 km away.
> PartPing turns "does anyone nearby have this part?" into a 10-minute, verified answer.

---

## 1. The problem

A factory production line can stop for one small part — a bearing, sensor, belt, valve. Every hour down costs
money, delays orders and idles workers. The same part very often sits unused in a nearby factory's stores, with
a local dealer, or in a repair shop a few kilometres away. Neither side knows about the other.

**Who is affected**

| Who | Pain |
|---|---|
| Maintenance / procurement teams | Pressure to restart the line; no fast way to locate the part |
| SMEs in MIDC / MIHAN-type estates | Can't afford multi-day stoppages; stock records on paper or Excel |
| Dealers, suppliers, repair shops | Usable stock is invisible to buyers; idle inventory |

**Nagpur geography that shapes the design** (approximate, unverified):
Hingna MIDC ~15 km west of the city · Butibori MIDC ~25 km south · MIHAN ~20 km south-east · Kalmeshwar ~25 km
north · Kamptee · city dealer clusters at Itwari/Gandhibagh. Estates are 20–40 km apart, so **travel time is
real**: same-estate is the only truly urgent radius.

---

## 2. The approach: consent, not catalogue

Both council advisors independently rejected building a browsable "spare-parts marketplace". The scarce good
is not a catalogue entry — it is a **10-minute human commitment that the part is actually on the shelf**.

So PartPing is a **request-driven RFQ board with an OTP-verified handover**, not an inventory marketplace.

1. The requester broadcasts **one part need**.
2. Verified nearby stores are pinged **Yes / Checking / No**.
3. A **Yes + a photo of the actual part** creates a short hold.
4. A runner moves the part; **OTP at handover**.

Why this fits the constraints:
- **Imperfect data**: nobody has to digitise a stockroom. The request is the verifier; stale listings are
  represented honestly (see §6) and a "No" reply demotes them.
- **Urgency**: no browsing, no negotiation thread — the 10-minute response window is the product.
- **Supplier trust**: competitors never see your stock levels; visibility is request-driven.
- **Start small**: 5 seeded stores in one estate make the board liquid.

---

## 3. MVP scope (what we build for the hackathon)

**In**

- Request form: part number / free text / photo, quantity, line-down flag, optional downtime cost per hour.
- Part card: one LLM/VLM call parses the request into `mpn`, `brand`, `attrs`, `photo`; requester confirms.
- Interchange lookup: equivalence table (e.g. `6305 ≈ 6305ZZ ≈ 6305-2RS`, `NSK ≈ SKF`) is the fitment answer.
- Two-tier RFQ ping with a 10-minute window, in-app supplier inbox (works on a second phone).
- First `HAVE IT` creates a hold; supplier must post a shelf photo within 15 minutes or the hold auto-releases.
- Ranked offers: fitment, road-time distance, confidence badge, price, supplier response/fill history.
- Runner view: `Reserved → Packed → Picked up → At gate → Delivered`, OTP handover, UPI QR shown.
- Concierge onboarding + CSV upload + WhatsApp/photo "stock card" draft rows.
- Staleness badges derived from `source` + `last_confirmed_at`.

**Out (deliberately cut)**

ERP/Tally sync · GST invoicing · escrow · ratings · ML image recognition (human confirms) · route
optimisation · counterfeit detection · multi-city · browseable stock catalogue · native mobile apps.

---

## 4. Core loop (what the judge sees)

```
Requester (maintenance engineer, phone)
   │  photo / part no. / text + qty + "LINE DOWN"
   ▼
Part card (LLM normalises: MPN, brand, attrs) ── requester taps Confirm
   │
   ▼
Wave 1 ── ping top 3 verified stores in the same estate (10-min window)
   │        HAVE IT / CHECKING (extends 5 min) / NO
   │
   ├─ first HAVE IT ──► 60-min hold (2 h if GREEN), supplier must post
   │                     shelf photo within 15 min or hold releases
   │
   ├─ no Yes by 10 min ──► Wave 2: next 5 stores, wider radius (~12 km), 10 min
   │
   └─ no Yes after wave 2 (20 min) ──► "No local match" card with 3 options:
         widen to city dealers · ops concierge calls · log unmet demand
         (never leave a requester in silence; unmet-demand log is growth evidence)

Requester picks offer ──► Reserve & dispatch ──► runner/courier assigned
   │
   ▼
Reserved → Packed → Picked up → At gate → Delivered (OTP) ── UPI QR / COD
```

**Inter-estate is not automatic.** There is no timer that quietly promises a part 35 km away. The requester
must tap *"Not available locally — escalate to other estates"*; the UI shows estimated cost and time next to
the part value. Auto-escalation is allowed only when the requester marks the line stopped or the part value
clears a threshold (e.g. ₹2,000).

**When nobody answers:** the request flips to "no local match" and the requester gets three one-tap options:
widen to city dealers, have ops call non-responders, or log unmet demand. The system never fabricates a match.

---

## 5. Delivery: who actually moves the part

Asset-light. **No owned fleet.** Same-estate default is a human runner; cross-estate is a booked bike courier.

| Mode | Distance | Time (est.) | Cost (est.) | Used for |
|---|---|---|---|---|
| Estate runner / factory's own boy | < 5 km | 30–60 min | ₹0–150 | Default for a line-stop inside the estate |
| Bike courier (Rapido / Porter 2W) | 15–30 km | 60–120 min | ₹250–500 (dedicated Porter ₹400–700) | Escalated inter-estate, urgent |
| Supplier's own delivery round | same estate | same day | free / negotiated | Non-urgent replenishment |
| Bus parcel (MSRTC / private) | inter-city | 3–6 h | ₹50–150 | Non-urgent only; later tier, not MVP |

> ⚠️ All times and prices are **unverified estimates** from council reasoning; get a real courier rate card
> before any pilot commitment. This is why the product promises a **single-estate SLA** and labels cross-estate
> transport as *not included / concierge-assisted*.

**Prototype execution**
- In-estate: a team member with a phone plays the runner; status taps and OTP are real in the app.
- Cross-estate: the app shows the mode, cost band and owner; one demo leg can be run for real over Porter.
- What is **mocked**: GPS tracking (manual status taps + deterministic haversine ETA), payment capture (UPI QR
  displayed), courier booking API (deep link or manual).

**Economics note:** a ₹250–500 courier leg can exceed a ₹150 bearing's value. Courier escalation only pays
when downtime cost dominates — which is true for a line-stop, not for routine replenishment. That's why the
request form carries an optional "downtime cost per hour" field and why inter-estate is opt-in.

---

## 6. Working with paper, Excel and WhatsApp stock

Onboarding is intentionally low-effort; nobody digitises a whole stockroom.

| Lane | How it works | Effort |
|---|---|---|
| **Concierge** (first 5 factories) | Ops team phones/visits, types or photographs paper stock into the app | Free listing is the hook |
| **WhatsApp stock card** | Owner photographs bin label / register page → OCR/VLM drafts rows → owner taps ✅/✗ | ~30 s per part |
| **Excel/CSV upload** | Tolerant column mapper (`Part No`, `Item`, `Make`, `Qty`, `Loc`) | Minutes for a dealer's sheet |

**Staleness is first-class.** The UI never says "in stock". It says:

> *Last confirmed 3 days ago by Ramesh (WhatsApp)*  🟢

| Field | Stored | Derived badge |
|---|---|---|
| `source`: `wa` \| `excel` \| `paper_photo` | yes | — |
| `last_confirmed_at` | yes | 🟢 GREEN: human re-confirmed < 7 days |
| `qty`, `condition`, optional `price` | yes | 🟡 AMBER: 7–30 days, **or paper/OCR-only even if recent** |
| | | 🔴 RED: > 30 days, or never confirmed |

The exponential decay idea (`base(source)·exp(-age/τ)`) stays behind the badge helper as a future ranking
input; it is never shown and never stored. Every RFQ reply re-scores the listing and the supplier's accuracy.

**Browse policy (owner decision, see §13):** MVP is **RFQ-only** — requesters see committed replies, not a
catalogue. Optional later: a coverage map showing holder, estate, part family and confidence colour, with
**no qty and no price**, so MSMEs feel safe. *Browse for coverage, RFQ for commitment.*

---

## 7. Matching and ranking

**Hard filter first:** exact MPN → interchange/cross-reference → description similarity → photo.

**Then rank offers** by:

```
score = w1 · road_time_distance + w2 · badge_confidence + w3 · price
      + w4 · supplier_response_rate + w5 · part_fitment_confidence
```

A human `YES` + shelf photo is the authority. Fitment confidence is always secondary to that.

**Minimum part model**

```sql
parts(id, name, brand, mpn, category, attrs jsonb, photo_url)
interchange(part_id, equiv_part_id, note)     -- 6305 ≈ 6305ZZ/2RS; NSK ≈ SKF
```

---

## 8. Trust, payment, failure handling

- **Identity**: supplier phone OTP + verified badge.
- **Commitment**: `HAVE IT` is recorded with a timestamp; shelf photo of the actual part within 15 minutes;
  hold auto-expires (60 min default, 2 h for GREEN). No double-promising.
- **Payment**: no escrow in MVP. UPI QR / UPI collect at dispatch or COD under ₹5,000. The platform is an
  introducer; the sale is between buyer and seller.
- **Wrong part**: photo at dispatch; 30-minute line-fit check at handover; receiver can reject. Return trip is
  paid by the side that mis-listed / mis-ordered. Supplier accuracy score gates visibility.
- **No guarantees we can't keep**: no counterfeit certification, no fixed delivery SLA outside the estate.
- **Privacy**: request-driven visibility means competitors cannot infer stock levels. Stores only see an RFQ;
  they never see each other's replies.

---

## 9. Architecture

Five components, free tiers, one mobile-first PWA, one LLM call, nothing that needs a paid key to demo.

```
┌──────────────────────────── Next.js PWA (Vercel) ────────────────────────────┐
│  Requester view     Supplier inbox (2nd phone)     Runner view     Ops console │
└───────────────────────────────────┬──────────────────────────────────────────┘
                                    │ same API routes
┌───────────────────────────────────▼──────────────────────────────────────────┐
│              Orchestrator (Next.js API routes / one small worker)            │
│  RFQ wave timer · hold expiry · ranking · part-card parse · OTP handover     │
└───────┬───────────────┬────────────────────┬─────────────────┬───────────────┘
        │               │                    │                 │
┌───────▼──────┐ ┌──────▼───────┐  ┌─────────▼────────┐ ┌──────▼──────────────┐
│ Supabase     │ │ Notification │  │ LLM / VLM call   │ │ Delivery adapter    │
│ Postgres +   │ │ adapter      │  │ 1 call: text →   │ │ mock: haversine ETA │
│ Storage +    │ │ WhatsApp     │  │ MPN/attrs, or    │ │ + status timeline   │
│ Realtime     │ │ Cloud API ──►│  │ photo/OCR → rows │ │ real: courier deep  │
│              │ │ in-app inbox │  │ (Gemini flash)   │ │ link (stretch)      │
│              │ │ fallback     │  │                  │ │                     │
└──────────────┘ └──────────────┘  └──────────────────┘ └─────────────────────┘
```

- **Channel strategy**: WhatsApp-first *UX*, **PWA-first *demo***. WhatsApp Cloud API is a notification/broadcast
  layer behind a `NotificationAdapter`; if the webhook, number verification or template approval fails, the
  adapter logs into the in-app supplier inbox. **No demo path may depend on a template clearing approval on stage.**
- **No Maps API**: static Nagpur estate coordinates + haversine; road-time = haversine × est. factor.
- **Stack**: Next.js (TypeScript, Tailwind) on Vercel · Supabase (Postgres, Storage, Realtime) · one LLM/VLM
  provider · Twilio/Meta WhatsApp Cloud API sandbox for the live stretch.
- **Alternative build** (if the team prefers Python): FastAPI orchestrator on Render/Fly + Postgres/PostGIS,
  same schema and same adapters. Nothing else changes.

### Data model

```sql
factories(id, name, kind, estate, lat, lng, phone, verified, accuracy_score, response_rate)
parts(id, name, brand, mpn, category, attrs jsonb, photo_url)
interchange(part_id, equiv_part_id, note)
listings(id, factory_id, part_id, qty, price, condition, source, last_confirmed_at)
requests(id, factory_id, raw_text, photo_url, part_id, qty, line_down, downtime_cost_hr, status, created_at)
rfq_pings(id, request_id, factory_id, wave, sent_at, response, responded_at)
holds(id, request_id, listing_id, status, hold_expires_at, shelf_photo_url)
shipments(id, request_id, mode, courier, eta, status, otp, delivered_at)
```

### What is mocked vs real

| Real in prototype | Mocked / stubbed |
|---|---|
| RFQ broadcast + response, holds, shelf photo, ranking | Courier GPS & ETA (deterministic + status taps) |
| Supplier inbox on a second phone | Payment capture (UPI QR shown, not collected) |
| Part parsing (LLM) and CSV/photo onboarding | Courier booking API (deep link/manual) |
| OTP handover, status flow | WhatsApp delivery if sandbox fails (in-app inbox) |

---

## 10. Three-minute demo script

1. **0:00** — Estate map of Hingna with ~40 seeded listings on real coordinates.
2. **0:20** — Judge sends a photo of a `6305` bearing at a stopped line. Part card appears with specs.
3. **0:50** — Wave 1 pings three stores on second phones. One stale listing answers **No, sold last week** and
   demotes to RED.
4. **1:20** — A repair shop taps **HAVE IT** and uploads a shelf photo → 60-minute hold.
5. **1:50** — Ranked offers (Hingna 🟢 4 km · city dealer 🟡 14 km) → **Reserve & dispatch**.
6. **2:20** — Runner status ticks: Picked up → At gate → **OTP handover**; UPI QR shown; stock decremented.
7. **2:50** — Ops console shows the unmet-demand log and the growth metric (median request → part).

**Pre-built fallbacks:** seeded listings, in-app supplier inbox, adapter that logs instead of sending, a
`/replay` endpoint that injects a webhook payload by hand, and a pre-recorded 3-minute video.

---

## 11. Pilot and growth

**Start: Hingna MIDC** (chosen over Butibori by both advisors). Hingna is ~15 km from the city dealer cluster
(Itwari/Gandhibagh), has a tight radius and is cheap for the team to visit. *This is conditional on the team
having no warm Butibori contacts — if they do, flip to Butibori; the product is estate-agnostic.*

**The first five stores** (supply first — liquidity beats features):
- 3 engineering / fabrication / auto-component SMEs (bearings, power transmission, belts)
- 1 bearing / power-transmission dealer
- 1 motor-rewinding or repair shop (repair shops are natural stock hubs)
- + 1–2 city dealers as the backstop for long-tail parts

**Seeding tactics**: one shared WhatsApp group *"Hingna Spares SOS"*; ops concierge answers dead listings;
free listing during the pilot; per-estate champion (a factory owner or association contact) to introduce 10
more factories.

**Gate to expand:** ≥ 1 successful match per week and median request → part under 3 hours.

**Growth path**
```
Hingna pilot (5 → 25 factories)
   → replicate estate-by-estate with 3 local anchors (supply seeded before demand)
   → Butibori, MIHAN
   → Kalmeshwar, Kamptee
   → city dealers as the always-on long-tail backstop
```

**Metrics that matter**
- Time to first `HAVE IT`
- % of requests filled within 2 hours
- Median request → part-in-hand
- % of listings GREEN; hold → dispatch conversion
- Unmet-demand log volume (the growth artefact)

---

## 12. Risks and mitigations

| Risk | Where it bites | Mitigation |
|---|---|---|
| Live WhatsApp API fails on stage (webhook, number, template) | Hackathon | PWA-first demo; in-app inbox fallback; `/replay`; pre-recorded video |
| Suppliers don't answer in 10 minutes → empty board | Pilot | Supply-first seeding; ops concierge calls; per-estate champion; SLA incentive later |
| Paper/photo onboarding produces wrong part descriptions | Pilot | Human ✅/✗ approval on every parsed row; shelf photo at commitment; no "in stock" claim |
| Wrong part reaches a stopped line | Trust | Dispatch photo, 30-min line-fit check, accuracy score gates visibility |
| Couriers cost more than the part | Economics | Single-estate SLA; inter-estate opt-in with cost shown against downtime cost |
| Supplier fear of exposing stock | Adoption | Request-driven visibility; no browseable qty/price; no peer replies visible |
| Cold-start churn after 1–2 unanswered requests | Growth | Unmet-demand fallback with 3 actions; never leave a requester in silence |

---

## 13. Council memo — what was decided and what is still open

**Roster:** `oracle` (forked, context-aware) and `reviewer` (runtime-default-unknown). No `council-*` profiles
were installed, so two builtin fallbacks were used; two advisors available → not degraded mode.
**Passes:** 2 (independent reports, then one curated cross-exam). Stopped at the pass cap: the only remaining
dispute is a product-policy judgement, not something advisor evidence can settle.

**Accepted**
- Consent/RFQ-first product, not an inventory catalogue. (Both)
- Hingna first, conditional on no warm Butibori contacts. (Both moved here in Pass 2)
- PWA-first demo with WhatsApp as notification layer only; pre-built in-app fallback. (Both)
- 3-badge staleness from `source` + `last_confirmed_at`; exponential decay stays in a helper, not on screen. (Both)
- Two-tier ping, 10-minute window, hold with shelf photo and auto-release. (Both; hold length reconciled to
  60 min default, 2 h GREEN, photo within 15 min)
- Single-estate SLA; inter-estate is an explicit, labelled, requester-triggered escalation. (Both)
- No escrow; UPI/COD; introducer-only liability. (Both)

**Rejected in synthesis**
- Inter-estate as an automatic wave 3 with a promised ETA — cost/time bands don't support the promise.
- A flat "in stock" flag or an exponential score shown in UI — judged unbuildable/unexplainable for a demo.
- Any build order that starts with ERP/Tally sync, escrow, ratings or map routing — cut for time.
- Reviewer's seeded "browse coverage map" as a default MVP feature: kept out of the default build; optional
  only if time allows (see owner decisions).

**Unresolved → owner decisions**
1. **Browse visibility**: RFQ-only (oracle, default in this README) vs a coverage map showing holder, estate,
   part family and badge with no qty/price (reviewer). Decision: keep RFQ-only; add the map only if the core
   loop is done and tested.
2. **Demo channel cut**: confirm PWA-first is the primary channel and WhatsApp-live is a stretch goal.
3. **First estate**: Hingna vs Butibori — settle with a 2-hour phone audit (count stores that answer a test
   RFQ within 10 min; median road time to 3 nearest dealers). If the team has warm Butibori contacts, flip.
4. **Payment in demo**: display UPI QR only vs actual UPI collect; confirm ₹5,000 COD threshold.
5. **Pilot charging**: stay free during pilot (recommended by both) vs listing/lead fee.
6. **Courier rate card**: obtain a real Nagpur bike-courier/Porter rate card before any pilot promise.

**Confidence:** medium-high on product shape, architecture and demo feasibility; **medium** on pilot
economics — all Nagpur distances, courier prices/times, dealer answer rates and estate densities are
unverified and must be treated as assumptions. What would change the decision: a real courier rate card
making inter-estate cheaper than assumed (revive radius waves), evidence that a dealer already publishes live
stock (reorder the pilot around that dealer), or the phone audit flipping the first estate to Butibori.

**Evidence & run ids** — full memo: [`docs/council-memo.md`](docs/council-memo.md).
Pass 1: `0e1da88f-5e53-4f80-8dd8-5630de328a9f` (oracle), `21d51b27-3509-4e28-a372-c40149e6f5a4` (reviewer).
Pass 2: `7c85f1be-42e0-4448-acf1-1590a1ed87aa` (oracle), `8aee0d39-b69a-46ba-8c64-c4341f901018` (reviewer).

---

## 14. Suggested 36–48 hour build order

| Block | Work |
|---|---|
| H0–4 | Schema + seed 40 listings on real Nagpur coordinates + PWA shell (requester, supplier, runner views) |
| H4–12 | Request → part card (LLM) → wave-1 ping → supplier response → hold + shelf photo |
| H12–20 | Ranking, offers list, reserve, runner status + OTP handover, UPI QR |
| H20–28 | Wave-2 timer, no-match fallback, CSV/photo onboarding, badge helper, notification adapter + in-app inbox fallback, `/replay` |
| H28–36 | Polish, ops console + unmet-demand log, seed demo data, record 3-min video, WhatsApp live as stretch |

**Team split (3–4 people):** backend/orchestrator + schema · requester/supplier PWA · runner + OTP/status flow ·
seed data, onboarding lanes, demo script & video.
