# OpenCode en local con MLX en macOS (LM Studio y mlx_lm.server)

Configuración completa para ejecutar un agente de código 100% local en **Apple Silicon** (**M5 Max con 64 GB de memoria unificada**, ~48 GB utilizables por GPU en Metal) como alternativa privada/offline a Codex, Claude Code o Antigravity.

---

## Arquitectura del stack

| Pieza | Elección | Motivo |
| :--- | :--- | :--- |
| **Motor de inferencia** | **LM Studio (MLX)** + **`mlx_lm.server`** | Máximo rendimiento nativo en Apple Silicon frente a GGUF/CPU; ambos comparten los mismos pesos en disco. |
| **Modelo** | `mlx-community/Qwen3.6-35B-A3B-4bit` | Arquitectura MoE (~3B parámetros activos por token, ~20,4 GB / 19 GiB): muy rápido y con buen soporte de *tool calling*. |
| **Agente / CLI** | **OpenCode** (`opencode`) | Alternativa open source (MIT) en terminal con soporte de providers OpenAI-compatible, `AGENTS.md`, *skills* y MCP. |

> [!TIP]
> Para evaluar otros modelos que encajen en el equipo antes de descargarlos, consulta [llmfit — Prueba recomendada en macOS](llmfit-Prueba-en-macOS.md) y ejecuta `llmfit recommend --use-case coding --runtime mlx`.

---

## Instalación (Homebrew)

```fish
brew install opencode mlx-lm
brew install --cask lm-studio
"/Applications/LM Studio.app/Contents/Resources/app/.webpack/lms" bootstrap -y
```

- `opencode` (`v2.5.1`+) y `mlx_lm.server` quedan disponibles en `/opt/homebrew/bin/`.
- `lms` queda en `~/.lmstudio/bin/lms`.

---

## Descarga única del modelo

Para no duplicar ~20 GB en disco, se descarga el modelo una sola vez a través de `lms` y `mlx_lm.server` apunta directamente a esa misma carpeta:

```fish
lms get https://huggingface.co/mlx-community/Qwen3.6-35B-A3B-4bit --mlx -y
```

- **Ruta local:** `~/.lmstudio/models/mlx-community/Qwen3.6-35B-A3B-4bit` (~20,4 GB / 19 GiB).
- **`modelKey` en LM Studio:** `qwen3.6-35b-a3b`.

---

## Configuración de OpenCode (`~/.config/opencode/opencode.json`)

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "lmstudio": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "LM Studio (MLX local)",
      "options": {
        "baseURL": "http://127.0.0.1:1234/v1",
        "apiKey": "lm-studio"
      },
      "models": {
        "qwen3.6-35b-a3b": {
          "name": "Qwen3.6 35B-A3B (MLX 4-bit)",
          "limit": {
            "context": 65536,
            "output": 16384
          }
        }
      }
    },
    "mlx": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "mlx_lm.server (local)",
      "options": {
        "baseURL": "http://127.0.0.1:8081/v1",
        "apiKey": "not-needed"
      },
      "models": {
        "/Users/pablo/.lmstudio/models/mlx-community/Qwen3.6-35B-A3B-4bit": {
          "name": "Qwen3.6 35B-A3B (MLX 4-bit)",
          "limit": {
            "context": 65536,
            "output": 16384
          }
        }
      }
    }
  },
  "model": "lmstudio/qwen3.6-35b-a3b"
}
```

> [!NOTE]
> - **`mlx_lm.server` usa el puerto `8081`** porque Docker Desktop ya escucha en `127.0.0.1:8080`.
> - **`context: 65536`** deja margen suficiente en los 64 GB de RAM unificada para macOS, el IDE y el *KV cache* sin entrar en *swap*.

---

## Instrucciones globales (`AGENTS.md`) y skills

El script `~/dev/ai/agents/agents/install.sh` enlaza automáticamente las instrucciones y *skills* compartidas en la configuración global de OpenCode:

- `~/.config/opencode/AGENTS.md` → `~/dev/ai/agents/agents/instructions/AGENTS.md`
- `~/.config/opencode/skills/<skill>` → `~/dev/ai/agents/agents/skills/<skill>`

Para regenerar los enlaces tras añadir una skill:

```fish
~/dev/ai/agents/agents/install.sh
```

---

## Uso diario (Fish)

### Opción A — Con LM Studio (recomendado por comodidad / UI)

```fish
lms server start
lms load qwen3.6-35b-a3b --context-length 65536
opencode
```

Para liberar los ~20 GB de RAM al terminar:

```fish
lms unload --all
lms server stop
```

### Opción B — Con `mlx_lm.server` (100% terminal, sin app gráfica)

En una pestaña de terminal:

```fish
mlx_lm.server --model ~/.lmstudio/models/mlx-community/Qwen3.6-35B-A3B-4bit --host 127.0.0.1 --port 8081
```

En tu proyecto (o cambiando de modelo dentro de la TUI con `/models`):

```fish
env OPENCODE_CONFIG_CONTENT='{"model":"mlx//Users/pablo/.lmstudio/models/mlx-community/Qwen3.6-35B-A3B-4bit"}' opencode --standalone
```

> [!NOTE]
> En OpenCode `v2.5+`, el flag `-m` / `--model` solo existe en los subcomandos `opencode mini` y `opencode run`, no en el comando raíz `opencode`. Para lanzar la TUI completa con otro modelo sin cambiar `opencode.json`, se pasa `OPENCODE_CONFIG_CONTENT` junto con `--standalone`.

### Comprobación rápida

```fish
opencode models   # lista los modelos reconocidos (incluidos lmstudio/* y mlx/*)
lms ls            # modelos descargados en LM Studio
lms ps            # modelos cargados actualmente en memoria
```

---

## Expectativa realista

- **Funciona muy bien en local (64 GB):** tareas acotadas, refactors, generación de tests, scripts, depuración puntual y repositorios privados u offline.
- **Dónde sigue ganando la nube:** sesiones muy largas multi-archivo (>64k tokens de contexto real) y planificación arquitectónica compleja; lo más práctico es usar este combo como primera línea privada/sin coste y recurrir a modelos frontera solo para tareas pesadas.

---

Volver a [Home](Home.md).
