# Council memo — Junction 2027 Problem 2: The Missing Spare Part (Nagpur)

> **Post-council note (parent, user request).** The product decisions below stand unchanged. The
> **architecture** was simplified after the council to fit a hackathon: one Flask app + SQLite, server-rendered
> pages, polling, lazy wave evaluation, in-app supplier inbox; no Next.js/Supabase/worker/WhatsApp Cloud
> API/LLM/VLM/maps/GPS/payment integration in the prototype. The council's five-component architecture and
> the "PWA-first + WhatsApp notification adapter" decision are superseded by README §8; the channel
> recommendation (in-app inbox first, WhatsApp as an optional later layer) still holds.

**Question.** How should a small hackathon team approach a spare-parts discovery-and-delivery product for
Nagpur's industrial belt so that it is demoable end-to-end in a prototype, usable with paper/spreadsheet
inventory, fast from request to part-in-hand, and credible as a seed that starts with 5 factories in one MIDC
estate and grows?

**Scope.** MVP definition, onboarding under messy data, matching, delivery model in Nagpur geography, trust
and payment, concrete architecture, demo script, 5→estate→city growth. **Non-goals:** production hardening,
ERP integration detail, regulatory/payment integration, funding or multi-city scale.

**Roster.** No `council-*` profiles were installed, so two builtin fallbacks were used:
- `oracle` — **context: fork**, context-aware (sees the parent conversation)
- `reviewer` — runtime-default-unknown context

Two advisors available → **not degraded mode**. **Pass cap: 2** (one independent report pass, one curated
cross-exam). Stopped at the cap: the sole remaining dispute is a product-policy choice, not evidence-settleable.

---

## Recommendation

Build **PartPing**: a **WhatsApp-first spare-part RFQ board with an OTP-verified handover and a human runner**
— not a browseable inventory marketplace. The scarce good is a 10-minute human commitment that the part is
actually on the shelf, not a catalogue entry.

1. **Core loop.** Requester sends part no. / photo / free text → part card (one LLM/VLM call) → two-tier RFQ
   ping to verified same-estate stores (top 3, 10-min window; if no Yes, next 5 at ~12 km, second 10-min
   window) → `HAVE IT / CHECKING / NO` → first `HAVE IT` creates a hold (60 min default, 2 h for GREEN) and
   requires a shelf photo of the actual part within 15 min or it auto-releases → requester picks a ranked
   offer → runner status flow `Reserved → Packed → Picked up → At gate → Delivered (OTP)` → UPI QR/COD.
   No Yes after 20 minutes: "no local match" card with widen-to-city-dealers / ops-concierge-calls / log
   unmet demand. Inter-estate is a manual requester-triggered escalation with cost and time shown, never an
   automatic promised ETA.
2. **Onboarding.** Concierge for the first five stores · WhatsApp stock card (photo → OCR/VLM draft rows → owner
   ✅/✗) · tolerant CSV/Excel mapper. Staleness is first-class: stored `source`, `last_confirmed_at`, `qty`;
   derived 🟢 GREEN (<7 d human re-confirmed), 🟡 AMBER (7–30 d or paper-only even if recent), 🔴 RED (>30 d or
   never confirmed). The UI never says "in stock". Each RFQ reply re-scores the listing and supplier accuracy.
3. **Matching.** Hard filter on exact MPN → interchange table (`6305 ≈ 6305ZZ/2RS`, `NSK ≈ SKF`) → description
   similarity → photo. Rank by road-time distance, confidence badge, price, supplier response rate, fitment
   confidence. A human Yes + shelf photo is the authority.
4. **Delivery.** In-estate (<5 km): holder's/requester's own runner, 30–60 min, ₹0–150. Escalated inter-estate
   (15–30 km): Rapido/Porter bike, 60–120 min, ₹250–500 (dedicated Porter ₹400–700). Supplier's own delivery
   round: free/negotiated, non-urgent. Bus parcel 3–6 h, ₹50–150, later non-urgent tier. All unverified
   estimates. Prototype executes the in-estate leg by hand (phone runner, real status taps + OTP); GPS and
   payment capture are mocked; one leg may be run for real over Porter.
