# VS Code — Extensiones de syntax highlighting

Extensiones útiles en VS Code para editar archivos de infraestructura y automatización.

## OpenTofu / Terraform (`.tf`, `.tfvars`)

Instala **solo una** de las dos para evitar conflictos de formateador o servidor de lenguaje (LSP):

| Extensión | ID | Cuándo usarla |
| :--- | :--- | :--- |
| **OpenTofu** *(recomendada)* | `opentofu.vscode-opentofu` | Si trabajas con `tofu`: syntax highlighting, autocompletado de proveedores y formateo con `tofu fmt`. |
| **HashiCorp Terraform** | `hashicorp.terraform` | Alternativa clásica si trabajas con el binario `terraform`. |

```bash
# Opción recomendada (OpenTofu)
code --install-extension opentofu.vscode-opentofu

# Alternativa (Terraform)
code --install-extension hashicorp.terraform
```

## Just (`justfile`)

| Extensión | ID | Qué aporta |
| :--- | :--- | :--- |
| **Just** | `skellock.just` | Syntax highlighting para archivos `justfile` y `.just`. |

```bash
code --install-extension skellock.just
```

---

Volver a [Home](Home.md).
