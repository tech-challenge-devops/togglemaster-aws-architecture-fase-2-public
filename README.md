# Tech Challenge - Fase 2

Repositório com o diagrama de arquitetura AWS da Fase 2 do Tech Challenge (Pós-Tech FIAP), modelado em [draw.io](https://www.diagrams.net/).

## Conteúdo

| Arquivo | Descrição |
|---|---|
| `togglemaster-aws-architecture-fase-2.drawio` | Diagrama com 2 páginas: **Arquitetura AWS** (o que existe) e **O que falta** (pendências e riscos). |

## Arquitetura

O ToggleMaster roda no Amazon EKS (`tech-challenge-eks-dev`, `us-east-1`) com 5 microsserviços:
`auth`, `flag`, `targeting`, `evaluation` e `analytics`.

- **Rede**: VPC com subnets públicas e privadas, NAT e endpoints.
- **Cálculo**: node group base (Spot) e **Karpenter** criando nós Spot Graviton (arm64) sob demanda, até 8 nós.
- **Dados**: RDS PostgreSQL por serviço com autenticação IAM, ElastiCache Redis com IAM, DynamoDB e SQS.
- **Escalonamento**: HPA e **KEDA** (o analytics escala pela fila SQS, de 0 a 10 pods).
- **Entrega**: imagens no ECR, Argo CD, GitHub Actions e Terraform em repositórios por módulo.
- **Custo**: EventBridge Scheduler + Lambda desligam o ambiente das 00h às 08h; AWS Budgets com alerta.

A página **O que falta** lista o que ainda não está pronto ou não foi validado.

## Como visualizar/editar

1. **Online**: [app.diagrams.net](https://app.diagrams.net/) → `File > Open From > Device`.
2. **Desktop**: [draw.io Desktop](https://github.com/jgraph/drawio-desktop/releases).
3. **VS Code**: extensão [Draw.io Integration](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio).

## GitHub Actions

O workflow [`export-diagrams.yml`](.github/workflows/export-diagrams.yml) exporta os `.drawio` para PNG em `exports/`:
em push na `main` as imagens são commitadas; em pull requests viram artifact; também roda manualmente.

Projeto desenvolvido para o Tech Challenge da Pós-Tech FIAP.
