# Antigravity CLI — Enviar instrucciones durante una tarea

Puedes escribir un mensaje mientras el agente está trabajando. Su entrega depende de **Queued Messages**: puede esperar a que termine el turno actual o interrumpirlo para enviar la instrucción inmediatamente.

## Envío normal y envío alternativo

Escribe la instrucción en el cuadro de entrada y usa el atajo correspondiente:

| Configuración de Queued Messages | `Enter` | `Alt` + `M` |
| :--- | :--- | :--- |
| **Queue** (`queue`, predeterminado) | Encola el mensaje hasta que termine el turno actual. | Interrumpe al agente y envía el mensaje inmediatamente. |
| **Send Immediately** (`send-immediately`) | Interrumpe al agente y envía el mensaje inmediatamente. | Encola el mensaje hasta que termine el turno actual. |

`Alt` + `M` aplica el comportamiento contrario **solo al mensaje que envías**; no cambia la configuración predeterminada. Por ejemplo, con **Queue**, escribe «Usa PostgreSQL en lugar de SQLite» y pulsa `Alt` + `M` para comunicar el cambio sin esperar al final del turno.

En macOS el atajo es `Option` + `M`. Está disponible desde la CLI **v1.4.0**; desde la **v1.5.2**, los atajos con Option funcionan por defecto sin configurar Option como Alt en el terminal. En versiones anteriores puede ser necesario activar esa opción en el terminal.

## Cambiar Queued Messages

1. En la CLI, escribe `/config` y pulsa `Enter`.
2. Busca **Queued Messages** y selecciónalo.
3. Elige **Queue** o **Send Immediately** con las flechas, o pulsa `Enter` para abrir las opciones y confirmar. El cambio se guarda al momento.
4. Pulsa `Esc` para cerrar la configuración.

También puedes editar `~/.gemini/antigravity-cli/settings.json`, conservando las demás opciones existentes. Por ejemplo, para enviar inmediatamente por defecto, añade la propiedad:

```json
"queuedMessages": "send-immediately"
```

Para volver al comportamiento predeterminado, selecciona **Queue** en `/config` o usa el valor `"queue"`. La CLI puede omitir del archivo las opciones que tienen su valor predeterminado.

## Fuentes

- [Configuración de Antigravity CLI](https://antigravity.google/docs/settings?tab=cli)
- [Atajos de Antigravity CLI](https://antigravity.google/docs/cli/using)
- [Historial de versiones de Antigravity CLI](https://antigravity.google/docs/changelog?tab=cli)

---

Volver a [Home](Home.md).
