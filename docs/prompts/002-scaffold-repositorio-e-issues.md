# Prompt 002 — Creación del repositorio, scaffold alineado al perfil de data e issues ordenados

- **Fecha:** 2026-12-16
- **Issue / PR:** Fase 0 (Scaffold inicial y tablero de issues)
- **Capa / Área:** `setup` · `docs` · `prompts`
- **Herramienta y modelo:** Google Antigravity CLI (Gemini 4 Neon)
- **Artefactos producidos / modificados:** Repositorio `Ignaciobrenas/datacycle-lakehouse-etl-elt`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `PLAN.md`, `README.md`, `requirements.txt`, `pyproject.toml`, `.gitignore`, `.gitattributes`, `data_lab/raw/*`, `data_lab/bronze/*`, `docs/decisions.md`, `docs/layers/README.md`, `docs/prompts/*`, `docs/ai_usage.md`, `.github/*`, etiquetas e issues `#1`–`#12`.

---

## 1. Objetivo y contexto previo
Crear el repositorio local y remoto en GitHub siguiendo el estilo, convenciones, etiquetas y estructura del repositorio de referencia del perfil de data (`Ignaciobrenas/datacycle-mini-lakehouse`), incorporando `AGENTS.md`, verificación SHA-256 de los datos crudos, documentación base de capas y prompts, y los 12 issues ordenados en GitHub listos para trabajar.

## 2. Prompt literal utilizado
> crea el repositorio y los issues , dejalo todo preparado como el repositorio de mi perfil de data

## 3. Resumen de la respuesta / salida generada
- Inspección de `Ignaciobrenas/datacycle-mini-lakehouse` vía GitHub CLI (`gh`) para replicar nomenclatura (`datacycle-*`), carpetas (`data_lab/{bronze,silver,gold}`, `src/`, `docs/`), estilo de `README.md`, `PLAN.md`, `docs/ai_usage.md`, etiquetas de colores por capa y formato de checklist en los issues.
- Copia de `lakehouse_data.zip` a `data_lab/raw/`, cálculo de su SHA-256 (`6eae58c074f3518dc41e75a48f59190a8dfea3973a89e97d58ebc7ea9a92e261`) y extracción inmutable en `data_lab/bronze/`.
- Redacción completa de `AGENTS.md`, `PLAN.md`, `README.md`, `docs/decisions.md`, sistema de documentación de capas y trazabilidad de prompts, y plantillas de PR/Issue.
- Creación del repositorio público `Ignaciobrenas/datacycle-lakehouse-etl-elt`, push inicial a `main`, configuración de topics/etiquetas y creación secuencial de los issues `#1` a `#12`.

## 4. Revisión crítica (qué se aceptó, qué se ajustó o rechazó)
- **Aceptado:** convención `data_lab/` y formato de issues con `**Archivos propios:**`, `**Depende de:**`, checklist verificable con cifras reales y `**Hecho cuando:**`.
- **Mejoras respecto a U2 (`datacycle-mini-lakehouse`):** adición de `AGENTS.md`, checksum SHA-256 del ZIP original, carpeta `docs/prompts/` con plantillas e índice, carpeta `docs/layers/` dedicada por capa, `pyproject.toml` con configuración de `pytest`/`ruff` y plantillas `.github/`.

## 5. Verificación realizada
- Comprobación de hashes SHA-256 de `lakehouse_data.zip` y de los tres ficheros extraídos en `data_lab/bronze/`.
- Verificación de `git status`, `git log`, push a `origin/main` y listado completo de etiquetas e issues `#1`–`#12` en GitHub con `gh`.
