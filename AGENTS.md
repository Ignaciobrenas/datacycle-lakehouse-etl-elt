# AGENTS.md — Datacycle Lakehouse Architecture (ETL vs. ELT)

> Instrucciones operativas para agentes de IA y colaboradores que trabajen en `Ignaciobrenas/datacycle-lakehouse-etl-elt` (**Datacycle · Unidad 3 · Activity 1 · Stucom Pelai · Curso 2026-27**).

---

## 1. Objetivo y prioridades

Construir un **Data Lakehouse reproducible** siguiendo la arquitectura **Medallion (`Bronze → Silver → Gold`)** y resolver el mismo problema analítico con dos paradigmas distintos para compararlos:

- **Tarea A — ETL (Extract, Transform, Load):** transformación en memoria con Python + Pandas → `outputs/reporte_gold_etl.csv`.
- **Tarea B — ELT (Extract, Load, Transform):** volcado crudo en SQLite (`bronze_sales`, `bronze_customers`) y transformación en motor mediante SQL → `outputs/reporte_gold_elt.csv`.

Orden de prioridades (estricto):
1. **Corrección y fidelidad al enunciado** (cero cifras inventadas, equivalencia exacta ETL ≡ ELT).
2. **Reproducibilidad** (cualquier persona que clone el repo obtiene los mismos resultados ejecutando los scripts).
3. **Claridad didáctica y documentación** (código comentado, capas documentadas, prompts trazados).
4. **Limpieza de ingeniería** (funciones puras, tipado, tests, linting).

---

## 2. Entorno y comandos (siempre desde la raíz del repositorio)

- **Python objetivo:** `3.10+` (desarrollado y probado en `Python 3.12`).
- **Dependencias principales:** `pandas` (`sqlite3` es librería estándar de Python).
- **Herramientas de desarrollo:** `pytest`, `ruff`.

```bash
# Crear entorno virtual e instalar dependencias
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt

# Comandos previstos por fases (se irán activando con los issues #1–#11)
python scripts/verify_bronze.py      # Issue #1: verifica SHA-256 y extrae data_lab/bronze/
python src/bronze_analysis.py        # Issue #2: diagnóstico de calidad en Bronze
python src/silver_clean.py           # Issues #3 y #4: limpieza, cuarentenas y enriquecimiento
python src/gold_analytics.py         # Issue #5: entregables analíticos de negocio (Fase 3)
python src/etl_pipeline.py           # Issue #6: Tarea A (ETL) -> outputs/reporte_gold_etl.csv
python src/elt_pipeline.py           # Issue #7: Tarea B (ELT) -> outputs/reporte_gold_elt.csv
python src/compare_pipelines.py      # Issue #8: verificación ETL == ELT + benchmark
python src/run_all.py                # Issue #11: reproducción completa en un comando

# Verificación de calidad y estilo
pytest -v
ruff check src scripts tests
```

---

## 3. Estructura del repositorio y responsabilidades

```text
datacycle-lakehouse-etl-elt/
├── AGENTS.md                        # Reglas para agentes IA (este archivo)
├── PLAN.md                          # Plan, hallazgos reales de Bronze y contratos
├── README.md                        # Portada, arquitectura, resultados y guía de uso
├── requirements.txt / pyproject.toml
├── data_lab/
│   ├── raw/                         # lakehouse_data.zip + lakehouse_data.sha256 (INMUTABLE)
│   ├── bronze/                      # clientes.json, ventas.csv, logs.txt (INMUTABLE)
│   ├── silver/                      # Datasets limpios, cuarentenas y sales_enriched.csv
│   ├── gold/                        # Entregables analíticos Fase 3 (top10, país, top5 WARN)
│   └── db/                          # lakehouse_lab.db (SQLite generado por ELT, gitignored)
├── src/                             # Scripts Python comentados (módulos del pipeline)
├── scripts/                         # Utilidades (verificación SHA-256, build de entrega)
├── outputs/                         # reporte_gold_etl.csv y reporte_gold_elt.csv
├── reports/                         # Métricas y perfiles en JSON (fuente única de cifras)
├── tests/                           # Tests unitarios, golden y equivalencia ETL == ELT
├── docs/
│   ├── layers/                      # Documentación detallada de Bronze, Silver y Gold
│   ├── prompts/                     # Registro individual numerado de prompts + INDEX.md
│   ├── ai_usage.md                  # Resumen consolidado de trazabilidad de IA por fase
│   ├── decisions.md                 # Decisiones técnicas (D1–D8) e inconsistencias del PDF
│   ├── architecture.md              # Arquitectura Medallion, linaje y ETL vs ELT (Issue #9)
│   ├── data_dictionary.md           # Diccionario completo de columnas (Issue #9)
│   └── informe_calidad_impacto.md   # Informe final + Cuestionario de Reflexión (Issue #10)
└── submission/                      # Script único consolidado + paquete ZIP final (Issue #12)
```

