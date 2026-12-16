# Global Health Supply Chain Data Audit

**Freight economics · Procurement visibility · MySQL / Python**

Can a distribution route appear more expensive simply because of the way cost is aggregated? Using 10,324 USAID/PEPFAR shipment records, this study investigates that question alongside a structural gap in purchase-order date coverage.

![Analytical summary: blended freight costs and data completeness](assets/freight-overview.svg)

*Static analytical exhibit based on the documented results; not a live dashboard.*

## Findings

- **$2.53/kg vs $4.55/kg:** observed blended freight cost for RDC and Direct Drop respectively (44% lower for RDC).
- **5,404 RDC records:** every record had the structured PO-date placeholder `N/A - From RDC`. This is a documentation gap in this dataset, not proof that procurement records were lost.
- The unweighted average of individual cost/kg ratios initially suggested RDC was 54% more expensive. Dividing total freight cost by total weight reversed the comparison.

These findings support further investigation into route choice and traceability, not a causal recommendation to switch routes. Shipment size, mode, destination and product mix are not controlled.

## Analytical workflow

![Raw MySQL table to audit, Python cleaning, clean table and SQL comparison](assets/workflow.svg)

| Phase | Work | Evidence |
|---|---|---|
| 01 — Audit | Preserve raw text; classify missing and placeholder values | [SQL audit](MySQL/01_Data_Quality_Audit.sql) · [Findings](Documentation/Phase1_findings.md) |
| 02 — Clean | Convert numeric and date fields; retain status categories; reconcile counts | [Python script](Python/02_Clean_Shipments.py) · [Findings](Documentation/Phase2_findings.md) |
| 03 — Analyse | Compare routes; inspect outliers; use volume-weighted cost | [SQL analysis](MySQL/03_Data_RDC_tradeoff.sql) · [Findings](Documentation/Phase3_findings.md) |

## Reproduce locally

1. Obtain the [USAID Supply Chain Shipment Pricing Dataset](https://data.usaid.gov/HIV-AIDS/Supply-Chain-Shipment-Pricing-Dataset/a3rc-nmf6) (CC-BY). Create a MySQL database named `scms_data` and import the source CSV into `raw_shipments`, preserving original column names and values as text.
2. Install dependencies: `python -m pip install -r requirements.txt`.
3. Set `MYSQL_PASSWORD` in your shell using your own local password. Optional variables: `MYSQL_HOST` (localhost), `MYSQL_USER` (root), `MYSQL_DATABASE` (scms_data). Do not commit credentials.
4. Run the Phase 1 SQL in MySQL, then `python Python/02_Clean_Shipments.py` from the repository root. This exports `shipments_clean.csv` and replaces the derived `clean_shipments` table, leaving `raw_shipments` intact.
5. Run Phase 3 SQL against the cleaned database and compare results with the documented findings.

## Interpretation

The source cautions against precise conclusions for narrow product or country subsets. The analysis focuses on aggregate patterns. The documented route comparison includes 3,193 RDC and 2,982 Direct Drop records with usable freight and weight. It does not establish a causal cost saving.

Author: Dayanand P C
