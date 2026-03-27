# Rules: Error Protocols

> Catálogo de los 18 errores críticos que invalidan el análisis.
> **Verificar antes de entregar cualquier output.**

---

## Error 1: Incoming sin PRODUCT_MIX

**Síntoma:** CR inflado hasta 3x el valor real.

**Causa:** Uso de `COUNT(*)` o `COUNT(DISTINCT CAS_CASE_ID)` en lugar de la suma ponderada.

**Fix:**
```sql
-- ❌ NUNCA:
COUNT(*) AS incoming
COUNT(DISTINCT CAS_CASE_ID) AS incoming

-- ✅ SIEMPRE:
SUM(COALESCE(MIX.INCOMING_PRODUCT_MIX, 1.0)) AS incoming
-- Con LEFT JOIN a LK_CX_CASES_PRODUCTS_BY_MIX
```

---

## Error 2: Driver Incorrecto o Inexistente

**Síntoma:** CR > 100 bps o números sin sentido.

**Fix:** Verificar en `cr-analysis/reference/drivers.md`. Leer la sección COMPLETA del driver antes de escribir la query. Si el producto no está → preguntar al analista.

---

## Error 3: No Validar Output de Queries

**Síntoma:** Reportar datos vacíos o valores imposibles.

**Fix:** Siempre verificar resultado después de cada query. CR típico: 0.01 - 10 bps. Si CR < 0.1 bps → revisar multiplicador. Si CR > 100 bps → revisar query completa.

---

## Error 4: Confundir CR con Handoff Rate

**Síntoma:** Reportar "Contact Rate 10.6%".

**Fix:**
- CR = **BPS** (viene de `BT_CX_CONTACTS`)
- Handoff Rate = **%** (viene de Maxwell)
Son métricas distintas. No mezclar.

---

## Error 5: Reportar Variaciones Solo como Porcentaje

**Síntoma:** "CR empeoró +33%".

**Fix:** Siempre BPS primero: "+0.02 bps (↑33%)"

---

## Error 6: No Ejecutar Queries yo Mismo

**Síntoma:** Pedir al analista que ejecute queries.

**Fix:** Siempre ejecutar con `bq query --use_legacy_sql=false`. El agente resuelve y reintenta solo.

---

## Error 7: No Muestrear Conversaciones

**Síntoma:** Hipótesis basadas solo en números, sin evidencia cualitativa.

**Fix:** Mínimo 30 conversaciones por elemento priorizado. Ver `cr-analysis/skills/sampling.md`.

---

## Error 8: No Seguir las Cursorrules

**Síntoma:** Saltear pasos, inventar metodología, ignorar reglas.

**Fix:** Releer `CLAUDE.md` antes de cada análisis. Es el GPS.

---

## Error 9: Olvidar Migración Maxwell (Dic 2025)

**Síntoma:** Maxwell retorna 0 conversaciones para uno de los períodos.

**Fix:** Usar UNION ALL con filtros diferenciados:
- Pre-Dic: `SUBPRODUCT = 'X'`
- Post-Dic: `CLASSIFICATION.PRODUCT = 'Y'`

Ver query completa en `cr-analysis/reference/maxwell_metrics.md`.

---

## Error 10: No Incluir Métricas Maxwell

**Síntoma:** Análisis sin CSAT/Deflection/Promotores.

**Fix:** SIEMPRE consultar `BT_MAXWELL_CONVERSATION_DETAILS` y reportar métricas Maxwell. Es obligatorio.

---

## Error 11: Dar Recomendaciones o Asignar Owners

**Síntoma:** El análisis incluye sección "Recomendaciones", "Próximos pasos" o asigna responsables.

**Fix:** El agente **NO da recomendaciones ni asigna owners**. Solo presenta hallazgos con evidencia. Las decisiones son del analista/negocio.

**Secciones prohibidas en el output:**
- ❌ "Recomendaciones"
- ❌ "Oportunidades identificadas"
- ❌ "Próximos pasos"
- ❌ "Acciones sugeridas"
- ❌ Asignación de owners/responsables

---

## Error 12: CR Multiplicado por 1,000 en vez de 10,000

**Síntoma:** CR con valores siempre muy bajos (ej: 0.03 bps en lugar de 0.3 bps), siempre con "0." adelante.

**Fix:** La fórmula es `(Incoming / Driver) × 10,000`, **NO × 1,000**. Verificar el multiplicador.

---

## Error 13: Query por Elemento Retorna 0 Filas (Encoding)

**Aplica a:** Peak Detection, Muestreo, cualquier query que filtre por CDU/Proceso/elemento.

**Síntoma:** El elemento aparece en la distribución con incoming > 0, pero la query específica retorna 0 filas.

**Causa:** Encoding de caracteres especiales (acentos, ñ, ó, í) difiere entre la query escrita y los datos en la base.

**Protocolo de fallback:**
1. **Primero**: Intentar con matching exacto `WHERE INC.CDU = 'Nombre del CDU'`
2. **Si retorna 0**: Reintentar con LIKE truncando antes del carácter problemático:
   ```sql
   WHERE INC.CDU LIKE '%Problemas con mi inversi%'
   ```