---

## 4. Reglas de datos (NO NEGOCIABLES)

1. **Inmutabilidad absoluta de `data_lab/raw/` y `data_lab/bronze/`:** jamás editar ni sobrescribir a mano `clientes.json`, `ventas.csv` o `logs.txt`. Todo procesamiento debe ser 100 % automático en Python/SQL.
2. **Nombres obligatorios del enunciado (resolver inconsistencias del PDF):**
   - Ficheros Bronze: `clientes.json`, `ventas.csv`, `logs.txt` *(no `clients.json` ni `sales.csv` de la guía técnica)*.
   - Tablas SQLite en ELT: `bronze_sales` y `bronze_customers` *(no `bronze_clientes`)*.
   - Ficheros de salida Gold (Tarea A y B): `outputs/reporte_gold_etl.csv` y `outputs/reporte_gold_elt.csv` *(no `gold_elt_report.csv`)*.
3. **Separación estricta de capas:**
   - Bronze se lee sin modificar.
   - Silver lee SOLO de Bronze y escribe datasets limpios + ficheros de cuarentena.
   - Gold (Fase 3) lee SOLO de Silver, nunca de Bronze.
   - ELT vuelca los datos **crudos sin limpiar** (`50.000` ventas huérfanas incluidas y `5.000` clientes) en SQLite antes de aplicar SQL.
4. **Cero borrados silenciosos:** todo registro descartado en Silver (ventas huérfanas, logs `[ERROR]`, usuarios inexistentes o malformados) debe aislarse en su archivo de cuarentena con columna `reason` y contabilizarse en `reports/*.json`.
5. **No eliminar clientes reales por errores en `logs.txt`:** los clientes válidos que acumulan `[ERROR]` o `[WARN]` en logs siguen siendo clientes legítimos en `clean_customers.csv` y en las ventas.
6. **Tipos explícitos y determinismo:**
   - `id_cliente`, `id_pedido`, `importe`, `user` → enteros `int64`.
   - Ordenación siempre determinista con criterio de desempate explícito:
     - Reportes Gold ETL/ELT: `total_ingresos DESC, nombre ASC` (esquema: `nombre,pais,total_ingresos`).
     - Top 5 `[WARN]`: `warn_count DESC, id_cliente ASC` (documentando el empate de 6 usuarios con 11 warnings).
7. **Equivalencia exacta ETL ≡ ELT:** `outputs/reporte_gold_etl.csv` y `outputs/reporte_gold_elt.csv` deben producir exactamente el mismo contenido numérico y orden de filas.
8. **Cifras golden de referencia (verificadas sobre el dataset original):**
   - `clientes.json`: `5.000` clientes (IDs `100..5099`, países `AR, CO, ES, MX`, 0 nulos, 0 duplicados).
   - `ventas.csv`: `50.000` pedidos (0 nulos, 0 duplicados); **`1.020` ventas huérfanas (`2,04 %`)**; `48.980` ventas válidas.
   - `logs.txt`: `100.000` líneas válidas sintácticamente (`59.934` INFO, `20.076` ERROR, `19.990` WARN); `7.339` de usuarios inexistentes (`1.470` coinciden con ERROR); **`25.945` trazas eliminadas** (`ERROR ∪ usuario inexistente`), `74.055` válidas.
   - Gold ETL / ELT: `4.999` clientes con ventas válidas (1 cliente sin pedidos: `id_cliente=230`), ingresos totales válidos **`12.449.274`** (`2.348` empates de `total_ingresos`, de ahí la obligatoriedad de `nombre ASC`).
   - Top 1 cliente: `Cliente_3371` (`ES`) con `6.494`.
   - Ventas por país: `CO: 3.243.769`, `ES: 3.107.445`, `AR: 3.055.151`, `MX: 3.042.909`.
   - Top `[WARN]` (usuarios válidos): líder `1989` (`12`), seguido de empate a `11` entre **6 usuarios** (`511, 1389, 2055, 3000, 4515, 5084`).
   - *Si un cambio altera alguna cifra golden, detenerse e investigar la causa raíz; nunca ajustar tests para tapar un error.*

