# PIXEL Tags v1 — Guía rápida de instalación

**Estado real:** prototipo con revisión estática. No declarar listo para producción hasta completar las pruebas de esta guía en un servidor privado de YAGPDB.

## Qué incluye

- **CC1 — Consulta**: ayuda, lista hasta 15 tags y publica tags de texto o embeds guardados como JSON.
- **CC2 — Administración**: crear, editar, previsualizar y borrar tags de texto. Requiere permiso Administrador.
- **CC3 — Embeds JSON**: prototipo separado para guardar embeds JSON. Requiere permiso Administrador.
- Los tres comandos comparten la base de datos global de YAGPDB: usuario DB `0`, clave `pixeltags_v1:tag:<nombre>`.

## Instalación

Hazlo primero en un servidor privado o canal de pruebas. No sustituyas comandos activos sin guardar una copia de su código.

1. Abre el panel de YAGPDB y entra en **Custom Commands**.
2. Crea un comando nuevo con tipo **Command**, trigger `tag`, y pega el bloque de código de [CC1 — Consulta](./CC1-CONSULTA.md). Guarda y habilítalo.
3. Crea otro comando tipo **Command**, trigger `tag-admin`, y pega el bloque de [CC2 — Administración](./CC2-ADMINISTRACION.md). Guarda y habilítalo.
4. Solo para probar embeds, crea un tercer comando tipo **Command**, trigger `tag-admin-embed`, y pega el bloque de [CC3 — Embeds JSON](./CC3-EMBEDS-JSON.md). Guarda y habilítalo.
5. Confirma el activador real del servidor. En los ejemplos de esta guía, reemplaza `<activador>` por el activador que tengas configurado; no escribas los signos `<>` literalmente.
6. Comprueba que no haya otros comandos con los mismos triggers y que los CC estén habilitados.

## Prueba mínima obligatoria

Ejecuta las pruebas en este orden y marca los resultados en [PRUEBAS.md](./PRUEBAS.md):

1. `<activador>tag` — debe mostrar la ayuda.
2. `<activador>tag lista` — debe informar que la lista está vacía, si aún no hay tags.
3. `<activador>tag-admin` — como administrador, debe mostrar la ayuda.
4. `<activador>tag-admin crear prueba Hola desde PIXEL Tags` — debe confirmar la creación.
5. `<activador>tag lista` — debe incluir `prueba`.
6. `<activador>tag prueba` — debe publicar el texto.
7. Prueba editar, ver y borrar usando un tag temporal; verifica también que una cuenta sin Administrador no pueda administrarlos.
8. Para CC3, crea primero un embed JSON sencillo en el servidor privado y publícalo con `<activador>tag <nombre>`. Comprueba también JSON con `fields` y JSON inválido; confirma el comportamiento de `try/catch` en runtime antes de confiar en el manejo de errores.

## Límites conocidos

- La lista muestra como máximo 15 tags y no tiene paginación.
- CC2 solo crea/edita tags de texto. No uses CC2 para editar un registro `embed-json`.
- CC3 y la conversión/publicación de embeds siguen siendo experimentales hasta completar pruebas reales.
- No hay soporte implementado todavía para adjuntos de imagen gestionados por el tag, alias, permisos configurables por tag ni importación/exportación.
- No hay prueba automática contra el runtime de YAGPDB desde este repositorio; la revisión estática no demuestra que los comandos funcionen en el servidor.

## Archivos

- [CC1 — Consulta](./CC1-CONSULTA.md)
- [CC2 — Administración](./CC2-ADMINISTRACION.md)
- [CC3 — Embeds JSON (experimental)](./CC3-EMBEDS-JSON.md)
- [Matriz de pruebas](./PRUEBAS.md)
