# YubiKey (C NFC) — SSH FIDO2 y 2FA en macOS

Guía de configuración para usar dos **YubiKey C NFC** (`yk1` de uso diario y `yk2` de respaldo) como llaves hardware FIDO2 para autenticación SSH (`ed25519-sk`) en múltiples Macs y como segundo factor (2FA) en cuentas principales.

> [!NOTE]
> El procedimiento para custodiar contraseñas y códigos de recuperación de las cuentas críticas está documentado en [Códigos de recuperación y 2FA — Procedimiento](Codigos-de-recuperacion-y-2FA.md).

---

## 1. Preparación (PIN FIDO2)

Identifica físicamente ambas llaves (`yk1` diaria y `yk2` respaldo) y configura un **PIN FIDO2** en cada una desde **Yubico Authenticator** o desde terminal (en **Fish**):

```fish
brew install ykman

# Con yk1 conectada:
ykman fido access change-pin

# Cambia a yk2 conectada:
ykman fido access change-pin
```

---

## 2. OpenSSH con soporte FIDO2 en macOS (en ambos Macs)

El binario nativo `/usr/bin/ssh` de macOS (compilado con `LibreSSL`) no incluye soporte interno `libfido2` para claves `-sk` ni para descargar credenciales residentes (`ssh-keygen -K` falla con `Cannot download keys without provider`).

1. Instala OpenSSH desde Homebrew:

   ```fish
   brew install openssh
   ```

2. Asegúrate de que `/opt/homebrew/bin` y `/opt/homebrew/sbin` tengan prioridad sobre `/usr/bin` en `~/.config/fish/config.fish` (colocándolo antes del bloque `# proto` para que `proto` conserve la máxima prioridad):

   ```fish
   # Homebrew
   fish_add_path --path --prepend --move /opt/homebrew/bin /opt/homebrew/sbin
   ```

3. Recarga la sesión y verifica:

   ```fish
   exec fish
   which -a ssh
   ssh -V
   ```

   El primer resultado de `which -a ssh` debe ser `/opt/homebrew/bin/ssh`, y `ssh -V` debe mostrar OpenSSH compilado con **OpenSSL** (no `LibreSSL`).

---

## 3. Generar claves `ed25519-sk` (en el Mac personal)

Con la clave `ed25519-sk`, la clave privada real **nunca sale de la YubiKey**. La opción `-O resident` guarda la credencial en la propia llave para poder recuperarla desde otro equipo, y `-O verify-required` exige **PIN FIDO2 + toque físico** en cada uso.

```fish
mkdir -p ~/.ssh
chmod 700 ~/.ssh

# Con yk1 conectada (PIN → tocar llave → Enter dos veces para passphrase vacía):
ssh-keygen -t ed25519-sk -O resident -O verify-required -O application=ssh:github -f ~/.ssh/id_ed25519_sk_yk1 -C "github-yk1"

# Desconecta yk1, conecta yk2 (PIN → tocar llave → Enter dos veces):
ssh-keygen -t ed25519-sk -O resident -O verify-required -O application=ssh:github -f ~/.ssh/id_ed25519_sk_yk2 -C "github-yk2"
```

> [!TIP]
> Deja la *passphrase* del fichero local **vacía** (pulsa Enter dos veces). La clave ya queda protegida por PIN FIDO2 + toque físico, y así evitas depender del `ssh-agent` nativo de macOS, que no gestiona bien claves `-sk`.

> [!NOTE]
> - **Varias cuentas en GitHub:** GitHub no permite registrar la misma clave pública en dos cuentas distintas. Si necesitas acceso SSH tanto para la cuenta personal como para la del trabajo, genera claves separadas cambiando `-O application=ssh:github-work` y los nombres de fichero (p. ej. `id_ed25519_sk_work_yk1` y `yk2`).
> - **`randomart`:** el dibujo ASCII que muestra `ssh-keygen` al final es solo una representación visual de la huella de la clave pública; no hace falta guardarlo ni copiarlo.

---

## 4. Subir las claves públicas a GitHub

Copia cada clave pública y añádela en **GitHub → Settings → SSH and GPG keys → New SSH key** como **Authentication Key**:

```fish
# Copia yk1 al portapapeles y pégala en GitHub:
pbcopy < ~/.ssh/id_ed25519_sk_yk1.pub

# Luego copia yk2 al portapapeles y pégala en GitHub:
pbcopy < ~/.ssh/id_ed25519_sk_yk2.pub
```

---

## 5. Configurar `~/.ssh/config` y Git (en ambos Macs)

Añade la configuración de `github.com` y fuerza a Git a usar el `ssh` de Homebrew (esto actualiza `~/.gitconfig` sin modificar `~/.gitconfig-identities`):

```fish
printf '%s\n' \
    'Host github.com' \
    '    HostName github.com' \
    '    User git' \
    '    IdentitiesOnly yes' \
    '    IdentityFile ~/.ssh/id_ed25519_sk_yk1' \
    '    IdentityFile ~/.ssh/id_ed25519_sk_yk2' >> ~/.ssh/config
chmod 600 ~/.ssh/config

git config --global core.sshCommand /opt/homebrew/bin/ssh
```

