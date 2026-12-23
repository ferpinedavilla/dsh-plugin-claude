# Changelog

## 0.1.3 — fork local para DSH 0.3.0-rc.5

- Clasifica el límite de uso de Claude Code (`subtype: success` + `is_error`)
  como `QUOTA` y los errores de rate limit como `RATE_LIMIT`; conserva
  `CLAUDE_<subtype>` para el resto.
- Sube peers y devDependencies a DSH 0.3.0-rc.5.
- Agrega tests de cuota y rate limit.
