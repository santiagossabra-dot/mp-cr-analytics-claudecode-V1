# Skill: Data Dura

> Módulo invocado en FASE 3 cuando el usuario pide incorporar variables duras del producto.
> Trigger: usuario elige "Incorporar data dura" o pide explícitamente "traer data dura".

---

## Detección Automática de Data Disponible

Al llegar a FASE 3 (post-análisis), verificar si existe archivo de data dura para el producto analizado.

**Búsqueda dinámica** — listar archivos en `cr-analysis/variables_duras/` (excluyendo `Template.md`) y matchear por nombre:
1. Buscar archivo cuyo nombre coincida con el **subproducto** (`MP_PRODUCT_DETAIL`) del análisis
2. Si no hay match → buscar por **nombre del producto** (`MP_PRODUCT`)
3. Si no hay archivo → **no ofrecer data dura** (silenciosamente, sin informar al usuario)

---

## Flujo de Ejecución

```
┌─────────────────────────────────────────────────────────────────┐
│ PASO 1: LEER DOCUMENTO DE DATA DURA                             │
│ 1.1 Leer variables_duras/[Producto].md                          │
│ 1.2 Identificar datos disponibles                               │
│ 1.3 Filtrar por site: SOLO ofrecer datos donde el site del      │
│     análisis esté en "Sites disponibles" de la metadata         │
├─────────────────────────────────────────────────────────────────┤
│ PASO 2: OFRECER OPCIONES AL USUARIO                             │
│                                                                  │
│ Tengo N datos disponibles para [Producto] en [Site]:            │
│                                                                  │
│ 1. [Nombre] - [Descripción breve]                               │
│    Modo: [cruzado/agregado] | Tiempo: [rapida/media/pesada]     │
│ 2. [Nombre] - [Descripción breve]                               │
│    Modo: [cruzado/agregado] | Tiempo: [rapida/media/pesada]     │
│                                                                  │
│ ¿Cuáles querés traer? (podés elegir varios)                     │
├─────────────────────────────────────────────────────────────────┤
│ PASO 3: EJECUTAR QUERIES                                        │
│ 3.1 Para cada dato seleccionado:                                │
│     - Leer metadata (modo default, tiempo estimado)             │
│     - Reemplazar parámetros ({SITE}, {FROM_DATE}, {TO_DATE})    │
│     - Si "Requiere tabla base" = sí → generar CTE casos_base   │
│     - Ejecutar query PRINCIPAL                                  │
│ 3.2 Si query principal FALLA (error de BQ):                     │
│     - Si hay query alternativa → ejecutar alternativa           │
│     - Si no hay alternativa → reportar como no disponible       │
│     ⚠️ NO hay límite de tiempo. Si tarda → esperar.            │
│     Solo usar alternativa si FALLA, no por lentitud.            │
│ 3.3 NO interpretar ni correlacionar los resultados              │
├─────────────────────────────────────────────────────────────────┤
│ PASO 4: PRESENTAR RESULTADOS                                    │
│ 4.1 Presentar cada dato en una sección separada                 │
│ 4.2 Indicar modo usado (cruzado/agregado)                       │
│ 4.3 Datos CRUZADOS → distribución PORCENTUAL (no absolutos)    │
│     Indicar N total pre-MIX como nota.                          │
│     Datos AGREGADOS → valores absolutos.                        │
│ 4.4 NO dar recomendaciones ni correlacionar                     │
│ 4.5 Dejar la interpretación al usuario                          │
└─────────────────────────────────────────────────────────────────┘
```

---

## Generación de `casos_base`

Cuando una query de data dura requiere `casos_base` ("Requiere tabla base" = sí), generarla automáticamente:

```sql
casos_base AS (
    SELECT DISTINCT
        INC.CAS_CASE_ID,
        INC.CUS_CUST_ID,
        INC.SIT_SITE_ID,
        DATE(INC.INCOMING_CASE_DATE) AS fecha_caso,
        INC.CDU,
        INC.SUB_CDU
    FROM `meli-bi-data.WHOWNER.BT_CX_CONTACTS` INC
    LEFT JOIN `meli-bi-data.WHOWNER.LK_CX_CASES_PRODUCTS_BY_MIX` MIX
        ON MIX.CAS_CASE_ID = INC.CAS_CASE_ID
    WHERE COALESCE(MIX.MP_PRODUCT_DETAIL, INC.MP_PRODUCT_DETAIL) = '{PRODUCTO}'
        AND INC.SIT_SITE_ID = '{SITE}'
        AND DATE(INC.INCOMING_CASE_DATE) BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
        AND COALESCE(INC.CI_REASON_ID, 0) NOT IN (2592, 6588)
        AND (INC.FLAG_EXCLUDE_NUMERATOR_CR = 0 OR INC.ORIGIN_TABLE = 'BT_CX_CLAIMS_CR')
)
```

**Reglas:**
- Reemplazar `{PRODUCTO}` con el nombre del producto del análisis en curso
- Reemplazar `{SITE}`, `{FROM_DATE}`, `{TO_DATE}` con los valores del análisis
- Insertar en lugar del placeholder `/* generada por el agente */` en la query del documento

---

## Formato de Presentación

### Datos Cruzados (cruzan con contactos)

```markdown
## Data Dura: [Producto]

### [Nombre del dato]
**Modo**: Cruzado con contactos | **Período**: [P1 vs P2] | **Site**: [SITE]

> Base: X casos distintos (P1) / Y casos distintos (P2) — conteo pre-PRODUCT_MIX

| Estado | Significado | % P1 | % P2 | Δ pp |
|--------|-------------|------|------|------|
| ...    | ...         | X%   | Y%   | ±Z   |
```

### Datos Agregados (métricas de base total)

```markdown
### [Nombre del dato]
**Modo**: Agregado (base total) | **Período**: [P1 vs P2] | **Site**: [SITE]

| Métrica | P1 | P2 | Δ |
|---------|----|----|---|
| ...     | valor | valor | ±valor |
```

---

## Reglas Clave

- **NO correlacionar**: El agente presenta datos crudos. El usuario interpreta.
- **NO recomendar**: Sin secciones de "Conclusiones" ni "Implicaciones" sobre data dura.
- **Filtrar por site**: Si un dato no está disponible para el site del análisis, NO ofrecerlo.
- **Fallback transparente**: Si se usó la query alternativa, informar al usuario.
- **Respetar modo default**: Ejecutar siempre el modo que indica la metadata. No preguntar al usuario qué modo quiere.
- Datos cruzados → **SIEMPRE en porcentajes** (los absolutos no coinciden con el incoming por el PRODUCT_MIX).
- Datos agregados → en valores absolutos (son independientes de la base de contactos).

---

## Documentación en Cierre

Si hubo data dura durante el análisis, el resumen ejecutivo (MD y HTML) **DEBE** incluir una sección "Data Dura" al final:
- Copiar valores exactos de las queries ejecutadas
- Indicar qué datos se solicitaron y cuáles se obtuvieron
- NO interpretar ni correlacionar → presentar como dato objetivo

> Para estructura de archivos de variables duras → ver `cr-analysis/variables_duras/Template.md`
