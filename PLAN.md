# Plan: Data Lakehouse Architecture — ETL vs. ELT (Datacycle · Unidad 3, Activity 1)

Repo: **datacycle-lakehouse-etl-elt**  
Curso: **Stucom Pelai · DAW 2 · Datacycle (2026-27)**

Flujos del laboratorio:
1. **Arquitectura Medallion (Fases 1–3):** `data_lab/bronze/` (raw inmutable) → `src/bronze_analysis.py` → `src/silver_clean.py` → `data_lab/silver/` → `src/gold_analytics.py` → `data_lab/gold/`.
2. **Tarea A (ETL en memoria con Pandas):** `data_lab/bronze/` → `src/etl_pipeline.py` → `outputs/reporte_gold_etl.csv`.
3. **Tarea B (ELT con SQLite + SQL):** `data_lab/bronze/` → `data_lab/db/lakehouse_lab.db` (`bronze_sales`, `bronze_customers`) → SQL `INNER JOIN` → `outputs/reporte_gold_elt.csv`.

---

## Hallazgos preliminares verificados en Bronze (`lakehouse_data.zip`)

Checksums SHA-256 verificados en el scaffold inicial:
- `lakehouse_data.zip`: `6eae58c074f3518dc41e75a48f59190a8dfea3973a89e97d58ebc7ea9a92e261`
- `clientes.json` (`423.203 B`): `5.000` registros (`id_cliente` `100..5099`, `nombre` `Cliente_100..Cliente_5099`, `pais` en `CO: 1.299`, `ES: 1.246`, `AR: 1.232`, `MX: 1.223`). `0` nulos, `0` IDs duplicados, `0` nombres duplicados.
- `ventas.csv` (`1.171.386 B`): `50.000` pedidos (`id_pedido` `0..49999`, `id_cliente` `100..5200`, `producto` en `impresora/teclado/monitor/raton`, `importe` entero `10..500`). `0` nulos, `0` duplicados. **`1.020` ventas huérfanas (`2,04 %`)** cuyos `id_cliente` no existen en `clientes.json` → `48.980` ventas válidas.
- `logs.txt` (`3.170.109 B`): `100.000` líneas con formato `[LEVEL] user=<id> action=<accion>`.
  - Niveles: `INFO` `59.934`, `ERROR` `20.076`, `WARN` `19.990`.
  - Acciones: `logout` `33.541`, `compra` `33.270`, `login` `33.189`.
  - Líneas malformadas: `0`. Usuarios no numéricos: `0`.
  - Usuarios inexistentes en maestro: `7.339` (de los cuales `1.470` también son `[ERROR]`).
  - Total trazas descartadas (`ERROR` ∪ usuario inexistente): **`25.945`** (`20.076` ERROR + `5.869` huérfanos no-ERROR) → `74.055` logs válidos.
- **Métricas Gold esperadas (golden):**
  - Clientes con ventas válidas: `4.999` (1 cliente del maestro sin compras: `id_cliente=230`).
  - Ingresos totales válidos: **`12.449.274`**.
  - Top 1 cliente: `Cliente_3371` (`ES`) con `6.494`. Sin empates en el corte del Top 10 (`#10 = 5.633`, `#11 = 5.587`).
  - Ventas por país: `CO: 3.243.769` · `ES: 3.107.445` · `AR: 3.055.151` · `MX: 3.042.909`.
  - Top 5 `[WARN]` (usuarios válidos): líder `1989` (`12`), seguido de **empate de 6 usuarios con `11` warnings** (`511`, `1389`, `2055`, `3000`, `4515`, `5084`) → se aplica desempate determinista `warn_count DESC, id_cliente ASC` (entran `1989, 511, 1389, 2055, 3000`) y se documenta explícitamente el empate con `4515` y `5084`.

---

## Contratos entre capas

### Capa Silver (`data_lab/silver/`)
- `clean_customers.csv`: `id_cliente,nombre,pais` (`int64`, `str`, `str`; `5.000` filas).
- `clean_sales.csv`: `id_pedido,id_cliente,producto,importe` (`int64`, `int64`, `str`, `int64`; `48.980` filas).
- `quarantine_sales_orphans.csv`: `id_pedido,id_cliente,producto,importe,reason` (`1.020` filas, `reason=ORPHAN_CUSTOMER_ID`).
- `clean_logs.csv`: `level,id_cliente,action` (`str` en `{INFO, WARN}`, `int64`, `str`; `74.055` filas).
- `quarantine_logs.csv`: `raw_line,level,user,action,reason` (`25.945` filas con motivo explícito).
- `recurring_error_users.csv`: `id_cliente,nombre,pais,error_count` (auditoría de usuarios válidos con `[ERROR]` recurrentes).
- `sales_enriched.csv`: `id_pedido,id_cliente,nombre,pais,producto,importe` (`48.980` filas, 0 nulos).

