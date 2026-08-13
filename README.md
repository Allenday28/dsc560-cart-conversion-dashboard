# Cart Conversion & Recovery Dashboard

An Excel decision-support dashboard that shows e-commerce sales managers **where shoppers leave the cart funnel**, **how much revenue an abandoned-cart email flow recovers**, and **what to recommend next** — built as the capstone deliverable for DSC/560 Data Visualization (M.S. program).

> **Illustrative sample data.** Every figure in this repository is fabricated for coursework and demonstration. Nothing here represents actual results for the retail client, Convert-Via, or Klaviyo. No client data, customer-level data, or proprietary metrics are included.

![Executive dashboard](images/dashboard-preview.png)

---

## The problem

A merchandising client sees strong traffic but flat orders. The account team can see *that* revenue is being lost, but not *where* — and without that, any recommendation is a guess. Four questions drive the tool:

1. Where do customers exit the path from session → product view → cart → checkout → order?
2. Are checkout conversion and cart abandonment improving or declining versus the prior four weeks?
3. How many orders and how much revenue does the abandoned-cart flow recover, and what share of total revenue is that?
4. Which change should be recommended first, and what evidence supports it?

## Who it's for

| Audience | What they use it for |
|---|---|
| **Sales managers / account leads** (primary) | Build a defensible client story: problem → evidence → action → owner |
| **Lifecycle marketing & CRM** | Prioritize flow tests; check suppression and eligibility logic |
| **E-commerce analysts** | Validate metric definitions, reconcile totals, audit formulas |
| **Client stakeholders** | Judge revenue opportunity and decide whether to test or scale |

## What's in the workbook

Five worksheets, deliberately separated so source values stay auditable while the presentation surface stays clean:

| Sheet | Role |
|---|---|
| **Executive Dashboard** | 8 KPI cards, funnel table + chart, two trend charts, sales-manager talk track |
| **Analysis** | Every rate, comparison, target, and status flag — all visible formulas |
| **Source Data** | The yellow input area; the only place you paste new numbers |
| **Read Me** | Purpose, step-by-step workflow, metric definitions, cautions |
| **References** | Sources used, plus a data-governance checklist |

<details>
<summary><b>Analysis sheet — formula layer and KPI summary</b></summary>

![Analysis sheet](images/analysis-preview.png)
</details>

<details>
<summary><b>Source Data sheet — the editable input area</b></summary>

![Source data sheet](images/source-data-preview.png)
</details>

---

## How to use it

1. **Read Me** — confirm definitions, cautions, and the illustrative-data status.
2. **Source Data** — replace only the yellow weekly inputs (rows 7–18) with authorized aggregate exports. Keep dates as dates, numbers as numbers, and the column order unchanged.
3. **Analysis** — review the recalculated rates, current-vs-prior four-week change, editable targets, and `On track` / `Watch` flags. Investigate exceptions before presenting.
4. **Executive Dashboard** — present KPI cards, funnel, trends, recovered revenue, and talk track in problem → evidence → action order.
5. **Quality check** — reconcile totals against source systems and confirm timezone, attribution window, event sync, purchaser suppression, refunds, permissions, and compliance before sharing externally.

Nothing outside the yellow input area needs to be edited. Targets on the **Analysis** sheet (column E) are editable assumptions, not benchmarks — set them with the client.

### Metric definitions

| Metric | Formula |
|---|---|
| Checkout conversion | Placed Orders ÷ Started Checkout |
| Cart abandonment | 1 − (Placed Orders ÷ Added to Cart) |
| Site conversion | Placed Orders ÷ Site Sessions |
| Flow placed-order rate | Recovered Orders ÷ Flow Recipients *(prototype proxy — align to the approved attribution definition)* |
| Recovered revenue share | Recovered Revenue ÷ Total Revenue |

### Worked example (sample figures)

- **Locate the leak.** 26,750 carts produce 10,935 orders → **59.1% abandonment**. The largest single drop-off is product view → add to cart (82.8%), but the cart-to-order gap is where recoverable revenue sits.
- **Check direction.** Checkout conversion is **66.4%** this period vs **64.1%** prior. Before claiming credit, verify reconciliation and test design — a rising trend is not proof of causation.
- **Size the opportunity.** Recovered revenue is **$41,775**, or **3.2%** of total revenue. Always state the attribution window alongside this number.
- **Recommend.** Priority 1 in the talk track is measurement integrity (validate `Started Checkout` / `Placed Order` sync and purchaser suppression) — fix the instrumentation before proposing message changes.

---

## Repository contents

```
workbook/  DSC560-Cart-Conversion-Dashboard.xlsx   the dashboard (open in Excel)
docs/      DSC560-Design-Brief-and-Instruction-Manual.docx   submitted design brief + 1-page manual
           design-brief.md, instruction-manual.md            same content, readable on GitHub
data/      weekly-source-data-illustrative.csv               the sample inputs as flat CSV
images/    rendered previews of each worksheet
```

**Requirements:** Microsoft Excel (2016 or later). The workbook uses only native formulas, conditional formatting, and charts — no macros, no add-ins, no external data connections.

## Design notes

- **Audience-first layout.** The few numbers needed for a decision sit at the top; supporting detail stays one sheet away rather than crowding the view (CDC, n.d.).
- **Auditability over convenience.** Inputs, calculations, and presentation live on separate sheets so any figure on the dashboard can be traced back to a cell someone typed.
- **Accessibility.** Descriptive chart titles, explicit units, strong contrast, and named worksheets (Microsoft, n.d.).
- **Honest framing.** The sample-data banner stays visible until every value is replaced and validated, and the talk track leads with measurement integrity rather than an unsupported promise.

## References

- Centers for Disease Control and Prevention. (n.d.). *Strategies for effective reporting and data communication for evaluators.* https://stacks.cdc.gov/view/cdc/136940/cdc_136940_DS1.pdf
- Klaviyo. (2025, September 29). *Getting started with analytics or overview dashboards.* https://help.klaviyo.com/hc/en-us/articles/4708299478427
- Klaviyo. (2026, January 27). *Getting started with reporting.* https://help.klaviyo.com/hc/en-us/articles/360047399472
- Klaviyo. (2026, March 30). *How to create an abandoned cart flow.* https://help.klaviyo.com/hc/en-us/articles/115002779411
- Microsoft. (n.d.). *Accessibility best practices with Excel spreadsheets.* https://support.microsoft.com/en-us/accessibility/excel/accessibility-best-practices-with-excel-spreadsheets

---

**Allen Day** · DSC/560 Data Visualization · M.S. coursework
