# Data Visualization Design Brief

### Cart Conversion & Klaviyo Recovery Dashboard
*Convert-Via scenario for a retail client sales recommendation*
*Course: DSC/560 — Data Visualization*

| | |
|---|---|
| **Primary audience** | Sales managers, account leadership, lifecycle marketing, and retail client stakeholders |
| **Data status** | Illustrative sample data; not actual company performance |

## Scenario

Based on prior professional experience at Convert-Via, this prototype models the task of diagnosing e-commerce cart leakage, using Klaviyo data to quantify recovery, and preparing sales managers to present a responsible recommendation to the retail client. Proprietary results were not provided, so every figure in the workbook is explicitly labeled illustrative.

## Questions and problems to resolve

- Where do customers leave the path from site session to product view, cart, checkout, and placed order?
- Are checkout conversion and cart abandonment improving or declining compared with the prior four weeks?
- How many orders and how much revenue are associated with the abandoned-cart flow, and what share of total revenue do they represent?
- Which operational or messaging change should sales managers recommend first, and what evidence supports that choice?

## Audience, workflow, and use cases

The primary users are Convert-Via sales managers and account leaders who need an executive story. Secondary users are lifecycle marketers and e-commerce analysts who validate the metrics, and retail client stakeholders who decide whether to test or expand the approach.

The workflow is: export approved aggregate data → replace the workbook's sample inputs → review formulas and current-versus-prior comparisons → identify the largest leak → present a recommendation with an owner and a measurement plan. Klaviyo's reporting guidance supports examining flow performance and trends, while its overview dashboards emphasize conversion, prior-period comparison, and funnel drop-off (Klaviyo, 2025, 2026b).

## Information needed and why

| Source | Fields | Decision supported |
|---|---|---|
| Storefront analytics | Sessions, product views, added-to-cart, started checkout, orders, total revenue | Locate funnel leakage and calculate conversion, abandonment, and average order value |
| Klaviyo | Recipients, delivered, opens, clicks, attributed/recovered orders and revenue | Evaluate flow reach, engagement, placed-order rate, and recovery contribution |
| Governance context | Date range, timezone, currency, attribution window, exclusions, refunds/cancellations | Make the comparison valid and prevent misleading claims |

## Who is impacted and how

Sales managers gain a defensible story; marketing operators receive prioritized tests and tracking checks; e-commerce leaders can judge revenue opportunity and customer friction; customers may receive more relevant, better-timed reminders; and retail client decision-makers receive a concise, auditable recommendation. The dashboard uses clear titles, strong contrast, explicit units, and named worksheets because accessible chart labels and navigation reduce interpretation barriers (Microsoft, n.d.).

## Design and development choices

The editable Excel file separates **Source Data**, **Analysis**, **Executive Dashboard**, **Read Me**, and **References**. Yellow cells identify replaceable sample inputs; visible formulas calculate conversion, abandonment, recovery, current-versus-prior changes, targets, and status. Eight KPI cards support rapid scanning, a funnel table and chart reveal drop-off, two time-series charts show direction, and the talk-track table connects each signal to an action, an owner, and a client message. This structure keeps source values auditable while giving sales managers a concise presentation surface.

## Expected use cases

- **Weekly performance review.** Detect a change in checkout conversion, abandonment, or recovery and assign follow-up analysis.
- **Sales recommendation.** Show the retail client the size and location of the opportunity, then propose a measured Klaviyo test rather than an unsupported promise.
- **Post-test readout.** Replace the sample inputs with approved results, compare periods, and decide whether to refine, scale, or stop the intervention.

Klaviyo recommends validating `Started Checkout` and `Placed Order` behavior and filtering purchasers from abandoned-cart flows; these checks are included because reporting quality depends on correct event sync and eligibility logic (Klaviyo, 2026a). Audience-first design also means emphasizing the few findings needed for a decision and keeping supporting detail available without crowding the main view (CDC, n.d.).

## Submission note

The accompanying editable Excel workbook includes five named worksheets: Executive Dashboard, Analysis, Source Data, Read Me, and References. The values are plausible fabricated examples created solely to demonstrate dashboard operation. They are not claims about the retail client, Convert-Via, or Klaviyo results.

---

## References

Centers for Disease Control and Prevention. (n.d.). *Strategies for effective reporting and data communication for evaluators.* https://stacks.cdc.gov/view/cdc/136940/cdc_136940_DS1.pdf

Klaviyo. (2025, September 29). *Getting started with analytics or overview dashboards.* https://help.klaviyo.com/hc/en-us/articles/4708299478427

Klaviyo. (2026a, March 30). *How to create an abandoned cart flow.* https://help.klaviyo.com/hc/en-us/articles/115002779411

Klaviyo. (2026b, January 27). *Getting started with reporting.* https://help.klaviyo.com/hc/en-us/articles/360047399472

Microsoft. (n.d.). *Accessibility best practices with Excel spreadsheets.* https://support.microsoft.com/en-us/accessibility/excel/accessibility-best-practices-with-excel-spreadsheets
