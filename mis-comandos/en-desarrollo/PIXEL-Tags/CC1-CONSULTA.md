# PIXEL Tags v1 — CC1 Consulta (prototipo)

- **Estado:** En desarrollo; revisión estática realizada, aún no probado en un servidor YAGPDB.
- **Trigger de YAGPDB:** Command
- **Nombre del trigger:** `tag`
- **Invocación prevista:** `<activador>tag` (sin espacio entre el activador y el nombre del comando; usa el activador configurado en YAGPDB).
- **Objetivo:** ayuda, listar tags y publicar tags guardados de tipo `text` y `embed-json` (estos últimos solo si fueron creados con JSON válido por CC3).
- **Permisos necesarios:** acceso de miembros al comando; restringe el CC a los canales donde se pueda usar.
- **Variables o claves de DB utilizadas:** usuario DB global `0`; claves `pixeltags_v1:tag:<nombre-normalizado>`.
- **Dependencias:** comparte la clave `pixeltags_v1:tag:<nombre>` y el usuario DB global `0` con CC2 (administración).

> **Alcance actual del prototipo:** publica tags de tipo `text` y convierte tags `embed-json` guardados por CC3 mediante `jsonToSdict` + `cembed`. Imágenes como adjuntos, alias, permisos configurables e importación/exportación siguen pendientes. Requiere prueba real en YAGPDB.

## Código completo

Copia todo el bloque en la respuesta del Custom Command:

```go
{{- $prefix := .ServerPrefix -}}
{{- $args := .CmdArgs -}}
{{- if eq (len $args) 0 -}}
{{- sendMessage nil (cembed
    "title" "🏷️ PIXEL Tags"
    "description" (print "Usa `" $prefix "tag lista` para ver los tags disponibles o `" $prefix "tag <nombre>` para publicar uno.")
    "color" 5793266
    "footer" (sdict "text" "PIXELITO BLOX · PIXEL Tags v1")
) -}}
{{- else -}}
  {{- $sub := lower (index $args 0) -}}
  {{- if eq $sub "lista" -}}
    {{- $entries := dbGetPattern 0 "pixeltags_v1:tag:%" 15 0 -}}
    {{- if eq (len $entries) 0 -}}
      {{- sendMessage nil "🏷️ Todavía no hay tags guardados." -}}
    {{- else -}}
      {{- $out := "" -}}
      {{- range $entry := $entries -}}
        {{- $parts := split $entry.Key ":" -}}
        {{- if ge (len $parts) 3 -}}
          {{- $name := index $parts 2 -}}
          {{- $out = print $out "• `" $name "`\n" -}}
        {{- end -}}
      {{- end -}}
      {{- if eq $out "" -}}
        {{- sendMessage nil "🏷️ No encontré tags válidos en el índice." -}}
      {{- else -}}
        {{- sendMessage nil (print "**🏷️ Tags disponibles**\n" $out "\nUsa `" $prefix "tag <nombre>` para publicar uno. (Máximo 15 en esta primera versión.)") -}}
      {{- end -}}
    {{- end -}}
  {{- else -}}
    {{- $name := lower (trimSpace (joinStr " " $args)) -}}
    {{- if or (gt (len $name) 64) (reFind `[^a-z0-9_-]` $name) -}}
      {{- sendMessage nil "⚠️ Nombre no válido. Usa letras sin tildes, números, guion o guion bajo; máximo 64 caracteres." -}}
    {{- else -}}
      {{- $entry := dbGet 0 (print "pixeltags_v1:tag:" $name) -}}
      {{- if not $entry -}}
        {{- sendMessage nil (print "❌ No existe el tag `" $name "`. Usa `" $prefix "tag lista` para ver los disponibles.") -}}
      {{- else -}}
        {{- $record := $entry.Value -}}
        {{- $type := $record.Get "type" -}}
        {{- if eq $type "text" -}}
          {{- $body := $record.Get "content" -}}
          {{- if $body -}}
            {{- sendMessage nil $body -}}
          {{- else -}}
            {{- sendMessage nil "⚠️ Este tag está vacío o tiene datos incompletos." -}}
          {{- end -}}
        {{- else if eq $type "embed-json" -}}
          {{- $body := $record.Get "content" -}}
          {{- if not $body -}}
            {{- sendMessage nil "⚠️ Este embed está vacío o tiene datos incompletos." -}}
          {{- else -}}
            {{- $parsed := jsonToSdict $body -}}
            {{- /* Validate and convert JSON nested objects before calling cembed. */ -}}
            {{- $validEmbed := true -}}
            {{- range $nested := cslice "author" "footer" "image" "thumbnail" -}}
              {{- if $parsed.HasKey $nested -}}
                {{- $value := $parsed.Get $nested -}}
                {{- if ne (kindOf $value true) "map" -}}
                  {{- $validEmbed = false -}}
                {{- else -}}
                  {{- $converted := sdict -}}
                  {{- range $key, $item := $value -}}
                    {{- $converted.Set $key $item -}}
                  {{- end -}}
                  {{- $parsed.Set $nested $converted -}}
                {{- end -}}
              {{- end -}}
            {{- end -}}
            {{- if $parsed.HasKey "fields" -}}
              {{- $rawFields := $parsed.Get "fields" -}}
              {{- if ne (kindOf $rawFields true) "slice" -}}
                {{- $validEmbed = false -}}
              {{- else if gt (len $rawFields) 25 -}}
                {{- $validEmbed = false -}}
              {{- else -}}
                {{- $fields := cslice -}}
                {{- range $field := $rawFields -}}
                  {{- if ne (kindOf $field true) "map" -}}
                    {{- $validEmbed = false -}}
                  {{- else -}}
                    {{- $converted := sdict -}}
                    {{- range $key, $item := $field -}}
                      {{- $converted.Set $key $item -}}
                    {{- end -}}
                    {{- $fields = $fields.Append $converted -}}
                  {{- end -}}
                {{- end -}}
                {{- $parsed.Set "fields" $fields -}}
              {{- end -}}
            {{- end -}}
            {{- if $validEmbed -}}
              {{- sendMessage nil (cembed $parsed) -}}
            {{- else -}}
              {{- sendMessage nil "⚠️ Este embed contiene objetos anidados o fields inválidos. Revisa author, footer, image, thumbnail y que fields sea una lista de máximo 25 objetos." -}}
            {{- end -}}
          {{- end -}}
        {{- else -}}
          {{- sendMessage nil "⚠️ Este tipo de tag todavía no está soportado." -}}
        {{- end -}}
      {{- end -}}
    {{- end -}}
  {{- end -}}
{{- end -}}
```

