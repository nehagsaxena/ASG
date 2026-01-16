# DAX Measures Confidence Analysis

## Summary

| Confidence Level | Count | Percentage |
|------------------|-------|------------|
| **HIGH** (Direct SQL) | 89 | 53% |
| **MEDIUM** (Careful handling) | 45 | 27% |
| **LOW** (Significant rework) | 34 | 20% |
| **TOTAL** | **168** | 100% |

---

## HIGH CONFIDENCE (89 measures) - Direct SQL Translation

These measures use simple DAX patterns with direct SQL equivalents.

| # | Measure Name | Table | DAX Pattern | SQL Equivalent |
|---|--------------|-------|-------------|----------------|
| 1 | HFB Sales Amount | Sales | `SUM() * [Rate]` | `SUM() * rate` |
| 2 | HFB Sales Quantity | Sales | `SUM()` | `SUM()` |
| 3 | HFB Sales Transactions | Sales | `DISTINCTCOUNT()` | `COUNT(DISTINCT)` |
| 4 | Sales Quantity | Sales | `SUM()` | `SUM()` |
| 5 | Cost Amount | Sales | `SUM() * [Rate]` | `SUM() * rate` |
| 6 | IFB Sales Amount | Sales | `SUM() * [Rate]` | `SUM() * rate` |
| 7 | IFB Sales Quantity | Sales | `SUM()` | `SUM()` |
| 8 | Service Sales Amount | Sales | `SUM() * [Rate]` | `SUM() * rate` |
| 9 | Service Sales Quantity | Sales | `SUM()` | `SUM()` |
| 10 | IFB Sales Transactions | Sales | `DISTINCTCOUNT()` | `COUNT(DISTINCT)` |
| 11 | ASIS Sales Amount | Sales | `SUM() * [Rate]` | `SUM() * rate` |
| 12 | Sales Amount | Sales | `SUM() * [Rate]` | `SUM() * rate` |
| 13 | ITEMS | Sales | `SUM()` | `SUM()` |
| 14 | Average Check | Sales | `DIVIDE()` | `CASE WHEN THEN` |
| 15 | Price Per Item | Sales | `DIVIDE()` | `CASE WHEN THEN` |
| 16 | IFB Visits | Sales | `DISTINCTCOUNT()` | `COUNT(DISTINCT)` |
| 17 | ITEMS Per Transaction | Sales | `DIVIDE()` | `CASE WHEN THEN` |
| 18 | Gross Profit 1 | Sales | `[A] - [B]` | `a - b` |
| 19 | Sales Amount.YoY | Sales | `[A] - [B]` | `a - b` |
| 20 | Sales Amount.YoY% | Sales | `([A]/[B])-1` | `(a/b)-1` |
| 21 | Transactions.YoY | Sales | `[A] - [B]` | `a - b` |
| 22 | Transactions.YoY% | Sales | `([A]/[B])-1` | `(a/b)-1` |
| 23 | ITEMS.YoY | Sales | `[A] - [B]` | `a - b` |
| 24 | ITEMS.YoY% | Sales | `([A]/[B])-1` | `(a/b)-1` |
| 25 | Average Check.YoY | Sales | `[A] - [B]` | `a - b` |
| 26 | Average Check.YoY% | Sales | `([A]/[B])-1` | `(a/b)-1` |
| 27 | Price Per Item.YoY | Sales | `[A] - [B]` | `a - b` |
| 28 | Price Per Item.YoY% | Sales | `([A]/[B])-1` | `(a/b)-1` |
| 29 | Take ups | Sales | `DIVIDE()` | `CASE WHEN THEN` |
| 30 | Take ups.YoY | Sales | `[A] - [B]` | `a - b` |
| 31 | Take ups.YoY% | Sales | `([A]/[B])-1` | `(a/b)-1` |
| 32 | VISITORS | Visits | `SUM()` | `SUM()` |
| 33 | SMALLAND VISITORS | Visits | `SUM()` | `SUM()` |
| 34 | SFM VISITORS | Visits | `SUM()` | `SUM()` |
| 35 | RESTAURANT VISITORS | Visits | `SUM()` | `SUM()` |
| 36 | VISITORS.YT | Visits | `SUM()` | `SUM()` |
| 37 | Budget.YT | Sales Budget | `SUMX() * [Rate]` | `SUM() * rate` |
| 38 | Budget.QTY.YT | Sales Budget | `SUM()` | `SUM()` |
| 39 | Budget.TRAN.YT | Sales Budget | `SUM()` | `SUM()` |
| 40 | IMV TOTAL TTS | Item Movement | `SUMX() * [Rate]` | `SUM() * rate` |
| 41 | IMV TOTAL TTS.YOY | Item Movement | `[A] - [B]` | `a - b` |
| 42 | Transaction.Budget.YT | Transaction Budget | `SUM()` | `SUM()` |
| 43 | Last Refresh | SSIS Config | `1` | `1` |
| 44 | tst SUM | Marketing Campaign | `SUM()` | `SUM()` |
| 45 | LY_Sales_Transactions | LY_Sales | `DISTINCTCOUNT()` | `COUNT(DISTINCT)` |
| 46 | LY_ITEMS | LY_Sales | `SUM()` | `SUM()` |
| 47 | LY_ITEMS Per Transaction | LY_Sales | `DIVIDE()` | `CASE WHEN THEN` |
| 48 | BOD Budget | BOD_Budget | `SUM() * [Rate]` | `SUM() * rate` |
| 49 | BOD Estimate | BOD_Budget | `SUM() * [Rate]` | `SUM() * rate` |
| 50 | Index To BOD Estimate | BOD_Budget | `DIVIDE()` | `CASE WHEN THEN` |
| 51 | Index To BOD Budget | BOD_Budget | `DIVIDE()` | `CASE WHEN THEN` |
| 52 | Payment Amount | Transaction Payment | `SUM()` | `SUM()` |
| 53 | Payment Order Count | Payment | `DISTINCTCOUNT()` | `COUNT(DISTINCT)` |
| 54 | OverStock % | Article Details | `DIVIDE()` | `CASE WHEN THEN` |
| 55 | Delta % | Article Details | `DIVIDE()` | `CASE WHEN THEN` |
| 56 | SL Available Count | Item Availability | `COUNTROWS + FILTER` | `COUNT WHERE` |
| 57 | SL Not Available Count | Item Availability | `COUNTROWS + FILTER` | `COUNT WHERE` |
| 58 | Total Count | Item Availability | `COUNTROWS()` | `COUNT(*)` |
| 59 | SL Available Percentage | Item Availability | `[A] / [B]` | `a / b` |
| 60 | SL Not Available Percentage | Item Availability | `[A] / [B]` | `a / b` |
| 61 | ISA Available Count | Item Availability | `COUNTROWS + FILTER` | `COUNT WHERE` |
| 62 | ISA Not Available Count | Item Availability | `COUNTROWS + FILTER` | `COUNT WHERE` |
| 63 | ISA Available Percentage | Item Availability | `[A] / [B]` | `a / b` |
| 64 | ISA Not Available Percentage | Item Availability | `[A] / [B]` | `a / b` |
| 65 | OSA Available Count | Item Availability | `COUNTROWS + FILTER` | `COUNT WHERE` |
| 66 | OSA Not Available Count | Item Availability | `COUNTROWS + FILTER` | `COUNT WHERE` |
| 67 | OSA Available Percentage | Item Availability | `[A] / [B]` | `a / b` |
| 68 | Total accuracy % | Item Period Sales | `DIVIDE()` | `CASE WHEN THEN` |
| 69 | Count_Of_Order | Daily Out Of Stock | `DISTINCTCOUNT()` | `COUNT(DISTINCT)` |
| 70 | Sum of Cart Value | Daily Out Of Stock | `SUM()` | `SUM()` |
| 71 | Sum of Available Cart Value | Daily Out Of Stock | `SUM()` | `SUM()` |
| 72 | Out Of Stock % | Daily Out Of Stock | Simple division | `a / b * 100` |
| 73 | Online Available Count | Item Online Availability | `COUNTROWS + FILTER` | `COUNT WHERE` |
| 74 | Online Not Available Count | Item Online Availability | `COUNTROWS + FILTER` | `COUNT WHERE` |
| 75 | Online Total Count | Item Online Availability | `COUNTROWS()` | `COUNT(*)` |
| 76 | Online Available Percentage | Item Online Availability | `[A] / [B]` | `a / b` |
| 77 | Online Not Available Percentage | Item Online Availability | `[A] / [B]` | `a / b` |
| 78 | Total Check Count | Out Of Stock | `SUM()` | `SUM()` |
| 79 | Total CX_OOS | Out Of Stock | `SUM()` | `SUM()` |
| 80 | OP | SOP Forecast | `SUM()` | `SUM()` |
| 81 | Budget diff to OP | SOP Forecast | `[A] - [B]` | `a - b` |
| 82 | Budget index to OP | SOP Forecast | `DIVIDE()` | `CASE WHEN THEN` |
| 83 | Sales diff to OP | SOP Forecast | `[A] - [B]` | `a - b` |
| 84 | Sales index to OP | SOP Forecast | `DIVIDE()` | `CASE WHEN THEN` |
| 85 | SOP Budget | SOP Budget | `SUM()` | `SUM()` |
| 86 | Total Actual Sale | SOP Forecast | `SUM()` | `SUM()` |
| 87 | New Registration | Customers Balance | `DISTINCTCOUNT + FILTER` | `COUNT DISTINCT WHERE` |
| 88 | Number of Void Transactions | Marketing Trans | `DISTINCTCOUNT + FILTER` | `COUNT DISTINCT WHERE` |
| 89 | Store Visits.YoY | Sales | `[A] - [B]` | `a - b` |

