# Driver: Online Payments

- **MP_PRODUCT**: Online Payments
- **Subproductos**: COW, Link de pago, API, Wallet Connect, Suscripciones
- **Driver**: TPN pagos online
- **Tablas**: BT_MP_PAY_PAYMENTS + LK_MP_MERCHANT_SERV_PAYMENT
- **Agregación**: SUM (Flow)
- **Sites**: Todos

## Query

```sql
SELECT
    DATE_TRUNC(p.PAY_MOVE_DATE, MONTH) AS period,
    p.SIT_SITE_ID,
    CASE
        WHEN prod.product IN ('COW', 'COW - SUBSCRIPTION') THEN 'COW'
        WHEN prod.product IN ('API', 'API - SUBSCRIPTION', 'API - MARKETPLACE') THEN 'API'
        WHEN prod.product IN ('LINK', 'BUTTON') THEN 'LINK'
        WHEN prod.product IN ('WALLET BUTTON', 'WALLET CONNECT') THEN 'WALLET_CONNECT'
        WHEN prod.product IN ('SUBSCRIPTION') THEN 'SUSCRIPCIONES'
        ELSE 'OTROS'
    END AS subproducto,
    COUNT(p.PAY_PAYMENT_ID) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` p
LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_MERCHANT_SERV_PAYMENT` prod
    ON p.PAY_PAYMENT_ID = prod.PAY_PAYMENT_ID
WHERE p.TPV_FLAG = 1
    AND p.TPV_SEGMENT_ID = 'Aggregator'
    AND p.PAY_MOVE_DATE BETWEEN '{start_date}' AND '{end_date}'
    AND prod.product IN (
        'API', 'API - SUBSCRIPTION', 'API - MARKETPLACE',
        'COW', 'COW - SUBSCRIPTION',
        'LINK', 'BUTTON',
        'WALLET BUTTON', 'WALLET CONNECT',
        'SUBSCRIPTION'
    )
GROUP BY 1, 2, 3
```
