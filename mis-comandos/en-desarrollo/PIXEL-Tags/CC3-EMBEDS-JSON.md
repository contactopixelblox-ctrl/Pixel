# PIXEL Tags v1 — CC3 Embeds JSON (prototipo de implementación)

- **Estado:** prototipo de almacenamiento; CC1 ya incluye conversión/publicación de registros `embed-json`, pero aún no probado en el runtime de YAGPDB.
- **Trigger Type:** Command
- **Trigger:** `tag-admin-embed` (CC separado; no comparte trigger con CC2).
- **Comando propuesto:** `<activador>tag-admin-embed <nombre> <JSON>`
- **Alcance inicial:** crear un tag de tipo `embed-json` desde JSON de embed de Discord con campos comunes: `title`, `description`, `url`, `color`, `image`, `thumbnail`, `author`, `footer` y `fields`. CC1 lo transforma al consultarlo.
- **Importante:** esta versión es experimental. No pegar en producción hasta probar parsing, conversión de campos anidados y publicación en un servidor de pruebas.

## Decisión técnica

La revisión del código fuente oficial confirma dos detalles importantes:

- `jsonToSdict` devuelve un error cuando el JSON no es válido. En el sistema de plantillas, ese error puede interrumpir la ejecución; no hemos encontrado una función `try/catch` documentada que permita convertirlo en un mensaje controlado.
- `cembed` acepta un diccionario y lo convierte a la estructura de embed de Discord. Por eso CC1 ya contiene una conversión estática: parsea el JSON guardado y llama a `cembed`.

El flujo esperado es: CC3 recibe y parsea JSON válido, guarda el texto original como `embed-json`, y CC1 lo convierte al consultarlo. La conversión está revisada en el código, pero aún no probada en un servidor real. No uses JSON mal formado en producción.

## Código de CC3 — crear tag embed

Este bloque es un **prototipo de validación y almacenamiento**. Añade un comando nuevo con trigger `tag-admin-embed` para evitar colisionar con CC2. Tras guardarlo, CC1 intenta publicar el embed mediante `<activador>tag <nombre>`. Todo sigue pendiente de prueba real.

```go
{{- $prefix := .ServerPrefix -}}
{{- $args := .CmdArgs -}}
{{- $perms := .Guild.GetMemberPermissions .Channel.ID .Member.User.ID .Member.Roles -}}
{{- if eq (bitwiseAnd $perms .Permissions.Administrator) 0 -}}
  {{- sendMessage nil "⛔ Solo administradores pueden gestionar los tags." -}}
{{- else if lt (len $args) 2 -}}
  {{- sendMessage nil (cembed
      "title" "🧩 PIXEL Tags · Crear embed"
      "description" (print "Uso: `" $prefix "tag-admin-embed <nombre> <JSON>`\nEl JSON debe ser un objeto de embed de Discord.")
      "color" 5793266
  ) -}}
{{- else -}}
  {{- $name := lower (index $args 0) -}}
  {{- $key := print "pixeltags_v1:tag:" $name -}}
  {{- $raw := reReplace "(?s)^.*?tag-admin-embed\\s+\\S+\\s+" .Message.Content "" -}}
  {{- if or (gt (len $name) 64) (reFind `[^a-z0-9_-]` $name) -}}
    {{- sendMessage nil "⚠️ Nombre no válido. Usa letras sin tildes, números, guion o guion bajo; máximo 64 caracteres." -}}
  {{- else if dbGet 0 $key -}}
    {{- sendMessage nil (print "⚠️ El tag `" $name "` ya existe. No se sobrescribió.") -}}
  {{- else if or (lt (len $raw) 2) (gt (len $raw) 5500) -}}
    {{- sendMessage nil "⚠️ El JSON está vacío o supera el límite preliminar de 5500 caracteres." -}}
  {{- else if not (hasPrefix "{" (trimSpace $raw)) -}}
    {{- sendMessage nil "⚠️ El JSON debe comenzar con un objeto `{ ... }`." -}}
  {{- else -}}
    {{- /* JSON inválido devuelve error de plantilla; no hay captura local tipo try/catch confirmada. */ -}}
    {{- $parsed := jsonToSdict $raw -}}
    {{- $hasEmbedField := or ($parsed.HasKey "title") ($parsed.HasKey "description") ($parsed.HasKey "url") ($parsed.HasKey "color") ($parsed.HasKey "image") ($parsed.HasKey "thumbnail") ($parsed.HasKey "author") ($parsed.HasKey "footer") ($parsed.HasKey "fields") -}}
    {{- $validShape := true -}}
    {{- range $nested := cslice "author" "footer" "image" "thumbnail" -}}
      {{- if $parsed.HasKey $nested -}}
        {{- if ne (kindOf ($parsed.Get $nested) true) "map" -}}
          {{- $validShape = false -}}
        {{- end -}}
      {{- end -}}
    {{- end -}}
    {{- if $parsed.HasKey "fields" -}}
      {{- $rawFields := $parsed.Get "fields" -}}
      {{- if ne (kindOf $rawFields true) "slice" -}}
        {{- $validShape = false -}}
      {{- else if gt (len $rawFields) 25 -}}
        {{- $validShape = false -}}
      {{- else -}}
        {{- range $field := $rawFields -}}
          {{- if ne (kindOf $field true) "map" -}}
            {{- $validShape = false -}}
          {{- else -}}
            {{- if or (not (index $field "name")) (not (index $field "value")) -}}
              {{- $validShape = false -}}
            {{- else if or (ne (kindOf (index $field "name") true) "string") (ne (kindOf (index $field "value") true) "string") -}}
              {{- $validShape = false -}}
            {{- end -}}
          {{- end -}}
        {{- end -}}
      {{- end -}}
    {{- end -}}
    {{- if not $hasEmbedField -}}
      {{- sendMessage nil "⚠️ No encontré campos típicos de embed. Revisa el JSON." -}}
    {{- else if not $validShape -}}
      {{- sendMessage nil "⚠️ La estructura de author/footer/image/thumbnail o fields no es válida. Revisa que sean objetos y que fields sea una lista de objetos con name y value; máximo 25 fields." -}}
    {{- else -}}
      {{- dbSet 0 $key (sdict "name" $name "type" "embed-json" "content" $raw) -}}
      {{- sendMessage nil (print "✅ Se guardó el tag embed `" $name "`. Pruébalo con `" $prefix "tag " $name "` en el canal de pruebas.") -}}
    {{- end -}}
  {{- end -}}
{{- end -}}
```