---

## MEDIUM CONFIDENCE (45 measures) - Requires Careful Handling

These need JOINs, subqueries, or careful filter translation.

| # | Measure Name | Challenge | Conversion Strategy |
|---|--------------|-----------|---------------------|
| 1 | Transactions | `CALCULATE + FILTER` on Transaction Type | WHERE clause with JOIN |
| 2 | Transactions.LY | Uses LY_Sales table | JOIN to LY table |
| 3 | Sales Amount.LY | Uses LY_Sales table | JOIN to LY table |
| 4 | ITEMS.LY | Uses LY_Sales table | JOIN to LY table |
| 5 | Average Check.LY | Derived from LY measures | Calculate from base LY |
| 6 | Price Per Item.LY | Derived from LY measures | Calculate from base LY |
| 7 | ITEMS Per Transaction.LY | Derived from LY measures | Calculate from base LY |
| 8 | Store Visits | `CALCULATE + FILTER` Order Type | WHERE with JOIN |
| 9 | Convertion | References another measure | View dependency |
| 10 | Transaction Budget During Offer | `CALCULATE + FILTER` | WHERE clause |
| 11 | Number Of Campaign | `CALCULATE + DISTINCTCOUNT + FILTER` | Subquery with filter |
| 12 | Point Balance | `CALCULATE + SUM + FILTER` | WHERE clause |
| 13 | Total Registered | `CALCULATE + DISTINCTCOUNT + FILTER` | Subquery |
| 14 | Male Registered | Nested CALCULATE | Nested WHERE |
| 15 | Female Registered | Nested CALCULATE | Nested WHERE |
| 16 | Active Customers | `CALCULATE + DISTINCTCOUNT + FILTER` | Complex WHERE |
| 17 | Count Of Transactions | `CALCULATE + DISTINCTCOUNT + FILTER` | Complex WHERE |
| 18 | Total Expired Points | `CALCULATE + ALL` on multiple dims | Window function |
| 19 | Total Sale Amount In Store | `CALCULATE + FILTER` | WHERE clause |
| 20 | Total Sale Amount In App | `CALCULATE + FILTER` | WHERE clause |
| 21 | Payment Accepted Count | `CALCULATE + FILTER` complex OR | Complex WHERE |
| 22 | Payment Accepted Rate | `DIVIDE + CALCULATE` | Subquery division |
| 23 | Overstock Count | `CALCULATE + COUNT + FILTER` | COUNT WHERE |
| 24 | EDS Count | `CALCULATE + COUNT + FILTER` | COUNT WHERE |
| 25 | Delta Count | `CALCULATE + COUNT + FILTER` | COUNT WHERE |
| 26 | Overstock last week Actual sale | `CALCULATE + SUM + FILTER` | SUM WHERE |
| 27 | EDS last week Actual sale | `CALCULATE + SUM + FILTER` | SUM WHERE |
| 28 | Delta last week Actual sale | `CALCULATE + SUM + FILTER` | SUM WHERE |
| 29 | Active Accuracy Count | `CALCULATE + COUNTROWS + FILTER` | COUNT WHERE |
| 30 | TOTAL Active Accuracy Count | `CALCULATE + COUNTROWS` | COUNT WHERE |
| 31 | Total TOP Range Count | `CALCULATE + COUNTROWS` | COUNT WHERE |
| 32 | TOP Accuracy Count | `CALCULATE + COUNTROWS + FILTER` | COUNT WHERE |
| 33 | 110 OOS Count | `SUMX + FILTER` on hardcoded SRGT | SUM WHERE |
| 34 | 608 OOS Count | `SUMX + FILTER` on hardcoded SRGT | SUM WHERE |
| 35 | 110 Total Check Count | `SUMX + FILTER` on hardcoded SRGT | SUM WHERE |
| 36 | 197 OOS % | Derived division | Calculate from base |
| 37 | 608 Total Check Count | `SUMX + FILTER` on hardcoded SRGT | SUM WHERE |
| 38 | 505 OOS % | Derived division | Calculate from base |
| 39 | 110 CX_OOS Count | `SUMX + FILTER` | SUM WHERE |
| 40 | 608 CX_OOS Count | `SUMX + FILTER` | SUM WHERE |
| 41 | 110 CX_OOS % | Derived division | Calculate from base |
| 42 | 608 CX_OOS % | Derived division | Calculate from base |
| 43 | Number of Registered Customer with Disable Status | `CALCULATE + DISTINCTCOUNT + complex FILTER` | Complex subquery |
| 44 | Number of Registered Customer with Enable Status | `CALCULATE + DISTINCTCOUNT + complex FILTER` | Complex subquery |
| 45 | HFB Price Item | Division with different aggregation | Careful NULL handling |

