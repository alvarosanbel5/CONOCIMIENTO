# CLAUDE.md · Base de conocimiento de Álvaro

Este repositorio es la memoria de conocimiento compartida entre todos los proyectos de Álvaro (Key Health, marca personal, 38N, finanzas personales, instituto, Eco/eleko…). No contiene código: contiene ideas aprendidas de charlas, vídeos, libros y decisiones, ya resumidas y aplicadas a sus proyectos.

## Cómo leerlo
1. Empieza por `README.md`: es el índice, con una línea por documento.
2. Lee **solo** los documentos del tema que toca (p. ej. `recursos/fundraising/` si la pregunta es sobre inversión). No cargues todo el repo.
3. Cada documento tiene cabecera YAML con `tema` y `aplica_a`: úsala para filtrar.
4. La sección **«Cómo aplicarlo a mis proyectos»** de cada documento es lo más útil: parte de ahí.
5. Distingue lo que dice la fuente (hecho de la fuente) de lo que añadió Claude (opinión o adaptación). Si algo depende de leyes, precios o fechas, verifícalo antes de usarlo: puede haber cambiado.

## Cómo añadir conocimiento
- Un archivo `.md` por fuente, en `recursos/<tema>/`, con nombre en minúsculas y guiones.
- Cabecera YAML: `titulo`, `fuente`, `tipo`, `tema`, `añadido`, `aplica_a`.
- Estructura: ideas clave (resumidas, nunca la transcripción entera) → matices o avisos (p. ej. diferencias España/EE. UU.) → «Cómo aplicarlo a mis proyectos».
- Si Álvaro pide guardar también la transcripción, va aparte, limpia (sin marcas de tiempo), en `recursos/<tema>/transcripciones/` con el mismo nombre de archivo. El documento principal sigue siendo el resumen.
- Añade una línea al índice de `README.md` en la misma tarea.
- Si un tema nuevo no encaja en las carpetas existentes, crea `recursos/<tema-nuevo>/` y añádelo al índice.

## Reglas
- Español, directo, sin relleno.
- Nada de datos privados sensibles (contraseñas, datos de salud, DNI, cuentas bancarias). Las decisiones de negocio sí.
- Si una idea nueva contradice algo ya escrito aquí, dilo y actualiza el documento antiguo en lugar de dejar dos versiones.
