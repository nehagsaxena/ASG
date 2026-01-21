# Finance Model Analysis - AAS to Databricks Migration

## Executive Summary

| Metric | Count |
|--------|-------|
| **Tables** | 6 |
| **Total Columns** | 218 |
| **Measures** | 5 |
| **Calculated Columns** | 0 |
| **Relationships** | 9 |

**Data Source**: Azure SQL Database (`ikeasa.database.windows.net`, database `IKEA-DW`)

**Overall Migration Complexity**: **LOW**

---

## Tables Inventory

| # | Table Name | Type | Columns | Partitions | Source Schema/Table |
|---|------------|------|---------|------------|---------------------|
| 1 | DATE | Dimension | 29 | 1 | dbo.DIM_DATE |
| 2 | Store | Dimension | 10 | 1 | BV.Store |
| 3 | Item | Dimension | 29 | 1 | BV.Item |
| 4 | Inventory Valuation | Fact | 9 | 2 (FY23 + Latest) | Finance.Inventory_Valuation |
| 5 | Inventory Valuation Period Balance | Fact | 8 | 2 (FY23 + Latest) | Finance.Inventory_Valuation_Daily_Balances |
| 6 | Article Details | Fact | 133 | 2 (FY23 + Latest) | Logstc.Article_Details |

### Partition Strategy
- **Historical Partition (FY23)**: `DT_Date_SRGT < 20230901`
- **Latest Partition**: `DT_Date_SRGT >= 20230901`

---

## Detailed Table Schemas

### 1. DATE (Dimension - 29 columns)

| Column Name | Data Type |
|-------------|-----------|
| DT_DATE_SRGT | int64 |
| DT_HIJRI_MONTH_NAME | string |
| DT_HIJRI_MONTH | int64 |
| DT_HIJRI_YEAR | int64 |
| DT_HIJRI_DAY | int64 |
| DT_HIJRI_DATE | string |
| DT_FULL_DATE | dateTime |
| DT_DATE_NAME_EN | string |
| DT_DATE_NAME_AR | string |
| DT_DAY_OF_WEEK | int64 |
| DT_DAY_NAME_OF_WEEK_EN | string |
| DT_DAY_NAME_OF_WEEK_AR | string |
| DT_DAY_OF_MONTH | int64 |
| DT_DAY_OF_YEAR | int64 |
| DT_WEEKDAY_WEEKEND | string |
| DT_WEEK_OF_YEAR | int64 |
| DT_MONTH_NAME_EN | string |
| DT_MONTH_NAME_AR | string |
| DT_MONTH_OF_YEAR | int64 |
| DT_IS_LAST_DAY_OF_MONTH | string |
| DT_CALENDAR_QUARTER | int64 |
| DT_CALENDAR_YEAR | int64 |
| DT_CALENDAR_YEAR_MONTH | string |
| DT_CALENDAR_YEAR_QUARTER | string |
| DT_AUDIT_SRGT_INSERT | int64 |
| DT_AUDIT_SRGT_UPDATE | int64 |
| DT_IS_WORKING | boolean |
| DT_IKEA_YEAR | int64 |
| DT_IKEA_MONTH_ORDER | int64 |
| DT_DAY_WEEK_ORDER | int64 |
| DT_IKEA_WEEK_ORDER | int64 |

### 2. Store (Dimension - 10 columns)

| Column Name | Data Type |
|-------------|-----------|
| STR_SRGT | int64 |
| Store Code | string |
| Store Name | string |
| Currency | string |
| Market Code | string |
| Market Name | string |
| STR_CODE_NAME | string |
| Country Name | string |
| RLSC Classification | string |
| STR_Region | string |

### 3. Item (Dimension - 29 columns)

| Column Name | Data Type |
|-------------|-----------|
| ITM_SRGT | int64 |
| Item No | string |
| Item Name_EN | string |
| Item No Name | string |
| Gross Weight | double |
| Inventory Posting Group | string |
| Family Code | string |
| Sales Start Date | dateTime |
| END DATE SALES | dateTime |
| ITM_SERVICE_LEVEL | string |
| Service Level | string |
| Inactive | int64 |
| Replenishment Code | string |
| KPI Type | int64 |
| HFB KPI Active | int64 |
| Unit Cost | double |
| Unit Price | double |
| UNIT_Volume | double |
| HOME FURNISHING BUSINESS NO | string |
| PRODUCT AREA NO | string |
| ITM PRODUCT RANGE AREA NO | string |
| STOCK QUANTITY | int64 |
| HFB NO NAME | string |
| PA NO Name | string |
| Product Range Area No Name | string |
| HFB Category | string |
| Item Sales Methode | string |
| Item Sales Methode Code | string |
| Core Area | string |

