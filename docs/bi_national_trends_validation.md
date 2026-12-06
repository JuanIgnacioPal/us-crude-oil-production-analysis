# 📊 National Production and Growth Dashboard Validation

> **Phase 6 · D1A–D1B** — Two linked national trend pages completed; final adjustments and verification confirmed by the report author.

**Checkpoint date:** 6 December 2026  
**Data coverage:** January 2010–July 2026  
**National series:** `MCRFPUS2`  
**Tools:** Power BI, DAX and independent Python recalculation.

## Dashboard Scope

| View | Purpose |
|---|---|
| D1A — National production | Examine monthly average daily production and changes in its level |
| D1B — National growth | Examine year-over-year growth and contraction over time |

The views are connected by navigation buttons. Separating the charts provides more space for historical detail and tooltips while retaining a consistent set of headline cards.

The reporting-month selector controls the cards. Historical charts retain their time series, with chart zoom available for closer inspection. The national context is fixed to the United States.

## Numerical Checkpoints

| Headline indicator | June 2026 | July 2026 |
|---|---:|---:|
| U.S. monthly production (kbpd) | 13,844 | 13,948 |
| MoM change (kbpd) | +33 | +104 |
| YoY growth (%) | 1.38% | 1.63% |
| YTD YoY growth (%) | 2.04% | 1.98% |

**kbpd** means thousand barrels per day. Production values are monthly average daily rates, not monthly volumes. YTD growth compares day-weighted averages covering the same calendar months in both years.

<details>
<summary><strong>Interaction checks and evidence</strong></summary>

| Check | Evidence |
|---|---|
| Navigation between the production and growth views | Both directions observed in the submitted recording |
| June 2026 headline values | Visible in the recording and matched by independent CSV recalculation |
| Growth-chart zoom and tooltips | Observed in the submitted recording |
| July 2026 numerical reference | Independently recalculated; consistent with the earlier KPI validation checkpoints |
| Final labels, tooltip context, chart presentation and month synchronization | Final changes and verification confirmed by the report author after review |

The recording reviewed on 6 December preceded the final adjustments. Those final adjustments are supported by the author's subsequent confirmation, not by a second independent recording review or fresh PBIX execution. Numerical checks were independently recalculated from the repository CSV. No new MySQL execution is claimed by this checkpoint.

The underlying CSV used for recalculation was taken from repository revision `559b302798a1583ed271c43c6c93a6ff9ad60d34`.

</details>

## Reporting Result

July 2026 production was **13,948 kbpd**, up **104 kbpd month over month** and **224 kbpd year over year**. The January–July weighted average was **13,760.132 kbpd**, **1.98%** above the comparable 2025 period.

These views describe production levels and changes. The dataset alone does not establish the causes of individual increases or declines.

## Checkpoint Outcome

The national production and growth dashboard block is complete based on the reviewed evidence and the author's final verification. **Phase 6 remains in progress**: the production concentration and growth contribution dashboards are subsequent blocks.

## Related Files

- [Power BI report](../powerbi/us_crude_oil_production.pbix)
- [DAX KPI validation](bi_kpi_validation.md)
- [KPI catalog](kpi_catalog.md)
- [SQL KPI validation](sql_kpi_validation.md)
- [Production data](../data/processed/production_monthly.csv)
- [Production page preview](../images/d1a_national_production.png)
- [Growth page preview](../images/d1b_national_growth.png)
