# Mis Custom Commands de PIXELITO BLOX

Esta carpeta contiene los Custom Commands (CCs) creados para el servidor. La documentación de referencia de YAGPDB permanece en `docs/`; aquí guardamos nuestras implementaciones, listas para revisar, probar o usar.

## Flujo de trabajo
1. **En desarrollo:** idea y primera versión.
2. **En pruebas:** CC que estamos probando en un servidor o canal controlado.
3. **Listos:** CC revisado y con pruebas satisfactorias.
4. **Archivados:** versiones antiguas o comandos retirados, conservados como referencia.

## Dónde guardar cada CC
- `en-desarrollo/`
- `en-pruebas/`
- `listos/`
- `archivados/`

Cada CC debe tener su propio archivo Markdown basado en [PLANTILLA.md](PLANTILLA.md). Incluye el código completo en un bloque de código, el tipo de trigger, las variables requeridas, permisos, instrucciones de instalación y pruebas realizadas.

**Importante:** no marques un comando como listo hasta verificar su sintaxis, trigger, permisos, límites y comportamiento real en YAGPDB. No incluyas tokens, contraseñas ni datos privados.
