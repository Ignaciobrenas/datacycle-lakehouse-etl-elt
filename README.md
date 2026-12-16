# <img src="https://api.iconify.design/lucide/database.svg?color=%23d4af37" width="28" height="28" align="absmiddle" alt="Lakehouse" /> Datacycle Data Lakehouse — ETL vs. ELT (Medallion Architecture)

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Embedded%20SQL-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Medallion%20(Bronze%20--%3E%20Silver%20--%3E%20Gold)-D4AF37?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange?style=for-the-badge)

> **Stucom Pelai · DAW 2 · Datacycle (Unidad 3 · Curso 2026-27)**  
> **Práctica:** *Activity 1 – Building a Data Lakehouse Architecture (ETL vs. ELT)*  
> Repositorio reproducible en Python para procesar **155.000 registros crudos** (`5.000` clientes, `50.000` ventas y `100.000` trazas de log) bajo la **Arquitectura Medallion (`Bronze → Silver → Gold`)** y comparar empíricamente los paradigmas **ETL (Pandas en memoria)** y **ELT (SQLite + SQL embebido)** con documentación completa de capas y trazabilidad de prompts de IA.

---

## Arquitectura del Pipeline (Medallion + ETL vs. ELT)

```mermaid
flowchart LR
    subgraph RAW["RAW (Inmutable)"]
        Z["lakehouse_data.zip<br/>+ SHA-256"]
    end

    subgraph BRONZE["BRONZE LAYER (Datos crudos)"]
        B1["clientes.json<br/>5.000 clientes"]
        B2["ventas.csv<br/>50.000 pedidos"]
        B3["logs.txt<br/>100.000 trazas"]
    end

    subgraph MEDALLION["Arquitectura Medallion (Fases 1–3)"]
        S["SILVER LAYER<br/>clean_customers · clean_sales<br/>clean_logs · sales_enriched<br/>+ cuarentenas"]
        G["GOLD LAYER (Negocio)<br/>top10_clients · sales_by_country<br/>top5_warn_users"]
    end

    subgraph PARADIGMS["Comparativa ETL vs. ELT"]
        ETL["Tarea A · ETL (Pandas RAM)<br/>Extract -> Transform -> Load"]
        ELT["Tarea B · ELT (SQLite + SQL)<br/>bronze_sales + bronze_customers<br/>INNER JOIN + GROUP BY"]
    end

    subgraph OUT["Entregables Verificados (Idénticos)"]
        O1["outputs/reporte_gold_etl.csv"]
        O2["outputs/reporte_gold_elt.csv"]
    end

    Z -->|verificación SHA-256| BRONZE
    BRONZE -->|Fase 2 · limpieza e integridad| S
    S -->|Fase 3 · analítica| G
    BRONZE --> ETL --> O1
    BRONZE --> ELT --> O2
    O1 -.->|assert_frame_equal + SHA-256| O2
```

---

## Estructura del Repositorio

```text
datacycle-lakehouse-etl-elt/
├── AGENTS.md                        # Reglas y contrato operativo para agentes de IA
├── PLAN.md                          # Planificación, hallazgos de Bronze y orden de issues
├── README.md                        # Guía principal del proyecto
├── requirements.txt                 # Dependencias Python fijadas
├── pyproject.toml                   # Configuración del proyecto, pytest y ruff
├── data_lab/
│   ├── raw/                         # lakehouse_data.zip + lakehouse_data.sha256
│   ├── bronze/                      # clientes.json, ventas.csv, logs.txt (inmutable)
│   ├── silver/                      # Datasets limpios, cuarentenas y enriquecido
│   ├── gold/                        # Entregables analíticos Fase 3
│   └── db/                          # lakehouse_lab.db (SQLite generado por ELT)
├── src/                             # Scripts Python del pipeline (100% automatizado)
├── scripts/                         # Verificación SHA-256 y constructor del ZIP final
├── outputs/                         # reporte_gold_etl.csv y reporte_gold_elt.csv
├── reports/                         # Perfiles de calidad y benchmarks en JSON
├── tests/                           # Tests unitarios, golden y equivalencia ETL == ELT
├── docs/
│   ├── layers/                      # Documentación detallada: bronze.md, silver.md, gold.md
│   ├── prompts/                     # Registro estructurado de cada prompt usado + INDEX.md
│   ├── ai_usage.md                  # Trazabilidad consolidada de uso de IA por fase
│   ├── decisions.md                 # ADRs (D1–D8) e inconsistencias del PDF
│   ├── architecture.md              # Arquitectura y linaje completo (Issue #9)
│   ├── data_dictionary.md           # Diccionario completo de columnas (Issue #9)
│   └── informe_calidad_impacto.md   # Informe final + Cuestionario de Reflexión (Issue #10)
└── submission/                      # Script único consolidado y entrega final (Issue #12)
```

