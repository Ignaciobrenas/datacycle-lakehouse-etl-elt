# Evidencia de Uso de IA — Activity 1: Data Lakehouse Architecture (ETL vs. ELT)

Documento consolidado de trazabilidad del uso de Inteligencia Artificial para la entrega de **Datacycle (Unidad 3 · Curso 2026-27 · Stucom Pelai)**, enlazado con el registro individual de prompts en [`docs/prompts/INDEX.md`](prompts/INDEX.md).

---

## 0. Fase 0 · Análisis del enunciado, perfilado de Bronze y preparación del repositorio (`@Ignaciobrenas`)

### Prompt 001 · Lectura del PDF y diseño del plan
- **Herramienta y modelo:** Google Antigravity CLI (`Claude Sonnet 5.5`)
- **Registro detallado:** [`docs/prompts/001-analisis-pdf-y-plan.md`](prompts/001-analisis-pdf-y-plan.md)
- **Objetivo:** Analizar en profundidad el PDF de la práctica, perfilar el dataset real (`lakehouse_data.zip`) y diseñar un plan reproducible con `AGENTS.md`, documentación de capas/prompts e issues ordenados.
- **Salidas y hallazgos verificados:**
  - Contraste del enunciado con la guía técnica del PDF y con los ficheros reales (`clientes.json`, `ventas.csv`, `logs.txt`).
  - Cifras golden obtenidas directamente del dataset: `5.000` clientes, `50.000` ventas (`1.020` huérfanas = `2,04 %`, `48.980` válidas), `100.000` logs (`20.076` `ERROR`, `7.339` usuarios inexistentes, `25.945` trazas a descartar), ingresos válidos totales `12.449.274`, y detección del empate a `11` `[WARN]` entre 6 usuarios válidos (`511, 1389, 2055, 3000, 4515, 5084`).

### Prompt 002 · Creación del repositorio, `AGENTS.md`, scaffold e issues ordenados
- **Herramienta y modelo:** Google Antigravity CLI (`Gemini 4 Neon`)
- **Registro detallado:** [`docs/prompts/002-scaffold-repositorio-e-issues.md`](prompts/002-scaffold-repositorio-e-issues.md)
- **Objetivo:** Preparar el repositorio local y remoto (`Ignaciobrenas/datacycle-lakehouse-etl-elt`) replicando las convenciones del repositorio hermano `Ignaciobrenas/datacycle-mini-lakehouse`, con verificación SHA-256 de datos, `AGENTS.md`, documentación base de capas y prompts, y los 12 issues ordenados en GitHub.
- **Salidas generadas:**
  - Scaffold inicial en `main` (`AGENTS.md`, `PLAN.md`, `README.md`, `pyproject.toml`, `requirements.txt`, `data_lab/raw/`, `data_lab/bronze/`, `docs/decisions.md`, `docs/layers/README.md`, `docs/prompts/`, `.github/`).
  - Etiquetas por capa/paradigma y 12 issues secuenciales (`#1`–`#12`) con dependencias y criterios de aceptación verificables.

---

## 1. Infraestructura y Capa Bronze *(Issues `#1`, `#2`)*
> Pendiente de completar conforme se resuelvan los issues `#1` y `#2`. Cada entrada debe enlazar su fichero `docs/prompts/NNN-*.md`.

## 2. Capa Silver *(Issues `#3`, `#4`)*
> Pendiente de completar conforme se resuelvan los issues `#3` y `#4`.

## 3. Capa Gold y Comparativa ETL vs. ELT *(Issues `#5`, `#6`, `#7`, `#8`)*
> Pendiente de completar conforme se resuelvan los issues `#5`–`#8`.

## 4. Documentación, Informe Final y Entrega *(Issues `#9`, `#10`, `#11`, `#12`)*
> Pendiente de completar conforme se resuelvan los issues `#9`–`#12`.