5. **Trust.** Supplier phone OTP + verified badge; `HAVE IT` timestamped and photo-backed; holds auto-expire;
   no escrow — UPI/QR at dispatch or COD under ₹5,000; platform is introducer, sale is buyer–seller; dispatch
   photo + 30-minute line-fit check at handover; mis-listing side pays return; accuracy score gates visibility.
6. **Architecture.** Five components, free tiers: Next.js PWA on Vercel (requester, supplier inbox, runner, ops
   console) · orchestrator in API routes/one worker (wave timer, hold expiry, ranking, part parse, OTP) ·
   Supabase Postgres + Storage + Realtime · one LLM/VLM call for part text and photo/OCR · WhatsApp Cloud API
   behind a notification adapter with in-app inbox fallback · mock delivery adapter (haversine ETA, status
   timeline). No Maps API. Data model: `factories, parts, interchange, listings, requests, rfq_pings, holds,
   shipments`. Python alternative: FastAPI + Postgres/PostGIS, same schema.
7. **Pilot and growth.** **Hingna MIDC** first (dealer proximity, tight radius, team travel) — conditional on
   the team having no warm Butibori contacts. First five: 3 engineering/fabrication SMEs + 1 bearing/power-
   transmission dealer + 1 repair shop, plus 1–2 city dealers as backstop. Supply seeded first; shared WhatsApp
   group; ops concierge answers dead listings; per-estate champion. Gate: ≥1 successful match/week and median
   request→part <3 h. Then Hingna 5→25 → Butibori, MIHAN → Kalmeshwar, Kamptee → city dealers as backstop.
8. **Biggest risks.** Hackathon: live WhatsApp API failure → PWA-first demo, in-app inbox fallback, `/replay`,
   pre-recorded video. Pilot: cold-start liquidity + stale stock → supply-first seeding, concierge, single-estate
   density; wrong part reaching a line → photo confirmation and short holds, no counterfeit promises.

---

## Claim matrix

| # | Claim | Oracle P1 | Reviewer P1 | After cross-exam | Verdict |
|---|---|---|---|---|---|
| 1 | RFQ/consent product, not an inventory catalogue | yes | yes | unchanged | **Agreed** |
| 2 | First pilot estate | Butibori | Hingna | both Hingna, conditional on no warm Butibori contacts | **Converged** |
| 3 | Cross-estate delivery time/cost | 60–90 min, ₹300–500 | 1.5–2.5 h, ₹400–700 + bus | 60–150 min, ₹250–600 bike; bus 3–6 h ₹50–150; single-estate SLA; inter-estate opt-in escalation | **Converged** (band variance immaterial) |
| 4 | Staleness representation | 3-level confidence + `last_verified_at` | decay formula + GREEN/AMBER/RED | stored fields + 3 derived badges; decay only in helper | **Converged** |
| 5 | Fan-out policy | expanding waves, 10 min | top-3 ping, 10 min, 2 h hold | two-tier ping (3 then 5), 10 min each, hold 60 min default / 2 h GREEN, shelf photo within 15 min, no-match fallback at 20 min | **Converged** |
| 6 | Demo channel | WhatsApp-live with fallback | PWA-first, WhatsApp notification | PWA-first, WhatsApp as notification layer, pre-built fallback | **Converged** |
| 7 | Browse visibility | RFQ-only, no browseable stock | coverage map, no qty/price, qty/price on RFQ reply | unresolved | **Owner decision** |
| 8 | Payment/escrow/liability | UPI/COD, no escrow, introducer | same | unchanged | **Agreed** |
| 9 | Interchange/fitment table is the fitment answer | cross-refs in part model | explicit interchange table | explicit table | **Agreed** |

**Missing proof (unverified throughout):** Nagpur estate distances and densities, courier prices/times, dealer
answer rates, WhatsApp Cloud API availability inside hackathon time, SME willingness to share visibility,
free-tier capacity. No advisor had network access; all are stated as assumptions in the README.

