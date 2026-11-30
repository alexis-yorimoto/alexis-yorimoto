# Prompt Log

## 2026-10-09
- **What I asked:** Requested initial setup for portfolio repository `firstname-lastname` with standard directory skeleton, baseline `AGENTS.md` tailored to my resume, `CLAUDE.md`, `.gitignore`, `RESUME.md`, and first log entry.
- **What you produced:** Generated full repository layout, `.gitignore`, canonical rule pointers, tailored `AGENTS.md`, `RESUME.md`, and initial `prompt-log.md` entry.
- **What was wrong and how it was caught:** N/A (initial repository setup session created directly from specification).

## 2026-11-12
**Tool:** Claude (claude.ai)

- **What I asked:** I pasted the Stage 2 feedback and the link to my spec, and asked Claude to help me fix each gap. First I asked Claude to open my current spec. Then I asked for help identifying where the changes needed to be made. I then gave Claude the scenario 36 call quote (strike at spot, premium USD 0.0296 per EUR) to fill the placeholders.
- **What you produced:** A plan in the feedback's order: move the spec, add the integrity rules, create the README, add a Stage 4 source column, add the call, add the tab architecture, and run a review. A revised `spec.md` (version 0.2). Call figures from the quote: premium $65,120, future value about $66,496, and a call cap of about −$2,531,376.
- **What was wrong and how it was caught:** The call figures were left as placeholders** because the quote was not in the files I had shared, and Claude did not guess them. After I supplied the quote, Claude ran the arithmetic to check the call figures (DF_USD = 1.02113, premium future value $66,496.13, cap −$2,531,376.13) and searched the files to confirm no placeholders were left.

## 2026-11-13
**Tool:** Claude (claude.ai)

- **What I asked:** "Build the workbook it specifies. Every requirement in the spec's build contract is binding: all ten named ranges, formulas only (no pasted values), cover page, Legend/Key tab with the color convention, all three hedge families, the ±5% sensitivity table with chart, and the validation checks computed in the workbook. Give me the result as a downloadable .xlsx file... If anything in the spec is ambiguous, ask me questions before you build." "Download and check the format... Open it and audit... Iterate... Upload... Add the audit note and prompt log." (the audit and submission instructions)
- **What you produced:** A nine-tab workbook (Cover, Legend, Inputs, Forward, MoneyMarket, Options, Sensitivity, Checks, Notes), with 53 named ranges, 497 formulas, an 11-row sensitivity grid with a line chart, and a Checks tab computed in the workbook.
- **What was wrong:** N/A
 
## 2026-11-21
**Tool:** Claude (claude.ai)

- **What I asked:** I gave Claude the Stage 4 instructions, my spec, `model.xlsx`, and my Stage 3 audit note, and asked for everything needed for Stage 4: live market data with sources, the populated workbook, and the market-data memo.
- **What you produced:** Live 2026-11-20 inputs (EURUSD close 1.0971, 6-month CME Term SOFR 4.3838%, 6-month Euribor 3.043%) with sources, a populated `model.xlsx` (inputs changed only in the named-range cells, plus provenance text), a market-data memo with a CIP-forward comparison, and this log entry.
- **What was wrong and how it was caught:** Yahoo returned the inverse pair `EUR=X` (0.9116), not `EURUSD=X`. This was caught by inverting the quote and cross-checking four other sources. Euribor for 11-20 was not posted, so 11-19 was used and noted in the memo. No published 182-day forward was found, so the outside-reference check stays pending. The `CHK_*` checkpoints on Inputs are stale at live inputs, and I left them unchanged because they are documentation only.

## 2026-11-29
**Tool:** Claude (claude.ai)

- **What I asked:** Documents provided: only spec v0.2 and the Stage 4 market-data memo; compute all hedge outcomes and recommend a strategy.
- **What you produced:** Derived values: accumulation factors of 1.022163 (USD) and 1.015384 (EUR), a put premium future value of $43,626, a call premium future value of $66,563, and a parity forward of 1.10442 against the 1.1705 quote.Base-case results (receivable) matching my memo: no hedge $2,413,620, forward $2,575,100, money market $2,429,733, put floor $2,369,994. A sensitivity table for seven of the eleven grid points (−5%, −3%, −1%, 0%, +1%, +3%, +5%), with the remaining four described as following the same pattern. Break-evens: forward vs. no hedge at 1.1705, put vs. money market at about 1.1243, put vs. forward at about 1.1903. The payable mirror: forward −$2,575,100, money market −$2,429,733, call cap −$2,480,183. A recommendation for the forward, conditional on the bank confirming that the quote is firm, with a fallback to the money market if a requote lands near 1.104.
- **What was wrong:** N/A