---

## LOW CONFIDENCE (34 measures) - Significant Rework Required

These measures use complex DAX patterns that don't translate directly to SQL.

| # | Measure Name | Complex Pattern | Why It's Difficult |
|---|--------------|-----------------|-------------------|
| 1 | **Total Store & Online Return Ratio** | `ALLSELECTED()` | Context removal requires window functions, semantics change based on filters |
| 2 | **VISITORS.LY** | Complex time intelligence with `HASONEVALUE`, `ISFILTERED`, multiple branches | 50+ lines of conditional logic based on filter context |
| 3 | **Budget.LY** | Complex time intelligence | Same pattern as VISITORS.LY |
| 4 | **IMV Total TTS.LY** | Complex time intelligence | Same pattern as VISITORS.LY |
| 5 | **IFB Visits.LY** | Complex time intelligence with leap year handling | Multi-branch context-aware logic |
| 6 | **Store Visits.LY** | Complex time intelligence with leap year handling | Multi-branch context-aware logic |
| 7 | **Take ups.LY** | Depends on other complex LY measures | Cascading complexity |
| 8 | **IFB Visits.YoY%** | Depends on complex LY measure | Cascading complexity |
| 9 | **Store Visits.YoY%** | Depends on complex LY measure | Cascading complexity |
| 10 | **Gross Profit 0** | References calculated column `COL_Gross Profit 0` | Need ETL for calculated column |
| 11 | **ASIS Discount** | `SUMX + RELATED()` | Row-by-row with dimension lookup |
| 12 | **Payment Value** | `SUMX + SUMMARIZE` | Nested aggregation pattern |
| 13 | **Payment Value.LY** | `SAMEPERIODLASTYEAR + ALLCROSSFILTERED` | Time intelligence + filter clearing |
| 14 | **Last Transaction Date** | `ALLEXCEPT` | Partial context clearing |
| 15 | **BOD Budget.YTD** | `CALCULATE + FILTER(ALL())` cumulative | Running total with filter clearing |
| 16 | **BOD Estimate.YTD** | `CALCULATE + FILTER(ALL())` cumulative | Running total with filter clearing |
| 17 | **Average Processing Time_Formatted** | `VAR + FORMAT + TIME` | Date/time formatting with variables |
| 18 | **Cash** | `SUMX + FILTER + RELATED` | Row iteration with dimension lookup |
| 19 | **Per Account** | `SUMX + FILTER + RELATED` | Row iteration with dimension lookup |
| 20 | **Weekly Sales** | `VAR + CALCULATE + FILTER(ALL()) + VALUE(MID())` | String parsing in filter |
| 21 | **Weekly Quantity** | Same as Weekly Sales | String parsing in filter |
| 22 | **Average Budget Next 16Weeks** | `AVERAGEX + DATESINPERIOD` | Future-looking time intelligence |
| 23 | **Average OP Next 16Weeks** | `AVERAGEX + DATESINPERIOD` | Future-looking time intelligence |
| 24 | **%>1000 to <2500** | `SUMMARIZE` inside `FILTER` inside `CALCULATE` | Nested virtual table filtering |
| 25 | **%>2500 to <5000** | Same pattern | Nested virtual table filtering |
| 26 | **%>5000 to <7500** | Same pattern | Nested virtual table filtering |
| 27 | **%>7500 to <10000** | Same pattern | Nested virtual table filtering |
| 28 | **%Spent < 1000** | Same pattern | Nested virtual table filtering |
| 29 | **%Spent > 10000** | Same pattern | Nested virtual table filtering |
| 30 | **< 1000 Spent SAR** | `COUNTROWS + FILTER + SUMMARIZE` | Virtual table filtering |
| 31 | **120 days churn** | `DATEDIFF` in context | Date difference per row |
| 32 | **Point Balance.YTD** | Likely cumulative with context | Running totals |
| 33 | **Redemption Transactions** | Complex marketing logic | Unknown full complexity |
| 34 | **Total** (Transaction Payment) | Unknown - truncated | Need to review full measure |

