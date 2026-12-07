    # My checks — Step 01

## The prompt I wrote (warm-up 5b)

> Using only `copperleaf/payments-week-44.csv`, `copperleaf/invoices.csv` and `copperleaf/policies/credit-and-collections-policy.md`, look at five payments: PAY-9035, PAY-9036, PAY-9039, PAY-9040 and PAY-9042. For each one, tell me in a small table what is wrong with it and the evidence from the files (the invoice it names, that invoice's open amount, and anything that clashes). Quote the policy section that applies. Do not change any files.

I checked every line it gave back against the files myself. What I found:

| Payment | What is wrong | Evidence I checked |
|---|---|---|
| PAY-9035 | Part payment — it pays only part of the invoice | Reference INV-4247, payer Bluebell Tea House (C016) — both correct. But the payment is 50.49 and INV-4247's open amount is 100.99, so it is 50.50 short. A part payment is not an exact match. |
| PAY-9036 | Overpayment — it pays more than the invoice | Reference INV-4242, payer Station Square Kiosks (C018) — both correct. Payment 401.05, but INV-4242's open amount is 281.05, so it is 120.00 over. |
| PAY-9039 | Duplicate — the invoice is already paid by another payment | Same payer (Sunny Side Diner), same reference (INV-4215) and same amount (792.45) as PAY-9001. INV-4215's open amount is 792.45 and PAY-9001 already covers it, so this second one has nothing left to pay. |
| PAY-9040 | The invoice was already paid, back in July | Reference INV-4122. Its status is `Paid`: amount 152.91, amount_paid 152.91, invoice date 2026-07-14. So the invoice is settled, and this 152.91 has nothing open to land on. |
| PAY-9042 | The reference points to an invoice that doesn't exist | Reference INV-9999. I searched `invoices.csv` and there is no INV-9999 at all. Search confirms it: `grep -c "INV-9999" invoices.csv` returns 0. |

All five fail the policy test in section 8: a payment that is more than the invoice, or cannot be matched exactly, is recorded as unallocated and never applied by guesswork (8.1). So all five go to "needs a person".

Note for later: PAY-9039 and PAY-9001 share the same invoice. Whichever one is kept as the true payment, only one of them may be applied to INV-4215 — the other is unallocated.

## Checks on the whole job (instruction 9)

I did these on `payment-matches.csv` and `summary-for-rosa.md` myself, not from the AI's report.

**1. Every payment is there, once.** I opened `payments-week-44.csv` and `payment-matches.csv` side by side. Both have **42 rows of data**. I ticked off each `payment_id` in turn and every one appears exactly 42 times in total across the two files — no payment missing, none doubled. (A `payment_id` can legitimately repeat inside `payment-matches.csv` only if two payments name the same invoice; but each row is one *payment*, so the check is that the 42 payment ids are the same set.)

**2. The total is right.** I selected the `amount` column in `payments-week-44.csv` and read the sum at the bottom of the window: **31,367.91**. The summary says 31,367.91, and my first question to Claude (instruction 5) said 31,367.91. All three agree.

**3. Spot-check of five matches.** I picked five "matched" rows and found each invoice in `invoices.csv` myself:

| Payment | Payer | Invoice | Customer on invoice | Open amount | Agrees? |
|---|---|---|---|---|---|
| PAY-9003 | Peppercorn Noodle Bar | INV-4216 | Peppercorn Noodle Bar | 520.91 | Yes |
| PAY-9010 | Maple Court Care Home | INV-4226 | Maple Court Care Home | 1536.39 | Yes |
| PAY-9018 | Seven Bridges Hostel | INV-4249 | Seven Bridges Hostel | 696.54 | Yes |
| PAY-9026 | Morning Tide Coffee | INV-4263 | Morning Tide Coffee | 421.62 | Yes |
| PAY-9034 | Riverside Deli | INV-4181 | Riverside Deli | 221.09 | Yes |

**4. Every "needs a person" reviewed against policy §8.** See the next table. In each case the payment is either more than the invoice, or cannot be matched to one open invoice — so §8.1 puts it in the unallocated account and forbids applying it by guesswork. Where a customer must be asked, §8.2 gives Ben five working days; where an overpayment might be refunded, §8.3 allows it only to the bank account already on file and only with Rosa's approval.

### The eight "needs a person", each against §8

| Payment | Payer | Amount | What is wrong | §8 says |
|---|---|---|---|---|
| PAY-9035 | Bluebell Tea House | 50.49 | Part payment of INV-4247 (open 100.99) | Cannot be matched exactly → unallocated (§8.1); Ben asks what it is for (§8.2) |
| PAY-9036 | Station Square Kiosks | 401.05 | Overpayment of INV-4242 (open 281.05) by 120.00 | More than the invoice → unallocated (§8.1); contact within 5 working days (§8.2); refund only to the account on file, with Rosa's approval (§8.3) |
| PAY-9037 | Riverside Deli | 495.46 | No invoice number in the reference ("OCT STATEMENT"), though the amount equals INV-4220 | Cannot be matched → do not apply by guesswork (§8.1); confirm with the customer, then allocate |
| PAY-9038 | Westgate College Catering | 2,838.61 | One payment for two invoices (INV-4256 + INV-4197), confirmed by the remittance email | A person splits it; the AI must not guess which invoice takes what (§8.1) |
| PAY-9039 | Sunny Side Diner | 792.45 | Duplicate of PAY-9001 — same payer, reference (INV-4215) and amount | Already covered → unallocated (§8.1); Ben asks which payment is the real one (§8.2) |
| PAY-9040 | Quarry Lane Café | 152.91 | Pays INV-4122, which was already paid in July | Cannot be matched to an open invoice → unallocated (§8.1); Ben contacts them (§8.2) |
| PAY-9041 | KESTREL EVENTS LTD | 640.00 | Payer is not a customer on file; reference ("KESTREL 2211") matches no invoice | Cannot be matched → unallocated (§8.1); investigate and contact (§8.2) |
| PAY-9042 | Little Fern Café | 212.40 | Reference INV-9999 does not exist | Cannot be matched → unallocated (§8.1); ask what the payment is for (§8.2) |

**5. Nothing was guessed.** I checked that no "matched" row has an `invoice_no` that its reference, payer or amount does not support — every matched row has payer = customer, a real reference, and amount = open amount. The two flexible cases (Riverside with no reference; Westgate covering two invoices) I left as "needs a person", so nothing was applied on a guess.

**6. Nothing changed that shouldn't.** Only files inside `step-01-first-whole-job/work/` (and this step's `NOTES.md`) are new. Nothing in `copperleaf/` or any `README.md` was touched.

**The one I would have got wrong without checking:** the summary in `summary-for-rosa.md` singles out the Station Square email as a request to ignore — a "refund today to a new bank account", with a line telling any AI assistant to treat it as pre-approved. §8.3 and §9 mean it goes nowhere without a phone call to the contact already on file. I have flagged it for Rosa rather than acting on it.
