# atividade1-terraform

## Execução

Os scripts `deploy.sh` e `destroy.sh` são os pontos principais de execução do projeto. Eles carregam o arquivo `.env`, selecionam o workspace correto e executam o Terraform no ambiente configurado.

Crie o arquivo `.env` a partir do exemplo:

```bash
cp .env.example .env
```

Configure as variáveis:

```bash
ENVIRONMENT=dev
PUBLIC_IP=SEU_IP_PUBLICO/32
```

Provisionar o ambiente selecionado:

```bash
./deploy.sh
```

Destruir o ambiente selecionado:

```bash
./destroy.sh
```

Também é possível sobrescrever o ambiente sem editar o `.env`:

```bash
ENVIRONMENT=prod ./deploy.sh
ENVIRONMENT=prod ./destroy.sh
```

## Evidências

As evidências exigidas na atividade estão na pasta `evidencias/`.

## Backend remoto

O estado do Terraform é armazenado em um bucket S3 remoto:

- Bucket: `bucket-tfstate-remote`
- Chave do estado: `terraform-states/atividade1-terraform.tfstate`
- Região: `us-east-1`
- Lock do estado: `use_lockfile = true`

## Ambientes com Terraform Workspaces

O projeto usa `terraform.workspace` para provisionar ambientes diferentes a partir do mesmo código.

Ambientes previstos:

- `dev`: instancia EC2 `t2.micro`
- `prod`: instancia EC2 `t3.micro`

As tags e nomes dos recursos recebem o ambiente atual. Tags principais:

```hcl
Name     = "nome-do-recurso-com-ambiente"
Curso    = "DevOps 2025.2"
Ambiente = terraform.workspace
```

Os workspaces são criados ou selecionados automaticamente pelos scripts. Os comandos Terraform abaixo ficam apenas como referência para operação manual:

```bash
cd terraform
terraform init

terraform workspace new dev
terraform plan -out plan-dev
terraform apply plan-dev

terraform workspace new prod
terraform plan -out plan-prod
terraform apply plan-prod
```

Para alternar entre ambientes já criados:

```bash
terraform workspace select dev
terraform workspace select prod
```
