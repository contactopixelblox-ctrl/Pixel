# PIXEL Tags v1 — CC2 Administración (prototipo)

- **Estado:** prototipo escrito; revisión estática inicial, no probado en un servidor YAGPDB.
- **Trigger Type:** Command
- **Trigger:** `tag-admin`
- **Invocación:** `<activador>tag-admin`; el código usa `.ServerPrefix` para mostrar instrucciones con el activador configurado.
- **Permisos:** comprobación interna de `Administrator`; además, limita este CC a canales administrativos desde el panel si quieres.
- **Base de datos compartida con CC1:** User ID `0`; clave `pixeltags_v1:tag:<nombre>`.
- **Alcance:** crear, editar, borrar y ver tags de texto. No gestiona embeds, alias, roles configurables ni importación/exportación. La edición rechaza registros de otros tipos para evitar convertir un embed a texto.

## Código completo

```go
{{- $prefix := .ServerPrefix -}}
{{- $args := .CmdArgs -}}
{{- if not (hasPermissions .Permissions.Administrator) -}}
  {{- sendMessage nil "⛔ Solo administradores pueden gestionar los tags." -}}
{{- else if eq (len $args) 0 -}}
  {{- sendMessage nil (cembed
      "title" "🛠️ PIXEL Tags · Administración"
      "description" (print "Usa `" $prefix "tag-admin crear <nombre> <texto>`, `" $prefix "tag-admin editar <nombre> <texto>`, `" $prefix "tag-admin ver <nombre>` o `" $prefix "tag-admin borrar <nombre> confirmar`")
      "color" 5793266
  ) -}}
{{- else -}}
  {{- $action := lower (index $args 0) -}}
  {{- if eq $action "crear" -}}
    {{- if lt (len $args) 3 -}}
      {{- sendMessage nil (print "Uso: `" $prefix "tag-admin crear <nombre> <texto>`") -}}
    {{- else -}}
      {{- $name := lower (index $args 1) -}}
      {{- $key := print "pixeltags_v1:tag:" $name -}}
      {{- $body := joinStr " " (slice $args 2) -}}
      {{- if or (gt (len $name) 64) (reFind `[^a-z0-9_-]` $name) -}}
        {{- sendMessage nil "⚠️ Nombre no válido. Usa letras sin tildes, números, guion o guion bajo; máximo 64 caracteres." -}}
      {{- else if eq (trimSpace $body) "" -}}
        {{- sendMessage nil "⚠️ El texto no puede estar vacío." -}}
      {{- else if dbGet 0 $key -}}
        {{- sendMessage nil (print "⚠️ El tag `" $name "` ya existe. Usa editar para cambiarlo.") -}}
      {{- else if gt (len $body) 1800 -}}
        {{- sendMessage nil "⚠️ El texto supera 1800 caracteres. Reduce su longitud para evitar fallos al publicarlo." -}}
      {{- else -}}
        {{- dbSet 0 $key (sdict "name" $name "type" "text" "content" $body) -}}
        {{- sendMessage nil (print "✅ Tag `" $name "` creado.") -}}
      {{- end -}}
    {{- end -}}
  {{- else if eq $action "editar" -}}
    {{- if lt (len $args) 3 -}}
      {{- sendMessage nil (print "Uso: `" $prefix "tag-admin editar <nombre> <texto>`") -}}
    {{- else -}}
      {{- $name := lower (index $args 1) -}}
      {{- $key := print "pixeltags_v1:tag:" $name -}}
      {{- $body := joinStr " " (slice $args 2) -}}
      {{- if or (gt (len $name) 64) (reFind `[^a-z0-9_-]` $name) -}}
        {{- sendMessage nil "⚠️ Nombre no válido. Usa letras sin tildes, números, guion o guion bajo; máximo 64 caracteres." -}}
      {{- else if eq (trimSpace $body) "" -}}
        {{- sendMessage nil "⚠️ El texto no puede estar vacío." -}}
      {{- else if gt (len $body) 1800 -}}
        {{- sendMessage nil "⚠️ El texto supera 1800 caracteres. Reduce su longitud para evitar fallos al publicarlo." -}}
      {{- else -}}
        {{- $existing := dbGet 0 $key -}}
        {{- if not $existing -}}
          {{- sendMessage nil (print "❌ No existe el tag `" $name "`. Créalo primero.") -}}
        {{- else if ne ($existing.Value.Get "type") "text" -}}
          {{- sendMessage nil "⛔ Este comando solo edita tags de texto. No se modificó el registro de otro tipo." -}}
        {{- else -}}
          {{- dbSet 0 $key (sdict "name" $name "type" "text" "content" $body) -}}
          {{- sendMessage nil (print "✅ Tag `" $name "` actualizado.") -}}
        {{- end -}}
      {{- end -}}
    {{- end -}}
  {{- else if eq $action "ver" -}}
    {{- if ne (len $args) 2 -}}
      {{- sendMessage nil (print "Uso: `" $prefix "tag-admin ver <nombre>`") -}}
    {{- else -}}
      {{- $name := lower (index $args 1) -}}
      {{- if or (gt (len $name) 64) (reFind `[^a-z0-9_-]` $name) -}}
        {{- sendMessage nil "⚠️ Nombre no válido." -}}
      {{- else -}}
        {{- $entry := dbGet 0 (print "pixeltags_v1:tag:" $name) -}}
        {{- if not $entry -}}
          {{- sendMessage nil (print "❌ No existe el tag `" $name "`.") -}}
        {{- else if ne ($entry.Value.Get "type") "text" -}}
          {{- sendMessage nil "ℹ️ Este tag no es de texto. Consulta los embeds con el comando tag normal." -}}
        {{- else -}}
          {{- sendMessage nil (cembed "title" (print "Vista previa: " $name) "description" ($entry.Value.Get "content") "color" 5793266) -}}
        {{- end -}}
      {{- end -}}
    {{- end -}}
  {{- else if eq $action "borrar" -}}
    {{- if ne (len $args) 3 -}}
      {{- sendMessage nil (print "Uso: `" $prefix "tag-admin borrar <nombre> confirmar`") -}}
    {{- else if ne (lower (index $args 2)) "confirmar" -}}
      {{- sendMessage nil (print "⚠️ Para confirmar, escribe exactamente: `" $prefix "tag-admin borrar <nombre> confirmar`") -}}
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
4. Ejecuta el comando con el activador configurado en tu servidor; el código muestra ese activador automáticamente en las instrucciones.
5. Pega el bloque completo y guarda.
6. En un canal de prueba, prueba primero `<activador>tag-admin`, luego crear, ver, editar y borrar un tag de prueba (reemplaza `<activador>` por el real).

## Pruebas pendientes

- No se ha ejecutado en el runtime de YAGPDB; la revisión estática no sustituye la prueba real.
- La comprobación `hasPermissions .Permissions.Administrator` sigue el patrón usado en ejemplos de YAGPDB; aun así, probarla en un CC real. También probar `joinStr`, `slice`, `sdict.Get` y `cembed`.
- Probar permiso denegado para una cuenta sin Administrador.
- Probar nombres inválidos, tag duplicado, texto vacío/incompleto, texto largo, edición y borrado confirmado.
- La edición comprueba el tipo del registro y rechaza tags que no sean `text`; el borrado sí permite eliminar cualquier tipo de tag por nombre.

## Documentación consultada

- [YAGPDB — Custom Commands, activador y límites](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/custom-commands/commands.md)
- [YAGPDB — Funciones de base de datos](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/templates/functions.md)
- [YAGPDB — Ejemplos de Custom Commands](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/custom-command-examples.md)
