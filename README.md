<p align="center"><img src="https://raw.githubusercontent.com/plantao365/terraform-plantao365-config/main/docs/terraform-icon.png" width="96" alt="Plantão365 + Terraform" /></p>

# Módulo Terraform: configuração do Plantão365

Declara em mapas a configuração do [Plantão365](https://github.com/plantao365/app): papéis, usuários, equipes, membros, parâmetros das equipes e retenção da auditoria. Usa o provider [`plantao365/plantao365`](https://registry.terraform.io/providers/plantao365/plantao365/latest).

## Uso

```hcl
# endpoint e token vêm de PLANTAO365_ENDPOINT e PLANTAO365_TOKEN.
provider "plantao365" {}

module "config" {
  source  = "plantao365/config/plantao365"
  version = "~> 1.0"

  users = { "ana@example.com" = { name = "Ana" } }
  teams = { "NOC" = { members = { "ana@example.com" = { role = "Gestor" } } } }
}
```

Exemplo completo em [`examples/basic`](examples/basic/main.tf). Requisitos, token de API e comportamento dos recursos: [README do provider](https://github.com/plantao365/terraform-provider-plantao365#readme).

## Desenvolvimento

```bash
terraform fmt -check -recursive
terraform -chdir=examples/basic init -backend=false
terraform -chdir=examples/basic validate
```

Commits em Gitmoji + Conventional Commits; o push em `main` gera a versão (semantic-release) e o Registry a publica.

## Licença

[GNU Affero General Public License v3.0](LICENSE) (`AGPL-3.0-only`).