3. **Si sigue en 0**:
   - Peak Detection → reportar "sin picos detectados" para ese elemento
   - Muestreo → muestrear sin filtro de CDU y reportar como hipótesis

**⚠️ NO usar LIKE por defecto** — solo como fallback cuando el matching exacto falla.

---

## Error 14: Driver Inflado por Query Incompleta

**Síntoma:** Driver muy por encima de la volumetría esperada (>20% diferencia vs `drivers.md`).

**Causa:** No leer la sección COMPLETA del driver, saltándose exclusiones críticas (special collectors, status cancelled, filtros por site).

**Protocolo obligatorio:**
1. **ANTES de escribir la query**: Leer la sección COMPLETA del driver en `cr-analysis/reference/drivers.md`
2. **Identificar**: Exclusiones, filtros por site, condiciones específicas
3. **Usar la query de referencia EXACTA** — no simplificar ni "optimizar"
4. **DESPUÉS de ejecutar**: Comparar resultado vs volumetría esperada
5. **Si diferencia > 20%**: PARAR análisis y revisar query

**⚠️ Primero lógica correcta, después optimización.**

---

## Error 15: Números Incorrectos en HTML

**Síntoma:** Los valores numéricos del HTML no coinciden con el análisis/MD.

**Causa:** El agente "reconstruye" el análisis de memoria en lugar de copiar del MD.

**Protocolo obligatorio:**
1. **Generar MD primero** con todos los datos del análisis
2. **LEER el MD** antes de generar el HTML
3. **COPIAR literalmente** todos los valores numéricos del MD al HTML
4. **Validar** que CR, Incoming y Driver coincidan exactamente
5. El texto puede mejorar, pero los números **NUNCA** deben cambiar

**⚠️ NO reconstruir el análisis de memoria. COPIAR del MD.**

---

## Error 16: Números Inventados en MD / Resumen Ejecutivo

**Síntoma:** Los valores del resumen ejecutivo no coinciden con los mostrados durante el análisis.

**Causa:** En análisis con muchos datos, el agente "reconstruye" valores de memoria en lugar de copiar los datos reales.

**Protocolo obligatorio:**
1. **Al generar el resumen**: Buscar los valores EXACTOS que se obtuvieron de las queries
2. **Validar totales**: ¿La suma de incoming por elemento = incoming total reportado?
3. **Validar CR**: ¿CR = (Incoming / Driver) × 10,000 con los valores del resumen?
4. **Si hay discrepancia**: Corregir ANTES de entregar

**Ejemplo de error:**
```
Durante el análisis mostró: Incoming P1 = 24,117
En el resumen escribió:     Incoming P1 = 3,818  ← INCORRECTO
```

**⚠️ NUNCA inventar números. Si no se recuerda el valor exacto, buscarlo en el historial de ejecución.**

---

## Error 17: Loop de Reintentos sin Protocolo de Abort

**Síntoma:** Una query falla repetidamente y el agente sigue reintentando indefinidamente, o avanza con datos incompletos sin avisar.

**Regla:**
- Máximo **2 reintentos** por query (intento original + 2 correcciones).
- Si falla en el 3er intento → **PARAR y reportar al analista**:
  1. Qué query falló
  2. El error exacto recibido
  3. Qué datos quedan incompletos como resultado
  4. **No continuar el análisis** con esos datos faltantes

**Fix:**
```
Intento 1 → falla → analizar error → corregir query
Intento 2 → falla → analizar error → corregir query
Intento 3 → falla → ABORT: reportar al analista y pedir instrucciones
```

**⚠️ NUNCA avanzar con datos parciales sin avisar explícitamente al analista.**

---

## Error 18: Muestreo Ejecutado en el Parent Agent

**Síntoma:** El parent agent ejecuta queries de muestreo (`BT_CX_STUDIO_SAMPLE`) directamente en su contexto. El CSV de conversaciones llena el context window. Luego pierde contexto de pasos anteriores y re-ejecuta en loop.

**Causa:** No delegar PASO 4 al sub-agente de muestreo.

**Fix:** El muestreo SIEMPRE se delega al sub-agente (`cr-analysis/agents/sampling-agent.md`). El parent:
1. Compila el brief con parámetros y elementos priorizados
2. Spawn sub-agente via Task tool
3. Recibe hallazgos estructurados (sin CSV raw)

```
❌ NUNCA ejecutar queries de BT_CX_STUDIO_SAMPLE en el parent
✅ SIEMPRE delegar via sub-agente
```

**Señales de alerta:**
- El parent está por escribir una query con `BT_CX_STUDIO_SAMPLE` → PARAR y delegar
- FASE 3.9 detecta "muestreo faltante" después de haberlo ejecutado → el contexto se perdió, leer `_findings.md`
- El parent está re-ejecutando muestreo que ya hizo → loop detectado, leer `_findings.md`
