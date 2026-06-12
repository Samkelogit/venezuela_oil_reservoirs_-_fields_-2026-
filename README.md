# Venezuela Economic Analytics Project

---

### I recently developed an end-to-end macroeconomic analytics project using 65 years of World Bank Development Indicators for Venezuela (1960–2024). The core objective was to model structural economic shifts, trade concentration, and extreme volatility patterns in a highly resource-dependent market. I engineered analytical SQL frameworks—including advanced window functions—to turn raw time-series data into clear, actionable business trends that show how macro shocks impact national GDP.

---

## Core Technical Competencies Highlighted


### A. Advanced Time-Series Smoothing (Handling Volatility)
* **The Challenge:** Commodity-driven economies experience intense, noisy annual fluctuations in GDP growth and resource rents.
* **The Solution:** I implemented analytical SQL window functions to calculate **multi-year rolling averages**. This methodology allows stakeholders to isolate structural, long-term macroeconomic cycles from short-term market noise.
* **The Code Blueprint:**
  ```sql
  SELECT 
      year, 
      gdp_growth_pct,
      AVG(gdp_growth_pct) OVER (
          ORDER BY year 
          ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
      ) AS gdp_growth_3yr_rolling_avg
  FROM venezuela_wdi_indicators;

 ### B. Feature Engineering & Diversification Gaps

* **The Challenge:** Raw historical tables mask the performance of non-primary sectors, making it difficult to visualize the true extent of economic diversification.
* **The Solution:** I engineered calculated fields directly within database queries to measure the exact spread between total resource rents and core oil rents, exposing structural diversification barriers.
* **The Code Blueprint:**
  ```sql
  SELECT 
      year,
      oil_rents_pct_gdp,
      total_natural_resource_rents_pct_gdp,
      -- Captures non-oil resource dependency (minerals, forestry, gas)
      (total_natural_resource_rents_pct_gdp - oil_rents_pct_gdp) AS non_oil_resource_rents_pct_gdp,
      -- Measures structural reliance on fuel over other goods
      (fuel_exports_pct_merch_exports - ores_and_metals_exports_pct_merch_exports) AS fuel_vs_metal_gap
  FROM venezuela_wdi_indicators
  ORDER BY year;

### C. Data Stewardship & Production Readiness

* **The Challenge:** Raw public datasets often lack normalized structures, uniform types, or clear structural transparency—leading to downstream technical debt and integration barriers for cross-functional business metrics.
* **The Solution:** I engineered a robust, documentation-first repository structure and framed a comprehensive data matrix. By mapping out a precise data schema and tracking mutation consistency across 65 years of observations, I ensured the repository serves as an enterprise-grade framework ready for seamless pipeline integration.
* **The Database Schema Matrix:**

| Attribute | SQL Type | Constraint / Rules | Business Logic / Analytic Role |
| :--- | :--- | :--- | :--- |
| `country_iso3` | `CHAR(3)` | `NOT NULL` | Primary country partition key (ISO Alpha-3 standard). |
| `year` | `INT` | `CHECK (year >= 1960)` | Primary chronological sort and indexing axis. |
| `oil_rents_pct_gdp` | `NUMERIC(6,3)` | `DEFAULT 0.000` | Macroeconomic indicator calculating oil resource extraction weight. |
| `total_natural_resource_rents_pct_gdp` | `NUMERIC(6,3)` | `NOT NULL` | Aggregated natural capital asset indicator (Cap). |
| `fuel_exports_pct_merch_exports` | `NUMERIC(6,3)` | `CHECK (value <= 100)` | Primary merchandise trade profile vector. |
| `ores_and_metals_exports_pct_merch_exports` | `NUMERIC(6,3)` | `CHECK (value <= 100)` | Diversification alternative baseline vector. |
| `gdp_current_usd` | `NUMERIC(15,2)` | `NOT NULL` | Nominal scale value measuring aggregate dollar economic output. |
| `gdp_growth_pct` | `NUMERIC(5,2)` | *None* | Main economic acceleration vector; models volatility elasticity. |
