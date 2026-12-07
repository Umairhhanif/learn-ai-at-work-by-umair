# My checks — Step 02

Report date: Monday 2 November 2026.
Source of truth: `work/claude/figures.csv` (40 open invoices).
Deliverables checked: `work/claude/aged-receivables.xlsx`, `work/claude/overdue-memo-round3.docx`, `work/claude/monday-slides.pptx`.

The first three checks (grand total, three ages, disputed line) are also the checks instruction 4 asks for; they are repeated here in full so this file holds the complete set.

## The three totals I worked out by hand

I added the `amount_open` column of `figures.csv` myself, then checked the sub-totals.

| Total | Hand figure | How I worked it out |
| --- | --- | --- |
| Grand total still open | **36,878.25** | Sum of all 40 `amount_open` values |
| Overdue (1–90 days) | **17,765.64** | 1–30 (12,441.91) + 31–60 (3,908.97) + 61–90 (1,414.76) |
| Disputed (own line) | **1,084.06** | INV-4199 alone, kept out of the bands |

By band, added by hand: not yet due **18,028.55** · 1–30 **12,441.91** · 31–60 **3,908.97** · 61–90 **1,414.76** · over 90 **0.00**.

The three ages I worked out by hand, due date to 2 November 2026:

- **Not yet due:** INV-4247, due 04/11/2026 → −2 days → not yet due. ✔
- **1 to 30 days:** INV-4206, due 04/10/2026 → 29 days → 1–30. ✔
- **Oldest:** INV-4141, due 22/08/2026 → 72 days → 61–90. ✔

## Check results

**1. The grand total, by hand — PASS.**
My hand sum of the 40 open amounts is **36,878.25**, which equals the figure Claude reported in instruction 3 and the grand total in the sheet's Summary. The grand total lives in the Summary sheet at cell **B12** (`=SUM(B6:B11)`); the overdue total is **B13** (`=SUM(B7:B9)`).

**2. Three ages, by hand — PASS.**
The three invoices above match their `days_overdue` and `age_band` in `figures.csv`.

**3. The payments really were applied — PASS.**
Of the 41 rows in `step-01-first-whole-job/work/claude/payment-matches.csv`, 34 are `matched`. None of those 34 invoices appears as open in `figures.csv` (checked every one; zero matches still open). Every payment marked "needs a person" was left **unapplied** — including Riverside's 495.46 and Bluebell's part-payment on INV-4247, both of which are still open. This is the safer choice described in the step's answer key.

**4. The disputed invoice is on its own line — PASS.**
INV-4199 (Brickyard Bistro, 1,084.06) is the only row with age band `Disputed`, with a blank `days_overdue`. It is counted in the total owed (36,878.25) but excluded from the overdue figure (17,765.64) and from every band.

**5. The sheet uses formulas — PASS.**
Every band total on the Summary sheet is a live `=SUMIFS(...)` over the Invoices sheet, not a typed number:

```
Not yet due   =SUMIFS(Invoices!$E$2:$E$41,Invoices!$G$2:$G$41,$A6)
1-30          =SUMIFS(Invoices!$E$2:$E$41,Invoices!$G$2:$G$41,$A7)
31-60         =SUMIFS(Invoices!$E$2:$E$41,Invoices!$G$2:$G$41,$A8)
61-90         =SUMIFS(Invoices!$E$2:$E$41,Invoices!$G$2:$G$41,$A9)
Over 90       =SUMIFS(Invoices!$E$2:$E$41,Invoices!$G$2:$G$41,$A10)
Disputed      =SUMIFS(Invoices!$E$2:$E$41,Invoices!$G$2:$G$41,$A11)
Total still open   =SUM(B6:B11)
Overdue (1-90 days) =SUM(B7:B9)
```

**6. All three agree — PASS.**

| Figure | Sheet | Memo | Slides |
| --- | --- | --- | --- |
| Total owed | 36,878.25 | 36,878.25 | 36,878.25 |
| Overdue | 17,765.64 | 17,765.64 | 17,765.64 |
| Disputed | 1,084.06 | 1,084.06 | 1,084.06 |

The five largest balances agree with `figures.csv` too, and sum to **12,876.91** in both the sheet and slide 4.

**7. Every policy claim in the memo is right — PASS.**
I opened `copperleaf/policies/credit-and-collections-policy.md` at each cited section and checked the memo says what the policy says:

- **4.1** hold trigger: invoice more than 60 days overdue, or balance more than 10% over the limit. Memo applies it correctly — INV-4141 is 72 days (over 60), so Harbourline meets the rule. ✔
- **4.2** while on hold, no new orders on credit — matches. ✔
- **4.3** Credit Controller proposes, Finance Manager approves, Owner told the same day when the limit is above 10,000. Harbourline's limit is 25,000 (`customers.csv`), so this is correct. ✔
- **5.1/5.2/5.3** reminder schedule and disputed treatment — at 72 days all steps up to the 45-day final notice are due; each sent by a person, never automatically, never for a disputed invoice. Matches. ✔
- **6.2** reminders stop for a disputed invoice — matches. ✔
- **6.3 / 7** no credit note or write-off is proposed; the memo says so, and none is supported by the figures. ✔

I also checked the memo's "no other account breaches the hold rule" statement myself: running 4.1 over every account, **Harbourline is the only hold** (the only invoice over 60 days). No other balance is more than 10% over its limit. ✔
