# 🚀 terraform-aws-ec2
Este projeto demonstra a criação de uma instância EC2 na AWS utilizando Terraform, seguindo o tutorial oficial da HashiCorp.
Link do tutorial: https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-create
O foco deste repositório é aprendizagem, explorando conceitos fundamentais de IaC (Infrastructure as Code) com Terraform.

> ⚠️ Aviso Importante
Como se trata de um projeto somente para fins educacionais, todos os serviços foram desativados após os testes.
Por isso, alguns dados sensíveis podem estar expostos nos arquivos, mas podem (e devem) ser substituídos caso você deseje reutilizar este projeto em ambientes reais.

--- 

## 📝 Sobre a Estrutura do Projeto

Este projeto foi criado manualmente do zero, sem clonar repositórios externos.
A estrutura dos arquivos (terraform.tf, main.tf, etc.) foi construída localmente para reforçar o aprendizado seguindo o tutorial da HashiCorp.

Se você deseja replicar este projeto, pode seguir dois caminhos:


👉 1. Criar o projeto do zero (recomendado para estudo)
```bash
mkdir terraform-aws-ec2
cd terraform-aws-ec2
touch terraform.tf main.tf variables.tf outputs.tf
```

Inicialize o Git e envie para o GitHub:
```bash
git init
git add .
git commit -m "feat: initial Terraform project structure"
git remote add origin https://github.com/seu-usuario/terraform-aws-ec2.git
git push -u origin main
```

👉 2. Clonar este repositório (caso queira apenas reutilizar)
```bash
git clone https://github.com/Jezebel1990/terraform-aws-ec2.git
cd terraform-aws-ec2
```

--- 


## 🧩 Estrutura Inicial dos Arquivos

**1. terraform.tf**
Declara o provedor e versões necessárias.

```tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.92"
    }
  }

  required_version = ">= 1.2"
}
```


**2. main.tf**
Define o provedor, busca a AMI Ubuntu e cria a instância EC2.


```tf
provider "aws" {
  region = "us-west-2"
}

data "aws_ami" "ubuntu" {
  most_recent = true

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }

  owners = ["099720109477"] # Canonical
}

resource "aws_instance" "app_server" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t2.micro"

  tags = {
    Name = "learn-terraform"
  }
}
```

### **Variáveis e Outputs**

O projeto utiliza arquivos separados para variáveis e outputs, seguindo boas práticas:

**3. variables.tf**

Define variáveis reutilizáveis para a instância EC2:

```tf
variable "instance_name" {
  description = "Value of the EC2 instance's Name tag."
  type        = string
  default     = "learn-terraform"
}

variable "instance_type" {
  description = "The EC2 instance's type."
  type        = string
  default     = "t2.micro"
}
```
> 💡 Use o  `variables.tf` para alterar o nome e tipo da instância sem modificar o `main.tf`.


**4. outputs.tf**

Exibe informações importantes da instância criada:
```tf
output "instance_hostname" {
  description = "Private DNS name of the EC2 instance."
  value       = aws_instance.app_server.private_dns
}

```
> 💡 Use `terraform output` após o `terraform apply` para visualizar os valores configurados.

---

## 📌 Objetivo

- Criar uma instância EC2 utilizando Terraform na AWS.
- Compreender o ciclo básico de execução:
- [x] terraform init
- [x] terraform validate
- [x] terraform apply
- Explorar boas práticas e organização de arquivos Terraform.

--- 

## 🛠️ Pré-requisitos
Antes de iniciar, certifique-se de ter instalado:

- **Terraform CLI (v1.2.0 ou superior)**
- **AWS CLI**
- **Conta AWS** com permissões para criar:
- EC2 Instance
- VPC
- Security Groups

Configure suas credenciais no ambiente:

```bash
export AWS_ACCESS_KEY_ID="SEU_ACCESS_KEY"
export AWS_SECRET_ACCESS_KEY="SEU_SECRET_KEY"
```

---  
## 📁 Criando o Projeto

```bash
mkdir terraform-aws-ec2
cd terraform-aws-ec2
```

--- 

## 🚀 Passo a Passo

1. Inicialize o Terraform
```bash
terraform init
```

2. Valide os arquivos de configuração
```bash
terraform validate
```

3. Aplique a infraestrutura
```bash
terraform apply
```

Confirme digitando yes quando solicitado.

--- 

## 🔍 Principais Arquivos
| Arquivo          | Descrição                                  |
| ---------------- | ------------------------------------------ |
| **terraform.tf** | Declara provider e versões                 |
| **main.tf**      | Contém a definição da instância EC2        |
| **variables.tf** | Armazena variáveis reutilizáveis           |
| **outputs.tf**   | Exibe o IP público ou outros valores úteis |

--- 

## 🧹 Destruindo a infraestrutura
Quando terminar os testes, lembre-se de remover os recursos criados:
```bash
terraform destroy
```
--- 
## 📄 Observação Final
Este repositório foi criado para fins educacionais.
Todos os serviços AWS utilizados foram desligados após os testes.
Os dados podem ser substituídos conforme necessidade em ambientes reais.

--- 
##  Autora
Feito com ❤️ por [Jezebel Guedes](https://www.linkedin.com/in/jezebel-guedes/) 👋Vamos nos conectar!