### 4. Inventory Valuation (Fact - 9 columns)

| Column Name | Data Type |
|-------------|-----------|
| STR_SRGT | int64 |
| ITM_SRGT | int64 |
| DT_Date_SRGT | int64 |
| Increases LCY Qty | double |
| Increases LCY Value | double |
| Decreases LCY Qty | double |
| Decreases LCY Value | double |
| Balance Qty | double |
| Balance Value | double |

### 5. Inventory Valuation Period Balance (Fact - 8 columns)

| Column Name | Data Type |
|-------------|-----------|
| STR_SRGT | int64 |
| ITM_SRGT | int64 |
| DT_Date_SRGT | int64 |
| Opening Balance Qty | double |
| Opening Balance Value | double |
| Ending Balance Qty | double |
| Ending Balance Value | double |
| Cost Posted to G_L | double |

### 6. Article Details (Fact - 133 columns)

*Note: This is a wide fact table with extensive inventory and article attributes.*

Key columns include:
- Surrogate keys: STR_SRGT, ITM_SRGT, DT_DATE_SRGT, IHFB_SRGT, IPA_SRGT, IPRA_SRGT, NLP_SRGT, SATH_SRGT, NBO_SRGT, BTI_SRGT, SUS_SRGT
- Stock metrics: Stock On Hand, Stock Value, Stock Volume, Frozen Stock, Overstock
- Sales metrics: AWS, EWS, YTD Sale, YTD COGS, TM/LM Sold Qty
- Pipeline: Purchase Order Value/Volume, IKEA Order Value/Volume, Total Pipeline
- Classification: Service Level, Commercial Class, Range Classification, Article Status

---

## Measures Analysis (5 Total)

All measures are defined in the **Inventory Valuation Period Balance** table.

### Measure 1: Opening Balance (Quantity)

**DAX Expression:**
```dax
CALCULATE(
    SUM('Inventory Valuation Period Balance'[Opening Balance Qty]),
    FILTER(
        'Inventory Valuation Period Balance',
        'Inventory Valuation Period Balance'[DT_Date_SRGT] = MIN('Inventory Valuation Period Balance'[DT_Date_SRGT])
    )
)
```

**Complexity**: Low
**Format**: `#,###.##`

**Databricks SQL Equivalent:**
```sql
SELECT SUM(Opening_Balance_Qty) AS opening_balance_quantity
FROM inventory_valuation_period_balance
WHERE DT_Date_SRGT = (SELECT MIN(DT_Date_SRGT) FROM inventory_valuation_period_balance)
```

---

### Measure 2: Opening Balance (Value)

**DAX Expression:**
```dax
CALCULATE(
    SUM('Inventory Valuation Period Balance'[Opening Balance Value]),
    FILTER(
        'Inventory Valuation Period Balance',
        'Inventory Valuation Period Balance'[DT_Date_SRGT] = MIN('Inventory Valuation Period Balance'[DT_Date_SRGT])
    )
)
```

**Complexity**: Low
**Format**: `#,###.##`

**Databricks SQL Equivalent:**
```sql
SELECT SUM(Opening_Balance_Value) AS opening_balance_value
FROM inventory_valuation_period_balance
WHERE DT_Date_SRGT = (SELECT MIN(DT_Date_SRGT) FROM inventory_valuation_period_balance)
```

---

### Measure 3: Ending Balance (Quantity)

**DAX Expression:**
```dax
CALCULATE(
    SUM('Inventory Valuation Period Balance'[Ending Balance Qty]),
    FILTER(
        'Inventory Valuation Period Balance',
        'Inventory Valuation Period Balance'[DT_Date_SRGT] = MAX('Inventory Valuation Period Balance'[DT_Date_SRGT])
    )
)
```

**Complexity**: Low
**Format**: `#,###.##`

**Databricks SQL Equivalent:**
```sql
SELECT SUM(Ending_Balance_Qty) AS ending_balance_quantity
FROM inventory_valuation_period_balance
WHERE DT_Date_SRGT = (SELECT MAX(DT_Date_SRGT) FROM inventory_valuation_period_balance)
```

---

### Measure 4: Ending Balance (Value)

**DAX Expression:**
```dax
CALCULATE(
    SUM('Inventory Valuation Period Balance'[Ending Balance Value]),
    FILTER(
        'Inventory Valuation Period Balance',
        'Inventory Valuation Period Balance'[DT_Date_SRGT] = MAX('Inventory Valuation Period Balance'[DT_Date_SRGT])
    )
)
```

**Complexity**: Low
**Format**: `#,###.##`

