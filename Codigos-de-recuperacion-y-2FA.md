# Códigos de recuperación y 2FA — Procedimiento

Estrategia por niveles para gestionar contraseñas, segundo factor (2FA) y códigos de recuperación evitando puntos únicos de fallo y dependencias circulares.

---

## Esquema por niveles

| Nivel | Dónde se guardan los secretos | Protección 2FA | Códigos de recuperación |
| :--- | :--- | :--- | :--- |
| **Mayoría de cuentas** | **Vaultwarden** | TOTP / Passkeys / 2FA estándar | Guardados en el campo de notas o campos ocultos de la propia entrada en Vaultwarden |
| **Cuentas principales** | **Vaultwarden** (contraseñas) | **Llaves de seguridad hardware** (YubiKey FIDO2/WebAuthn, mínimo 2: principal y respaldo) | **Fuera de Vaultwarden**, en una bóveda local `.kdbx` dedicada |

Separar los códigos de recuperación de las cuentas críticas evita dos riesgos:
1. **Dependencia circular:** poder recuperar Vaultwarden y tu infraestructura si la bóveda principal queda inaccesible.
2. **Concentración de factores:** impedir que un acceso no autorizado a Vaultwarden permita saltarse las llaves de seguridad de las cuentas principales.

---

## Bóveda de recuperación (`.kdbx`)

Para las cuentas principales se utiliza un pequeño archivo **KeePassXC** (`.kdbx`) dedicado únicamente a:
- Códigos o claves de recuperación de las cuentas críticas.
- Datos mínimos necesarios para recuperar el propio **Vaultwarden** (contraseña maestra/pista y código de recuperación).

Configuración recomendada:
- Proteger el `.kdbx` con una **frase de paso larga y aleatoria de 5–6 palabras** (tipo Diceware), distinta al resto de contraseñas y fácil de recordar/escribir.
- KeePassXC cifra en local con criptografía fuerte (AES-256 / ChaCha20 + Argon2id), edita en memoria sin dejar texto plano en disco y permite abrir la bóveda en cualquier momento sin depender de ningún servidor.

---

## Copias y disponibilidad

- **Copia física offline:** guardar el archivo `.kdbx` en una **llave USB** (idealmente junto a la YubiKey de respaldo en un lugar seguro).
- **Copia redundante en la nube:** mantener una segunda copia sincronizada en la nube (por ejemplo, **Dropbox**) para tener redundancia y acceso cómodo desde el móvil; el archivo ya viaja y reposa fuertemente cifrado.
- **Opcional:** complementar con una hoja de emergencia impresa si se busca independencia total de dispositivos electrónicos.

---

## Consulta desde Android

- **Opción principal:** **[KeePassDX](https://play.google.com/store/apps/details?id=com.kunzisoft.keepass.free)** — aplicación open-source, 100 % offline y sin permisos de red, ideal para abrir el `.kdbx` en local cuando haga falta.
- **Alternativa con nube integrada:** **[Keepass2Android](https://play.google.com/store/apps/details?id=keepass2android.keepass2android)** — útil si se prefiere abrir y sincronizar el `.kdbx` directamente desde almacenamiento en la nube.

---

## Buenas prácticas operativas

> [!TIP]
> Registra siempre **ambas YubiKeys** (principal y respaldo) en cada cuenta principal desde el primer día, configura un **PIN FIDO2** en ambas y etiqueta en Vaultwarden qué cuentas tienen llaves asociadas para saber exactamente dónde revocarlas en caso de pérdida.

> [!WARNING]
> Los códigos de recuperación suelen ser de **un solo uso**: tacha o elimina cada código en cuanto lo utilices, regenera la lista cuando queden pocos y actualiza tanto la copia de la llave USB como la de Dropbox.

- Verifica periódicamente que la frase de paso sigue abriendo correctamente el archivo `.kdbx`.

---

Volver a [Home](Home.md).
