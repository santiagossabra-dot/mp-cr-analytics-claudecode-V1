# Driver: Credit Cards

- **MP_PRODUCT**: Credit Cards
- **Driver**: TPN crédito
- **Tabla**: BT_CCARD_PURCHASE
- **Agregación**: SUM (Flow)
- **Sites**: MLA, MLB, MLM

⚠️ Credit Cards es un MP_PRODUCT separado de Cards (Débito).

## Query

```sql
SELECT
    DATE_TRUNC(TPN.CCARD_PURCH_OP_DT, MONTH) AS period,
    TPN.SIT_SITE_ID,
    COUNT(*) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_CCARD_PURCHASE` TPN
WHERE TPN.CCARD_PURCH_OP_STATUS IN ('processed', 'normal', 'pending', 'partially_confirmed')
    AND DATE(TPN.CCARD_PURCH_OP_DT) BETWEEN '{start_date}' AND '{end_date}'
    AND TPN.SIT_SITE_ID IN ({sites})
GROUP BY 1, 2
```
