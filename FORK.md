# Fork local de dsh-plugin-claude

- **Repo de origen:** https://github.com/Tavlo-dsh/tavlo-plugins-claude
- **Tag de origen:** `v0.1.2` (commit `2c3b6222002e779849792545e1290f75621a3fea`)
- **Repo de este fork:** https://github.com/ferpinedavilla/dsh-plugin-claude
- **Rama/tag:** `compat/0.3.0-rc.5` / `dsh-0.3.0-rc.5`
- **Versión del fork:** `0.1.4`
- **Licencia:** se conserva `LICENSE` (MIT). Los cambios locales también se ofrecen bajo MIT.

## Cambios locales

- `src/request-input.ts` (`FORWARDED_KINDS`): reenvía a Claude Code los mensajes
  con `source.kind === 'agent-message'`. Una sesión de rol Swarm recibe la tarea
  del Lead como `agent-message`; sin reenviarla, Claude iniciaba el turno con
  entrada vacía y devolvía `completed` sin texto ni veredicto. Test de regresión
  en `tests/request-input.spec.ts`.
- `src/claude-session.ts` (`finishFor`/`claudeFailureCode`): el resultado con
  `subtype: "success"` e `is_error: true` —el límite de uso de Claude Code— deja
  de mapearse a `CLAUDE_SUCCESS` y se clasifica como `QUOTA`. Los errores de
  rate limit (429/overloaded) se clasifican como `RATE_LIMIT`. El resto conserva
  `CLAUDE_<subtype>`. Así Swarm puede reconocer la cuota y recorrer la cadena
  antes de pausar.
- `package.json`: `engines.dsh >=0.3.0-rc.5 <0.4.0`, peers y devDependencies de
  DSH 0.3.0-rc.5; Cordis 4.2.1 y Schemastery 3.20.1.
- Tests nuevos en `tests/claude-session.spec.ts` para cuota y rate limit.
- Verificado contra DSH 0.3.0-rc.5: 9 archivos, 87 tests, `tsc --noEmit` y build
  en verde.

Con el login de Claude Code renovado (`claude auth login`, `loggedIn: true`) se
probó un turno real en un perfil aislado de DSH 0.3.0-rc.5: el reviewer de un
run Swarm (provider `claude-code`, modelo `sonnet`, `reasoningEffort: medium`)
respondió y su dictamen quedó capturado en el outbox. La prueba previa sin el
reenvío de `agent-message` había devuelto un turno vacío y expuso ese bug.

## Instalación

No se publica en npm desde este fork. Se compila con pnpm y se instala en el
perfil de DSH desde el checkout local mediante
`dsh-flujo-swarm/scripts/instalar-0.3.sh` (ver
`dsh-flujo-swarm/docs/INSTALACION-0.3.md`).
