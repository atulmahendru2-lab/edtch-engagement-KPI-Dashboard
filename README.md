#     ↓ user_id
purchase_success_374 (*)
    
purchase_success_374 (1) → ps_date
    ↓ date join
kpi_activation_daily (*)

users_base_table (1)
    ↓ signup_date
kpi_signup_to_category_daily (*)
```

**Suggested visuals per KPI:**

| KPI | Recommended visual |
|---|---|
| Activation | Line chart (daily %) + KPI card (W avg vs W-1 avg) |
| Activation by category | Clustered bar (pct by exam category) |
| Retention | Cohort table / waterfall (D7 vs D30 by month) |
| Signup → Category | Funnel chart (D0 → D1 → D3 → D7) + line trend |
| Content consumed | Area chart (DAU) + stacked bar (by content type) |
| Summary snapshot | KPI card grid with conditional formatting |

**Date table:** Create a calculated date dimension table in Power BI using:
```
DateTable = CALENDAR(DATE(2025,1,1), DATE(2025,4,14))
```
Add columns: Year, Month, Week, Day of Week, Is Weekend.

---

## Notes

- All timestamps in source tables are **UTC**. IST conversion = `date_add('minute', 330, server_time)`.
- Partition pruning: always filter on `date(day)` before applying the IST-converted date filter.
- The category `IN (...)` list in each query covers all exam verticals excluding school classes, CA, CUET, and other non-core verticals. Extend as needed.
- `NULLIF(..., 0)` is used throughout to prevent division-by-zero on sparse date windows.

- ## Dashboard Views

### KRA Overview Dashboard
![KPI Dashboard](screenshots/product_KRAs.png)

Tracks key business metrics like revenue, orders, AOV, and conversion rates.

---

### KPI Overview Dashboard
![Funnel Dashboard](screenshots/product_KPIs.png)