## Ejemplo de JSON aceptado como punto de partida

```json
{
  "title": "Bienvenido a PIXELITO BLOX",
  "description": "Lee las reglas y pásalo bien en la comunidad.",
  "color": 3968767,
  "thumbnail": {
    "url": "https://example.com/imagen.png"
  },
  "footer": {
    "text": "PIXELITO BLOX"
  }
}
```

Usa una URL de imagen real al probar. El ejemplo no demuestra que el enlace exista.

## Limitaciones conocidas

1. `jsonToSdict` devuelve error ante JSON mal formado; no hay un `try/catch` confirmado en las funciones de plantillas. No uses JSON inválido en producción.
2. CC3 guarda el JSON original; CC1 lo convierte a `cembed` al consultarlo. La integración solo está revisada estáticamente.
3. La conversión de CC1 está implementada estáticamente, pero no está probada en YAGPDB real.
4. La expresión regular de extracción se corrigió para usar el escape de Go-template/regexp esperado (`\\s` y `\\S` dentro de la cadena del template). Aun así, debe verificarse con el activador real, JSON multilínea y nombres válidos; no se ha ejecutado en YAGPDB.
5. La validación inicial acepta ahora también objetos que solo contienen `url`, `color`, `author` o `footer`; antes rechazaba algunos embeds válidos que no tenían title/description/image/thumbnail/fields. La validación sigue siendo preliminar: faltan tipos, longitudes, URLs y límite de campos de Discord.
6. No está probado en un servidor YAGPDB real.

## Siguiente paso técnico

Probar en un servidor privado: JSON válido sencillo, JSON con `fields`, URLs y colores; después probar JSON inválido para registrar el comportamiento exacto del runtime. CC2 debe seguir limitado a tags de texto: editar un embed con CC2 lo convertiría a tipo texto, por lo que no debe usarse sobre registros `embed-json` hasta añadir edición por tipo.

## Fuentes oficiales

- [YAGPDB — funciones de plantillas, incluido `jsonToSdict`](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/templates/functions.md)
- [YAGPDB — sintaxis y tipos `sdict` / `cslice`](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/templates/syntax-and-data.md)
- [YAGPDB — Custom Embeds y embeds dentro de Custom Commands](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/custom-embeds.md)