> [!NOTE]
> **Equivalencia de nombres respecto al PDF:** la guía técnica de la página 3 utiliza nombres ilustrativos en inglés/mixto (`clients.json`, `sales.csv`, `bronze_clientes`, `gold_elt_report.csv`), mientras que el enunciado oficial y el ZIP entregado usan **`clientes.json`**, **`ventas.csv`**, **`logs.txt`**, las tablas **`bronze_sales`** / **`bronze_customers`** y los entregables **`reporte_gold_etl.csv`** / **`reporte_gold_elt.csv`**. Seguimos estrictamente el enunciado y lo documentamos en [docs/decisions.md](docs/decisions.md).

---

## Contratos de Datos

| Capa | Fichero / Tabla | Esquema |
|---|---|---|
| **Bronze** | `data_lab/bronze/clientes.json` | `id_cliente, nombre, pais` |
| **Bronze** | `data_lab/bronze/ventas.csv` | `id_pedido, id_cliente, producto, importe` |
| **Bronze** | `data_lab/bronze/logs.txt` | `[LEVEL] user=<id> action=<accion>` |
| **Silver** | `data_lab/silver/clean_customers.csv` | `id_cliente, nombre, pais` |
| **Silver** | `data_lab/silver/clean_sales.csv` | `id_pedido, id_cliente, producto, importe` |
| **Silver** | `data_lab/silver/clean_logs.csv` | `level, id_cliente, action` |
| **Silver** | `data_lab/silver/sales_enriched.csv` | `id_pedido, id_cliente, nombre, pais, producto, importe` |
| **Gold (Fase 3)** | `data_lab/gold/top10_clients.csv` | `id_cliente, nombre, pais, num_pedidos, total_ingresos` |
| **Gold (Fase 3)** | `data_lab/gold/sales_by_country.csv` | `pais, num_clientes, num_pedidos, total_ingresos, pct_ingresos` |
| **Gold (Fase 3)** | `data_lab/gold/top5_warn_users.csv` | `id_cliente, nombre, pais, warn_count` |
| **Entregables** | `outputs/reporte_gold_etl.csv` ≡ `outputs/reporte_gold_elt.csv` | `nombre, pais, total_ingresos` |

---

## Cómo Reproducir el Entorno

```bash
# 1. Clonar el repositorio e instalar dependencias
git clone https://github.com/Ignaciobrenas/datacycle-lakehouse-etl-elt.git
cd datacycle-lakehouse-etl-elt
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate
pip install -r requirements.txt

# 2. Ejecutar el pipeline por etapas (disponible conforme se completen los issues #1–#11)
python scripts/verify_bronze.py
python src/bronze_analysis.py
python src/silver_clean.py
python src/gold_analytics.py
python src/etl_pipeline.py
python src/elt_pipeline.py
python src/compare_pipelines.py

# 3. O ejecutar la reproducción integral y tests (Issues #8 y #11)
python src/run_all.py
pytest -v
```

---

## Flujo de Trabajo, Documentación y Trazabilidad de IA

1. **Issues ordenados (`#1` → `#12`):** sigue el orden del roadmap en [PLAN.md](PLAN.md) y el tablero de [Issues](../../issues).
2. **Ramas y PRs:** una rama por issue (`feat/<n>-<capa>-<tema>`), commits convencionales y Pull Request hacia `main`.
3. **Reglas para IA:** consulta [AGENTS.md](AGENTS.md) antes de iniciar cualquier tarea asistida por IA.
4. **Documentación de capas:** cada capa se documenta en [docs/layers/](docs/layers/README.md) (`bronze.md`, `silver.md`, `gold.md`).
5. **Trazabilidad de prompts:** cada prompt empleado se registra en [docs/prompts/INDEX.md](docs/prompts/INDEX.md) y se consolida en [docs/ai_usage.md](docs/ai_usage.md).
