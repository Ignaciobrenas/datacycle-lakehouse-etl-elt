# Registro de Decisiones Técnicas (ADRs) e Incoherencias del PDF

Este documento registra las decisiones de diseño adoptadas al iniciar el repositorio `datacycle-lakehouse-etl-elt` para resolver ambigüedades del enunciado y garantizar reproducibilidad total.

---

## 1. Incoherencias detectadas en el PDF (*Activity 1 · Unidad 3*)

| Elemento | Enunciado principal (Secciones 2, 3 y 6) | Guía técnica SQLite (Páginas 3–4) | Decisión adoptada |
|---|---|---|---|
| Fichero maestro de clientes | `clientes.json` (coincide con el ZIP) | `clients.json` | **`clientes.json`** (inmutable en `data_lab/bronze/`) |
| Fichero transaccional de ventas | `ventas.csv` (coincide con el ZIP) | `sales.csv` | **`ventas.csv`** (inmutable en `data_lab/bronze/`) |
| Tabla SQLite de clientes | `bronze_customers` | `bronze_clientes` | **`bronze_customers`** |
| Tabla SQLite de ventas | `bronze_sales` | `bronze_sales` | **`bronze_sales`** |
| Variable SQL de ejemplo | — | `query_transformacion` definida / `query_transformation` ejecutada | Nombre consistente en inglés (`QUERY_TRANSFORMATION`) |
| CSV de salida ELT | `reporte_gold_elt.csv` | `gold_elt_report.csv` | **`outputs/reporte_gold_elt.csv`** |
| CSV de salida ETL | `reporte_gold_etl.csv` | — | **`outputs/reporte_gold_etl.csv`** |

---

## 2. Decisiones de Arquitectura y Datos (D1–D8)

### D1 · Código "de generación de entorno proporcionado por el profesor"
- **Situación:** la sección 6 del PDF menciona un bloque inicial con código de generación de entorno del profesor, pero en el material entregado solo figura `lakehouse_data.zip`.
- **Decisión:** se guarda `data_lab/raw/lakehouse_data.zip` junto con su checksum `lakehouse_data.sha256` (`6eae58c074f3518dc41e75a48f59190a8dfea3973a89e97d58ebc7ea9a92e261`) y se implementa `scripts/verify_bronze.py` (Issue `#1`) como paso idempotente de verificación y extracción. Si el profesor entrega posteriormente un script generador, podrá acoplarse en el bloque 1 del script consolidado (`submission/lakehouse_lab.py`).

### D2 · Desempate determinista en Top 5 usuarios con más `[WARN]`
- **Situación:** el perfilado real de `logs.txt` muestra que, entre usuarios válidos, el usuario `1989` acumula `12` avisos `[WARN]`, pero **6 usuarios empatan en el segundo puesto con `11` avisos** (`511`, `1389`, `2055`, `3000`, `4515`, `5084`). Sin desempate explícito, el Top 5 dependería del orden interno de hashing/ordenación.
- **Decisión:** ordenar deterministamente por `warn_count DESC, id_cliente ASC` (entrando `1989, 511, 1389, 2055, 3000` y dejando constancia explícita del empate con `4515` y `5084` en `docs/layers/gold.md` y en el informe).

### D3 · Universo de usuarios para la métrica Top 5 `[WARN]`
- **Decisión:** calcularla exclusivamente sobre `data_lab/silver/clean_logs.csv` (usuarios existentes en `clean_customers.csv` y sin `[ERROR]`), respetando la regla de que Gold consume únicamente de Silver.

### D4 · Formato de almacenamiento de capas Silver y Gold
- **Decisión:** utilizar **CSV UTF-8 con LF** en `data_lab/silver/`, `data_lab/gold/` y `outputs/`, manteniendo la misma convención que `datacycle-mini-lakehouse` (U2 Activity 3), cero dependencias binarias extra y lectura directa en GitHub/Excel/tests, validando siempre tipos explícitos (`dtype`) al leer con Pandas.

### D5 · Idioma del repositorio
- **Decisión:** documentación, issues, informes y comentarios didácticos en **español** (coherente con `datacycle-mini-lakehouse` y el entorno académico), y nombres de funciones, variables técnicas, etiquetas Git y commits convencionales en **inglés** (manteniendo nombres de columnas/ficheros del enunciado como `id_cliente`, `importe`, `reporte_gold_etl.csv`).

### D6 · Alcance de Medallion vs. Tarea B (ELT)
- **Decisión:** el pipeline Medallion completo (Fases 1–3: `bronze_analysis.py` → `silver_clean.py` → `gold_analytics.py`) se implementa en Python/Pandas; la Tarea A (`etl_pipeline.py`) y la Tarea B (`elt_pipeline.py` con SQLite `bronze_sales` + `bronze_customers` → SQL `INNER JOIN`) implementan exactamente las dos filosofías pedidas en la sección 3 del PDF para su comparativa directa.

### D7 · Comparación numérica exacta entre ETL y ELT
- **Situación:** en `ventas.csv`, todos los importes son enteros entre `10` y `500` (sin decimales ni valores nulos).
- **Decisión:** preservar `total_ingresos` como entero (`int64`), ordenar ambos reportes por `total_ingresos DESC, nombre ASC` y exigir **igualdad exacta** (`pd.testing.assert_frame_equal` + igualdad SHA-256 byte a byte).

### D8 · Versionado de datos en Git
- **Decisión:** versionar `data_lab/raw/lakehouse_data.zip` (`768 KB`), `lakehouse_data.sha256` y `data_lab/bronze/*` (inmutables, `~4,7 MB`, igual que en `datacycle-mini-lakehouse`) para garantizar reproducibilidad inmediata tras `git clone`. Excluir de Git la base de datos binaria `data_lab/db/*.db` y el `.zip` generado de entrega (`submission/*.zip`), ya que se regeneran en segundos con los scripts.