### Capa Gold — Fase 3 (`data_lab/gold/`)
- `top10_clients.csv`: `id_cliente,nombre,pais,num_pedidos,total_ingresos` (10 filas).
- `sales_by_country.csv`: `pais,num_clientes,num_pedidos,total_ingresos,pct_ingresos` (4 filas).
- `top5_warn_users.csv`: `id_cliente,nombre,pais,warn_count` (5 filas, orden `warn_count DESC, id_cliente ASC`).

### Entregables ETL vs ELT (`outputs/`)
- `outputs/reporte_gold_etl.csv` y `outputs/reporte_gold_elt.csv`:
  - Esquema exacto: `nombre,pais,total_ingresos`
  - Filas: `4.999`
  - Orden determinista: `total_ingresos DESC, nombre ASC`
  - Requisito obligatorio: **idénticos numérica y estructuralmente** (`assert_frame_equal` + mismo SHA-256).

---

## Incoherencias del PDF resueltas (detalle en `docs/decisions.md`)

1. La guía técnica del PDF escribe `clients.json`, `sales.csv`, `bronze_clientes`, `gold_elt_report.csv`; el enunciado exige `clientes.json`, `ventas.csv`, `bronze_customers` y `reporte_gold_elt.csv`. **Seguimos los nombres del enunciado y del ZIP real.**
2. El PDF menciona un *"código de generación de entorno proporcionado por el profesor"* que no viene incluido en el ZIP. Se sustituye por un script determinista de verificación SHA-256 y extracción (`scripts/verify_bronze.py`) manteniendo compatibilidad si el profesor proporciona uno posteriormente.
3. El PDF exige un único script consolidado en la entrega final (`.zip`): se construye automáticamente en `submission/lakehouse_lab.py` (Issue #12) sin sacrificar la modularidad del repositorio.

---

## Orden de ejecución de los Issues

| Orden | Issue | Capa / Área | Depende de |
|---|---|---|---|
| 1 | `#1` Rutas comunes, verificación SHA-256 e infraestructura base | `setup` `bronze` `blocker` | — |
| 2 | `#2` Diagnóstico de calidad en Bronze + `docs/layers/bronze.md` | `bronze` `docs` | `#1` |
| 3 | `#3` Silver: integridad referencial, normalización y cuarentena de ventas | `silver` | `#1`, `#2` |
| 4 | `#4` Silver: parseo/auditoría de logs, enriquecimiento + `docs/layers/silver.md` | `silver` `docs` | `#3` |
| 5 | `#5` Gold: Top 10 clientes, análisis geográfico, Top 5 WARN + `docs/layers/gold.md` | `gold` `docs` | `#4` |
| 6 | `#6` Tarea A (ETL en memoria con Pandas) → `reporte_gold_etl.csv` | `etl` `gold` | `#1`, `#2` |
| 7 | `#7` Tarea B (ELT con SQLite y SQL) → `reporte_gold_elt.csv` | `elt` `gold` | `#1`, `#2` |
| 8 | `#8` Suite de tests, validación golden, equivalencia ETL ≡ ELT y benchmark | `testing` `etl` `elt` | `#5`, `#6`, `#7` |
| 9 | `#9` Diccionario de datos, arquitectura, linaje y trazabilidad de prompts | `docs` `prompts` | `#5`, `#8` |
| 10 | `#10` Informe de Calidad e Impacto + Cuestionario de Reflexión | `docs` | `#8`, `#9` |
| 11 | `#11` Orquestador reproducible en un comando (`run_all.py`) y README final | `setup` `docs` | `#8`, `#9`, `#10` |
| 12 | `#12` Script único consolidado, CI (GitHub Actions) y ZIP de entrega final | `setup` `testing` `docs` | `#10`, `#11` |

*(Los issues `#6` y `#7` pueden ejecutarse en paralelo con `#3`–`#5` una vez cerrados `#1` y `#2`.)*

---

## Reglas de trabajo

1. Una rama por issue (`feat/<n>-<capa>-<tema>` o `docs/<n>-<tema>`) → Pull Request a `main`.
2. Procesamiento **100 % automático** con comentarios explicativos en Python y SQL (sin ediciones manuales de datos).
3. Toda capa modificada debe mantener actualizada su documentación en `docs/layers/` y todo prompt de IA empleado debe registrarse en `docs/prompts/` y `docs/ai_usage.md`.
4. Seguir todas las reglas de [AGENTS.md](AGENTS.md).
