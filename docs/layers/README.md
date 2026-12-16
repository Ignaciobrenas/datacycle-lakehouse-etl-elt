# Documentación de Capas de Datos (Medallion Architecture)

Esta carpeta contiene la documentación técnica completa de cada capa del Data Lakehouse:

- `docs/layers/bronze.md` *(pendiente — Issue `#2`)* — Datos crudos inmutables, formatos, perfilado forense de calidad y anomalías detectadas.
- `docs/layers/silver.md` *(pendiente — Issue `#4`)* — Limpieza, normalización de tipos, integridad referencial, cuarentenas y enriquecimiento transaccional.
- `docs/layers/gold.md` *(pendiente — Issue `#5`)* — Entregables analíticos de negocio (Fase 3) y resultados consolidados ETL/ELT.

---

## Plantilla obligatoria para cada documento de capa

Cada archivo (`bronze.md`, `silver.md`, `gold.md`) debe incluir exactamente estas secciones para mantener trazabilidad completa:

1. **Propósito de la capa** y reglas de gobernanza (qué puede leer y escribir).
2. **Origen y linaje** (entradas exactas, script generador y salidas producidas).
3. **Esquema y diccionario de columnas** (nombre, tipo Pandas/SQL, nulabilidad, rango/valores permitidos, ejemplo real).
4. **Reglas de calidad y transformación aplicadas** (integridad referencial, regex, casting, desempates).
5. **Registros descartados / cuarentena y motivo** (conteos exactos, porcentajes y balance de conservación `entrada = válidos + descartados`).
6. **Volúmenes verificados** (referenciando `reports/*.json`).
7. **Cómo regenerar la capa** (comando exacto desde la raíz del repo).
8. **Tests que protegen la capa** (referencia a `tests/test_*.py`).
