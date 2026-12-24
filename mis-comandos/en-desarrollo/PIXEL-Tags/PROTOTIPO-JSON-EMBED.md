# Prototipo de prueba — JSON de embed

**Estado:** candidato experimental; no está probado en un servidor y no debe instalarse en producción todavía.

## Objetivo

Comprobar si un CC puede tomar un objeto JSON pegado en el mensaje, convertirlo con `jsonToSdict` y publicarlo con `cembed`.

## Configuración de prueba

- Tipo de trigger: **Starts With**
- Trigger: `;tagjson`
- Restringir el grupo del CC a administradores o a un canal privado de pruebas.
- Activar la salida de errores para el administrador durante las pruebas.
- No usar este trigger como parte del sistema final; es solo un nombre aislado para la prueba.

## Código candidato

```go
{{- $raw := reReplace `(?is)\A;tagjson\s*` .Message.Content "" -}}
{{- if not (trimSpace $raw) -}}
Pega un objeto JSON después de `;tagjson`.
{{- else -}}
{{- $embedData := jsonToSdict $raw -}}
{{- sendMessage nil (cembed $embedData) -}}
{{- end -}}
```

## Pruebas obligatorias

1. JSON mínimo: `{"title":"Prueba PIXEL","description":"Embed de prueba","color":5793266}`.
2. JSON con `image`, `thumbnail`, `author`, `footer` y `fields`.
3. JSON multilínea con espacios y caracteres españoles.
4. JSON inválido: comprobar qué error produce el CC.
5. JSON válido pero sin ningún campo visible.
6. Campo con tipo incorrecto, por ejemplo `"color":"azul"`.
7. Embed que supera límites de Discord.

## Criterio de aceptación

El prototipo solo se considera aprobado si:
- conserva el JSON completo al extraerlo del mensaje;
- convierte el objeto y publica el embed correctamente;
- los errores no quedan silenciosos ni exponen datos internos a miembros;
- los límites se comprueban antes de guardar un tag;
- se confirma cómo se manejarán JSON inválidos y campos anidados.

## Riesgo conocido

`jsonToSdict` devuelve un error de plantilla cuando el JSON no puede decodificarse; la plantilla puede abortar antes de mostrar un mensaje amigable. Esta prueba debe confirmar el comportamiento real y, si hace falta, el diseño deberá validar el JSON por otro camino o limitar el flujo de entrada. El prototipo no incluye permisos propios: la restricción del grupo es solo una barrera adicional para el canal de pruebas.

## Referencias

- [Implementación de `jsonToSdict`](https://github.com/botlabs-gg/yagpdb/blob/master/common/templates/general.go)
- [Implementación de funciones de plantilla](https://github.com/botlabs-gg/yagpdb/blob/master/common/templates/context.go)
- [Documentación de embeds personalizados](https://github.com/botlabs-gg/yagpdb-docs-v2/blob/master/content/docs/reference/custom-embeds.md)
