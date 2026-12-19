# SSH con YubiKey y Cloudflared contra el servidor de casa (`ms-home`)

Guía para conectarse por SSH al servidor de casa (`ms-home`, publicado en `ssh.applearrow.dev`) a través de **Cloudflare Tunnel + Cloudflare Access** (`cloudflared`) autenticándose con claves FIDO2 residentes (`ed25519-sk`) en **YubiKey**.

```mermaid
flowchart LR
    MAC["Mac cliente (OpenSSH Homebrew + YubiKey)"] -->|"ProxyCommand"| CF["cloudflared access ssh"]
    CF -->|"HTTPS + Cloudflare Access"| TUNNEL["Cloudflare Tunnel (ssh.applearrow.dev)"]
    TUNNEL -->|"SSH local"| MS["ms-home (sshd + authorized_keys)"]
```

> [!NOTE]
> Para la configuración inicial del PIN FIDO2 en ambas YubiKeys (`yk1` y `yk2`) y el uso con GitHub/2FA, consulta [YubiKey (C NFC) — SSH FIDO2 y 2FA en macOS](YubiKey-SSH-y-2FA-macOS.md). Para la arquitectura general de Cloudflare Tunnel y Access en el dominio, consulta [Arquitectura de `applearrow.dev`](Arquitectura-applearrow-dev.md).

---

## 1. Requisitos en el Mac cliente

### OpenSSH de Homebrew (soporte `libfido2`)

El binario nativo `/usr/bin/ssh` de macOS (compilado con `LibreSSL`) **no** soporta claves hardware `-sk` ni `ssh-keygen -K`.

1. Instala OpenSSH y `cloudflared` con Homebrew:

   ```fish
   brew install openssh cloudflared
   ```

2. Asegura en `~/.config/fish/config.fish` que `/opt/homebrew/bin` tenga prioridad sobre `/usr/bin` (en sesiones *login* de Fish en macOS, `path_helper` antepone `/usr/bin`), manteniendo `proto` por delante de Homebrew:

   ```fish
   # Homebrew (antes de /usr/bin para priorizar OpenSSH/OpenSSL de Homebrew)
   if test -x /opt/homebrew/bin/brew
       /opt/homebrew/bin/brew shellenv fish | source
   end

   # Mantener los shims de proto por delante de Homebrew y del sistema
   if test -d "$HOME/.proto"
       set -gx PROTO_HOME "$HOME/.proto"
       fish_add_path --global --move --path "$PROTO_HOME/shims" "$PROTO_HOME/bin"
   end
   ```

3. Recarga la sesión y comprueba que se resuelven los binarios correctos:

   ```fish
   source ~/.config/fish/config.fish
   which -a ssh
   ssh -V
   which cloudflared
   ```

   - `which -a ssh` debe devolver `/opt/homebrew/bin/ssh` en primer lugar.
   - `ssh -V` debe mostrar OpenSSH compilado con **OpenSSL** (no `LibreSSL`).
   - `which cloudflared` debe devolver `/opt/homebrew/bin/cloudflared`.

---

## 2. Crear las claves residentes `ssh:ms` (una sola vez)

Si todavía no existen las credenciales residentes para el servidor en tus YubiKeys, créalas desde tu Mac principal (`yk1` diaria y `yk2` de respaldo) usando `-O application=ssh:ms`:

```fish
mkdir -p ~/.ssh
chmod 700 ~/.ssh

# Con yk1 conectada (PIN → tocar llave → Enter dos veces para passphrase vacía):
ssh-keygen -t ed25519-sk -O resident -O verify-required -O application=ssh:ms -f ~/.ssh/id_ed25519_sk_ms_yk1 -C "ms-yk1"

# Cambia a yk2 conectada (PIN → tocar llave → Enter dos veces):
ssh-keygen -t ed25519-sk -O resident -O verify-required -O application=ssh:ms -f ~/.ssh/id_ed25519_sk_ms_yk2 -C "ms-yk2"
```

Después autoriza ambas claves públicas en `~/.ssh/authorized_keys` de `ms-home` (usando tu acceso SSH previo):

