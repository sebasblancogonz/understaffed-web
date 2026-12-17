# Adaptar la portada a los agentes y a los cuatro proveedores

## Why

La app ya no habla de «roles» que se «contratan»: tiene agentes que se añaden y se quitan, y cada uno trabaja con un proveedor. Además, un proyecto nuevo trae un agente por defecto, hay instrucciones del proyecto, se puede revisar y rechazar lo recibido de otro ordenador y los CLI compatibles son cuatro. La portada seguía contando la versión de noviembre.

## What Changes

- **Vocabulario**: «agente», «añadir» y «proveedor» en los dos idiomas, también en la demostración, los textos alternativos y los metadatos. La sección pasa de `#roles` a `#agents`.
- **Proveedores**: Claude Code, Codex, GitHub Copilot CLI y opencode en Cómo funciona, el diálogo y Requisitos, con una nota de lo que aún no se ha comprobado en macOS.
- **Agentes**: el diálogo enseña el proveedor, y bajo las plantillas se cuentan el agente por defecto y las instrucciones del proyecto.
- **Cómo funciona**: el agente pregunta en la app si necesita algo.
- **Con cuenta**: al recibir se revisa lo que cambió y se puede rechazar.
- **Estado**: coste por agente, que hoy solo informa Claude Code.

No se anuncia la colaboración con ramas y logs bajo demanda ni Aprobar que sube al remoto: falta su recorrido a mano.

## Impact

- Specs: `landing-content` y `site-presentation`.
- Código: los textos de `src/i18n/`, `Roles.astro` y `Requirements.astro`; en los demás solo cambian comentarios. Por dentro se conservan los nombres `role`, como en la app.
- Recursos: ninguno. Las capturas y la imagen para compartir no llevan el vocabulario anterior.
- Documentación: `PRODUCT.md`, `DESIGN.md` y `.impeccable/design.json`.