---

## Detailed Analysis of LOW Confidence Measures

### Pattern 1: ALLSELECTED (1 measure)
```dax
-- Total Store & Online Return Ratio
CALCULATE([Return Sales], ALLSELECTED(Sales)) /
(CALCULATE([Return Sales], ALLSELECTED(Sales)) +
 CALCULATE([Sales Amount], ALLSELECTED(Sales)))
```
**Problem**: `ALLSELECTED()` removes filters from Sales table while keeping external slicer filters. This context-aware behavior has no direct SQL equivalent.

**Workaround**: Window functions with dynamic partitioning, but semantics may differ depending on how the measure is used.

---

### Pattern 2: Complex Time Intelligence (8 measures)
```dax
-- Example: VISITORS.LY (50+ lines)
VAR CURRENT_DATE = DATE(YEAR(NOW())-1, MONTH(NOW()), DAY(NOW()))
RETURN
IF (
    HASONEVALUE('Date'[Fiscal Year])
    && NOT ISFILTERED('Date'[Month Name])
    && NOT ISFILTERED('Date'[Date])
    && NOT ISFILTERED('Date'[Week])...,
    -- Branch 1: Year-level
    CALCULATE([X], DATESBETWEEN(...)),
    IF(
        COUNTROWS(DISTINCT('Date'[Date])) < 7,
        -- Branch 2: Day-level with leap year
        CALCULATE([X], ALLCROSSFILTERED('Date'), FILTER(ALL('Date'), ...)),
        IF(
            HASONEVALUE('Date'[Week]),
            -- Branch 3: Week-level
            ...
        )
    )
)
```
**Problem**: This DAX checks what filters are applied and uses different calculation logic accordingly. SQL doesn't have this filter introspection.

