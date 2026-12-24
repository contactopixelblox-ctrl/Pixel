# PIXEL Tags v1 — CC3 Embeds JSON (prototipo de implementación)

- **Estado:** diseño y código preliminar; no probado en el runtime de YAGPDB.
- **Trigger Type:** Command
- **Trigger:** `tag-admin` (extensión del CC2 existente; no crear un segundo CC con el mismo trigger).
- **Comando propuesto:** `<activador>tag-admin embed <nombre> <JSON>`
- **Alcance inicial:** crear un tag de tipo `embed` desde JSON con campos comunes: `title`, `description`, `url`, `color`, `image`, `thumbnail`, `author`, `footer` y `fields`.
- **Importante:** esta versión es experimental. No pegar en producción hasta probar parsing, conversión de campos anidados y publicación en un servidor de pruebas.

## Decisión técnica

La documentación oficial confirma que `jsonToSdict` convierte JSON en un diccionario, `sdict.Get` permite acceder a claves y `cembed` construye embeds en Custom Commands. También indica que `jsonToSdict` devuelve un error si el JSON no es válido; por ello, el prototipo no debe considerarse listo hasta diseñar y probar una respuesta de error controlada. En este primer corte, el código guarda el JSON validado como texto y no intenta ejecutar contenido arbitrario.

## Código de CC3 — crear tag embed

Este bloque es un **prototipo de validación y almacenamiento**, no el publicador final. Añade un comando nuevo con trigger `tag-admin-embed` para evitar colisionar con CC2. Para usarlo, el formato se mantiene como `<activador>tag-admin-embed <nombre> <JSON>`.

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
    {{- /* jsonToSdict valida y parsea; los errores de parseo todavía requieren prueba para confirmar cómo los muestra el runtime. */ -}}
    {{- $parsed := jsonToSdict $raw -}}
    {{- if not (or ($parsed.HasKey "title") ($parsed.HasKey "description") ($parsed.HasKey "image") ($parsed.HasKey "thumbnail") ($parsed.HasKey "fields")) -}}
      {{- sendMessage nil "⚠️ No encontré campos típicos de embed. Revisa el JSON." -}}
    {{- else -}}
      {{- dbSet 0 $key (sdict "name" $name "type" "embed-json" "content" $raw) -}}
      {{- sendMessage nil (print "✅ Se guardó el JSON del tag `" $name "`. La publicación del embed se habilitará tras validar el conversor.") -}}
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

1. `jsonToSdict` puede detener la ejecución ante JSON mal formado; el comportamiento exacto y la forma de capturar el error deben probarse antes de uso real.
2. El bloque guarda el JSON original; todavía no lo transforma en un objeto `cembed` publicable.
3. CC1 todavía solo publica tags `text`; no publiques tags `embed-json` hasta añadir el conversor.
4. La extracción del JSON depende de `.Message.Content` y de la expresión regular del trigger; hay que comprobar cómo se comporta con activadores personalizados, JSON multilínea y nombres válidos.
5. La validación de campos es preliminar; falta validar tipos, longitud de título/descripción/campos, URLs y el límite de campos de Discord.
6. No está probado en un servidor YAGPDB real.

## Próximo paso técnico

Implementar y probar un conversor seguro que transforme el objeto parseado a `cembed`, normalizando explícitamente cada campo y los arrays anidados (`fields`, `author`, `footer`, `image`, `thumbnail`). Después se integra con CC1 y con edición/borrado de CC2 sin convertir registros de otros tipos a texto.

## Fuentes oficiales

- [YAGPDB — funciones de plantillas, incluido `jsonToSdict`](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/templates/functions.md)
- [YAGPDB — sintaxis y tipos `sdict` / `cslice`](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/templates/syntax-and-data.md)
- [YAGPDB — Custom Embeds y embeds dentro de Custom Commands](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/custom-embeds.md)
