# proyectos-random-Mork

## Claude Code

El entorno de GitHub Copilot instala Claude Code en cada sesion ejecutada en GitHub Actions mediante
`.github/workflows/copilot-setup-steps.yml`.

Para habilitar la autenticacion, crea en este repositorio un entorno de GitHub Actions llamado `copilot`
y agrega una de estas opciones:

- `ANTHROPIC_API_KEY`: clave de API de Anthropic.
- `CLAUDE_CODE_OAUTH_TOKEN`: token OAuth de Claude Code.

Los secretos deben configurarse desde **Settings > Environments > copilot > Environment secrets**.
No incluyas credenciales en el repositorio ni en los archivos de configuracion.

La integracion solo esta disponible cuando el workflow esta presente en la rama predeterminada.
