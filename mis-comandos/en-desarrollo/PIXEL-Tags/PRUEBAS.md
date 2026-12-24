# PIXEL Tags v1 — Matriz de pruebas

**Estado:** pruebas documentadas; todavía no ejecutadas en un servidor YAGPDB real.

## Antes de probar

- [ ] Crear CC1 con trigger type **Command** y trigger `tag`.
- [ ] Crear CC2 con trigger type **Command** y trigger `tag-admin`.
- [ ] Crear CC3 con trigger type **Command** y trigger `tag-admin-embed` solo si se van a probar embeds; es un prototipo separado.
- [ ] Confirmar el activador real del servidor; ambos códigos usan `.ServerPrefix` en sus mensajes de ayuda.
- [ ] Hacer las primeras pruebas en un canal privado de pruebas.
- [ ] No importar ni editar datos de producción: CC2 administra tags de texto; CC3 y la publicación de embeds JSON siguen siendo experimentales y requieren pruebas en un servidor privado.
- [ ] Confirmar que ambos CC están habilitados y que no existe otro comando con el mismo trigger que interfiera.

## CC1 — Consulta

| Prueba | Acción | Resultado esperado |
|---|---|---|
| C1-01 | Ejecutar el activador + `tag` | Embed de ayuda con el activador real |
| C1-02 | Ejecutar el activador + `tag lista` sin tags guardados | Mensaje de lista vacía |
| C1-03 | Crear un tag de prueba desde CC2 y ejecutar `tag lista` | El tag aparece en la lista |
| C1-04 | Ejecutar `tag bienvenida` para un tag existente de texto | Publica exactamente el contenido guardado |
| C1-05 | Consultar un nombre inexistente | Mensaje controlado de tag no encontrado |
| C1-06 | Consultar un nombre con espacios o caracteres no admitidos | Mensaje de nombre no válido |
| C1-07 | Consultar un registro de tipo distinto de texto (solo en entorno de prueba) | No intenta publicarlo como texto; informa que el tipo no está soportado |
| C1-08 | Guardar más de 15 tags de prueba | La lista muestra hasta 15; no debe asumirse que hay paginación |

## CC2 — Administración y permisos

| Prueba | Acción | Resultado esperado |
|---|---|---|
| C2-01 | Ejecutar `tag-admin` como administrador | Embed de ayuda con el activador real |
| C2-02 | Ejecutar `tag-admin` con una cuenta sin permiso Administrador | Acceso denegado |
| C2-03 | Crear `bienvenida` con texto | Se guarda y confirma la creación |
| C2-03b | Crear un tag con texto vacío/espacios | Rechaza el contenido vacío |
| C2-04 | Intentar crear `bienvenida` otra vez | Advierte que ya existe; no sobrescribe |
| C2-05 | Intentar crear un nombre con espacios, tildes o símbolos | Rechaza el nombre |
| C2-05b | Intentar editar un tag usando un nombre inválido | Rechaza el nombre sin ejecutar la consulta/edición de DB |
| C2-06 | Crear un tag sin texto suficiente | Muestra uso correcto |
| C2-07 | Crear o editar texto superior a 1800 caracteres | Rechaza el contenido largo |
| C2-08 | Ver un tag existente | Muestra vista previa |
| C2-08b | Ver un nombre inválido o un tag embed | Rechaza el nombre o informa que no es un tag de texto |
| C2-09 | Editar un tag existente | Actualiza el contenido |
| C2-09b | Editar un tag con texto vacío | Rechaza el cambio y conserva el contenido anterior |
| C2-10 | Editar o ver un tag inexistente | Mensaje controlado de tag no encontrado |
| C2-11 | Borrar sin escribir `confirmar` | No borra; explica la confirmación requerida |
| C2-12 | Borrar con confirmación explícita un tag de prueba | Elimina el tag y confirma |
| C2-13 | Consultar el tag borrado desde CC1 | Mensaje de tag no encontrado |
| C2-14 | Intentar editar desde CC2 un tag de tipo `embed-json` | Rechaza la edición y conserva el embed sin cambios |

