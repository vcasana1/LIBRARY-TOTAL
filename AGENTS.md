# Normas permanentes de LIBRARY-TOTAL

- El repositorio vivo debe tener el nombre estable `LIBRARY-TOTAL`, sin fecha. No incorporar fechas de última actualización a nombres de repositorios, carpetas o archivos de uso permanente.
- Registrar la fecha real de la última incorporación en `INDEX.md`, en el historial de Git y en las tablas históricas cuando correspondan. Una fecha histórica explícita (p. ej. `CAMBIOS_2026-12-20.md`) no es una fecha de actualización del repositorio.
- Al añadir PDF, comprobar el documento original, autor, título, año, páginas, DOI o procedencia y SHA-256. Mantener el catálogo completo, la numeración consecutiva por orden alfabético ASCII y las referencias cruzadas actualizadas en una sola operación. Registrar el mapa de renumeración y no alterar las tablas históricas de cambios anteriores.
- Antes de cerrar cada incorporación, verificar en el árbol final de `main` que todos los PDF citados en `INDEX.md`, `FUENTES.json` y `REFERENCIAS_TP-v22.md` existen y que el recuento y la fecha de `INDEX.md` coinciden con la incorporación real. No anunciar cambios que no se hayan comprobado en GitHub.
- Para referencias bibliográficas persistentes, utilizar DOI, autor/año/título o enlaces Git fijados a un commit, no depender exclusivamente de números que pueden cambiar al renumerar.
