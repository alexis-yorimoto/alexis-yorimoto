# Hospital Records FX Hedge: Validation Analysis (Stage 5)

**Scenario:** hospital-records (Scenario 36). EUR 2,200,000 receivable, 182 days.
**Author:** Alexis Yorimoto, Treasury Analyst
**Date:** 2026-11-29
**Inputs under test:** spec v0.2 (`capabilities/fx-hedging/spec.md`) and Stage 4 market-data memo dated 2026-11-21 (market data as of 2026-11-20 close).

---

## 1. Independent LLM execution (Part 1)

| Item | Record |
| --- | --- |
| LLM / model used | Claude AI |
| Session | Fresh conversation, no history |
| Documents provided | Exactly two: spec v0.2 and Stage 4 market-data memo |
| Coaching | None |
| Prompt | See below (also logged in `prompt-log.md`) |
| Raw output | Appendix A (pasted verbatim) |

```
You are a treasury analyst. I have attached two documents: a technical
specification for an FX transaction hedge model and a market-data memo with
live inputs. Using only these two documents, compute the USD outcome of each
strategy (no hedge, forward, money-market, put option) for the receivable at
three settlement spot rates: 5% below, equal to, and 5% above the live spot.
Also compute the CIP-implied forward and compare it to the bank's quote.
Then recommend one strategy to the CFO. Show your calculations.
```

---

## 2. Comparison table (Part 2.1)

Workbook values use the live inputs from the market-data memo. The base-case row comes from memo §5. The ±5% rows are recomputed from the spec formulas, so **confirm them against your `Sensitivity` tab**. LLM columns are for you to fill in from the fresh run.

