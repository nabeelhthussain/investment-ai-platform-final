# Phase 4: Financial Model — Sable Offshore Corp (SOC)
**Extraction method:** SEC EDGAR XBRL Company Facts API  
**Currency:** USD millions  
**Generated:** May 25, 2026

> ⚠️ **All figures require analyst verification before use in a financial model.**
> Source traces are provided for every figure. Review flagged items before proceeding.

## ⚑ Review Flags

| Field | Issue | Severity | Action |
|---|---|---|---|
| income_statement.revenue | Zero revenue confirmed — pre-revenue company | **INFO** | Expected for SOC — no action needed |

## Income Statement (USD millions)

|                                     |         2025 |         2024 |         2023 |            — |
|-------------------------------------|--------------|--------------|--------------|--------------|
| Revenue                             |          0.0 |          0.0 |          0.0 |            — |
| Gross Profit                        |            — |            — |            — |            — |
| Operating Income (EBIT)             |       -408.3 |       -326.8 |        -94.5 |         -6.2 |
| EBITDA                              |            — |            — |            — |            — |
| D&A                                 |            — |            — |            — |            — |
| Interest Expense                    |            — |            — |            — |            — |
| Net Income                          |       -410.2 |       -617.3 |        -93.7 |         -2.6 |

## Balance Sheet (USD millions)

|                                     |         2025 |         2024 |         2023 |            — |
|-------------------------------------|--------------|--------------|--------------|--------------|
| Cash & Equivalents                  |         52.2 |         97.7 |         41.6 |        247.1 |
| Current Assets                      |         85.0 |        135.7 |         78.0 |        308.2 |
| Total Assets                        |      1,729.9 |      1,740.8 |      1,649.6 |      1,772.0 |
| Current Liabilities                 |      1,077.8 |      1,023.4 |      1,061.7 |      1,062.4 |
| Long-Term Debt                      |          0.0 |          0.0 |          0.0 |        854.6 |
| Total Liabilities                   |      1,308.0 |      1,206.5 |      1,301.6 |      1,326.4 |
| Stockholders' Equity                |        421.9 |        534.3 |        348.1 |        445.6 |
| Accumulated Deficit                 |     -1,305.5 |     -1,108.5 |     -1,046.3 |       -935.9 |

## Cash Flow Statement (USD millions)

|                                     |         2025 |         2024 |         2023 |            — |
|-------------------------------------|--------------|--------------|--------------|--------------|
| Operating Cash Flow                 |       -351.7 |       -163.0 |        -70.1 |         -1.7 |
| Capital Expenditures                |            — |            — |            — |            — |
| Investing Cash Flow                 |       -417.6 |       -276.2 |          0.0 |          0.8 |
| Financing Cash Flow                 |        531.2 |        721.7 |         70.1 |          0.7 |

## Derived Metrics

| Metric | Value | Formula |
|---|---|---|
| Net Debt |        -52.2 | total_debt - cash |

## XBRL Source Concepts

*Each field maps to a specific XBRL concept tag in the filing — full audit trail.*

**Income Statement:**
- `revenue` ← `RevenueFromContractWithCustomerExcludingAssessedTax`
- `operating_expenses` ← `OperatingExpenses`
- `ebitda_proxy` ← `OperatingIncomeLoss`
- `operating_income` ← `OperatingIncomeLoss`
- `net_income` ← `NetIncomeLoss`
**Balance Sheet:**
- `total_assets` ← `Assets`
- `current_assets` ← `AssetsCurrent`
- `cash` ← `CashAndCashEquivalentsAtCarryingValue`
- `total_liabilities` ← `Liabilities`
- `current_liabilities` ← `LiabilitiesCurrent`
- `long_term_debt` ← `LongTermDebt`
- `total_debt` ← `LongTermDebt`
- `stockholders_equity` ← `StockholdersEquity`
- `retained_earnings` ← `RetainedEarningsAccumulatedDeficit`
- `accumulated_deficit` ← `RetainedEarningsAccumulatedDeficit`
**Cash Flow:**
- `operating_cf` ← `NetCashProvidedByUsedInOperatingActivities`
- `investing_cf` ← `NetCashProvidedByUsedInInvestingActivities`
- `financing_cf` ← `NetCashProvidedByUsedInFinancingActivities`

## Validation Results

- ✓ Balance sheet balances (within 1% tolerance)

---
*Financial model extraction generated 2026-05-25 11:00 UTC*  
*All figures must be verified against source filings before use in investment models.*