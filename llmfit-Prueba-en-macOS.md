# llmfit — Prueba recomendada en macOS

[AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) es una herramienta CLI/TUI en Rust que detecta el hardware local (CPU, RAM y memoria unificada / límite Metal en Apple Silicon) y estima qué modelos LLM locales encajan en el equipo y a qué velocidad.

---

## Instalación recomendada

En macOS es preferible instalarlo mediante Homebrew antes que usar el script `install.sh` (`curl ... | sh`), ya que este último continúa aunque no encuentre el archivo de verificación `.sha256`.

```fish
brew install llmfit
```

Como alternativa, también se puede compilar directamente desde crates.io:

```fish
cargo install llmfit
```

---

## Cómo probarlo de forma limpia

### Modo TUI interactivo (sin servidor local)

```fish
llmfit --no-dashboard
```

### Comandos de solo lectura por CLI

Estos subcomandos no levantan ningún servidor en segundo plano:

```fish
llmfit system      # muestra el hardware detectado (incluye límite Metal en Apple Silicon)
llmfit recommend   # lista los mejores modelos para este equipo
llmfit list        # catálogo completo evaluado para tu hardware
llmfit doctor      # diagnóstico de detección de hardware
```

---

## Notas de seguridad y red (revisión sobre v1.1.26)

> [!NOTE]
> Al ejecutar `llmfit` sin `--no-dashboard` en modo TUI, arranca automáticamente un proceso hijo HTTP en `127.0.0.1:8787` (que se cierra al salir). Su endpoint `POST /api/v1/download` está restringido a loopback pero no requiere autenticación; usar `--no-dashboard` evita abrir cualquier puerto local.

- **Sin telemetría al arrancar:** no realiza conexiones externas automáticas al iniciarse. Todas las peticiones de red son bajo demanda explícita del usuario:
  - `huggingface.co`: al actualizar el catálogo, buscar GGUF o descargar modelos.
  - `localmaxxing.com/api`: solo al abrir o refrescar la vista de benchmarks comunitarios en la TUI (envía las especificaciones del hardware para filtrar resultados).
  - `api.github.com`: únicamente al usar `bench --share` para abrir una PR con resultados de benchmark.
  - `localhost`: sondas locales para detectar runtimes instalados (Ollama, MLX, LM Studio, llama.cpp, vLLM o Docker Model Runner).
- **Variables de entorno sensibles:** solo consulta credenciales cuando se utiliza la funcionalidad asociada (`HF_TOKEN` / `HUGGING_FACE_HUB_TOKEN`, `GITHUB_TOKEN` / `GH_TOKEN`, `LMSTUDIO_API_KEY`, `LOCALMAXXING_API_KEY`, `RAY_AUTH_TOKEN`).

---

## Desinstalar y limpiar

```fish
brew uninstall llmfit
```

Si llegaste a guardar caché o configuración (por ejemplo, filtros, tema o tokens cacheados), puedes revisar y limpiar estas rutas locales:

- `~/Library/Application Support/llmfit`
- `~/.config/llmfit`

---

## Referencias

- [Repositorio oficial: AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)

---

Volver a [Home](Home.md).
