# PIXEL Tags v1 — Diseño técnico

- **Estado:** diseño revisado; CC1 de consulta de texto creado como prototipo y revisado estáticamente. Aún no probado en un servidor YAGPDB; faltan CC2/CC3 y pruebas de integración.
- **Proyecto:** PIXELITO BLOX
- **Prefijo elegido:** `;tag` (invocación explícita para evitar capturar todo `;...`).
- **Contenido:** texto, enlaces, imágenes y embeds; JSON de embed como modo de entrada.
- **Permisos:** administradores y roles configurables.
- **Estadísticas:** no en v1.
- **Papelera:** descartada.
- **Objetivo de arquitectura:** 3 Custom Commands (CC); cifra de diseño, pendiente de validar en pruebas reales.

## 1. Objetivo y decisiones

Crear un sistema propio de tags/snippets para guardar respuestas reutilizables y publicarlas desde YAGPDB. Debe ser fácil de mantener, seguro frente a entradas no autorizadas y compatible con otros CCs del servidor.

Se mantiene `;tag <nombre>` como invocación principal. No usar un trigger genérico `;` ni alias directos como `;reglas` hasta auditar los triggers que ya están instalados. La documentación local indica que los triggers de tipo **Command** añaden el activador del servidor al texto configurado; el activador real debe confirmarse en el panel de YAGPDB antes de crear los CCs.

## 2. Arquitectura objetivo: 3 CCs

### Enrutamiento de comandos (pendiente de validar)
La interfaz pública debe seguir siendo uniforme: `;tag ...` para consultas y administración, y `;tag importar` / `;tag exportar` para las operaciones de datos. No se deben cambiar estos comandos a `;tag-admin` y `;tag-import` solo para facilitar la configuración de triggers.

La opción preferida es un único trigger de tipo **Command** con texto `tag` como punto de entrada, y delegación interna a los CC auxiliares solo si la sintaxis real de `execCC` y el contexto de argumentos se verifican en un prototipo. Si la delegación no resulta fiable o supera límites, se simplificará a un único CC enrutador antes de añadir dependencias. No configurar `Exact Match` para el comando principal, porque no capturaría subcomandos con argumentos.

### CC 1 — Consulta
- Punto de entrada preferido: comando `tag` que acepta `;tag` y sus argumentos, sujeto a confirmar el activador del servidor.
- Publicar tags de texto, enlaces, imágenes y embeds guardados.
- Listar y paginar con `;tag lista [página]`.
- Búsqueda parcial, sugerencias, categorías, alias e información.
- No usar un CC global de reacciones para la paginación inicial.

### CC 2 — Administración
- Crear, editar y borrar con confirmación explícita.
- Vista previa antes de guardar.
- Administración de alias, categorías y roles autorizados.
- Comprobar permisos dentro del código antes de cualquier escritura.
- Permitir construir embeds mediante campos y mediante JSON validado.

### CC 3 — Importación, exportación y diagnóstico
- Exportar/importar colección de tags en JSON.
- Validar estructura, nombres duplicados, alias y límites antes de aplicar una importación.
- Diagnóstico administrativo de configuración y datos.
- No ejecutar importaciones parcialmente si falla una validación: validar primero y guardar después, en la medida que lo permita la DB de YAGPDB.

La separación en tres CCs es una **meta de diseño, no una garantía**. Debe preservarse una sola interfaz `;tag ...`. Antes de decidir que el router llame a los CC auxiliares, se debe probar `execCC`, el paso de argumentos y el contexto de usuario/canal; no se deben inventar triggers mutuamente excluyentes que rompan los comandos previstos. Si delegar añade fragilidad, es preferible reducir a un router único más helpers solo si realmente aportan valor.

## 3. JSON de embeds: viabilidad y prueba requerida

El código actual de YAGPDB expone la función de plantilla `jsonToSdict`, que convierte una cadena JSON en un diccionario, y `cembed` admite un diccionario para construir un embed. Esto indica que procesar JSON de embed dentro de un CC es técnicamente plausible; no equivale aún a una prueba ejecutada dentro del servidor.