```fish
ssh-copy-id -f -i ~/.ssh/id_ed25519_sk_ms_yk1.pub ms-home
ssh-copy-id -f -i ~/.ssh/id_ed25519_sk_ms_yk2.pub ms-home
```

> [!TIP]
> Deja vacía la *passphrase* del fichero local al crear o descargar el *key handle*: la protección real ya recae en el **PIN FIDO2 + toque físico** de la YubiKey, y así evitas depender del `ssh-agent` nativo de macOS.

---

## 3. Recuperar los *key handles* en otro Mac

Gracias a `-O resident`, no hace falta copiar ficheros entre equipos. En cualquier Mac nuevo (tras completar el paso 1):

```fish
mkdir -p ~/.ssh
chmod 700 ~/.ssh
cd ~/.ssh

# Con la YubiKey conectada (PIN → tocar llave → Enter dos veces para passphrase vacía):
ssh-keygen -K
```

OpenSSH descargará en `~/.ssh/` los *key handles* de todas las credenciales residentes de esa llave, por ejemplo:

- `id_ed25519_sk_rk_ms` y `id_ed25519_sk_rk_ms.pub` (para `ssh:ms`)
- `id_ed25519_sk_rk_github` y `id_ed25519_sk_rk_github.pub` (para `ssh:github`)

> [!WARNING]
> Si vas a recuperar los *handles* de **dos** YubiKeys (`yk1` y `yk2`) en el mismo Mac, **renombra** los ficheros de la primera llave (p. ej. `id_ed25519_sk_ms_yk1` y `.pub`) antes de ejecutar `ssh-keygen -K` con la segunda; de lo contrario la segunda descarga sobrescribirá `id_ed25519_sk_rk_ms`.

---

## 4. Configurar `~/.ssh/config`

Configura el bloque `Host ms-home` en `~/.ssh/config` indicando el *key handle* FIDO2, desactivando `AddKeysToAgent` para este host y manteniendo `cloudflared` como `ProxyCommand`:

```sshconfig
# ms
Host ms-home
  HostName ssh.applearrow.dev
  User pablo
  IdentityFile ~/.ssh/id_ed25519_sk_rk_ms
  AddKeysToAgent no
  ProxyCommand /opt/homebrew/bin/cloudflared access ssh --hostname %h

Host *
  AddKeysToAgent yes
  IdentitiesOnly yes
```

- **Por qué `AddKeysToAgent no`:** si `Host *` tiene `AddKeysToAgent yes`, OpenSSH intentará añadir la clave `-sk` al `ssh-agent` nativo de macOS, que no soporta FIDO2. Con `AddKeysToAgent no` en `ms-home`, el cliente SSH habla directamente con la YubiKey.
- **Con dos YubiKeys configuradas:** añade una segunda línea `IdentityFile` en el mismo bloque (`id_ed25519_sk_ms_yk1` y `id_ed25519_sk_ms_yk2`). OpenSSH probará ambas automáticamente hasta encontrar la llave conectada.

---

## 5. Probar y conectar

Para la primera comprobación conviene lanzar SSH en modo verboso y confirmar qué clave acepta el servidor:

```fish
ssh -v ms-home
```

Flujo esperado al conectar:

1. `cloudflared access ssh --hostname ssh.applearrow.dev` negocia el túnel; si no hay sesión local vigente de **Cloudflare Access**, abrirá el navegador para autenticarte.
2. OpenSSH ofrece `id_ed25519_sk_rk_ms` (`ED25519-SK`), pide el **PIN FIDO2** (si la clave usa `verify-required`) y solicita **tocar la YubiKey**.
3. En el log `-v` verás `Server accepts key` y se abrirá la sesión en `ms-home`.

A partir de ahí basta con:

```fish
ssh ms-home
```

---

## 6. Conexión desde Android (Debian en Terminal / Termux)

> [!NOTE]
> Aunque Debian incluye `openssh-client` con soporte `libfido2`, **Android no hace *passthrough* de dispositivos USB HID ni NFC** hacia la VM Debian de la app oficial **Terminal (AVF / `crosvm`)** ni hacia **Termux (`proot-distro`)** sin root. Sin acceso a `/dev/hidraw*`, no es posible ejecutar `ssh-keygen -K` ni autenticar con claves `ed25519-sk` directamente desde ese Debian.
>
> Además, las **YubiKey Security Key C NFC** solo soportan FIDO2/U2F (sin applet OpenPGP/PIV; ver [YubiKey (C NFC) — SSH FIDO2 y 2FA en macOS](YubiKey-SSH-y-2FA-macOS.md)), por lo que no aplica el puente clásico con OpenKeychain + OKC Agent.

