# MDM Checklist — LiteLLM, Claude y Codex

Checklist de verificación para comprobar que el despliegue por MDM de **LiteLLM CLI (`lite`)**, **Claude Code / Claude Desktop** y **Codex** está correctamente aplicado en Windows y macOS.

---

## 1. LiteLLM CLI (`lite`) — necesario antes de Claude y Codex

| Comprobación | Windows | macOS |
| :--- | :--- | :--- |
| **Programa `lite`** | `C:\Program Files\LiteLLM\venv\Scripts\lite.exe` | `/opt/sage/ai-gateway/bin/lite` (apunta a `/opt/sage/ai-gateway/venv/bin/lite`) |
| **`lite` en línea de comandos** | `Get-Command lite` muestra la ruta anterior | `command -v lite` muestra `/usr/local/bin/lite`, que apunta a la ruta anterior |
| **Versión** | `lite --version` es `1.108.3` o posterior | Igual |
| **Gateway URL** | `lite --version` muestra la URL del gateway tanto en terminal normal como en el terminal del IDE | Igual |
| **Configuración de la URL** | `LITELLM_PROXY_URL` definida a nivel máquina y sin copia a nivel de usuario | `/etc/zshenv` y `/etc/profile` la definen; `~/.zshrc`, `~/.zprofile`, `~/.bash_profile`, `~/.profile` y similares **no** la definen |
| **Permisos** | El usuario puede ejecutar `lite`, pero no modificarlo | Igual |

> [!NOTE]
> Para entender el rol de `/etc/zshenv` y `/etc/profile` en macOS, consulta [macOS — Para qué sirven `/etc/zshenv` y `/etc/profile`](macOS-Shell-zshenv-y-profile.md). En shells no POSIX como **Fish** (que no leen ninguno de los dos archivos), conviene heredar dinámicamente `LITELLM_PROXY_URL` desde `/etc/zshenv` en `~/.config/fish/config.fish` en lugar de hardcodear la URL.

---

## 2. Claude Code y Claude Desktop

| Comprobación | Windows | macOS |
| :--- | :--- | :--- |
| **Archivo de configuración de Claude Code** | `C:\Program Files\ClaudeCode\managed-settings.json` (solo lectura) | `/Library/Application Support/ClaudeCode/managed-settings.json` (solo lectura) |
| **Programa Claude Code** | Bajo `%USERPROFILE%\.local\bin`, que está en `PATH` | Bajo `~/.local/bin`, que está en `PATH` |
| **Versión de Claude Code** | `claude --version` es `2.1.295` o posterior | Igual |
| **Versión de Claude Desktop** | `(Get-AppxPackage -Name Claude).Version` es `3.6556.1.0` o posterior | `/Applications/Claude.app/Contents/Info.plist` muestra `4.29.0` o posterior |
| **Política de Claude Desktop** | Los 16 valores en `HKLM\SOFTWARE\Policies\Claude` están presentes, sin valores extra | El perfil `com.anthropic.claudefordesktop` está instalado a nivel de dispositivo (`/Library/Managed Preferences/`), sin perfil per-user conflictivo |
| **Actualizaciones desactivadas** | En el registro, `disableAutoUpdates` es el número `1`; `DISABLE_UPDATES` en `managed-settings.json` es `"1"` | En el perfil, `disableAutoUpdates` es el booleano `true` (no el texto `"true"`); `DISABLE_UPDATES` en `managed-settings.json` es `"1"` |
| **Sign-in** | Desktop no muestra *"Or sign in with Claude.ai"* | Igual |

---

## 3. Codex

| Comprobación | Windows | macOS |
| :--- | :--- | :--- |
| **Carpeta de configuración** *(solo lectura; el usuario no puede añadir ni borrar archivos)* | `C:\ProgramData\OpenAI\Codex\` | `/etc/codex/` (propiedad de `root`, permisos `755`) |
| **Archivos en esa carpeta** | `requirements.toml`, `config.toml`, `model-catalog.json` | Igual |
| **Versión** | `codex --version` es `0.165.0` o posterior, sin ninguna copia anterior encontrada antes en `PATH` | Igual |
| **Desktop app y extensión IDE** | Versiones aprobadas; la extensión `openai.chatgpt` no tiene carpetas residuales `.<id>` en `%USERPROFILE%\.vscode\extensions` | Igual (en `~/.vscode/extensions`) |
| **Modelos** | `codex debug models` lista únicamente los modelos del archivo `model-catalog.json` | Igual |
| **Sign-in** | `/status` muestra el proveedor `litellm`, no `openai`, y no hay inicio de sesión de ChatGPT | Igual |

---

## 4. Variables de entorno que NO deben estar definidas (ambas plataformas)

- `ANTHROPIC_API_KEY`
- `ANTHROPIC_AUTH_TOKEN`
- `CLAUDE_CODE_OAUTH_TOKEN`
- `CLAUDE_CODE_USE_BEDROCK`
- Credenciales de AWS (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_PROFILE`, etc.)
- `LITELLM_PROXY_API_KEY`
- `LITELLM_API_KEY`
- `OPENAI_API_KEY`

---

## Verificación automatizada

En el repositorio `dai.ai-coding-tools` existe el script `scripts/mdm_check.py` (Python 3.11+, solo librería estándar) que audita automáticamente todos los puntos anteriores:

```bash
just mdm-check
# Salida JSON:
just mdm-check --json
```

---

Volver a [Home](Home.md).
