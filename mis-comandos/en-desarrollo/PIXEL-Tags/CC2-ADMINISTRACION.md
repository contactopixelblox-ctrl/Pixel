# PIXEL Tags v1 — CC2 Administración (prototipo)

- **Estado:** prototipo escrito; revisión estática inicial, no probado en un servidor YAGPDB.
- **Trigger Type:** Command
- **Trigger:** `tag-admin`
- **Invocación prevista:** `;tag-admin` (solo si el activador real del servidor es `;`).
- **Permisos:** comprobación interna de `Administrator`; además, limita este CC a canales administrativos desde el panel si quieres.
- **Base de datos compartida con CC1:** User ID `0`; clave `pixeltags_v1:tag:<nombre>`.
- **Alcance:** crear, editar, borrar y ver tags de texto. No gestiona embeds, alias, roles configurables ni importación/exportación.

## Código completo

```go
{{- $args := .CmdArgs -}}
{{- if not (hasPermissions .Permissions.Administrator) -}}
  {{- sendMessage nil "⛔ Solo administradores pueden gestionar los tags." -}}
{{- else if eq (len $args) 0 -}}
  {{- sendMessage nil (cembed
      "title" "🛠️ PIXEL Tags · Administración"
      "description" "Usa `;tag-admin crear <nombre> <texto>`, `;tag-admin editar <nombre> <texto>`, `;tag-admin ver <nombre>` o `;tag-admin borrar <nombre> confirmar`."
      "color" 5793266
  ) -}}
{{- else -}}
  {{- $action := lower (index $args 0) -}}
  {{- if eq $action "crear" -}}
    {{- if lt (len $args) 3 -}}
      {{- sendMessage nil "Uso: `;tag-admin crear <nombre> <texto>`" -}}
    {{- else -}}
      {{- $name := lower (index $args 1) -}}
      {{- $key := print "pixeltags_v1:tag:" $name -}}
      {{- $body := joinStr " " (slice $args 2) -}}
      {{- if or (gt (len $name) 64) (reFind `[^a-z0-9_-]` $name) -}}
        {{- sendMessage nil "⚠️ Nombre no válido. Usa letras sin tildes, números, guion o guion bajo; máximo 64 caracteres." -}}
      {{- else if dbGet 0 $key -}}
        {{- sendMessage nil (print "⚠️ El tag `" $name "` ya existe. Usa editar para cambiarlo.") -}}
      {{- else if gt (len $body) 1800 -}}
        {{- sendMessage nil "⚠️ El texto supera 1800 caracteres. Reduce su longitud para evitar fallos al publicarlo." -}}
      {{- else -}}
        {{- dbSet 0 $key (sdict "name" $name "type" "text" "content" $body "created_by" (str .User.ID) "updated_by" (str .User.ID)) -}}
        {{- sendMessage nil (print "✅ Tag `" $name "` creado.") -}}
      {{- end -}}
    {{- end -}}
  {{- else if eq $action "editar" -}}
    {{- if lt (len $args) 3 -}}
      {{- sendMessage nil "Uso: `;tag-admin editar <nombre> <texto>`" -}}
    {{- else -}}
      {{- $name := lower (index $args 1) -}}
      {{- $key := print "pixeltags_v1:tag:" $name -}}
      {{- $body := joinStr " " (slice $args 2) -}}
      {{- if or (gt (len $name) 64) (reFind `[^a-z0-9_-]` $name) -}}
        {{- sendMessage nil "⚠️ Nombre no válido. Usa letras sin tildes, números, guion o guion bajo; máximo 64 caracteres." -}}
      {{- else if not (dbGet 0 $key) -}}
        {{- sendMessage nil (print "❌ No existe el tag `" $name "`. Créalo primero.") -}}
      {{- else if gt (len $body) 1800 -}}
        {{- sendMessage nil "⚠️ El texto supera 1800 caracteres. Reduce su longitud para evitar fallos al publicarlo." -}}
      {{- else -}}
        {{- dbSet 0 $key (sdict "name" $name "type" "text" "content" $body "updated_by" (str .User.ID)) -}}
        {{- sendMessage nil (print "✅ Tag `" $name "` actualizado.") -}}
      {{- end -}}
    {{- end -}}
  {{- else if eq $action "ver" -}}
    {{- if ne (len $args) 2 -}}
      {{- sendMessage nil "Uso: `;tag-admin ver <nombre>`" -}}
    {{- else -}}
      {{- $name := lower (index $args 1) -}}
      {{- $entry := dbGet 0 (print "pixeltags_v1:tag:" $name) -}}
      {{- if not $entry -}}
        {{- sendMessage nil (print "❌ No existe el tag `" $name "`.") -}}
      {{- else -}}
        {{- sendMessage nil (cembed "title" (print "Vista previa: " $name) "description" ($entry.Value.Get "content") "color" 5793266) -}}
      {{- end -}}
    {{- end -}}
  {{- else if eq $action "borrar" -}}
    {{- if ne (len $args) 3 -}}
      {{- sendMessage nil "Uso: `;tag-admin borrar <nombre> confirmar`" -}}
    {{- else if ne (lower (index $args 2)) "confirmar" -}}
      {{- sendMessage nil "⚠️ Para confirmar, escribe exactamente: `;tag-admin borrar <nombre> confirmar`" -}}
    {{- else -}}
      {{- $name := lower (index $args 1) -}}
      {{- $key := print "pixeltags_v1:tag:" $name -}}
      {{- if or (gt (len $name) 64) (reFind `[^a-z0-9_-]` $name) -}}
        {{- sendMessage nil "⚠️ Nombre no válido." -}}
      {{- else if not (dbGet 0 $key) -}}
        {{- sendMessage nil (print "❌ No existe el tag `" $name "`.") -}}
      {{- else -}}
        {{- dbDel 0 $key -}}
        {{- sendMessage nil (print "🗑️ Tag `" $name "` eliminado.") -}}
      {{- end -}}
    {{- end -}}
  {{- else -}}
    {{- sendMessage nil "Acción desconocida. Usa crear, editar, ver o borrar." -}}
  {{- end -}}
{{- end -}}
```

## Instalación

1. En YAGPDB → Custom Commands, crea un comando nuevo.
2. En **Trigger Type**, selecciona **Command**.
3. En **Trigger**, escribe `tag-admin` sin el activador.
4. Confirma que el activador del servidor sea `;` para que los ejemplos ` ;tag-admin ...` funcionen.
5. Pega el bloque completo y guarda.
6. En un canal de prueba, prueba primero `;tag-admin`, luego crear, ver, editar y borrar un tag de prueba.

## Pruebas pendientes

- No se ha ejecutado en el runtime de YAGPDB; la revisión estática no sustituye la prueba real.
- Verificar en un servidor de prueba la disponibilidad y comportamiento de `hasPermissions .Permissions.Administrator`, `joinStr`, `slice`, `sdict.Get` y la salida de `cembed`.
- Probar permiso denegado para una cuenta sin Administrador.
- Probar nombres inválidos, tag duplicado, texto vacío/incompleto, texto largo, edición y borrado confirmado.
- La edición reescribe el registro del tag como tipo texto; no usar todavía para registros de otros tipos.

## Documentación consultada

- [YAGPDB — Custom Commands, activador y límites](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/custom-commands/commands.md)
- [YAGPDB — Funciones de base de datos](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/templates/functions.md)
- [YAGPDB — Ejemplos de Custom Commands](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/custom-command-examples.md)
