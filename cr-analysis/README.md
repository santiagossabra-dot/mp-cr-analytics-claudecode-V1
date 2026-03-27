# CR Analysis Agent - Mercado Pago

Agente de análisis de Contact Rate para CX Analysts.

## Qué hace

- Analiza variaciones de CR entre períodos
- Identifica root causes con evidencia cuantitativa y cualitativa
- Entrega outputs en formato pirámide invertida

## Cómo usarlo

1. Abrí el repositorio en Cursor
2. Pedí un análisis de CR (producto, site, período, dimensión)
3. El agente ejecuta todo: queries, muestreo, hipótesis

## Estructura

```
cr-analysis/
├── CLAUDE.md             # Reglas del agente (GPS) — leer primero
├── README.md             # Este archivo
├── agents/               # Sub-agentes especializados
│   ├── deep-dive.md      # Drill-down y apertura por dimensiones
│   ├── multi-site.md     # Análisis cross-site y multi-site
│   ├── volume-mode.md    # Modo Producto = Todos
│   └── reviewer.md       # Auditoría del repositorio
├── skills/               # Módulos de habilidades
│   ├── segmentation.md   # Filtros Sellers/Buyers
│   ├── sampling.md       # Muestreo cualitativo
│   ├── output-format.md  # Estructura de hallazgos y tablas
│   └── data-dura.md      # Variables duras por producto
├── rules/
│   └── error-protocols.md # Catálogo de errores críticos
├── reference/            # Datos de consulta
│   ├── drivers.md        # Mapeo de drivers por producto
│   ├── peak_detection.md # Metodología peak detection
│   ├── maxwell_metrics.md
│   ├── product_taxonomy.md
│   ├── product_aliases.md
│   ├── multi_site_analysis.md
│   ├── documentation_workflow.md
│   └── html_template.html
├── variables_duras/      # Data dura por producto
└── analyses/
    ├── active/           # Espacio de trabajo
    └── completed/        # Análisis archivados
```

## Regla #1

**El agente SIEMPRE lee `CLAUDE.md` antes de cualquier análisis.**

Sin eso, no funciona correctamente.
