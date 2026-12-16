# Prompt 001 — Lectura del PDF, perfilado de Bronze y diseño del plan

- **Fecha:** 2026-12-16
- **Issue / PR:** Fase 0 (Planificación inicial)
- **Capa / Área:** `setup` · `bronze` · `docs`
- **Herramienta y modelo:** Google Antigravity CLI (Claude Sonnet 5.5)
- **Artefactos producidos / modificados:** Plan maestro del repositorio, borrador de `AGENTS.md`, inventario de inconsistencias del PDF y cifras golden preliminares.

---

## 1. Objetivo y contexto previo
Leer el enunciado oficial en PDF (*Activity 1 · Unidad 3: Building a Data Lakehouse Architecture (ETL vs. ELT)*), inspeccionar los archivos reales dentro de `lakehouse_data.zip` y diseñar un plan reproducible con `AGENTS.md`, estructura de repositorio, documentación de capas y prompts, e issues ordenados.

## 2. Prompt literal utilizado
> necesito que te leas el pdf de ahi, leetelo bien , y desarrolla un plan para crear un repositorio , un agents.md, dime todo lo que se tiene que ahcer y prompenme los issues ordenados por orden . tienen que ser correctos, ya que esto es para practicar python orientado a la IA , tenemos que conseguir un repositorio que permita reproducir los resultados, todo bien explicado, con documentacion de todas las capas de datos y documentacion de los promnts usados para consiguir hacer el objetivo de la practica

## 3. Resumen de la respuesta / salida generada
- Extracción y análisis de las 5 páginas del PDF (Introducción, Bronze, Tarea A ETL, Tarea B ELT con guía SQLite, Fases Medallion 1–3, Cuestionario de Reflexión y Criterios de Entrega).
- Perfilado real con Python/Pandas sobre `lakehouse_data.zip`:
  - `clientes.json`: `5.000` registros (`100..5099`), sin nulos ni duplicados.
  - `ventas.csv`: `50.000` registros, `1.020` ventas huérfanas (`2,04 %`), `48.980` válidas.
  - `logs.txt`: `100.000` líneas (`59.934` INFO, `20.076` ERROR, `19.990` WARN), `7.339` usuarios inexistentes (`1.470` coinciden con ERROR), `25.945` trazas eliminadas.
  - Gold: `4.999` clientes con ventas (`id_cliente=230` sin compras), `12.449.274` ingresos totales, empate a `11` `[WARN]` tras `1989` (`12`) *(inicialmente contado como 5 usuarios en el resumen del plan y corregido a 6 tras auditoría automatizada: `511, 1389, 2055, 3000, 4515, 5084`)*.
- Detección de incoherencias en la guía técnica del PDF (`clients.json`/`sales.csv`/`bronze_clientes`/`gold_elt_report.csv` vs. enunciado) y ausencia del script generador del profesor.
- Propuesta de estructura de repositorio, `AGENTS.md`, política de prompts y lista ordenada de issues.

## 4. Revisión crítica (qué se aceptó, qué se ajustó o rechazó)
- **Aceptado:** todas las cifras verificadas sobre el ZIP, las decisiones técnicas D1–D8 y el enfoque de cuarentena explícita + equivalencia estricta ETL ≡ ELT.
- **Ajustado en auditoría posterior:** al verificar programáticamente las cifras golden se detectó que eran **6** los usuarios válidos empatados con `11` `[WARN]` (faltaba incluir `5084`), corrigiéndose en `AGENTS.md`, `PLAN.md`, `docs/decisions.md` y el Issue `#5`.
- **Ajustado en el Prompt 002:** se alineó la estructura (`data_lab/`, `src/`, `docs/ai_usage.md`, `PLAN.md`) y las etiquetas con el repositorio previo del perfil de data (`Ignaciobrenas/datacycle-mini-lakehouse`), consolidando las tareas en 12 issues sin redundancias con el scaffold inicial.

## 5. Verificación realizada
- Lectura completa del PDF página a página (páginas 1–5).
- Ejecución de script Python de perfilado directo sobre `clientes.json`, `ventas.csv` y `logs.txt` extraídos del ZIP original.
