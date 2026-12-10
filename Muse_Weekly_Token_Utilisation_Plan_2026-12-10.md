# Muse Weekly Token Utilisation Plan

**Date:** 10 Dec 2026 · **Owner:** Gopalan · **Status:** PROPOSED — cron changes in §6 need owner approval
**Supersedes:** the 4 Dec fixed allocation (Operations 40 / Origination 30 / Interactive 20 / Reserve 10), which had no pacing or enforcement and failed on 10 Dec.

## 1. Facts (verified 10 Dec 2026, ~19:05 IST)

- No Muse subscription; free weekly limit. Usage is reported only as **% of weekly allowance** — no exact token balance exists to plan against.
- At check time: **0% used; reset Thursday 17 Dec 2026, 19:05 IST.** The allowance had just reset — which is why operations stopped earlier today and resumed this evening.
- The reset is a **cliff, not a slope**: when the allowance is exhausted, everything stops, including the 08:45 Shoonya exchange. The plan must therefore never let discretionary work consume the last portion before a trading morning.
- No single scheduled job is flagged high-usage. The burn is **aggregate**: ~11 scheduled agent runs per weekday (booking watch ×2, arbitrage EOD + late seed refresh, Da Nang, origination, Grok watch, merged daily, paper monitor, verifier ×2, Shoonya reminder) **plus** interactive work, of which X-link triage batches and long-context design reads are the largest discretionary loads.

## 2. Root cause of today's stop

1. Allocation existed on paper; nothing measured spend against it during the week.
2. No daily pacing — front-loaded discretionary work (triage batches, deep reads) borrowed silently from later trading days.
3. A Tier-0 operation (Shoonya morning token exchange) depended on Muse being alive. Any allowance exhaustion therefore became an operations outage (mock-feed scanner day, TPSeries test blocked).
4. Several scheduled runs re-derive state an agent does not need to re-derive (seed refresh, duplicate verifier, separate paper monitor) — deterministic script work billed at agent rates.

## 3. Principle: operations must not depend on Muse tokens

Three layers, in order of permanence:

| Layer | Runs on | Muse tokens |
|---|---|---|
| **L0 — deterministic ops** | forge-os systemd timers/scripts; Forge-OS Ops Console UI (separate design doc) for Shoonya activation | Zero. This is the end state for token exchange, scanner launch, seed refresh, EOD file generation, health alerts. |
| **L1 — Muse exception handling** | Muse, only when L0 reports an anomaly or a judgement is required | Small, protected reserve. |
| **L2 — discretionary** | Muse / Kilo / Grok / Bifrost-routed models | Everything else; first to be cut. |

Until the Ops Console is live, the Shoonya exchange stays L1 and its reserve is untouchable.

## 4. Weekly pacing (the enforcement the old plan lacked)

Budget = 100 units/week. Reset Thu ~19:05 IST. Trading mornings to protect: Fri, Mon, Tue, Wed, Thu.

| Checkpoint | Cumulative ceiling | If breached |
|---|---|---|
| Fri EOD | 15% | Freeze L2 until Mon |
| Mon EOD | 35% | Freeze L2; L1 only |
| Tue EOD | 55% | Freeze L2; owner notified |
| Wed EOD | 75% | L1 only; queue everything else post-reset |
| Thu 12:00 | 90% | Emergency mode (§7) |
| Thu 19:05 | reset | Release queued work in priority order |

Daily soft cap ≈ **12% per weekday** for all Muse work combined. A single task estimated >5% of weekly allowance needs owner approval before starting, with the estimate stated.

Envelope split inside the pacing (guide, not entitlement): L1 operations 35, owner-directed interactive 35, origination/architecture 20, reserve 10. Reserve may be spent only on L1 or by explicit owner instruction.

## 5. Measurement

- Check usage **each morning before the first heavy run** and before any task expected >5%; record date, %, and pace status (on/ahead/behind) in a one-line ledger in the Forge goal hidden_files. One line a day — the ledger itself must not become a token load.
- Report to owner only at **50%, 75%, 90%** crossings, or when pace is breached — not daily noise.
- Every scheduled run's final message stays short; long evidence goes to files, not chat (chat context is re-billed every turn).

## 6. Scheduled-work rationalisation (needs owner approval)

| Job | Proposal | Reason |
|---|---|---|
| Shoonya token reminder 08:45 | Keep until Ops Console live, then retire | L1 → L0 migration |
| Verifier 11:30 + 16:30 | Merge to **one** 16:30 run; 11:30 only on owner request | Duplicate state derivation |
| Paper monitor evening | Merge into arbitrage/Forge EOD run | Same evidence, one context load |
| Arbitrage late seed refresh 23:15 | Move to forge-os script/timer (L0); Muse checks result in EOD | Deterministic |
| Forge origination daily | Reduce to **Mon/Wed/Fri** during freeze; daily only post-freeze if pace allows | Freeze period; hypothesis-a-day is L2 |
| Design scout Mon | Keep weekly, cap output to 1 page | Already weekly |
| Booking watch ×2/day | Keep (revenue/safety), but exception-only reporting | Already lean |
| Da Nang fare monitor | Reduce to **Mon/Thu** until fare nears ₹20k target | Slow-moving price |
| Grok watch daily | Keep; script-first check, agent only on change | Watch-only by design |
| Merged daily run 10:00 | Keep as the single board/intake context load | Consolidation point |

## 7. Emergency mode (≥90% or pace breach)

1. L2 stops immediately; queued items listed for post-reset, no partial starts.
2. L1 only: Shoonya exchange, booking exceptions, EOD verification if anomaly.
3. Owner told once, plainly: % used, reset time, what is queued.
4. No subagent fan-out, no browser research, no triage batches, no new documents.

## 8. Working rules (all weeks)

- **Script first:** if a task is deterministic (fetch, diff, refresh, check), write/run a script; Muse reads only the exception summary.
- **Batch discipline:** X triage capped at **6 links/day** unless owner overrides knowing the pace cost; overflow queues to next day.
- **Context hygiene:** one topic per side chat; do not re-read whole registries/manuals — read the changed section; summaries in files, not repeated in chat.
- **Offload:** coding scaffolding → Kilo; architecture rulings → Grok; bulk research/extraction → Bifrost-routed cheap models once live (separate design note v1.1). Muse verifies, does not generate bulk.
- **No parallel agent fan-out** for routine work; sequential, one targeted retry per failure (Neon Desk rule already standing).
- **Reset-day rule:** on reset day before 19:05, assume the allowance is nearly empty — schedule nothing heavy that morning; heavy work starts after reset.

## 9. Success criterion

Four consecutive weeks with **zero L0/L1 operations missed due to allowance**, pace ceilings held, and L2 queue visible rather than silently dropped. Review at the 17 Dec Forge review, then monthly.

**Sources:** subscription status check 10 Dec 2026 (0%, reset 17 Dec 19:05 IST); cron list same date; 4 Dec allocation in memory. **Unverified:** per-job token cost (not reported by Muse) — savings in §6 are directional, not quantified.