## Instalación exacta

1. Entra al panel de YAGPDB de tu servidor → **Custom Commands**.
2. Crea un CC nuevo en un grupo de pruebas.
3. En **Trigger Type**, selecciona **Command**.
4. En **Trigger**, escribe solo `tag` (no escribas ` ;tag` ni el prefijo).
5. Usa el activador configurado en tu servidor; el código toma el valor dinámicamente de `.ServerPrefix`.
6. Pega el código completo y guarda.
7. Ejecuta `<activador>tag` y `<activador>tag lista` en un canal de pruebas (reemplaza `<activador>` por el configurado en tu servidor). Si instalaste CC2, crea primero un tag de texto; si aún no hay registros, la lista debe indicar que no hay tags.

## Esquema de datos que este CC espera

La clave se construye como `pixeltags_v1:tag:<nombre>` con User ID de DB `0`. El valor debe ser un `sdict`, por ejemplo:

```go
{{- dbSet 0 "pixeltags_v1:tag:bienvenida" (sdict
    "name" "bienvenida"
    "type" "text"
    "content" "¡Bienvenido a PIXELITO BLOX!"
) -}}
```

Este último bloque es un ejemplo de estructura para la base de datos, no un segundo CC para instalar. No lo ejecutes en producción sin revisar antes dónde y cómo se administrará la creación de tags.

## Pruebas estáticas y pendientes

- **Revisión de documentación:** `Command`, `.CmdArgs`, `dbGet`, `dbGetPattern`, `sdict`, `cembed` y `sendMessage` contrastados con la documentación oficial consultada.
- **Revisión estática:** flujo de ayuda, lista vacía, lista con entradas, validación del nombre, tag inexistente, contenido vacío y rechazo de tipos no compatibles.
- **No probado en YAGPDB:** aún no se ha ejecutado en tu servidor; el conector no puede confirmar el resultado del editor ni el comportamiento de runtime.
- **Pruebas obligatorias en un servidor/canal de prueba:** activar el trigger real; verificar que `.CmdArgs` llega como se espera; verificar que `dbGetPattern` devuelve `.Key` y `.Value` con el formato esperado; probar un tag real y un nombre inexistente.
- **Limitación actual:** la lista muestra hasta 15 claves y no incluye paginación ni búsqueda parcial. No es una versión final de PIXEL Tags.

## Referencias

- [YAGPDB — Custom Commands y activador](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/custom-commands/commands.md)
- [YAGPDB — funciones de plantillas, DB y mensajes](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/templates/functions.md)
- [YAGPDB — sintaxis y datos, incluido `.CmdArgs`](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/templates/syntax-and-data.md)
- [YAGPDB — embeds en Custom Commands](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/custom-embeds.md)
