# Instrucciones permanentes

Antes de responder cualquier pregunta sobre YAGPDB, consulta primero los archivos de `docs/` y `COMMANDS.md` de este repositorio. Si la documentación no cubre la duda, indícalo y sugiere actualizarla.

## Reglas de uso
1. Prioriza los archivos locales y verifica las referencias enlazadas cuando sea necesario.
2. Distingue entre contenido documentado, ejemplos comunitarios y recomendaciones.
3. No afirmes que un CC funciona sin revisar su sintaxis, permisos y condiciones de activación.
4. Conserva la atribución, la licencia y los enlaces de la fuente al copiar o adaptar contenido.
5. Si la respuesta no está cubierta por la documentación local, dilo explícitamente y propone documentar la solución tras verificarla.

## Cuando creemos un Custom Command
1. Guarda cada CC propio en `mis-comandos/`, en un archivo Markdown independiente.
2. Usa `mis-comandos/PLANTILLA.md` y conserva el código completo, el trigger exacto, las variables de base de datos, los permisos, la instalación y las pruebas.
3. Empieza en `en-desarrollo/`; muévelo a `en-pruebas/` cuando esté listo para validación y a `listos/` solo después de probarlo.
4. Si se reemplaza o retira, muévelo a `archivados/` y explica el motivo.
5. Si un CC depende de otro, documenta la dependencia y enlaza ambos archivos.
6. No guardes tokens, contraseñas ni datos privados.
7. No inventes resultados de pruebas: indica claramente qué se revisó por código y qué se probó realmente en YAGPDB.
