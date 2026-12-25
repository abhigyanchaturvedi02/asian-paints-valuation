# Valuing Asian Paints

A discounted cash flow (DCF) and peer valuation of Asian Paints Ltd. (NSE: ASIANPAINT), built in Excel with live formulas, plus a one-page case study.

**The finding:** on analysts' consensus revenue to FY30 and an 18.5% operating margin, the business is worth about ₹968 a share against a market price of ₹2,470 (24 Dec 2026). Even at a 9.4% discount rate and 6.5% long-run growth, the model gets to ₹1,674. The price assumes faster growth for longer than the forecasts do, or a lower required return.

- [Read the case study](https://abhigyanchaturvedi.vercel.app/asian-paints/) ([`index.html`](index.html))
- [`asian-paints-valuation.xlsx`](asian-paints-valuation.xlsx): the model

## What is in the workbook

| Sheet | What it does |
| --- | --- |
| Read me | The method in plain words, sources, colour legend |
| Summary | Every method side by side against the share price |
| Inputs | All assumptions, each with its source or reason; scenario switch in `C30` |
| DCF | 10-year free cash flow forecast (FY27 to FY36), terminal value, bridge to one share |
| Scenarios | Bear, base and bull run side by side |
| Sensitivity | Value per share across WACC and long-run growth |
| Peers | P/E and EV/EBITDA against Berger Paints, Kansai Nerolac and Indigo Paints |
| Historical | FY22 to FY26 accounts and ratios |

Blue cells are inputs; everything else is a formula. Two check cells confirm that the scenario sheet and the sensitivity table agree with the DCF sheet.

## Modelling choices

- **Operating EBITDA, not reported EBITDA.** The data provider's EBITDA includes treasury income. The model uses operating EBITDA (18.8% of revenue in FY26, from the audited filing) and adds cash and investments separately, so that income isn't counted twice.
- **Consensus first, then a fade.** FY27 to FY30 revenue is the analyst mean (low and high for the bear and bull cases). After FY30 growth falls in a straight line to 5.5%.
- **Growth costs money.** Capital spending runs above depreciation and working capital grows with sales.
- **Valued on 25 Dec 2026.** Each year is discounted from that date, and dividends paid since the 31 March 2026 balance sheet are taken off.

Not modelled: segment forecasts, lease accounting, share-based pay, mid-year discounting.

## Data

Financial statements, prices, beta, consensus estimates and peer multiples from [Bigdata.com](https://bigdata.com), read 25 Dec 2026. FY26 audited and H1 FY27 figures from the company's results filing of 29 Oct 2026. India 10-year yield from BusinessLine, 20 Dec 2026.

## Licence

MIT. An educational exercise, not investment advice.
