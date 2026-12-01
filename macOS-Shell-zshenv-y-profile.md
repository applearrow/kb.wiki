# macOS — Para qué sirven `/etc/zshenv` y `/etc/profile`

Tanto **`/etc/zshenv`** como **`/etc/profile`** son archivos de configuración de shell **a nivel de sistema** (propiedad de `root`, aplican a todos los usuarios del Mac y un usuario estándar no puede modificarlos).

Sirven para inyectar variables de entorno globales —por ejemplo, en despliegues MDM como `LITELLM_PROXY_URL`— según el shell y el tipo de sesión que se abra.

---

## Comparativa rápida

| Archivo | Qué shell lo lee | Cuándo se ejecuta |
| :--- | :--- | :--- |
| **`/etc/zshenv`** | **Zsh** (shell por defecto en macOS) | **Siempre**, en *cualquier* instancia de `zsh`: terminal normal, terminal de un IDE, shells de login, no-login y comandos no interactivos (`zsh -c ...`). Es el primer archivo que Zsh lee al arrancar. |
| **`/etc/profile`** | **Bash / `sh`** (shells POSIX) | Al iniciar un shell de **login** en `bash` o `sh` (por ejemplo, usuarios que usan `bash` en lugar de `zsh` o herramientas que invocan `bash -l`). |

---

## ¿Por qué los despliegues MDM usan ambos y prohíben poner la variable en `~/.zshrc`?

1. **Porque `~/.zshrc` no siempre se carga**:
   `~/.zshrc` solo se ejecuta en shells **interactivos** de Zsh. Cuando un IDE, una extensión o un script lanza un subproceso no interactivo (`zsh -c "..."` o `zsh -l -c "..."`), `~/.zshrc` **se ignora**, mientras que `/etc/zshenv` se carga **siempre**.
2. **Para cubrir también `bash` y `sh`**:
   `bash` y `sh` no leen `/etc/zshenv`; leen `/etc/profile`. Definiendo la variable en ambos se cubre prácticamente cualquier terminal o script en macOS.
3. **Para evitar que el usuario sobrescriba la configuración gestionada**:
   El orden de carga en Zsh es:

   ```text
   /etc/zshenv → ~/.zshenv → /etc/zprofile → ~/.zprofile → /etc/zshrc → ~/.zshrc
   ```

   Como `~/.zshrc` se lee **al final**, cualquier `export` definido ahí a nivel de usuario **pisa** el valor desplegado por MDM (por ejemplo, impidiendo que un cambio centralizado de URL de sandbox a producción surta efecto).

> [!NOTE]
> Si necesitas comprobar si una variable viene realmente del sistema (y no de `~/.zshrc` o del entorno heredado del terminal/IDE), puedes probar con un shell limpio:
> ```bash
> env -i HOME="$HOME" USER="$USER" /bin/zsh -c 'env | grep LITELLM_PROXY_URL'
> env -i HOME="$HOME" USER="$USER" /bin/bash -l -c 'env | grep LITELLM_PROXY_URL'
> ```

---

Volver a [Home](Home.md).
