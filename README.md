# lab_aws_cloudformation

## Sobre o projeto

Este repositório contém o material desenvolvido durante o laboratório de **AWS CloudFormation**, cujo objetivo foi criar a primeira **Stack** utilizando **Infraestrutura como Código (Infrastructure as Code - IaC)**.

Além da implementação prática, este projeto serve como documentação dos conceitos aprendidos durante o laboratório e como material de consulta para futuras implementações.

---

# Objetivos do laboratório

- Compreender os conceitos de Infrastructure as Code (IaC);
- Criar uma Stack utilizando AWS CloudFormation;
- Entender a estrutura de um Template CloudFormation;
- Automatizar a criação de recursos na AWS;
- Documentar todo o processo utilizando GitHub.

---

# O que é o AWS CloudFormation?

O AWS CloudFormation é um serviço de Infrastructure as Code (IaC) que permite criar, atualizar e excluir recursos da AWS através de arquivos declarativos (Templates), eliminando a necessidade de configurações manuais no Console.

Entre suas principais vantagens estão:

- Padronização da infraestrutura;
- Reprodutibilidade dos ambientes;
- Versionamento da infraestrutura;
- Automação de deploys;
- Redução de erros humanos.

---

# Estrutura de um Template CloudFormation

Um template normalmente é escrito em **YAML** ou **JSON** e pode conter as seguintes seções:

| Seção | Descrição |
|--------|-----------|
| AWSTemplateFormatVersion | Versão do template |
| Description | Descrição da infraestrutura |
| Parameters | Parâmetros informados pelo usuário |
| Resources | Recursos que serão criados |
| Outputs | Informações retornadas ao final da criação |

---

# Fluxo de criação da Stack

1. Criar o Template CloudFormation.
2. Validar o Template.
3. Criar uma Stack.
4. CloudFormation provisiona os recursos automaticamente.
5. Monitorar os eventos de criação.
6. Validar os recursos criados.
7. Atualizar ou excluir a Stack quando necessário.

---

# Recursos utilizados

- AWS CloudFormation
- AWS Management Console
- YAML
- GitHub

---

# Estrutura do repositório

```
.
├── README.md
├── templates/
│   └── template.yaml
├── images/
│   ├── stack-created.png
│   ├── stack-events.png
│   └── resources.png
└── LICENSE (opcional)
```

---

# Conceitos aprendidos

## Infrastructure as Code (IaC)

Permite definir toda a infraestrutura utilizando arquivos de configuração, facilitando automação, versionamento e reutilização.

---

## Stack

Uma Stack representa um conjunto de recursos AWS criados e gerenciados pelo CloudFormation.

Todos os recursos da Stack podem ser:

- Criados
- Atualizados
- Excluídos

como uma única unidade.

---

## Template

É o arquivo que descreve toda a infraestrutura.

Pode ser escrito em:

- YAML
- JSON

---

## Recursos (Resources)

São os componentes que serão criados na AWS.

Exemplos:

- EC2
- S3
- IAM
- VPC
- Security Groups
- Lambda

---

## Parameters

Permitem tornar o Template reutilizável, recebendo informações durante a criação da Stack.

Exemplo:

- Nome da instância
- Tipo da instância
- Nome do bucket

---

## Outputs

Exibe informações importantes após a criação da Stack.

Exemplos:

- ID da Instância
- IP Público
- Nome do Bucket

---

# Aprendizados

Durante este laboratório foi possível compreender:

- A importância da Infraestrutura como Código.
- Como automatizar a criação de recursos AWS.
- Como o CloudFormation facilita a padronização dos ambientes.
- Como reutilizar Templates em diferentes projetos.
- Como acompanhar eventos de criação e atualização das Stacks.
- A importância do versionamento da infraestrutura utilizando GitHub.

---

# Possíveis melhorias futuras

- Criar Templates mais complexos.
- Utilizar Nested Stacks.
- Implementar parâmetros e condições.
- Utilizar Mappings.
- Integrar CloudFormation com CI/CD.
- Utilizar Change Sets antes das atualizações.

---

# Referências

- Documentação oficial AWS CloudFormation
- AWS Well-Architected Framework
- Documentação YAML