**Workaround**:
- Create separate views for each granularity (daily, weekly, monthly, yearly)
- Use parameters or session variables to switch between views
- Or use application logic to select appropriate query

---

### Pattern 3: SUMMARIZE inside FILTER (7 measures)
```dax
-- Customer Insights percentages
DIVIDE(
    CALCULATE(
        SUM('Customer Insights'[Gross Trans value SAR]),
        FILTER(
            SUMMARIZE('Customer Insights', [Mobile Number],
                "Sum", SUM([Gross Trans value SAR])),
            [Sum] > 1000 && [Sum] <= 2500
        )
    ),
    SUM([Gross Trans value SAR]), 0
)
```
**Problem**: Creates a virtual table grouped by customer, filters that table, then uses it as a filter context. This is a nested aggregation pattern.

**Workaround**: Use CTEs with multiple aggregation levels:
```sql
WITH customer_totals AS (
    SELECT mobile_number, SUM(gross_trans_value) as customer_total
    FROM customer_insights
    GROUP BY mobile_number
),
filtered_customers AS (
    SELECT * FROM customer_totals
    WHERE customer_total > 1000 AND customer_total <= 2500
)
SELECT
    SUM(ci.gross_trans_value) / NULLIF(total.total_value, 0)
FROM customer_insights ci
JOIN filtered_customers fc ON ci.mobile_number = fc.mobile_number
CROSS JOIN (SELECT SUM(gross_trans_value) as total_value FROM customer_insights) total
```

