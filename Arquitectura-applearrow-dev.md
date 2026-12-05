# Arquitectura de `applearrow.dev` (Landing pública + Hub privado)

Resumen de la arquitectura del dominio personal `applearrow.dev`, separando infraestructura, web pública, portal privado y servicios individuales en Cloudflare (plan Free).

---

## Visión general

```mermaid
flowchart LR
    U["Usuario"] --> WWW["www.applearrow.dev"]
    WWW -->|"301 Redirect"| APEX["applearrow.dev (Landing pública)"]
    APEX -->|"Botón Login"| ACCESS["Cloudflare Access (SSO)"]
    ACCESS --> HUB["hub.applearrow.dev (Portal de tiles)"]
    HUB -->|"SSO activo"| SVC1["servicio-1.applearrow.dev (Pages / Tunnel)"]
    HUB -->|"SSO activo"| SVC2["servicio-n.applearrow.dev (Pages / Tunnel)"]
```

- **Landing pública (`applearrow.dev`)**: sitio estático en **Cloudflare Pages** sin lógica de autenticación. El botón **Login** es un enlace directo a `https://hub.applearrow.dev`.
- **Redirección `www`**: `www.applearrow.dev` redirige con `301` hacia `https://applearrow.dev` mediante una *Redirect Rule* de Cloudflare.
- **Portal privado (`hub.applearrow.dev`)**: sitio estático independiente en **Cloudflare Pages**, protegido por **Cloudflare Access** (incluyendo también su subdominio técnico `*.pages.dev`). Muestra una cuadrícula de tiles cargados desde `hub/services.json`.
- **Servicios privados (`<servicio>.applearrow.dev`)**: cada aplicación vive en su propio subdominio, protegida por la misma política reutilizable de Cloudflare Access. Al autenticarte en el Hub, la sesión de Access funciona como **SSO** para entrar directamente a los servicios sin volver a hacer login.

---

## Mapa de repositorios en GitHub

| Repositorio | Visibilidad | Responsabilidad | Despliegue |
| :--- | :--- | :--- | :--- |
| `applearrow/cloudflare` | Infraestructura (IaC) | Gestiona DNS, proyectos Cloudflare Pages, Redirect Rules, rutas de Cloudflare Tunnel y políticas compartidas de Cloudflare Access con **OpenTofu** (estado remoto en Cloudflare R2). | Local (`just plan` / `just apply`) |
| `applearrow/applearrow.dev` | Privado | Contiene la landing pública (`landing/`) y el portal de tiles (`hub/` + `hub/services.json`). | Automático en push a `main` vía **GitHub Actions + Wrangler** (*Direct Upload* a Cloudflare Pages) |
| Repos de cada servicio | Privado / según app | Código fuente y despliegue propio de cada servicio (Docker + Cloudflare Tunnel si es *self-hosted*, o Cloudflare Pages/Workers si es *serverless*). | Independiente por servicio |

> [!NOTE]
> Mantener `applearrow/applearrow.dev` como repositorio privado evita exponer el catálogo `hub/services.json` con el listado de subdominios internos, mientras que el despliegue *Direct Upload* con Wrangler funciona igual que en un repo público.

---

## Decisiones clave de diseño

1. **Separar infraestructura de código**: `applearrow/cloudflare` solo provisiona recursos en Cloudflare; nunca compila ni despliega el código de las webs o servicios.
2. **Cero autenticación propia**: toda la autenticación de la zona privada se delega a **Cloudflare Access** con una política reutilizable a nivel de cuenta (`owner`).
3. **Subdominio separado para el Hub**: alojar el portal en `hub.applearrow.dev` (proyecto Pages independiente) en lugar de una ruta bajo `applearrow.dev` evita filtrar assets o configuración privada en el bundle público.
4. **Protección de `*.pages.dev`**: el módulo de OpenTofu añade automáticamente `<proyecto>.pages.dev` y `*.<proyecto>.pages.dev` a la aplicación de Cloudflare Access cuando un proyecto Pages tiene `access.enabled = true`, impidiendo saltar el login por la URL técnica de Pages.

---

## Cómo añadir un nuevo servicio privado

1. **Infraestructura (`applearrow/cloudflare`)**: declarar el nuevo subdominio en `terraform.tfvars` (tipo `tunnel` o `pages`) asociándolo a la política compartida de Access, y aplicar con `just plan` + `just apply`.
2. **Despliegue del servicio**: publicar el servicio desde su propio repositorio (contenedor + túnel o despliegue a Pages/Workers).
3. **Portal (`applearrow/applearrow.dev`)**: añadir una nueva entrada en `hub/services.json` y hacer push a `main` para que GitHub Actions publique el nuevo tile en `hub.applearrow.dev`.
