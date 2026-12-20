# Android Terminal — Configuración desde cero

Guía paso a paso para preparar una terminal Debian limpia en **Android Terminal** tras un reset o instalación inicial: instalar los paquetes mínimos, autenticarse en **GitHub**, clonar los repositorios en su ruta canónica (`repos.toml`), ejecutar el *bootstrap* y configurar la conexión **SSH** a `ms-home` (`ssh.applearrow.dev`) mediante **Cloudflare Tunnel (`cloudflared`)** y **certificados SSH efímeros (Short-Lived Certificates)**.

```mermaid
flowchart LR
    APT["1. apt (git, curl, gh)"] --> GH["2. gh auth login (HTTPS)"]
    GH --> CLONE["3. Clonar repos en ~/dev/sysadmin"]
    CLONE --> BOOT["4. bootstrap.sh + shell-utils"]
    BOOT --> SSH["5. cloudflared + cert efímero -> ms-home"]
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

## 5. Configurar SSH hacia `ms-home` (`ssh.applearrow.dev`) con certificados efímeros (`cloudflared`)

Gracias a **Cloudflare Access Short-Lived Certificates**, no necesitas generar ni subir claves SSH estáticas ni tocar `~/.ssh/authorized_keys` en `ms-home` tras cada reset de Android Terminal.

Configura `~/.ssh/config` e inicia sesión en Cloudflare Access (se abrirá Chrome para autenticarte con tu YubiKey por NFC o USB-C):

```bash
cd ~/dev/sysadmin/android-terminal
just ssh-ms-home
cloudflared access login ssh.applearrow.dev
```

*(También puedes hacerlo en un solo comando con `./scripts/setup-ssh-ms-home.sh --login`.)*

Al ejecutar `ssh ms-home`, `cloudflared access ssh-gen` solicita automáticamente un certificado SSH efímero (`~/.cloudflared/ssh.applearrow.dev-cf_key-cert.pub`) firmado por la CA de Cloudflare Access, que `ms-home` valida mediante `TrustedUserCAKeys /etc/ssh/ca.pub` y `/etc/ssh/auth_principals/pablo`.

<details>
<summary>Configuración única en infraestructura / servidor (y opción con clave estática)</summary>

- **Cloudflare (OpenTofu):** la CA SSH de `ssh.applearrow.dev` se gestiona en `~/dev/infra/cloudflare` (`ssh_short_lived_certs`), y su clave pública se obtiene con `just ssh-ca-key ms-home`.
- **Servidor (`ms-home`):** `sshd` confía en `/etc/ssh/ca.pub` mediante `/etc/ssh/sshd_config.d/060-cloudflare-ca.conf` (`TrustedUserCAKeys /etc/ssh/ca.pub` y `AuthorizedPrincipalsFile /etc/ssh/auth_principals/%u`), autorizando los *principals* de Access (`manzanoflecha` y `pablo.manzano`) en `/etc/ssh/auth_principals/pablo`.
- **Modo alternativo con clave estática:** si en otro entorno prefieres usar una clave `ed25519` tradicional en `~/.ssh/authorized_keys`, ejecuta `./scripts/setup-ssh-ms-home.sh --static-key`.

</details>

---

## 6. Probar la conexión y verificar el entorno

Desde Android Terminal, realiza la primera conexión en modo verboso para confirmar que Cloudflare Access emite el certificado efímero y `ms-home` lo acepta:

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

## 7. Solución de problemas

| Síntoma / error | Causa | Solución |
| :--- | :--- | :--- |
| `.../shell-utils/bin/git-credential-gh-by-owner: not found` al hacer `git pull` | `~/.gitconfig-identities` apunta a una ruta antigua de `shell-utils` | Ejecuta `~/dev/sysadmin/shell-utils/bin/git_setup_identities` (o, si aún no has clonado `shell-utils`, ejecuta `rm -f ~/.gitconfig-identities && gh auth setup-git`). |
| Error o expiración de sesión de Cloudflare Access | El token local de `cloudflared` ha caducado o aún no se ha emitido | Ejecuta `cloudflared access login ssh.applearrow.dev` y aprueba el acceso en el navegador con la YubiKey por NFC. |
| `Permission denied (publickey)` al conectar con certificado efímero | El certificado no incluye un *principal* autorizado o falta la CA en `ms-home` | Inspecciona el certificado con `ssh-keygen -L -f ~/.cloudflared/ssh.applearrow.dev-cf_key-cert.pub` y verifica en `ms-home` `/etc/ssh/ca.pub`, `/etc/ssh/auth_principals/pablo` y `/etc/ssh/sshd_config.d/060-cloudflare-ca.conf`. |

---

Volver a [Home](Home.md).
