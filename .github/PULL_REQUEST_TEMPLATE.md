## Resumen del cambio
- Resuelve el issue: Closes #<numero>
- Capa / área afectada: `setup` / `bronze` / `silver` / `gold` / `etl` / `elt` / `docs`

## Qué se ha hecho
- ...

## Verificación
- [ ] Scripts ejecutados correctamente desde la raíz (`python src/...` y `python -m src....`)
- [ ] `pytest -v` pasa sin errores (cuando aplique)
- [ ] `ruff check src scripts tests` sin avisos
- [ ] Cifras contrastadas con `reports/*.json` y coherentes con las cifras golden de `AGENTS.md`

## Documentación y trazabilidad de IA
- [ ] Documentación de la capa actualizada en `docs/layers/` (si aplica)
- [ ] Prompts utilizados registrados en `docs/prompts/` (`INDEX.md`) y resumidos en `docs/ai_usage.md` (o marcado "No se utilizó IA")
- [ ] Sin modificaciones manuales en `data_lab/raw/` ni `data_lab/bronze/`
