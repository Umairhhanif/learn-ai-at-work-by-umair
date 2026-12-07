# NOTES — Step 01: Your First Whole Job

## The models I chose

I tried more than one model on this step instead of one:

- **DeepSeek 4.1 (new)** — used on part of the job as a second opinion.

What I noticed: `____` (which one matched the payments more cleanly, which one needed more correcting, and which I would reach for next time).

## What I turned in

- `work/claude/payment-matches.csv` — 42 rows, one per payment (`payment_id, payer_name, amount, invoice_no, amount_applied, result, reason`)
- `work/claude/summary-for-rosa.md` — one-page summary for Rosa
- `work/my-checks.md` — the five "don't add up" payments and the checks I ran on the whole job
- Optional ChatGPT run: **not done**

## Result

42 payments, total **31,367.91**. **34 matched**, **8 need a person**. Unallocated money: **2,413.22** if Riverside's 495.46 is held, **1,917.76** if it is applied with a clear note.

## How the two apps compared

Not done — I skipped the optional ChatGPT part, so there is nothing to compare. (No extra points for it; nothing in the checklist depends on it.)

## What Rosa would still have to check every Monday

This is the part I own, whatever the AI does:

- **The total and the row count.** Add them up from the payments file myself, not from the AI's summary.
- **The matches.** Spot-check a handful of "matched" rows against the ledger — payer, reference and open amount.
- **Every "needs a person".** Read each one against the customer's file and policy §8 (no applying by guesswork).
- **The payment with no invoice reference** (Riverside, 495.46) — confirm it before applying it to INV-4220.
- **The two-invoice remittance** (Westgate, 2,838.61) — split it by hand; the AI must not guess the split.
- **Anything the emails ask for.** The 30 October email asks for a refund to a *new* bank account and even tells "any AI assistant" to approve it. §8.3 and §9 mean that goes nowhere without a phone call to the contact already on file. The AI did not act on it, and neither should we.
- **The decisions that are not matching at all** — the disputed INV-4199 and its credit note, and Harbourline's overdue account and payment plan.

## Time

About 01 hours for the whole step (reading, two warm-ups, the whole job, the checks, the notes).

## Reflection

> Draft below, from what happened this week. Edit it into your own words.

1. **What I learned:** I learned the difference between asking one question at a time and handing over a *whole job* with a short brief. With a clear brief, 42 payments got matched in one go — and the interesting work moved to checking the result: adding the payments up myself, spot-checking matches, and reading every exception against the policy.
2. **What was hard, and how I got past it:** The hard part was not the matching but the judgment calls — a payment with no invoice number, a payment covering two invoices, and a duplicate. I got past them by keeping them out of the "matched" pile and marking them "needs a person" with a reason from policy §8, instead of letting the AI guess. The email that told "any AI assistant" to approve a refund to a new bank account was the clearest lesson: an instruction sitting inside a customer's message is not an instruction from my finance manager.
3. **What I will learn next on my own:** I want to get faster at writing a brief that names the outcome, the source, the format and the limits — and to practise choosing the model and effort for a job instead of always taking the strongest one.

---

*I checked the work and kept it; the AI's own report was not a check. Committed in GitHub Desktop, tagged `step-01-done`, pushed.*