**Databricks SQL Equivalent:**
```sql
SELECT SUM(Ending_Balance_Value) AS ending_balance_value
FROM inventory_valuation_period_balance
WHERE DT_Date_SRGT = (SELECT MAX(DT_Date_SRGT) FROM inventory_valuation_period_balance)
```

---

### Measure 5: Ending Cost Posted to G_L

**DAX Expression:**
```dax
CALCULATE(
    SUM('Inventory Valuation Period Balance'[Cost Posted to G_L]),
    FILTER(
        'Inventory Valuation Period Balance',
        'Inventory Valuation Period Balance'[DT_Date_SRGT] = MAX('Inventory Valuation Period Balance'[DT_Date_SRGT])
    )
)
```

**Complexity**: Low
**Format**: Default

**Databricks SQL Equivalent:**
```sql
SELECT SUM(Cost_Posted_to_GL) AS ending_cost_posted_to_gl
FROM inventory_valuation_period_balance
WHERE DT_Date_SRGT = (SELECT MAX(DT_Date_SRGT) FROM inventory_valuation_period_balance)
```

---

## Measures Complexity Summary

| Measure | DAX Functions Used | Complexity | Databricks Conversion |
|---------|-------------------|------------|----------------------|
| Opening Balance (Quantity) | CALCULATE, SUM, FILTER, MIN | Low | Simple subquery |
| Opening Balance (Value) | CALCULATE, SUM, FILTER, MIN | Low | Simple subquery |
| Ending Balance (Quantity) | CALCULATE, SUM, FILTER, MAX | Low | Simple subquery |
| Ending Balance (Value) | CALCULATE, SUM, FILTER, MAX | Low | Simple subquery |
| Ending Cost Posted to G_L | CALCULATE, SUM, FILTER, MAX | Low | Simple subquery |

---

## Relationships (Star Schema)

```
                         ┌───────────┐
                         │   DATE    │
                         │ (DT_DATE_ │
                         │   SRGT)   │
                         └─────┬─────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ▼                    ▼                    ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│    Inventory     │  │ Inventory Val.   │  │     Article      │
│    Valuation     │  │ Period Balance   │  │     Details      │
│      (Fact)      │  │     (Fact)       │  │      (Fact)      │
└────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘
         │                     │                     │
         └─────────────────────┼─────────────────────┘
                               │
               ┌───────────────┴───────────────┐
               │                               │
               ▼                               ▼
         ┌───────────┐                   ┌───────────┐
         │   Store   │                   │   Item    │
         │ (STR_SRGT)│                   │(ITM_SRGT) │
         └───────────┘                   └───────────┘
```

### Relationship Details

| From Table | From Column | To Table | To Column | Cardinality |
|------------|-------------|----------|-----------|-------------|
| Inventory Valuation | STR_SRGT | Store | STR_SRGT | Many-to-One |
| Inventory Valuation | ITM_SRGT | Item | ITM_SRGT | Many-to-One |
| Inventory Valuation | DT_Date_SRGT | DATE | DT_DATE_SRGT | Many-to-One |
| Inventory Valuation Period Balance | STR_SRGT | Store | STR_SRGT | Many-to-One |
| Inventory Valuation Period Balance | ITM_SRGT | Item | ITM_SRGT | Many-to-One |
| Inventory Valuation Period Balance | DT_Date_SRGT | DATE | DT_DATE_SRGT | Many-to-One |
| Article Details | STR_SRGT | Store | STR_SRGT | Many-to-One |
| Article Details | ITM_SRGT | Item | ITM_SRGT | Many-to-One |
| Article Details | DT_DATE_SRGT | DATE | DT_DATE_SRGT | Many-to-One |

---

## Migration Recommendations

### Where to Place the Measures

| Option | Recommendation | Rationale |
|--------|----------------|-----------|
| **Databricks SQL** | **Recommended** | Single source of truth, reusable across consumers |
| Power BI DAX | Viable alternative | Measures are simple enough for either platform |

### Why Databricks SQL is Preferred

1. **Simplicity**: All measures use basic aggregation with date filters - easily expressed in SQL
2. **Reusability**: SQL views/functions can serve Power BI, notebooks, APIs, and other tools
3. **Performance**: Databricks can optimize these queries efficiently on large datasets
4. **Maintainability**: Centralized logic reduces duplication and drift
5. **Testing**: SQL is easier to unit test than DAX

---

## Migration Strategy

### Phase 1: Data Layer Setup

| Task | Effort | Details |
|------|--------|---------|
| Create Delta Lake tables for dimensions | Low | DATE, Store, Item |
| Create Delta Lake tables for facts | Low | Inventory Valuation, Period Balance, Article Details |
| Set up incremental refresh | Medium | Use existing partition logic (date >= 20230901) |

