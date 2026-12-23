# Changelog

## 0.1.4 — agent-message prompts hacia Claude Code

- `src/request-input.ts`: los mensajes con `source.kind === 'agent-message'`
  ahora se reenvían a Claude Code. Sin esto, una sesión de rol Swarm (que
  recibe la tarea del Lead como `agent-message`) iniciaba el proceso Claude con
  entrada vacía y devolvía un turno `completed` sin texto ni veredicto.
- Test de regresión en `tests/request-input.spec.ts`.

## 0.1.3 — fork local para DSH 0.3.0-rc.5

- Clasifica el límite de uso de Claude Code (`subtype: success` + `is_error`)
  como `QUOTA` y los errores de rate limit como `RATE_LIMIT`; conserva
  `CLAUDE_<subtype>` para el resto.
- Sube peers y devDependencies a DSH 0.3.0-rc.5.
- Agrega tests de cuota y rate limit.
