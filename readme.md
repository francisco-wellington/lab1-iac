# Lab de IaC — site estático e backend na AWS com Terraform

Infraestrutura na AWS descrita em código com Terraform, organizada em módulos reutilizáveis: site estático no S3 entregue via CloudFront e backend em EC2 dentro de uma VPC, com estado remoto versionado no S3.

## Por que este projeto

Clique em console não escala e não se audita. Este laboratório pratica o fluxo real de Infraestrutura como Código: módulos separados por responsabilidade, variáveis e outputs entre eles, estado remoto com versionamento e proteção contra destruição acidental.

## Arquitetura

```mermaid
flowchart LR
    U[Usuário] --> CF[CloudFront<br/>CDN]
    CF --> S3[(S3<br/>site estático)]
    U -->|chamadas de API| IGW[Internet Gateway]
    IGW --> VPC[VPC / Subnet pública]
    VPC --> SG[Security Group]
    SG --> EC2[EC2<br/>backend]
    TF[Terraform] -.->|módulos s3, cloudfront, ec2| CF
    TF -.-> S3
    TF -.-> EC2
    TF -.->|estado remoto| ST[(S3 state<br/>versionado)]
```

## Estrutura

```
.
├── main.tf          # compõe os módulos
├── provider.tf      # provider AWS 5.36.0 + backend S3
├── variables.tf
├── outputs.tf       # URL do site, domínio do CloudFront, IP público
└── modules/
    ├── s3/          # bucket do site estático
    ├── cloudfront/  # distribuição CDN
    └── ec2/         # instância do backend
```

## Stack

- **Terraform** com provider AWS fixado em `5.36.0`
- **Amazon S3** — site estático e estado remoto com versionamento
- **Amazon CloudFront** — entrega via CDN
- **Amazon EC2 + VPC** — backend em subnet pública com Security Group
- **Workspaces** do Terraform para separar ambientes

## Como rodar

Pré-requisitos: Terraform e credenciais AWS configuradas (`aws configure`).

```bash
git clone https://github.com/francisco-wellington/lab1-iac.git
cd lab1-iac
terraform init
terraform plan
terraform apply
```

Os outputs mostram a URL do site, o domínio do CloudFront e o IP público da instância.

> Atenção: `apply` cria recursos reais na sua conta AWS e pode gerar custo. Use `terraform destroy` ao terminar o laboratório.

## O que aprendi

- Modularização: cada módulo expõe variáveis e outputs, sem acoplamento direto
- Estado remoto no S3 com versionamento e `prevent_destroy` no bucket do estado
- Workspaces para reutilizar o mesmo código em ambientes diferentes
- Fluxo plan → apply → destroy como rotina de laboratório seguro

## Próximos passos

- Lock de estado com DynamoDB
- HTTPS com certificado ACM no CloudFront
- Pipeline de CI para `terraform plan` em pull request

---

Projeto de laboratório de [Francisco Wellington](https://github.com/francisco-wellington) — infraestrutura que desenvolve.
