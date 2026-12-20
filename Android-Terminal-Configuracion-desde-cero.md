# Android Terminal — Configuración desde cero

Guía paso a paso para preparar una terminal Debian limpia en **Android Terminal** tras un reset o instalación inicial: instalar los paquetes mínimos, autenticarse en **GitHub**, clonar los repositorios en su ruta canónica (`repos.toml`), ejecutar el *bootstrap* y configurar la conexión **SSH** a `ms-home` (`ssh.applearrow.dev`) mediante **Cloudflare Tunnel (`cloudflared`)**.

```mermaid
flowchart LR
    APT["1. apt (git, curl, gh)"] --> GH["2. gh auth login (HTTPS)"]
    GH --> CLONE["3. Clonar repos en ~/dev/sysadmin"]
    CLONE --> BOOT["4. bootstrap.sh + shell-utils"]
    BOOT --> SSH["5. cloudflared + clave SSH -> ms-home"]
```

> [!NOTE]
> Esta guía se centra en **Android Terminal (Debian / Bash)**. Para el acceso desde macOS con llaves hardware FIDO2, consulta [SSH con YubiKey y Cloudflared contra `ms-home`](SSH-YubiKey-Cloudflared-ms-home.md).

---

## 1. Requisitos mínimos para conectar con GitHub

En una terminal Debian recién creada, instala únicamente las herramientas base necesarias para autenticarte en GitHub y clonar repositorios por HTTPS:

```bash
sudo apt-get update
sudo apt-get install -y git curl ca-certificates gh
```

<details>
<summary>Si <code>apt-get install -y gh</code> no encuentra el paquete en los repositorios de Debian</summary>

Añade el repositorio oficial de GitHub CLI y vuelve a instalar `gh`:

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg >/dev/null
sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list >/dev/null
sudo apt-get update
sudo apt-get install -y gh
```

</details>

---

## 2. Autenticarse en GitHub (`gh auth login`)

Inicia sesión con tu cuenta personal (`applearrow`) usando HTTPS y flujo web en Chrome (donde puedes aprobar el 2FA con tu YubiKey por NFC o USB-C):

```bash
gh auth login
```

Responde así al asistente interactivo:

1. **Where do you use GitHub?** → `GitHub.com`
2. **What is your preferred protocol for Git operations on this host?** → `HTTPS`
3. **Authenticate Git with your GitHub credentials? (Y/n)** → **`Y`**
4. **How would you like to authenticate GitHub CLI?** → `Login with a web browser`

> [!TIP]
> Responder **`Y`** en el paso 3 configura `gh` como *credential helper* de Git en `~/.gitconfig`. Así `git clone`, `git pull` y `git push` por HTTPS usarán automáticamente tu sesión de `gh`, sin necesidad de subir claves SSH del móvil a GitHub.

Comprueba que la sesión ha quedado activa:

```bash
gh auth status
```

---

## 3. Crear directorios y clonar los repositorios (`repos.toml`)

Crea la estructura de carpetas siguiendo `repos.toml` (`~/dev/sysadmin` para utilidades de sistema) y clona primero `android-terminal` y `shell-utils`:

```bash
mkdir -p ~/dev/sysadmin
gh repo clone applearrow/android-terminal ~/dev/sysadmin/android-terminal
gh repo clone applearrow/shell-utils ~/dev/sysadmin/shell-utils
```

Opcionalmente, si también necesitas el repositorio `agents` en su ruta de `repos.toml`:

```bash
mkdir -p ~/dev/ai/agents
gh repo clone applearrow/agents ~/dev/ai/agents/agents
```

---

## 4. Ejecutar el *bootstrap* e instalar `shell-utils`

1. Instala las herramientas base (`git`, `gh`, `cloudflared`, `proto`, `just`, `jq`, `openssh-client`) y los extras de terminal (`tmux`, `fzf`, `ripgrep`, `fd`, `bat`, `tree`) desde `android-terminal`:

   ```bash
   cd ~/dev/sysadmin/android-terminal
   ./bootstrap.sh --only base,extras
   source ~/.bashrc
   ```

   > [!NOTE]
   > Si prefieres ejecutar `./bootstrap.sh` en modo interactivo completo, puedes añadir módulos opcionales como `secrets` (`age`, `sops`) o `proto` (Python/`uv`, Node, Rust, Go...), pero responde **`n`** al módulo final `repos` porque su catálogo clona en `~/dev/` en lugar de `~/dev/sysadmin/`.

2. Instala `shell-utils` en Bash y genera la configuración de identidades/credenciales de Git desde su ruta definitiva:

   ```bash
   cd ~/dev/sysadmin/shell-utils
   just install bash
   just git-identities
   source ~/.bashrc
   ```

3. Verifica que `git pull` funciona correctamente usando las nuevas rutas:

   ```bash
   git -C ~/dev/sysadmin/android-terminal pull
   ```

> [!TIP]
> Una vez instalado `shell-utils`, puedes clonar cualquier otro repositorio directamente en la ruta definida en `repos.toml` con `gh_repos clone <owner>/<repo>`.

---

## 5. Configurar SSH hacia `ms-home` (`ssh.applearrow.dev`) con `cloudflared`

Como Android Terminal no expone dispositivos USB HID/NFC hacia la VM Debian para usar `ed25519-sk` directamente, genera una clave `ed25519` exclusiva para el móvil (protegida con *passphrase* y con el comentario `ms-android` para poder identificarla y revocarla si hace falta):

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_ms_android -C "ms-android"
```