Prueba **ambas** YubiKeys por separado:

```fish
# Con yk1 conectada:
ssh -T git@github.com

# Cambia a yk2 conectada:
ssh -T git@github.com
```

> Al probar `yk2`, OpenSSH intentará primero `yk1`, mostrará un aviso inofensivo de dispositivo no encontrado y pasará automáticamente a `yk2`.

---

## 6. Recuperar los *key handles* en el segundo Mac (equipo del trabajo)

Lo que guarda `~/.ssh/id_ed25519_sk_yk1` en disco no es la clave privada real, sino un **key handle**: una referencia opaca cifrada con el secreto interno de la YubiKey que resulta inútil sin el dispositivo físico, el PIN y el toque.

Gracias a `-O resident`, no hace falta copiar ficheros entre equipos. En el Mac del trabajo (tras completar el paso 2):

```fish
mkdir -p ~/.ssh
chmod 700 ~/.ssh
cd ~/.ssh

# Con yk1 conectada:
ssh-keygen -K
mv id_ed25519_sk_rk_github id_ed25519_sk_yk1
mv id_ed25519_sk_rk_github.pub id_ed25519_sk_yk1.pub

# Cambia a yk2 conectada:
ssh-keygen -K
mv id_ed25519_sk_rk_github id_ed25519_sk_yk2
mv id_ed25519_sk_rk_github.pub id_ed25519_sk_yk2.pub
```

Después aplica el paso 5 en el Mac del trabajo y verifica que ambas llaves autentican correctamente.

> [!WARNING]
> - `ssh-keygen -K` extrae los *handles* de **todas** las credenciales SSH residentes almacenadas en esa YubiKey. Si en el Mac del trabajo no quieres tener el *handle* de alguna cuenta (p. ej. personal), borra ese fichero en concreto tras ejecutar `-K`.
> - Cuando ambas YubiKeys funcionen en los dos equipos, **elimina la clave SSH antigua** del disco (y del Llavero de macOS si se añadió con `--apple-use-keychain`) y **revócala en GitHub**.

---

## 7. Opcional: firmar commits con SSH (`gpg.format = ssh`)

Git y GitHub permiten firmar commits directamente con la clave SSH `ed25519-sk` (sin instalar GPG; además, las Security Key C NFC no tienen applet OpenPGP).

1. En **GitHub → Settings → SSH and GPG keys → New SSH key**, vuelve a pegar `id_ed25519_sk_yk1.pub` (y `yk2.pub` si quieres firmar también con la de respaldo) eligiendo **Signing Key** como *Key type*.
2. Configura Git:

   ```fish
   git config --global gpg.format ssh
   git config --global gpg.ssh.program /opt/homebrew/bin/ssh-keygen
   git config --global user.signingkey ~/.ssh/id_ed25519_sk_yk1.pub
   ```

3. Elige cómo firmar:
   - **Bajo demanda:** firma solo cuando quieras con `git commit -S` (permite hacer commits sin la YubiKey enchufada).
   - **Automático:** activa `git config --global commit.gpgsign true`. Con `-O verify-required`, pedirá **PIN + toque en cada commit** (y si usas `yk2`, habría que apuntar `user.signingkey` a `yk2.pub`).
   - **Solo toque sin PIN:** crea una clave `ed25519-sk` dedicada a firma **sin** `-O verify-required` para que pida únicamente un toque rápido.
4. *(Opcional)* Para verificar firmas localmente con `git log --show-signature`, crea `~/.ssh/allowed_signers` con tu email y tu `.pub`, y configura `git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers`.

---

## 8. Checklist de 2FA en cuentas principales

Registra **siempre ambas YubiKeys** (`yk1` y `yk2`) en cada servicio, elimina SMS como segundo factor y guarda los códigos de recuperación en la bóveda `.kdbx` dedicada ([Codigos-de-recuperacion-y-2FA](Codigos-de-recuperacion-y-2FA.md)).

| Cuenta | Configuración recomendada |
| :--- | :--- |
| **Apple** | Activar *Llaves de seguridad para la cuenta de Apple* (exige mínimo 2 llaves FIDO2; sustituye los códigos de 6 dígitos en nuevos inicios de sesión). |
| **Google** | Añadir ambas llaves de seguridad / passkeys, desactivar SMS y valorar el **Programa de Protección Avanzada** si no interfiere con integraciones OAuth de terceros. |
| **GitHub** | Añadir ambas llaves en 2FA (WebAuthn/Passkeys), desactivar SMS, guardar códigos de recuperación y migrar SSH a `ed25519-sk`. |
| **Cloudflare** | Registrar ambas llaves WebAuthn en 2FA y guardar códigos de respaldo (evitar SMS; mantener TOTP solo como contingencia en gestor seguro si hace falta). |

---

Volver a [Home](Home.md).
