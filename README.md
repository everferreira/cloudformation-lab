# AWS CloudFormation - Primeira Stack com IaC

![DIO](https://img.shields.io/badge/DIO-Bootcamp-blueviolet)
![AWS](https://img.shields.io/badge/AWS-CloudFormation-FF9900?logo=amazon-aws)

> **Laboratorio de documentacao** - Implementando sua primeira stack com AWS CloudFormation. Conceitos, templates e exemplos praticos de Infrastructure as Code (IaC).

---

## Indice

- [O que e AWS CloudFormation?](#o-que-e-aws-cloudformation)
- [Conceitos Fundamentais](#conceitos-fundamentais)
- [Anatomy de um Template](#anatomia-de-um-template)
- [Funcoes Intrinsecas](#funcoes-intrinsecas)
- [Atributos de Recursos](#atributos-de-recursos)
- [Operacoes com Stack](#operacoes-com-stack)
- [Casos de Uso](#casos-de-uso)
- [Exemplos Praticos](#exemplos-praticos)
- [Boas Praticas](#boas-praticas)
- [Referencias](#referencias)

---

## O que e AWS CloudFormation?

AWS CloudFormation e um servico de Infrastructure as Code (IaC) que permite modelar e provisionar recursos AWS usando templates JSON ou YAML. Com CloudFormation, voce define toda a infraestrutura como codigo, permitindo versionamento, replicacao e automacao.

### Por que usar CloudFormation?

| Problema | Solucao CloudFormation |
|----------|----------------------|
| Provisao manual de recursos | Infraestrutura como codigo (IaC) |
| Dificuldade de replicar ambientes | Templates reutilizaveis em multiplas regioes |
| Gerenciamento desorganizado | Recursos agrupados em stacks |
| Mudancas sem rastreabilidade | Versionamento de templates (Git) |
| Rollback complexo | Change sets e rollback automatico |

### Beneficios

- **IaC** - Infraestrutura definida em arquivos de texto (YAML/JSON)
- **Gerenciamento de dependencias** - CloudFormation resolve ordem de criacao automaticamente
- **Replicacao** - Mesmo template para dev, staging, prod
- **Change Sets** - Visualize mudancas antes de aplicar
- **Rollback automatico** - Se algo falha, desfaz tudo
- **Drift detection** - Detecta se recursos foram alterados manualmente

---

## Conceitos Fundamentais

| Conceito | Descricao |
|----------|-----------|
| **Template** | Arquivo YAML/JSON que descreve os recursos AWS |
| **Stack** | Conjunto de recursos gerenciados como uma unidade |
| **Change Set** | Resumo das alteracoes antes de aplicar |
| **Recurso** | Componente AWS criado/gerenciado (EC2, S3, RDS...) |
| **Parametro** | Valor de entrada fornecido ao criar/atualizar stack |
| **Mapping** | Mapeamento chave-valor estatico (ex: AMI por regiao) |
| **Condicao** | Logica condicional para criar ou nao um recurso |
| **Output** | Valor exportado apos criacao da stack |

---

## Anatomia de um Template

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Descricao do template"
Parameters:
  InstanceType:
    Type: String
    Default: t2.micro
Mappings:
  RegionMap:
    us-east-1:
      AMI: ami-0abc123
Conditions:
  IsProd: !Equals [!Ref Environment, prod]
Resources:
  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !Ref InstanceType
      ImageId: !FindInMap [RegionMap, !Ref "AWS::Region", AMI]
Outputs:
  InstanceID:
    Value: !Ref MyEC2Instance
```

### Secoes do Template

| Secao | Obrigatorio | Descricao |
|-------|-------------|-----------|
| **AWSTemplateFormatVersion** | Nao | Versao do formato (atual: 2010-09-09) |
| **Description** | Nao | Descricao textual do template |
| **Parameters** | Nao | Valores de entrada para personalizar a stack |
| **Mappings** | Nao | Tabelas de mapeamento estatico (chave/valor) |
| **Conditions** | Nao | Condicoes para criar recursos condicionalmente |
| **Transform** | Nao | Declaracao de macros SAM ou Language Extensions |
| **Resources** | **Sim** | Definicao dos recursos AWS a serem criados |
| **Outputs** | Nao | Valores exportados apos criacao da stack |

### Parameters - Tipos Disponiveis

- String, Number, List<Number>, CommaDelimitedList
- AWS::EC2::KeyPair::KeyName, AWS::EC2::SecurityGroup::Id
- AWS::SSM::Parameter::Name

---

## Funcoes Intrinsecas

Funcoes nativas para manipular valores em tempo de execucao.

| Funcao | Descricao | Exemplo |
|--------|-----------|---------|
| **Ref** | Referencia um parametro ou recurso | `!Ref MyResource` |
| **GetAtt** | Obtem um atributo de recurso | `!GetAtt EC2Instance.PublicDnsName` |
| **Sub** | Substitui variaveis em string | `!Sub "${AWS::StackName}-bucket"` |
| **Join** | Junta valores em string | `!Join [",", [a, b, c]]` |
| **Select** | Seleciona item de uma lista | `!Select [0, !GetAZs ""]` |
| **FindInMap** | Busca valor em Mappings | `!FindInMap [Map, Key, Value]` |
| **Split** | Divide string em lista | `!Split [",", "a,b,c"]` |
| **GetAZs** | Lista de AZs da regiao | `!GetAZs ""` |
| **Base64** | Codifica string em Base64 | `Fn::Base64: texto` |
| **Cidr** | Gera blocos CIDR | `!Cidr [10.0.0.0/16, 4, 8]` |
| **Equals**/If/Not/And/Or | Logica condicional | `!Equals [a, b]` |

### Pseudo-parametros

Variaveis fornecidas automaticamente pelo CloudFormation:

- `AWS::StackName`, `AWS::Region`, `AWS::AccountId`
- `AWS::StackId`, `AWS::NotificationARNs`

---

## Atributos de Recursos

Atributos especiais que controlam comportamento dos recursos.

| Atributo | Descricao |
|----------|-----------|
| **DependsOn** | Define dependencia explicita entre recursos |
| **DeletionPolicy** | Comportamento ao deletar (Delete, Retain, Snapshot) |
| **UpdatePolicy** | Politica de atualizacao (ASG rolling update, etc.) |
| **CreationPolicy** | Aguarda sinal de sucesso antes de prosseguir |
| **Metadata** | Metadados associados ao recurso |
| **Condition** | Referencia a uma condicao |

---

## Operacoes com Stack

### CLI Basica

```
# Criar stack
aws cloudformation create-stack --stack-name minha-stack --template-body file://template.yaml --parameters ParameterKey=KeyName,ParameterValue=my-key

# Listar stacks
aws cloudformation list-stacks

# Descrever recursos da stack
aws cloudformation describe-stack-resources --stack-name minha-stack

# Atualizar stack com change set
aws cloudformation create-change-set --stack-name minha-stack --template-body file://template.yaml --change-set-name my-change

# Deletar stack
aws cloudformation delete-stack --stack-name minha-stack
```

### Comandos Uteis

| Comando | Acao |
|---------|------|
| `validate-template` | Valida sintaxe do template |
| `deploy` | Cria ou atualiza stack (modo gerenciado) |
| `describe-stacks` | Detalhes da stack |
| `describe-stack-events` | Eventos durante operacao |
| `get-template` | Obtem template usado na stack |
| `detect-stack-drift` | Detecta mudancas manuais |

---

## Casos de Uso

| Caso | Descricao |
|------|-----------|
| Ambiente web completo | VPC + ALB + ASG + RDS |
| Site estatico S3 | Bucket com website hosting e CloudFront |
| Pipeline serverless | Lambda + API Gateway + DynamoDB |
| Rede corporativa | VPC com subnets, VPN, Direct Connect |
| CI/CD automatizado | CodePipeline + CodeBuild + ECS |
| Disaster Recovery | Replicacao de infra em regiao secundaria |
| Ambiente de lab | EC2 + Security Group + Elastic IP para estudos |

---

## Exemplos Praticos

Pasta `templates/` com 5 templates CloudFormation em YAML:

| Template | Arquivo | Descricao |
|----------|---------|-----------|
| 1. EC2 Basica | `ec2-instance.yaml` | Instancia EC2 com SG, UserData, Elastic IP |
| 2. VPC Completa | `vpc-network.yaml` | VPC com subnets publicas/privadas, NAT, IGW |
| 3. S3 Static Site | `s3-static-website.yaml` | Bucket S3 com website hosting |
| 4. API Serverless | `lambda-api.yaml` | Lambda + API Gateway + DynamoDB CRUD |
| 5. Multi-camadas | `multi-tier-app.yaml` | VPC + ALB + ASG + RDS (aplicacao completa) |

---

## Boas Praticas

1. **Sempre valide o template** - use `aws cloudformation validate-template`
2. **Use Parametros** para valores variaveis (ambiente, tipo de instancia)
3. **Use Mappings** para valores fixos por regiao (AMI IDs)
4. **Use Conditions** para criar recursos condicionalmente (ex: NAT so em prod)
5. **Defina DeletionPolicy** - Retain para dados importantes
6. **Evite hardcoding** - use funcoes intrinsecas e pseudo-parametros
7. **Use Change Sets** antes de atualizar stacks em producao
8. **Versionamento** - mantenha templates em Git
9. **Modularize** - divida infra grande em multiplas stacks aninhadas
10. **Documente Outputs** - facilita integracao entre stacks

---

## Referencias

- [Documentacao Oficial AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [Template Reference Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-reference.html)
- [Funcoes Intrinsecas](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html)
- [Tipos de Recursos AWS](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)
- [Amostras de Templates](https://github.com/aws-cloudformation/aws-cloudformation-templates)
- [AWS CLI CloudFormation](https://docs.aws.amazon.com/cli/latest/reference/cloudformation)
- [GitHub Quick Start](https://github.com/digitalinnovationone/github-quickstart)

---

## Autora

**Ever Maria T. Ferreira**

[LinkedIn](https://linkedin.com/in/evermaria) | [GitHub](https://github.com/everferreira) | [YouTube](https://youtube.com/@everCodes)

---

<p align="center">
  | Com ❤ por Ever Ferreira - Desafio DIO (cenario ficticio) - Dados ficticios |
</p>
