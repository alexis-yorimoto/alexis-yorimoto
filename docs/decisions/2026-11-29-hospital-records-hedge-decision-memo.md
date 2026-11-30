# Decision Memo: Hedging the EUR 2.2M Austrian Hospital Receivable

**To:** CFO / Director of Treasury
**From:** Alexis Yorimoto, Treasury Analyst
**Date:** 2026-11-29
**Market data as of:** 2026-11-20 close (see Stage 4 market-data memo)
**Recommendation in one line:** Hedge the full EUR 2,200,000 with the **forward**, but only after the bank confirms its 1.1705 quote is firm. Today that quote is 6.7% above spot and about $145,000 above what interest parity supports.

---

## A. Exposure summary

We will receive EUR 2,200,000 in 182 days. At spot 1.0971 that is worth **$2,413,620** today. Every 5% fall in the euro removes about **$120,700** of USD proceeds, and a 10% fall removes about **$241,400**. That loss comes straight out of profit.

## B. Hedge outcomes

All figures are USD proceeds at settlement. Spot is 1.0971. The grid runs ±5%, which is 1.0422 to 1.1520.

| Strategy | EUR −5% | Spot unchanged | EUR +5% |
| --- | --- | --- | --- |
| No hedge | $2,292,939 | $2,413,620 | $2,534,301 |
| Forward (1.1705) | $2,575,100 | $2,575,100 | $2,575,100 |
| Money market | $2,429,733 | $2,429,733 | $2,429,733 |
| Put (net of $43,626 FV premium) | $2,369,994 | $2,369,994 | $2,490,675 |

- **Forward:** it is the best strategy at all 11 grid points. It beats no hedge by $161,480 at today's spot and still wins by $40,799 if the euro rises 5%. The euro would have to rise **6.7%** (to 1.1705) before no hedge catches it.
- **Money market:** it gives a certain $2,429,733, only $16,113 above today's unhedged value. This is the most we can lock in without relying on the bank's quote.
- **Put:** it guarantees a floor of **$2,369,994**. The premium cost makes the put worse than no hedge by $43,626 unless the euro moves up sharply. It overtakes the money-market hedge if the euro settles above **1.1243** (2.5% above spot), and the forward only above **1.1903** (8.5% above spot, outside the tested grid).
- **No hedge:** it has full upside and downside, with a $120,700 swing for each 5% move.

## C. Sensitivity interpretation

- **If the euro depreciates:** the forward and money market are unaffected. The put floors the loss at $43,626 below today's spot value. Unhedged, the firm absorbs the whole loss.
- **If the euro appreciates:** the forward and money market do not participate. At +5% the put retains $2,490,675 and gives up $84,425 against the forward. The forward still beats no hedge at +5% because the quote is so favorable.
- **Cost and flexibility:** the forward and money market cost nothing upfront and offer certainty but no flexibility. The put costs $42,680 today and is the only strategy that keeps upside. The price of that upside is high here, because the forward already outperforms the put across every tested scenario.

## D. Recommendation

**Execute a full-notional forward at 1.1705, locking in $2,575,100, subject to the bank confirming the quote.**

**Parity check.** The bank's quote and our CIP-implied forward do not agree.

| | Rate (USD/EUR) | USD on EUR 2.2M |
| --- | --- | --- |
| Bank quote | 1.1705 | $2,575,100 |
| CIP-implied forward | 1.10442 | $2,429,733 |
| **Gap** | **0.06608** | **$145,367** |

The CIP forward uses 6-month Term SOFR (4.3838%) and 6-month Euribor (3.043%), both ACT/360. That rate gap supports a forward only about 0.7% above spot, but the quote sits 6.7% above spot.

**Explanation.** Bid-ask spreads and counterparty charges would explain tens of basis points, not 6%. The likeliest explanation is that the quote is **stale**: the scenario's quote sheet was set when spot was 1.1204, and spot has since fallen 2.1% while the quote did not move. Even at the original spot the quote was about $96,000 above parity. A live dealer would not normally offer a forward this far from parity, so I treat it as unconfirmed.

**Does it change the recommendation?** It does not change which strategy I recommend, but it does change the conditions. If the quote is firm, the forward is a $145,000 improvement over what we could replicate ourselves, and we should take it immediately. If a requote lands near 1.1044, the forward is worth only about $16,000 more than no hedge, the same as the money market, and the decision should be revisited. In that case I would still hedge for budget certainty, and the put becomes a reasonable alternative if the board wants upside, since it then beats the money-market hedge once the euro rises more than 2.5%.

## E. Executive justification

- **Cash-flow stability and budget certainty:** the forward fixes the USD receipt at a known figure and removes the $120,700-per-5% swing.
- **Liquidity:** the forward needs no upfront cash. The money market requires borrowing about EUR 2.17M and converting it today. The put requires $42,680 in cash now.
- **Optionality:** we give up upside above 1.1705. The euro would need to rise more than 6.7% in six months, and the put would need a rise above 8.5%, before that upside is worth anything against the forward.
- **Premium cost:** the forward has none. The put's cost ($43,626 at settlement) is 1.8% of notional.
- **Assumption on risk posture:** I assume the firm prioritizes protecting profit over capturing euro upside, which is the stated objective in our model specification. If the board expects a euro rally and wants to participate, the put is the alternative.

**Limitations:** this analysis assumes a static, full-notional hedge, no credit or counterparty risk, and no transaction costs. Option premiums are the scenario's original figures, not re-priced at the new spot, so the put's cost is indicative only.

**Next steps:** (1) ask the bank for a firm requote on the 182-day forward; (2) if it is confirmed, execute; (3) if it moves toward 1.1044, revisit the strategy choice using the sensitivity table above.