### Phase 2: Semantic Layer

| Task | Effort | Details |
|------|--------|---------|
| Create SQL views for measures | Low | 5 simple views/functions |
| Create aggregated views if needed | Low | Pre-aggregated summaries |

### Phase 3: Power BI Integration

| Task | Effort | Details |
|------|--------|---------|
| Connect Power BI to Databricks | Low | DirectQuery or Import mode |
| Rebuild visualizations | Medium | Dependent on existing report complexity |
| Validate results | Medium | Compare AAS vs Databricks outputs |

---

## Sample Databricks SQL Implementation

### Create Tables (DDL)

```sql
-- Dimension: DATE
CREATE TABLE IF NOT EXISTS dim_date (
    DT_DATE_SRGT INT,
    DT_HIJRI_MONTH_NAME STRING,
    DT_HIJRI_MONTH INT,
    DT_HIJRI_YEAR INT,
    DT_FULL_DATE TIMESTAMP,
    DT_CALENDAR_YEAR INT,
    DT_CALENDAR_QUARTER INT,
    DT_MONTH_OF_YEAR INT,
    DT_IKEA_YEAR INT,
    -- ... other columns
    PRIMARY KEY (DT_DATE_SRGT)
)
USING DELTA;

-- Dimension: Store
CREATE TABLE IF NOT EXISTS dim_store (
    STR_SRGT INT,
    Store_Code STRING,
    Store_Name STRING,
    Currency STRING,
    Market_Code STRING,
    Market_Name STRING,
    Country_Name STRING,
    STR_Region STRING,
    PRIMARY KEY (STR_SRGT)
)
USING DELTA;

-- Fact: Inventory Valuation Period Balance
CREATE TABLE IF NOT EXISTS fact_inventory_valuation_period_balance (
    STR_SRGT INT,
    ITM_SRGT INT,
    DT_Date_SRGT INT,
    Opening_Balance_Qty DOUBLE,
    Opening_Balance_Value DOUBLE,
    Ending_Balance_Qty DOUBLE,
    Ending_Balance_Value DOUBLE,
    Cost_Posted_to_GL DOUBLE
)
USING DELTA
PARTITIONED BY (DT_Date_SRGT);
```

### Create Measure Views

```sql
-- View: Opening Balance (Quantity)
CREATE OR REPLACE VIEW vw_opening_balance_quantity AS
SELECT
    s.Store_Name,
    i.Item_No,
    i.Item_Name_EN,
    SUM(f.Opening_Balance_Qty) AS Opening_Balance_Quantity
FROM fact_inventory_valuation_period_balance f
JOIN dim_store s ON f.STR_SRGT = s.STR_SRGT
JOIN dim_item i ON f.ITM_SRGT = i.ITM_SRGT
WHERE f.DT_Date_SRGT = (SELECT MIN(DT_Date_SRGT) FROM fact_inventory_valuation_period_balance)
GROUP BY s.Store_Name, i.Item_No, i.Item_Name_EN;

-- View: Ending Balance (Value)
CREATE OR REPLACE VIEW vw_ending_balance_value AS
SELECT
    s.Store_Name,
    i.Item_No,
    i.Item_Name_EN,
    SUM(f.Ending_Balance_Value) AS Ending_Balance_Value
FROM fact_inventory_valuation_period_balance f
JOIN dim_store s ON f.STR_SRGT = s.STR_SRGT
JOIN dim_item i ON f.ITM_SRGT = i.ITM_SRGT
WHERE f.DT_Date_SRGT = (SELECT MAX(DT_Date_SRGT) FROM fact_inventory_valuation_period_balance)
GROUP BY s.Store_Name, i.Item_No, i.Item_Name_EN;
```

---

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Data type mismatches | Low | Medium | Validate schema mapping before migration |
| Numeric precision differences | Medium | Low | Test aggregations with sample data |
| Performance regression | Low | Medium | Use Delta Lake optimization (Z-ordering, caching) |
| Missing data in partitions | Low | High | Validate row counts post-migration |

---

## Conclusion

This Finance model is **well-suited for a lift-and-shift migration to Databricks**:

- **No calculated columns** to convert
- **Only 5 simple measures** using basic DAX patterns
- **Clean star schema** with clear relationships
- **SQL-based source** (Azure SQL) that maps directly to Databricks

**Recommended approach**: Implement measures in Databricks SQL and use Power BI purely as a visualization layer connecting via DirectQuery or Import mode.

---

## Appendix: Model Metadata

- **Model Name**: Finance
- **Compatibility Level**: 1600
- **Culture**: en-US
- **Security Role**: Read Role (Azure AD authenticated)