| Strategy | S_T | Workbook (USD) | LLM (USD) | Difference | Diagnosis (LLM error / workbook error / spec ambiguity) |
| --- | --- | --- | --- | --- | --- |
| No hedge | 1.0422 (−5%) | 2,292,939 | 2,292,939 | $0 | None |
| No hedge | 1.0971 (spot) | 2,413,620 | 2,413,620 | $0 | None |
| No hedge | 1.1520 (+5%) | 2,534,301 | 2,534,301 | $0 | None |
| Forward | any | 2,575,100 | 2,575,100 | $0 | None |
| Money market | any | 2,429,733 | 2,429,733 | $0 | None |
| Put (net of premium) | 1.0422 (−5%) | 2,369,994 | 2,369,994 | $0 | None |
| Put (net of premium) | 1.0971 (spot) | 2,369,994 | 2,369,994 | $0 | None |
| Put (net of premium) | 1.1520 (+5%) | 2,490,675 | 2,490,675 | $0 | None |
| Call (payable view cap) | ≥ 1.0971 | −2,480,183 | −2,480,183 | $0 | None |
| CIP-implied forward | n/a | 1.10442 | 1.10442 | 0 | None |
| Quote − CIP gap (USD) | n/a | 145,367 | 145,367 (stated as the forward's edge over money market) | $0 | None |

**Additional LLM rows checked by hand** (not in the main table; all agree with the spec formulas):

| S_T | No hedge | Put (net) | Hand check |
| --- | --- | --- | --- |
| 1.0642 (−3%) | 2,341,211 | 2,369,994 | 1.064187 × 2,200,000 = 2,341,211; put at floor ✓ |
| 1.0861 (−1%) | 2,389,484 | 2,369,994 | 1.086129 × 2,200,000 = 2,389,484; put at floor ✓ |
| 1.1081 (+1%) | 2,437,756 | 2,394,130 | 2,437,756 − 43,626 = 2,394,130 ✓ |
| 1.1300 (+3%) | 2,486,029 | 2,442,403 | 2,486,029 − 43,626 = 2,442,403 ✓ |

**Break-evens the LLM reported, verified by hand:**

- Put vs. money market: (2,429,733 + 43,626) / 2,200,000 = **1.1243**, which is 2.5% above spot ✓.
- Put vs. forward: 1.1705 + 43,626 / 2,200,000 = **1.1903**, which is 8.5% above spot ✓.
- Forward vs. no hedge: **1.1705**, which is 6.7% above spot ✓.

**Result: no numeric discrepancies.** Every figure the LLM reported matches the workbook and my hand recomputation. Findings:

1. **Wording, not arithmetic.** The LLM called the put "dominated". That holds against the forward within the ±5% grid, but not against the money-market hedge, since the LLM's own break-even shows the put beats it above 1.1243. This is an LLM imprecision, not a workbook error.
2. **Incomplete output.** The LLM showed 7 of the 11 grid rows and said the rest "follow the same pattern". The shown rows are all correct. This is an LLM shortcut, not a spec gap.
3. **Extra analysis the workbook lacks.** The put-vs-money-market break-even (1.1243) is not in the workbook or the spec, which define only the put-vs-forward break-even. This is a **spec gap** (see §5.1).
4. **Caveat on independence.** The market-data memo already contains the live base-case results (§5) and the CIP calculation (§3), and the LLM said "the base-case figures match your memo". The base-case match therefore does not prove the LLM computed them from the spec. The ±1%, ±3% and ±5% rows and the break-evens are not in the memo, so those are the real evidence that the spec was enough to compute from.

---

## 3. Hand-verification table (Part 2.2)

Calculator arithmetic, no Excel. Inputs: `FC_AMT` = 2,200,000; `S0_in` = 1.0971; `F0_in` = 1.1705; `R_USD` = 4.3838%; `R_FC` = 3.043%; `T_DAYS` = 182; `BASIS` = 360; `K_PUT` = 1.0971; `PREM_PUT` = 0.0194.

| # | Outcome | Step-by-step arithmetic | Hand result | Workbook | Match |
| --- | --- | --- | --- | --- | --- |
| H1 | Forward proceeds | `FC_AMT × F0_in` = 2,200,000 × 1.1705 | **$2,575,100** | $2,575,100 | ✓ |
| H2 | Money-market hedge | **Step 1:** `DF_FC` = 1 + 0.03043 × 182/360 = 1.015384. Borrow `FC_AMT / DF_FC` = 2,200,000 / 1.015384 = **EUR 2,166,668**. **Step 2:** convert at spot: 2,166,668 × 1.0971 = **$2,377,051**. **Step 3:** `DF_USD` = 1 + 0.043838 × 182/360 = 1.022163; invest: 2,377,051 × 1.022163 = **$2,429,733** | **$2,429,733** | $2,429,733 | ✓ |
| H3 | Parity forward | `USD_MM / FC_AMT` = 2,429,733 / 2,200,000 | **1.10442** | 1.10442 | ✓ |
| H4 | Put floor, net of premium | Premium = 0.0194 × 2,200,000 = $42,680. `FV_PREM_PUT` = 42,680 × 1.022163 = $43,626. Floor = 1.0971 × 2,200,000 − 43,626 = 2,413,620 − 43,626 | **$2,369,994** | $2,369,994 | ✓ |
| H5 | Put at S_T = 1.1520 (+5%) | `MAX(1.151955, 1.0971)` × 2,200,000 = 2,534,301. Minus 43,626 | **$2,490,675** | $2,490,675 per spec formulas | ✓ |
| H6 | Put vs. forward break-even | `F0_in − FV_PREM_PUT / FC_AMT` = 1.1705 + 43,626 / 2,200,000 = 1.1705 + 0.01983 | **1.1903** (8.5% above spot) | 1.1903 | ✓ |
| H7 | Quote vs. CIP gap | Rate: 1.1705 − 1.10442 = 0.06608. USD: 2,575,100 − 2,429,733 | **$145,367** | $145,367 | ✓ |
| H8 | Call cap (payable view) | `FV_PREM_CALL` = 0.0296 × 2,200,000 × 1.022163 = $66,563. Cap = −(1.0971 × 2,200,000) − 66,563 | **−$2,480,183** | −$2,480,183 | ✓ |

**Reconciliation:** all hand results agree with the workbook to the dollar (differences under $1, from rounding the intermediate EUR and USD amounts). The LLM's independent figures also agree with every row above.

---

## 4. Other cross-checks still open

- **FX Lab cross-check** (memo §6) is **not yet run**. Enter the live inputs at the FX Hedging Lab and record: forward $2,575,100; CIP forward 1.10442; money market $2,429,733; put floor $2,369,994.
- **Outside reference** for a published 182-day EURUSD forward: none found, `MKT_FWD_REF` blank. 
- **Spot source:** the spec names Yahoo `EURUSD=X`, but the page retrieved was the inverse `EUR=X`. Re-pull before submitting.

---

## 5. Spec retrospective (Part 4)

### 5.1 What the LLM got wrong or had to guess

The fresh run made **no numeric errors**, so the retrospective is about what the LLM had to guess, what it added, and what the test could not show.

| What the LLM did | Spec gap it reveals | v2 fix |
| --- | --- | --- |
| Computed a put-vs-money-market break-even (1.1243) that the workbook lacks | The spec defines only `S_BREAKEVEN_PUT_FWD`. Once the forward quote is in doubt, the money market is the realistic fallback, so the break-even against it is the one a CFO needs. | Add `S_BREAKEVEN_PUT_MM` = `(USD_MM − FV_PREM_PUT) / FC_AMT` to §4 Step 6 and a Sensitivity-tab output |
| Flagged that premiums need re-pricing because they were set at spot 1.1204 | The spec calls the premiums "scenario inputs" but has no rule for when spot moves. The LLM only knew this because the memo said so. | State in §3 that premiums are kept as given when spot changes, and the memo must flag them as an assumption |
| Called the put "dominated" | The spec's `Best active hedge` label (`ARGMAX`) compares strategies row by row and does not define "dominated". Without a stated test, the LLM's wording was loose. | Define dominance (better at every grid point) or avoid the term in outputs |
| Treated the $145K quote gap as a likely stale quote and told the user to confirm with the bank | Not a gap. The spec's §3 and §6.2 say the parity gap is a finding, and the LLM followed that. | None. This is evidence the spec's treatment of the gap worked. |
| Gave 7 of 11 grid rows and said the rest "follow the pattern" | The spec says the grid has 11 rows but does not require every row in the output. | Require the full 11-row table in any model output |

**Limit of the test:** the memo gave away the base-case answers, so the base-case match is weak evidence. A cleaner production test would give the LLM the spec and a memo with inputs only, with no computed results.

### 5.2 Spec gaps already identified (build audit, 2026-11-13, and this review)

1. **Placeholder figures embedded in prose.** §3, §4 Step 3, §5.1 and §6.2 state numbers that hold only for spot 1.1204. v2 should say explicitly that they are case-input checkpoints that stop being valid when Stage 4 inputs replace them. Alternatively, v2 should move them into one clearly labeled "regression checkpoint" table.
2. **Regression checks break when inputs move.** The audit showed 9 checks fail at `S0_in` = 1.20, which is correct behavior. The spec should say the §5.1/§5.2 checks apply only at the case inputs.
3. **Strikes were not linked to spot.** `K_PUT` and `K_CALL` were separate inputs, so the put-floor check failed once spot moved outside the grid. v2 should define the strikes as `S0_in`, or restrict the check to cases where the strike is inside the grid.
4. **Source access dates were absent.** §6.2 required them but the spec gave none, which left `MKT_FWD_REF` blank and the outside-reference check pending.
5. **Call-cap formula defect (`MAX` should be `MIN`).** The audit logged this as unfixed in the spec. The v0.2 text I reviewed shows `MIN`, so it appears fixed, but the version number was not bumped.
6. **Stale premiums and quote.** The spec does not say what to do when live spot makes the scenario's premiums and forward quote inconsistent. v2 should add a rule, such as "keep the quote, report the CIP gap, and ask for a requote before the memo."

### 5.3 What v2 would say differently

v2 of the spec would separate the case-input checkpoints from the live-data workflow, so that a reader does not meet two sets of numbers (1.127 and $96,000 in the spec, 1.10442 and $145,367 in the memo) without being told which applies. It would add the put-vs-money-market break-even and a rule for stale premiums, and it would define strikes as `S0_in`. It would also require the full 11-row output. The fresh LLM matched my workbook everywhere, which tells me the formulas in §4 were precise enough, but my memo contained computed results, so I would send inputs only next time.

---

## Appendix A. Raw LLM output

The raw LLM output is below, unedited.

```
I ran the numbers on your Stage 4 live inputs: spot 1.0971, forward quote 1.1705, USD 4.3838%, EUR 3.043%, ACT/360, 182 days, EUR 2,200,000, at-the-money strikes of 1.0971, and scenario premiums of $42,680 (put) and $65,120 (call). The base-case figures match your memo.

Derived values

USD accumulation factor 1.022163, EUR accumulation factor 1.015384
Future value of the put premium: $43,626
Future value of the call premium: $66,563
Parity forward: 1.10442, versus the 1.1705 quote

Base case (settlement spot = 1.0971), receivable

Strategy        USD proceeds    vs. no hedge
No hedge        $2,413,620      n/a
Forward         $2,575,100      +$161,480
Money market    $2,429,733      +$16,113
Put (at floor)  $2,369,994      -$43,626

Sensitivity (spot at settlement)

S_T change  S_T     No hedge    Forward     Money market  Put
-5%         1.0422  $2,292,939  $2,575,100  $2,429,733    $2,369,994
-3%         1.0642  $2,341,211  $2,575,100  $2,429,733    $2,369,994
-1%         1.0861  $2,389,484  $2,575,100  $2,429,733    $2,369,994
0%          1.0971  $2,413,620  $2,575,100  $2,429,733    $2,369,994
+1%         1.1081  $2,437,756  $2,575,100  $2,429,733    $2,394,130
+3%         1.1300  $2,486,029  $2,575,100  $2,429,733    $2,442,403
+5%         1.1520  $2,534,301  $2,575,100  $2,429,733    $2,490,675

The -4%, -2%, +2% and +4% rows follow the same pattern, and the forward is best in all 11 rows.

Key breakpoints

Forward vs. no hedge: the forward only loses to doing nothing if the euro rises above 1.1705, which is 6.7% above spot and outside the grid.
Put vs. money market: the put only wins if spot at settlement rises above about 1.1243, which is 2.5% above spot.
Put vs. forward: the put only wins above about 1.1903, which is 8.5% above spot and outside the grid.
Downside protection: the put floor is $2,369,994, which is $43,626 below today's value. The forward and money market floors are higher.

Payable mirror (if the firm owed the euros)

Forward: -$2,575,100
Money market: -$2,429,733
Call cap: -$2,480,183
No hedge: -$2,413,620 at the base case

For a payable the forward is the worst choice here, because the above-parity quote makes the firm pay more.

Recommendation: forward hedge, conditional on the quote being firm

The forward wins at every grid point. It locks in $2,575,100. That is $145,367 more than the $2,429,733 a money-market hedge can replicate, and the quote sits 6.0% above parity.
The put is dominated. It costs about $43.6K for upside that only pays off if the euro rises more than 2.5% (versus money market) or 8.5% (versus the forward).
The quote is the weak link. A forward priced this far above parity usually means a stale or non-executable quote. Before recommending it to the CFO, confirm with the bank (your instructor) that 1.1705 is firm at today's spot. If it holds, execute it. The mispricing is worth about $145K.
Fallback: if the bank requotes near parity (about 1.104), the forward and money market converge at roughly $2.43M. Either is then the right choice, with the money-market hedge as a self-funded alternative.
When the put would make sense: only if management has a strong view that the euro will rally more than 8.5% and accepts a $43.6K insurance cost for it. The put premium also needs re-pricing, since it was set when spot was 1.1204.
```
