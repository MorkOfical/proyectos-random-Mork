# proyectos-random-Mork

## Claude Code en GitHub

El workflow `.github/workflows/claude.yml` permite pedirle a Claude que trabaje en issues y pull requests
cuando una persona con permiso de escritura comenta `@claude`. Claude puede leer y modificar el código de
este repositorio, además de responder en issues y pull requests.

Para activarlo:

1. Instala la [GitHub App oficial de Claude](https://github.com/apps/claude) en este repositorio. Si quieres
   instalarla en toda tu cuenta, selecciona **All repositories** durante la instalación. Debes ser
   administrador del repositorio para autorizarla.
2. En **Settings > Secrets and variables > Actions**, agrega **uno** de estos secretos:
   - `ANTHROPIC_API_KEY`: clave de API de Anthropic.
   - `CLAUDE_CODE_OAUTH_TOKEN`: token de Claude Code, generado localmente con `claude setup-token`.
3. Menciona `@claude` en un comentario de issue o pull request. La acción solo se ejecuta para usuarios con
   acceso de escritura al repositorio.

Aunque instales la app para todos tus repositorios, cada ejecución solo recibe acceso al repositorio que la
disparó. Para usar `@claude` en otros repositorios también, configura allí un workflow equivalente y el
secreto de autenticación.

## Claude Code en el entorno de Copilot

`.github/workflows/copilot-setup-steps.yml` instala la CLI de Claude Code en el entorno de GitHub Copilot.
Esto es independiente de la integración `@claude` descrita arriba y no autentica por sí solo la CLI con tu
cuenta de Anthropic.
