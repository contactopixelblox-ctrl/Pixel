# PIXEL Tags v1 — Diseño técnico

- **Estado:** Diseño; todavía no es código instalable.
- **Proyecto:** PIXELITO BLOX
- **Prefijo elegido:** `;`
- **Contenido:** texto, enlaces, imágenes y embeds.
- **Permisos:** administradores y roles configurables.
- **Estadísticas:** no se implementan en v1.

## 1. Objetivo

Crear un sistema propio de tags/snippets para guardar respuestas reutilizables y publicarlas desde YAGPDB. La implementación debe ser fácil de mantener, segura frente a entradas no autorizadas y compatible con los CCs existentes.

## 2. Decisión importante sobre el trigger

El sistema de referencia usa un Custom Command de tipo **Starts With** con el trigger `;`, lo que le permite interpretar invocaciones como `;nombre`. Es una estrategia de captura amplia: podría coincidir con otros comandos que usen el mismo prefijo.

**Decisión recomendada para la primera versión:** usar `;tag <nombre>` como invocación principal para evitar que un trigger general `;` capture comandos existentes. Ejemplos: `;tag reglas`, `;tag info reglas`, `;tag buscar evento`.

El atajo directo `;reglas` puede añadirse después si se revisan todos los triggers existentes y se confirma que no produce conflictos. No dar por hecho que dos CCs con prefijos coincidentes se ejecutarán de forma segura o exclusiva.

## 3. Arquitectura propuesta

### CC A — Router y consulta de tags
- Trigger propuesto: **Starts With**, texto exacto a configurar en el panel: `;tag`.
- Responsabilidad: analizar subcomandos, validar argumentos, recuperar tags, presentar ayuda y resultados.
- Operaciones de consulta: mostrar un tag, listar, buscar e informar sobre un tag.
- No debe ejecutar operaciones de escritura para usuarios sin autorización.

### CC B — Navegación paginada
- Se implementará solo si las pruebas demuestran que la lista de tags puede superar cómodamente el límite de un único mensaje.
- Preferencia inicial: paginación con comandos explícitos (por ejemplo, `;tag lista 2`) para reducir dependencias de reacciones y evitar un CC global de reacciones.
- Las reacciones se podrían añadir en una mejora posterior.

### Administración
Se puede integrar en el mismo router con comprobaciones de permisos, o separar en otro CC si facilita el mantenimiento. Antes de elegir, validar cómo se leerán los roles autorizados en las plantillas actuales de YAGPDB. Los permisos del grupo de CC son una capa adicional; no sustituyen las comprobaciones de autorización dentro del código administrativo.

## 4. Comandos propuestos

- `;tag` — ayuda.
- `;tag <nombre>` — publicar el contenido guardado.
- `;tag lista [página]` — listar nombres.
- `;tag buscar <texto>` — buscar por nombre.
- `;tag info <nombre>` — mostrar metadatos básicos.
- `;tag crear <nombre> ...` — crear un tag.
- `;tag editar <nombre> ...` — actualizar contenido.
- `;tag borrar <nombre>` — borrar con confirmación explícita o una segunda palabra de confirmación.
- `;tag alias <nombre> <alias>` — agregar alias.
- `;tag permisos` — ayuda para configurar los roles autorizados; no debe permitir que un miembro se conceda permisos a sí mismo.

Los comandos de administración deberán aceptar contenido largo de forma segura. Antes de fijar la sintaxis final de creación/edición, probar el análisis de argumentos y decidir cómo representar comillas, texto multilínea, URLs y campos de embed sin ambigüedades.

## 5. Modelo de datos propuesto

Usar claves con un prefijo propio para evitar colisiones con otros CCs. Por ejemplo:
- `pixeltags_v1:<nombre-normalizado>` — objeto del tag.
- `pixeltags_v1:alias:<alias-normalizado>` — referencia al nombre canónico.
- `pixeltags_v1:config` — configuración administrativa si se decide guardar roles autorizados en DB.

Campos sugeridos para un tag:
- `name`: nombre canónico.
- `aliases`: lista de alias normalizados.
- `type`: `text` o `embed`.
- `content`: texto principal.
- `url`: enlace opcional.
- `image`: URL de imagen opcional.
- `embedTitle`, `embedDescription`, `embedColor`: campos opcionales.
- `createdBy`, `updatedBy`: IDs de usuario.
- `createdAt`, `updatedAt`: fechas.

Validar límites de longitud de cada campo y el tamaño total del valor antes de guardar. La documentación local indica un máximo de 100 kB por valor de DB, pero los límites de mensajes y embeds de Discord son independientes y más restrictivos en varios campos.

## 6. Seguridad y validaciones

- Autorizar las operaciones de escritura solo a administradores o a IDs de roles configurados.
- Comprobar el permiso antes de cualquier escritura o borrado.
- Normalizar nombres y alias (minúsculas, longitud acotada y caracteres permitidos).
- Evitar sobrescribir un tag existente sin una operación explícita de edición.
- Impedir que un alias ya ocupado apunte a dos tags.
- Verificar que las imágenes sean URLs HTTP/HTTPS válidas; no asumir que toda URL es una imagen directa.
- Desactivar menciones accidentales en contenido generado por usuarios cuando sea posible.
- Evitar interpolar texto sin validar en patrones Regex o consultas de DB.
- No guardar tokens ni secretos.
- Usar confirmación explícita para borrar y mantener mensajes de error claros.

## 7. Compatibilidad comprobada y pendientes

### Confirmado por la documentación local consultada
- YAGPDB ofrece Custom Commands con varios tipos de trigger, incluido Starts With y Regex.
- La DB de CC admite almacenamiento persistente y valores estructurados.
- Las plantillas admiten creación de embeds.
- La documentación local describe límites de tamaño de valores de DB y las restricciones de roles/canales de grupos de CC.
- El sistema de referencia usa un CC principal, datos persistentes, embeds y un CC de reacción para paginación.

### Pendiente antes de escribir código instalable
1. Revisar los CCs ya instalados en PIXELITO BLOX y sus triggers para prevenir conflictos con `;`.
2. Verificar la forma más fiable de consultar roles configurables en el entorno actual de YAGPDB.
3. Probar la sintaxis de almacenamiento/lectura de objetos y las funciones de plantillas necesarias.
4. Definir límites de contenido compatibles con Discord y el esquema final de creación/edición.
5. Probar en un servidor o canal controlado: crear, consultar, editar, borrar, alias duplicado, rol no autorizado, URL inválida, contenido largo y paginación.

## 8. Fuentes y atribución

- Documentación local de Custom Commands: [../..../../docs/custom-commands/commands.md](../../../docs/custom-commands/commands.md)
- Documentación local de DB: [../../../docs/custom-commands/database.md](../../../docs/custom-commands/database.md)
- Código de referencia: https://github.com/BlackWolfWoof/yagpdb-cc/tree/master/Snippets
- Trigger/CC principal de referencia: https://github.com/BlackWolfWoof/yagpdb-cc/blob/master/Snippets/snippet.yag
- Paginación de referencia: https://github.com/BlackWolfWoof/yagpdb-cc/blob/master/Snippets/pagination.yag
- El repositorio de referencia indica licencia MIT en su archivo LICENSE. Si se reutiliza o adapta sustancialmente su código, conservar el aviso de copyright y la licencia. Este documento es un diseño propio, no una copia del código.