---

## 5. Estándares de código (Python, Pandas y SQL)

- **Ejecución universal:** todos los scripts en `src/` deben funcionar tanto con `python src/<script>.py` como con `python -m src.<script>` desde la raíz del repositorio, usando `src/common.py` (`pathlib.Path`) sin rutas absolutas hardcodeadas.
- **Comentarios didácticos obligatorios:** explicar el *por qué* de cada bloque (Extract, Transform, Load, integridad referencial, manejo de tipos y SQL) porque es un criterio directo de evaluación.
- **Estilo Python:** type hints en funciones públicas, docstrings claros, funciones pequeñas y puras, punto de entrada `main()` protegido por `if __name__ == "__main__":`. Formateo y lint con `ruff`.
- **Pandas:** evitar `inplace=True`, evitar `iterrows()` para lógica de negocio, usar operaciones vectorizadas (`.isin()`, `.merge()`, `.groupby()`, `.str.extract()`) y tipos explícitos.
- **SQLite / SQL (Tarea B):** definir la consulta SQL como constante multilínea legible y comentada, usar alias explícitos (`v`, `c`), prohibido `SELECT *`, prohibido `LEFT JOIN` para la tabla Gold (debe ser `INNER JOIN`), y cerrar siempre la conexión con `with sqlite3.connect(...)` / `try ... finally: conn.close()`.

---

## 6. Flujo Git y Pull Requests

- **Un issue = una rama = un PR enfocado.**
- Convención de ramas: `feat/<n>-<capa>-<slug>` o `docs/<n>-<slug>` (ej. `feat/2-bronze-quality-analysis`).
- Convención de commits (Conventional Commits): `feat(bronze): ...`, `feat(silver): ...`, `feat(etl): ...`, `feat(elt): ...`, `test(compare): ...`, `docs(layers): ...`, `chore(setup): ...` referenciando `(#N)`.
- No tocar archivos fuera de los **Archivos propios** declarados en el issue salvo necesidad justificada en el PR.

---

## 7. Trazabilidad obligatoria de Prompts e IA

Esta práctica requiere documentar los prompts usados para lograr el objetivo:

1. **Cada prompt relevante** (que genere arquitectura, código, SQL, tests o redacción de informes) debe registrarse:
   - En un fichero numerado en `docs/prompts/NNN-slug.md` usando `docs/prompts/_TEMPLATE.md`.
   - Añadiendo la entrada a la tabla de `docs/prompts/INDEX.md`.
   - Resumiendo la fase y verificación en `docs/ai_usage.md` (siguiendo el formato consolidado del equipo).
2. **Nunca copiar salidas de IA sin verificarlas:** toda afirmación numérica en la documentación o informe debe contrastarse con `reports/*.json` o la salida real de los scripts/tests.

---

## 8. Prohibiciones explícitas

- Modificar a mano ficheros en `data_lab/raw/` o `data_lab/bronze/` o editar CSVs de salida manualmente.
- Subir bases de datos SQLite binarias (`*.db`) o paquetes `.zip` de entrega generados a `main`.
- Desactivar, saltar o debilitar tests para hacer pasar CI.
- Añadir dependencias externas sin justificarlas en el PR y fijarlas en `requirements.txt` / `pyproject.toml`.
- Inventar cifras o desviar el esquema de `reporte_gold_etl.csv` / `reporte_gold_elt.csv`.

---

## 9. Definition of Done (DoD) por issue

Un issue solo puede marcarse como completado cuando cumple TODOS estos puntos:
- [ ] Scripts ejecutados de principio a fin con código de salida `0` (`python src/...` y `python -m src....`).
- [ ] `pytest -v` y `ruff check src scripts tests` en verde (a partir de su activación).
- [ ] Documentación de la capa afectada actualizada (`docs/layers/{bronze,silver,gold}.md` según corresponda).
- [ ] Prompts utilizados registrados en `docs/prompts/` (`INDEX.md`) y resumidos en `docs/ai_usage.md`.
- [ ] Cifras verificadas contra `reports/*.json` y coherentes con las cifras golden.
