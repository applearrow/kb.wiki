# Mac Studio — Energía y programación de reposo

Configuración de energía del **Mac Studio** usado como servidor diurno: siempre activo durante el día (sin reposo por inactividad), suspensión automática por la noche y despertar programado por la mañana.

---

## Configuración aplicada

| Ajuste | Valor | Efecto |
| :--- | :--- | :--- |
| Horario diario (`repeat`) | `07:00` despertar · `23:00` suspender (`MTWRFSU`) | Activo de 07:00 a 23:00 todos los días |
| Reposo por inactividad (`sleep`) | `0` *(pantalla: `displaysleep 10`)* | No se duerme por inactividad durante el día |
| Despertar por red (`womp`) | `1` | Permite despertarlo remotamente por red si hace falta |
| Arranque tras corte eléctrico (`autorestart`) | `1` | Se enciende automáticamente si se va y vuelve la luz |

### Comandos ejecutados

```bash
# Programar despertar/encendido a las 07:00 y suspensión a las 23:00 todos los días
sudo pmset repeat wakeorpoweron MTWRFSU 07:00:00 sleep MTWRFSU 23:00:00

# Activar arranque automático tras un corte de suministro eléctrico
sudo pmset -a autorestart 1
```

---

## Comandos útiles de consulta y mantenimiento

| Comando | Qué hace |
| :--- | :--- |
| `pmset -g` | Muestra la configuración actual de energía (`sleep`, `womp`, `autorestart`, etc.) |
| `pmset -g sched` | Muestra los eventos de encendido/reposo programados |
| `pmset -g assertions` | Muestra qué procesos están impidiendo el reposo en ese momento |
| `sudo pmset repeat cancel` | Elimina toda la programación repetitiva |
| `sudo pmset -a womp 0` / `1` | Desactiva o activa *Activar para acceso a la red* |
| `sudo pmset -a sleep 0` | Desactiva el reposo automático por inactividad |
| `pmset sleepnow` | Suspende el Mac inmediatamente |

---

## Referencia rápida de `pmset repeat`

* **Días de la semana:** `M` (Lunes), `T` (Martes), `W` (Miércoles), `R` (Jueves), `F` (Viernes), `S` (Sábado), `U` (Domingo). Ej.: `MTWRFSU` (todos los días), `MTWRF` (lunes a viernes).
* **Tipos de evento:**
  * `wakeorpoweron`: despierta si está en reposo o lo enciende si estuviera apagado.
  * `sleep`: suspende el sistema.
  * Otros: `wake`, `poweron`, `shutdown`.

> **Notas importantes:**
> * `pmset repeat` solo admite **un** evento de despertar/encendido y **un** evento de reposo/apagado a la vez; ejecutar otro `pmset repeat` sobrescribe el anterior.
> * Con `womp 1` y `sleep 0`, si algo provoca un despertar completo (*full wake*) por red en mitad de la noche (por ejemplo, una conexión SSH o compartir pantalla), el Mac permanecerá despierto hasta las 23:00 del día siguiente. Los micro-despertares de `powernap` (*dark wakes*) sí vuelven a suspenderse solos.

---

Volver a [Home](Home.md).
