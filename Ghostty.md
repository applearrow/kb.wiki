# Ghostty

Notas y soluciones rápidas de configuración para [Ghostty](https://ghostty.org/).

---

## Error `'xterm-ghostty': unknown terminal type.` al conectar por SSH

Por defecto, Ghostty exporta `TERM=xterm-ghostty`. Muchos servidores Linux remotos no traen preinstalada la entrada *terminfo* de `xterm-ghostty`, lo que provoca errores en comandos como `clear`, `tmux`, `vim` o `htop`:

```text
'xterm-ghostty': unknown terminal type.
```

### Solución recomendada (global, para todos los servidores SSH)

Abre la configuración de Ghostty (`Cmd+,`, normalmente `~/.config/ghostty/config` o `~/.config/ghostty/config.ghostty`) y añade:

```ini
shell-integration-features = ssh-terminfo,ssh-env
```

Reinicia Ghostty para aplicar el cambio.

- **`ssh-terminfo`**: la primera vez que haces `ssh` a un servidor, instala automáticamente la entrada *terminfo* de `xterm-ghostty` en `~/.terminfo` del host remoto (sin `sudo` y cacheado para futuras conexiones). Si el servidor no tiene `tic`, hace *fallback* automático a `TERM=xterm-256color`.
- **`ssh-env`**: propaga variables útiles como `COLORTERM` y `TERM_PROGRAM` (si el servidor las permite con `AcceptEnv`).

> [!NOTE]
> Estas opciones dependen de la integración de shell de Ghostty (soportada en `fish`, `zsh` y `bash`) y envuelven invocaciones interactivas de `ssh`. No se aplican a herramientas como `mosh` ni a scripts no interactivos.

### Solución puntual para un único servidor

Si solo quieres copiar el *terminfo* manualmente a un host concreto desde macOS (sin `sudo`):

```fish
infocmp -x xterm-ghostty | ssh <host> -- tic -x -
```

---

Volver a [Home](Home.md).