Ejecuta el script de configuración de SSH para `ms-home`, que verifica `cloudflared`, escribe el bloque `Host ms-home` en `~/.ssh/config` y lanza el login de Cloudflare Access:

```bash
cd ~/dev/sysadmin/android-terminal
./scripts/setup-ssh-ms-home.sh --key ~/.ssh/id_ed25519_ms_android --login
```

*(Si prefieres usar la clave por defecto `~/.ssh/id_ed25519`, puedes ejecutar directamente `just ssh-ms-home` y luego `cloudflared access login ssh.applearrow.dev`.)*

---

## 6. Registrar la clave pública en `ms-home` (`~/.ssh/authorized_keys`)

En `ms-home`, el acceso SSH por contraseña está deshabilitado (`PasswordAuthentication no` en `/etc/ssh/sshd_config.d/050-hardening.conf`), así que `ssh-copy-id` con contraseña no funcionará.

La forma más práctica desde Android es usar un **gist secreto temporal** aprovechando que ya tienes `gh` autenticado en ambos equipos:

1. **En Android Terminal (`bash`)**, sube la clave pública a un gist secreto:

   ```bash
   gh gist create -d "ms-android-pubkey" ~/.ssh/id_ed25519_ms_android.pub
   ```

   Copia el ID del gist que aparece al final de la URL devuelta (o lístalo con `gh gist list`).

2. **En `ms-home` (`fish`)**, revisa el contenido, añádelo a `~/.ssh/authorized_keys` y elimina el gist temporal:

   ```fish
   gh gist view <GIST_ID> --raw
   printf '%s\n' (gh gist view <GIST_ID> --raw) >> ~/.ssh/authorized_keys
   chmod 700 ~/.ssh
   chmod 600 ~/.ssh/authorized_keys
   gh gist delete <GIST_ID>
   ```

> [!WARNING]
> Tras un reset de Android Terminal habrás generado una clave nueva con comentario `ms-android`. Conviene borrar de `~/.ssh/authorized_keys` en `ms-home` la línea antigua de `ms-android` para no acumular claves huérfanas.

*(Alternativa si ya tienes el texto de la clave en el portapapeles de `ms-home`: `printf '%s\n' (pbpaste) >> ~/.ssh/authorized_keys`.)*

---

## 7. Probar la conexión y verificar el entorno

Desde Android Terminal, realiza la primera conexión en modo verboso para confirmar que Cloudflare Access y la clave pública funcionan:

```bash
ssh -v ms-home
```

Una vez dentro (o en sesiones siguientes), basta con:

```bash
ssh ms-home
```

También puedes validar la salud completa de ambos repositorios de configuración en Android:

```bash
cd ~/dev/sysadmin/android-terminal && just doctor
cd ~/dev/sysadmin/shell-utils && just doctor
```

---

## 8. Solución de problemas

| Síntoma / error | Causa | Solución |
| :--- | :--- | :--- |
| `.../shell-utils/bin/git-credential-gh-by-owner: not found` al hacer `git pull` | `~/.gitconfig-identities` apunta a una ruta antigua de `shell-utils` | Ejecuta `~/dev/sysadmin/shell-utils/bin/git_setup_identities` (o, si aún no has clonado `shell-utils`, ejecuta `rm -f ~/.gitconfig-identities && gh auth setup-git`). |
| `Permission denied (publickey)` al conectar a `ms-home` | La clave pública de Android no está en `~/.ssh/authorized_keys` de `ms-home` o `IdentityFile` no coincide | Revisa `IdentityFile` en `~/.ssh/config` (debe apuntar a `~/.ssh/id_ed25519_ms_android`) y comprueba la última línea de `~/.ssh/authorized_keys` en `ms-home`. |
| Error o expiración de sesión de Cloudflare Access | El token local de `cloudflared` ha caducado o aún no se ha emitido | Ejecuta `cloudflared access login ssh.applearrow.dev` y aprueba el acceso en el navegador con la YubiKey por NFC. |

---

Volver a [Home](Home.md).
