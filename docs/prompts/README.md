# Registro y Trazabilidad de Prompts de IA (`docs/prompts/`)

Uno de los objetivos clave de esta práctica de Python orientado a la IA es mantener una **trazabilidad completa y verificable** de todos los prompts utilizados para diseñar, implementar, probar y documentar el Data Lakehouse.

## Política de registro

1. Cada prompt relevante que produzca planificación, código Python, consultas SQL, tests o documentación se registra en un fichero propio numerado secuencialmente: `NNN-slug-descriptivo.md` (por ejemplo: `003-bronze-quality-analysis.md`).
2. Usa siempre la plantilla [`_TEMPLATE.md`](_TEMPLATE.md).
3. Añade la fila correspondiente en [`INDEX.md`](INDEX.md) vinculando el prompt con su Issue/PR y los archivos generados.
4. Resume los hitos de cada fase/issue en [`../ai_usage.md`](../ai_usage.md) para disponer de una vista ejecutiva consolidada (mismo formato que `datacycle-mini-lakehouse`).
5. **Regla de oro:** nunca copiar una salida generada por IA sin ejecutarla y verificarla contra los datos reales y tests. Documenta siempre qué se aceptó, qué se corrigió y cómo se verificó.
