# SSH — Nomenclatura de claves, algoritmos y ficheros

Guía rápida para interpretar la nomenclatura de **claves SSH** (incluidas las nuevas claves híbridas post-cuánticas y las respaldadas por hardware) y cómo se traduce al nombre de los ficheros en disco.

> [!NOTE]
> **SSH vs. SSL/TLS:** Aunque en el día a día a veces se confunden las siglas, identificadores como `ssh-mldsa87-p384`, `ssh-mldsa44-ed25519` o `ecdsa-sha2-nistp384` pertenecen a **SSH** (OpenSSH / IETF), **no a SSL/TLS**.
>
> En **SSL/TLS** los ficheros suelen nombrarse por su **formato o rol**, no por el algoritmo:
> - **`.key`**: clave privada.
> - **`.crt` / `.cer`**: certificado público (X.509).
> - **`.pem`**: contenedor codificado en Base64 (puede incluir certificado, clave privada o cadena completa).
> - **`.csr`**: solicitud de firma de certificado (*Certificate Signing Request*).
> - **`.p12` / `.pfx`**: contenedor binario PKCS#12 con clave privada + certificado(s) protegidos por contraseña.

---

## 1. Identificadores de algoritmo en SSH

Es la cadena que aparece al inicio de cada línea en un fichero `.pub`, en `authorized_keys`, en `known_hosts` o en la salida de `ssh-add -L`:

- **`ssh-mldsa87-p384`**
  - `ssh-`: prefijo estándar de tipo de clave SSH.
  - `mldsa87`: **ML-DSA-87** (algoritmo de firma post-cuántico basado en retículos, estandarizado en **NIST FIPS 204**; nivel máximo de seguridad).
  - `p384`: curva elíptica clásica **NIST P-384** (ECDSA).
  - Es una firma **híbrida / compuesta**: combina ambos algoritmos en una sola clave.

- **`ssh-mldsa44-ed25519`**
  - `ssh-`: prefijo estándar.
  - `mldsa44`: **ML-DSA-44** (variante más ligera de ML-DSA, con menor tamaño de clave y firma).
  - `ed25519`: curva elíptica clásica **Ed25519**.
  - Habilitado de serie en **OpenSSH 10.6+** como algoritmo de firma post-cuántico híbrido por defecto.

- **`ecdsa-sha2-nistp384`**
  - `ecdsa`: algoritmo clásico ECDSA (*Elliptic Curve Digital Signature Algorithm*).
  - `sha2`: familia de función hash asociada (SHA-384 para P-384).
  - `nistp384`: curva **NIST P-384** (sus equivalentes son `nistp256` y `nistp521`).

### ¿Cómo funcionan las claves híbridas y qué implica *"in hardware"*?

1. **Verificación compuesta (híbrida):** En `ssh-mldsa44-ed25519` y `ssh-mldsa87-p384`, el cliente firma con **ambos** algoritmos (post-cuántico + clásico) y el servidor exige que **las dos firmas validen**. Si en el futuro apareciera una debilidad en ML-DSA o un ordenador cuántico rompiera Ed25519/P-384, la otra mitad mantiene la seguridad.
2. **Claves en hardware (`-sk` vs. agente/PIV como `yubikey-agent`):**
   - **FIDO2 nativo de OpenSSH (`-sk`):** el identificador del algoritmo **sí cambia** y añade el prefijo `sk-` y el sufijo de dominio: por ejemplo `sk-ssh-ed25519@openssh.com` o `sk-ecdsa-sha2-nistp256@openssh.com`.
   - **Agente SSH respaldado por PIV/hardware (p. ej. `yubikey-agent` v0.2.0+):** cuando la mitad clásica (P-384 o Ed25519) vive en el chip de la YubiKey y el agente compone la firma híbrida, **el identificador de algoritmo no cambia** (`ssh-mldsa87-p384`, `ssh-mldsa44-ed25519`, `ecdsa-sha2-nistp384`). Para el servidor remoto es indistinguible de una clave estándar.

> [!TIP]
> Herramientas como `yubikey-agent` v0.2.0+ exponen en el agente **varias claves ordenadas de mayor seguridad post-cuántica a mayor compatibilidad clásica**. Para cada servidor o plataforma (GitHub, GitLab, hosts propios), registra únicamente la **primera clave de la lista que el destino soporte**.

---

## 2. Nomenclatura de ficheros en disco (`~/.ssh/` y `/etc/ssh/`)

OpenSSH **no deduce el algoritmo a partir del nombre del fichero** (inspecciona la cabecera del contenido), pero `ssh-keygen` y `sshd` siguen convenciones muy consistentes:

- **Claves de usuario (`~/.ssh/`):**
  - Privada: `id_<algoritmo>` (sin extensión; se elimina el prefijo `ssh-` y los guiones `-` pasan a `_`).
  - Pública: `id_<algoritmo>.pub`
  - Certificado SSH (emitido por una CA): `id_<algoritmo>-cert.pub`
- **Claves de servidor (`/etc/ssh/`):**
  - `ssh_host_<algoritmo>_key` y `ssh_host_<algoritmo>_key.pub`

### Equivalencias habituales

| Algoritmo en la clave | Fichero privado por defecto (`~/.ssh/`) | Fichero público |
| :--- | :--- | :--- |
| `ssh-ed25519` | `id_ed25519` | `id_ed25519.pub` |
| `ecdsa-sha2-nistp256` / `384` / `521` | `id_ecdsa` | `id_ecdsa.pub` |
| `sk-ssh-ed25519@openssh.com` | `id_ed25519_sk` | `id_ed25519_sk.pub` |
| `sk-ecdsa-sha2-nistp256@openssh.com` | `id_ecdsa_sk` | `id_ecdsa_sk.pub` |
| `ssh-mldsa44-ed25519` | `id_mldsa44_ed25519` | `id_mldsa44_ed25519.pub` |
| `ssh-mldsa87-p384` | `id_mldsa87_p384` | `id_mldsa87_p384.pub` |

### ¿Cómo nombrar ficheros cuando la clave vive en hardware (YubiKey / agente)?

Cuando la clave privada (o su parte clásica) reside en un token hardware vía agente (PIV / PKCS#11 / `yubikey-agent`), **no existe fichero privado en `~/.ssh/`**. Solo necesitas guardar el `.pub` si quieres fijarlo en `~/.ssh/config` mediante `IdentityFile` + `IdentitiesOnly yes`.

Una convención clara siguiendo el patrón de OpenSSH es añadir el sufijo del dispositivo o propósito:

- `id_mldsa87_p384_yubikey.pub` (o `_hw.pub`)
- `id_mldsa44_ed25519_yubikey.pub`
- `id_ecdsa_p384_yubikey.pub`

---

## 3. Comandos útiles de inspección

En **Fish**:

```fish
# Ver los tipos de clave soportados por tu versión local de OpenSSH
ssh -Q key

# Ver los algoritmos de firma soportados
ssh -Q sig

# Listar las claves públicas que expone actualmente tu agente SSH
ssh-add -L

# Consultar la huella y el algoritmo real de un fichero .pub
ssh-keygen -lf ~/.ssh/id_mldsa44_ed25519.pub
```

---

## 4. Referencias y lecturas recomendadas

### Estándares y especificaciones
- [IETF `draft-ietf-sshm-composite-sigs` — Post-Quantum Composite Signatures in SSH](https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/) — borrador de especificación (escrito por Damien Miller) que define `ssh-mldsa44-ed25519`, `ssh-mldsa87-p384` y las firmas híbridas en SSH.
- [NIST FIPS 204 — Module-Lattice-Based Digital Signature Standard (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final) — estándar oficial de ML-DSA (anteriormente CRYSTALS-Dilithium) y sus conjuntos de parámetros 44, 65 y 87.
- [IANA — Secure Shell (SSH) Protocol Parameters](https://www.iana.org/assignments/ssh-parameters/ssh-parameters.xhtml) — registro oficial de nombres e identificadores de algoritmos SSH.

### OpenSSH
- [OpenSSH Release Notes](https://www.openssh.com/releasenotes.html) (y en particular las [notas de OpenSSH 10.6](https://www.openssh.com/txt/release-10.6), versión que habilita `ssh-mldsa44-ed25519` por defecto).
- [Manual de `ssh-keygen(1)` (OpenBSD)](https://man.openbsd.org/ssh-keygen) — referencia autoritativa sobre tipos `-t`, nombres por defecto de ficheros y claves `-sk`.

### Claves en hardware (`yubikey-agent` y YubiKey)
- [FiloSottile/yubikey-agent (GitHub)](https://github.com/FiloSottile/yubikey-agent) — repositorio y documentación del agente SSH para YubiKey con soporte post-cuántico (`v0.2.0+`).
- [Blog de Filippo Valsorda (`words.filippo.io`)](https://words.filippo.io/) — artículos técnicos sobre criptografía post-cuántica práctica y el diseño de claves híbridas en `yubikey-agent`.

### Notas relacionadas en esta wiki
- [YubiKey (C NFC) — SSH FIDO2 y 2FA en macOS](YubiKey-SSH-y-2FA-macOS.md)
- [SSH con YubiKey y Cloudflared contra `ms-home`](SSH-YubiKey-Cloudflared-ms-home.md)

---

Volver a [Home](Home.md).