## CC3 — Embeds JSON (prototipo; solo servidor de pruebas)

| Prueba | Acción | Resultado esperado |
|---|---|---|
| E3-01 | Ejecutar el comando sin argumentos suficientes | Muestra el uso correcto |
| E3-02 | Intentar crear un embed con nombre inválido | Rechaza el nombre |
| E3-03 | Intentar duplicar un nombre existente | No sobrescribe el tag |
| E3-04 | Probar JSON válido con title y description | Guarda el JSON original como tipo `embed-json` |
| E3-05 | Probar JSON mal formado en canal de pruebas | Registrar el error exacto; todavía no se garantiza respuesta controlada |
| E3-06 | Probar JSON multilínea con activador personalizado | La extracción conserva el JSON completo |
| E3-07 | Consultar un tag `embed-json` válido desde CC1 | Publica el embed con `cembed`; pendiente de prueba real |
| E3-08 | JSON con `author`, `footer`, `image` y `thumbnail` anidados | CC1 normaliza los objetos anidados antes de llamar a `cembed`; comprobar en runtime |
| E3-09 | JSON con `fields` como arreglo de objetos | CC1 transforma cada elemento en `sdict` y conserva `inline`; comprobar en runtime |
| E3-10 | `author`, `footer`, `image` o `thumbnail` como texto/número en vez de objeto | CC3 rechaza la estructura antes de guardar |
| E3-11 | `fields` como texto u objeto en vez de lista | CC3 rechaza la estructura antes de guardar |
| E3-12 | `fields` con más de 25 elementos | CC3 rechaza la estructura antes de guardar |
| E3-13 | Un elemento de `fields` sin `name`/`value` o con valores no textuales | CC3 rechaza la estructura antes de guardar |

**Advertencia:** CC3 valida tipos básicos de objetos anidados y `fields` antes de guardar; CC1 normaliza esos objetos antes de `cembed`. Ambos cambios siguen pendientes de prueba en un servidor real. `jsonToSdict` devuelve error con JSON inválido y no se ha confirmado una forma de capturarlo dentro del template; no probar JSON inválido en producción. El trigger de CC3 es `tag-admin-embed`, separado de `tag-admin`.

## Integridad y límites

- [ ] Confirmar que CC1 y CC2 usan la misma clave `pixeltags_v1:tag:<nombre>` y el mismo usuario DB global `0`.
- [ ] Confirmar que editar un tag de texto no afecta otros tags.
- [ ] Verificar que CC2 rechaza la edición de registros que no sean `text`; probarlo con un embed de prueba y confirmar que sigue publicándose.
- [ ] Revisar los logs del editor de YAGPDB si cualquier CC devuelve error de plantilla.
- [ ] Releer el bloque completo de CC1 después de cada edición: confirmar que cada `if/else` está balanceado y que la rama `embed-json` no contiene lógica duplicada.
- [ ] Registrar aquí fecha, responsable y resultado real de cada prueba antes de marcarla como superada.

## Criterio para declarar v1 lista

No declarar PIXEL Tags v1 como lista hasta completar todas las pruebas críticas de consulta, creación, edición, borrado y permisos en un servidor de prueba. La revisión estática y la existencia de estos archivos no demuestran que el runtime haya funcionado.

## Archivos del prototipo

- [CC1 — Consulta](./CC1-CONSULTA.md)
- [CC2 — Administración](./CC2-ADMINISTRACION.md)
- [CC3 — Embeds JSON (prototipo)](./CC3-EMBEDS-JSON.md)

## Fuentes oficiales consultadas

- [YAGPDB — Custom Commands](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/custom-commands/commands.md)
- [YAGPDB — funciones de plantillas](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/templates/functions.md)
- [YAGPDB — sintaxis y datos](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/templates/syntax-and-data.md)