---

### Pattern 4: DATESINPERIOD (2 measures)
```dax
-- Average Budget Next 16Weeks
AVERAGEX(
    DATESINPERIOD('Date'[Date], MAX('Date'[Date]), 16*7, DAY),
    CALCULATE(SUM('SOP Budget'[SOP_BUDGET]))
)
```
**Problem**: Generates a dynamic date range from the current context and iterates over it.

**Workaround**: Use date range joins and window functions, but requires knowing the anchor date.

---

## Recommendations

### For HIGH confidence measures:
- Direct conversion, no issues expected

### For MEDIUM confidence measures:
- Test thoroughly with sample data
- Verify NULL handling matches DAX behavior

### For LOW confidence measures:
1. **Business review**: Confirm if these measures are actively used
2. **Simplify if possible**: Some complex time intelligence may be replaced by pre-calculated LY tables (which the model already does for some measures)
3. **Application layer**: Move some logic to the BI tool (Power BI, Tableau) which may handle time intelligence better
4. **Custom UDFs**: Create Databricks UDFs for reusable complex patterns
5. **Accept semantic differences**: Document where SQL behavior differs from DAX

---

## Final Count Summary

| Category | Count | Notes |
|----------|-------|-------|
| **Fully convertible** | 89 | Direct translation |
| **Convertible with effort** | 45 | Needs testing |
| **Not confident** | **34** | Significant rework or semantic differences |
| **Total measures** | 168 | |

**Bottom line: 34 measures (20%) require significant attention and may not behave identically to the original DAX.**