Fuentes verificadas:
- [Implementación de `jsonToSdict` en YAGPDB](https://github.com/botlabs-gg/yagpdb/blob/master/common/templates/general.go)
- [Funciones de plantilla, incluida `jsonToSdict` y `cembed`](https://github.com/botlabs-gg/yagpdb/blob/master/common/templates/context.go)
- [Documentación de embeds en Custom Commands](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/custom-embeds.md)

### Prototipo controlado pendiente
1. Crear un CC de prueba con acceso restringido a administradores.
2. Extraer la cadena JSON sin destruir saltos de línea ni comillas.
3. Convertirla con `jsonToSdict`.
4. Construir el embed con `cembed` y enviarlo.
5. Probar JSON válido, JSON inválido, campos opcionales, imagen, miniatura, autor, pie, campos y límites de Discord.
6. Comprobar qué ocurre con errores de parseo; no desplegar la entrada JSON libre a usuarios normales hasta tener un manejo de errores seguro.

No debe suponerse que cualquier JSON de un generador de embeds se pueda pegar sin adaptar. Si el generador incluye una envoltura como `content` y `embeds`, habrá que extraer el objeto embed correcto o rechazarlo con una explicación.

## 4. Comandos previstos

- `;tag` — ayuda.
- `;tag <nombre>` — publicar contenido guardado.
- `;tag lista [página]` — listar nombres.
- `;tag buscar <texto>` — buscar parcialmente y sugerir coincidencias.
- `;tag info <nombre>` — metadatos básicos.
- `;tag crear <nombre> ...` — crear un tag.
- `;tag editar <nombre> ...` — editar, con vista previa.
- `;tag borrar <nombre> confirmar` — borrar con confirmación explícita.
- `;tag alias <nombre> <alias>` — gestionar alias.
- `;tag categoria ...` — gestionar categorías.
- `;tag permisos` — ayuda/gestión de roles autorizados.
- `;tag importar` / `;tag exportar` — flujo de importación/exportación JSON para administradores.

La sintaxis exacta de comandos de administración se cerrará tras probar el análisis de argumentos y cómo introducir JSON multilínea. No asumir que un mensaje de Discord puede transportar cualquier JSON de tamaño arbitrario.

## 5. Modelo de datos propuesto

Claves con prefijo propio y ámbito global consistente:
- `pixeltags_v1:<nombre-normalizado>` — objeto del tag.
- `pixeltags_v1:alias:<alias-normalizado>` — referencia al nombre canónico.
- `pixeltags_v1:config` — roles autorizados y configuración.
- `pixeltags_v1:category:<nombre>` — opcional, si las categorías necesitan índices separados.

Para los datos compartidos por todo el servidor, el diseño usará `user_id = 0` en las funciones DB, siempre que la firma exacta de cada función confirme ese parámetro. No usar el ID del creador como ámbito de almacenamiento global.

Campos sugeridos:
- `name`, `aliases`, `category`, `type`.
- `content` para texto; `embedJSON` o un objeto validado para embeds.
- `createdBy`, `updatedBy`, `createdAt`, `updatedAt`.

La documentación local indica un máximo de 100 kB por valor de DB. Los límites de mensajes y embeds de Discord son independientes y más restrictivos en varios campos.

## 6. Seguridad y validaciones

- Autorizar escritura/borrado solo a administradores o IDs de roles configurados.
- Comprobar autorización en cada operación de administración.
- Normalizar nombres y alias mediante una única función determinista (mínimo: recortar espacios y aplicar minúsculas); no eliminar todos los signos automáticamente si eso cambia nombres legítimos. Detectar colisiones y duplicados antes de guardar.
- No sobrescribir un tag existente con la operación de crear.
- Validar JSON y URLs antes de guardar. No considerar una regex que compruebe llaves/comillas como validación completa de JSON; primero hay que confirmar si YAGPDB ofrece un camino de parseo con error controlable. Si `jsonToSdict` aborta la plantilla con JSON inválido y no existe una forma fiable de capturar ese error, restringir el flujo de entrada a un proceso de validación viable o utilizar un formato estructurado alternativo.
- Proteger contra menciones accidentales (`@everyone`, `@here` y roles/usuarios).
- Limitar tamaño total, descripción, título y cantidad de campos a límites de Discord.
- Evitar interpolar texto sin validar en Regex o claves de DB.
- No guardar tokens ni secretos.
- Para importar JSON, validar la colección completa antes de escribir.
- Sin papelera ni estadísticas en v1.

## 7. Compatibilidad documentada y pendientes

### Confirmado en la documentación/código consultado
- Hay triggers de CC como Starts With y Regex.
- La DB de CC permite almacenamiento persistente y valores estructurados.
- La documentación de YAGPDB muestra `cembed` en plantillas.
- El código de YAGPDB expone `jsonToSdict`, que hace un `json.Unmarshal` a un diccionario.
- La DB local documentada tiene máximo de 100 kB por valor.

### Pendiente de prueba real
1. Auditar los triggers y CCs existentes en PIXELITO BLOX y confirmar el activador actual del servidor.
7. Probar la delegación mediante `execCC` y el paso de argumentos; mantener la interfaz `;tag ...` independientemente del resultado.
2. Verificar extracción de JSON multilínea sin pérdida de caracteres.
3. Probar parseo de JSON y conversión con `cembed`.
4. Confirmar consulta de roles configurables y permisos efectivos.
5. Probar errores de parseo, contenido excesivo, alias/categorías duplicados e importación inválida.
6. Confirmar el conteo real de CCs y no exceder límites de ejecución por mensaje.

## 8. Fuentes y atribución

- [Documentación local de Custom Commands](../../../docs/custom-commands/commands.md)
- [Documentación local de DB](../../../docs/custom-commands/database.md)
- [Implementación de jsonToSdict](https://github.com/botlabs-gg/yagpdb/blob/master/common/templates/general.go)
- [Funciones de plantillas YAGPDB](https://github.com/botlabs-gg/yagpdb/blob/master/common/templates/context.go)
- [Documentación de embeds personalizados](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/custom-embeds.md)
- [Código de referencia Snippets](https://github.com/BlackWolfWoof/yagpdb-cc/tree/master/Snippets)

El repositorio de referencia indica licencia MIT. Si se reutiliza o adapta sustancialmente su código, conservar los avisos y la licencia. Este diseño no copia su implementación.