---

## Accepted feedback (with reasons)

- **Hingna over Butibori.** The binding constraint for the first match is dealer answer-rate and team access,
  not raw factory count; city dealers hold the deep intermittent stock. Butibori remains the scale-up target.
- **Upward revision of inter-estate estimates.** Oracle accepted 60–150 min / ₹250–600 for bike; reviewer
  revised down from 2.5 h after removing double-counted pickup. Consequence: inter-estate is opt-in and
  labelled, not a promised ETA.
- **PWA-first demo channel.** Demo determinism beats channel authenticity; a template approval must never
  gate the live moment.
- **3-badge rule, no visible decay.** Judge-explainable in one line; decay formula retained only as a helper.
- **Hold must be photo-backed.** A hold on stale stock is worse than no hold; 15-minute shelf-photo deadline,
  auto-release.
- **Two-tier ping instead of pre-ranking top 3 once.** Pre-ranking relies on the stale data the product
  distrusts; a second wave at wider radius gives liquidity a second chance.
- **Unmet-demand log as fallback.** Never leave a requester in silence; the log is also the growth artefact.

## Rejected feedback (with reasons)

- **Automatic wave 3 with promised inter-estate ETA** — cost/time bands can't support the promise, and cheap
  bearings can cost less than the courier leg. Replaced by an explicit requester-triggered escalation.
- **Showing the exponential confidence score or a flat "in stock" flag in UI** — unexplainable to judges and
  a trust failure in the pilot.
- **Building Tally/ERP sync, escrow, ratings, route optimisation or ML image recognition in the prototype** —
  uses build time without improving the core loop.
- **Coverage map as a default MVP feature** — kept as optional; RFQ-only is the default build. (Ordinary
  disagreement resolved to the oracle position for build speed and supplier privacy; recorded as an owner
  decision rather than a fact.)

## Owner decisions

1. Browse visibility: RFQ-only (default in README) vs optional coverage map without qty/price.
2. Confirm PWA-first as primary demo channel; WhatsApp-live is a stretch goal.
3. Settle Hingna vs Butibori with a 2-hour phone audit (answer rate within 10 min, median road time to the
   3 nearest dealers); flip if the team has warm Butibori contacts.
4. Payment in demo: UPI QR display only vs actual UPI collect; confirm ₹5,000 COD threshold.
5. Pilot charging: free (recommended by both) vs listing/lead fee.
6. Obtain a real Nagpur courier/porter rate card before any pilot delivery promise.

## Confidence and what would change the decision

**Confidence: medium-high** on product shape, architecture and demo feasibility; **medium** on pilot
economics. Would change the decision:
- A real courier rate card showing inter-estate much cheaper/faster → revive radius-wave promises.
- Evidence that a dealer already publishes live stock (ERP/WhatsApp catalogue) → reorder the pilot around that
  dealer and push paper onboarding to phase two.
- The phone audit showing Butibori stores answer at 2× and hold stock in-house → flip the first estate.
- An existing active estate WhatsApp group with stock replies → integrate instead of building a new board.

## Evidence and run ids

| Pass | Advisor | Run id | Context |
|---|---|---|---|
| 1 | oracle | `0e1da88f-5e53-4f80-8dd8-5630de328a9f` | fork (context-aware) |
| 1 | reviewer | `21d51b27-3509-4e28-a372-c40149e6f5a4` | runtime-default-unknown |
| 2 | oracle | `7c85f1be-42e0-4448-acf1-1590a1ed87aa` | resumed |
| 2 | reviewer | `8aee0d39-b69a-46ba-8c64-c4341f901018` | resumed |

Workflow runs: Pass 1 `e2267c11-891d-493c-a2e0-599ae4f205e6`; Pass 2 `a9199f82-1844-4309-80fd-68bacc9bc1ac`.
Passes: 2. Fallbacks: both (oracle forked/context-aware, reviewer normal context). Degraded mode: no.