### Comprobación rápida de acceso USB HID

Por si en una versión futura de Android/AVF se habilita el *passthrough* USB HID, conecta la YubiKey por USB-C y comprueba dentro del Debian:

```bash
ls -l /dev/hidraw*
```

Si apareciera un `/dev/hidraw*` accesible, los *handles* se descargarían igual que en el paso 3:

```bash
sudo apt update && sudo apt install -y openssh-client fido2-tools
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cd ~/.ssh
ssh-keygen -K
```

### Alternativa 1 (recomendada): Debian en Android + `cloudflared` + clave dedicada

1. Genera en el Debian de Android una clave `ed25519` exclusiva para el móvil **protegida con *passphrase***:

   ```bash
   mkdir -p ~/.ssh && chmod 700 ~/.ssh
   ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_ms_android -C "ms-android"
   ```

2. Añade `~/.ssh/id_ed25519_ms_android.pub` a `~/.ssh/authorized_keys` en `ms-home` (el comentario `ms-android` permite revocarla de forma independiente en caso de pérdida del móvil).
3. Instala `cloudflared` (`arm64`) en el Debian de Android y añade en `~/.ssh/config`:

   ```sshconfig
   Host ms-home
     HostName ssh.applearrow.dev
     User pablo
     IdentityFile ~/.ssh/id_ed25519_ms_android
     IdentitiesOnly yes
     ProxyCommand cloudflared access ssh --hostname %h
   ```

4. Conecta con `ssh ms-home`.

> [!TIP]
> Al renovar la sesión de **Cloudflare Access** en el navegador de Android, WebAuthn **sí** soporta la YubiKey por **NFC o USB-C**, por lo que el acceso mantiene doble barrera: YubiKey en Cloudflare Access + clave dedicada con *passphrase* en el dispositivo.

### Alternativa 2: SSH en el navegador con Cloudflare Access

Si habilitas **Browser Rendering (SSH)** en la aplicación de Cloudflare Access para `ssh.applearrow.dev`, puedes abrir una sesión SSH directamente desde Chrome en Android autenticándote con la YubiKey por NFC, sin instalar `cloudflared` ni mantener claves SSH en el móvil.

---

## 7. Solución de problemas

| Síntoma / error | Causa | Solución |
| :--- | :--- | :--- |
| `Cannot download keys without provider` al ejecutar `ssh-keygen -K` | Se está usando `/usr/bin/ssh-keygen` (macOS/LibreSSL) en lugar del de Homebrew | Revisa `which -a ssh-keygen` y el orden del `$PATH` en `~/.config/fish/config.fish` (paso 1). |
| `ssh -V` muestra `LibreSSL` en sesiones nuevas de Fish | `path_helper` antepone `/usr/bin` en shells *login* de macOS | Añade `/opt/homebrew/bin/brew shellenv fish \| source` en `~/.config/fish/config.fish` antes de `/usr/bin` (y mantén `proto` por delante). |
| `agent refused operation` al conectar | `AddKeysToAgent yes` intenta cargar una clave `-sk` en el `ssh-agent` nativo de macOS | Añade `AddKeysToAgent no` en el bloque `Host ms-home` (o prueba con `-o AddKeysToAgent=no`). |
| `Permission denied (publickey)` | La clave pública de esa YubiKey no está en `authorized_keys` o `IdentitiesOnly yes` ignora la clave correcta | Comprueba `ssh -v ms-home` y verifica que el contenido de `~/.ssh/id_ed25519_sk_rk_ms.pub` esté en `~/.ssh/authorized_keys` del servidor. |
| `cloudflared: No such file or directory` | `cloudflared` no está instalado o está en otra ruta | Ejecuta `brew install cloudflared` y comprueba `which cloudflared`. |

---

Volver a [Home](Home.md).
