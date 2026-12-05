
# SOPS — Gestión de secretos sin texto plano

Estrategia general para evitar secretos en texto plano (`.env` o variables persistentes en la shell) en todos los proyectos usando **SOPS** + **`age`** + `sops exec-env`.

---

## Principio

Los secretos nunca existen en claro en disco ni en el entorno de la shell interactiva: se cifran con SOPS y se inyectan en memoria **solo al subproceso** que los necesita mediante `sops exec-env`.

---

## Plan por capas

### 1. Claves (`age`)

- Usar **`age`** en lugar de GPG.
- **Nivel práctico:** clave privada en `~/.config/sops/age/keys.txt` (`chmod 600`).
- **Nivel cero secretos en disco (macOS):** guardar la clave en **Secure Enclave + Touch ID** (`age-plugin-se`) o en **macOS Keychain** e inyectarla solo al vuelo vía `SOPS_AGE_KEY`.

### 2. Convención en cada repositorio

| Archivo | Uso | En Git |
| :--- | :--- | :--- |
| `.sops.yaml` | Reglas de cifrado y clave(s) pública(s) `age` | Sí |
| `secrets.enc.env` *(o `secrets.<entorno>.enc.env`)* | Variables `dotenv` cifradas con SOPS | Sí (o local según proyecto) |
| `.env.example` | Plantilla de claves sin valores | Sí |

Ejemplo de `.sops.yaml`:

```yaml
creation_rules:
  - path_regex: \.enc\.env$
    age: age1tu_clave_publica_aqui
```

Edición sin dejar texto plano en disco:

```bash
sops secrets.enc.env
```

### 3. Ejecución con inyección al vuelo

**Wrapper global en `shell-utils`** (para lanzar cualquier comando):

```zsh
srun() {
  local env_file="${SOPS_ENV_FILE:-secrets.enc.env}"
  [[ -f "$env_file" ]] || { echo "No se encontró $env_file" >&2; return 1; }
  sops exec-env "$env_file" "${(q)@}"
}
```

**Integración en `justfile`** (por proyecto):

```just
[group('run')]
run *args:
    sops exec-env secrets.enc.env "uv run python main.py {{args}}"
```

---

## Notas clave

> [!TIP]
> Si una herramienta requiere un **fichero de credenciales** en lugar de variables de entorno (p. ej. JSON de GCP), usa `sops exec-file creds.enc.json 'GOOGLE_APPLICATION_CREDENTIALS={} mi-app'`.

> [!WARNING]
> Evita cargar secretos en la shell interactiva con `direnv` + `eval "$(sops -d ...)"`: quedarían expuestos en `env` para cualquier otro proceso o herramienta que corra en ese directorio.

---

Volver a [Home](Home.md).
