# Automatizando Infraestrutura com AWS CloudFormation

## 📋 Descrição

Este projeto foi desenvolvido como parte do desafio da DIO com o objetivo de aplicar os conceitos de **Infrastructure as Code (IaC)** utilizando o serviço **AWS CloudFormation**.

O CloudFormation permite automatizar a criação, atualização e exclusão de recursos na AWS por meio de arquivos de configuração em YAML ou JSON, garantindo padronização, agilidade e reprodutibilidade da infraestrutura.

---

# Objetivos

* Compreender os conceitos de Infrastructure as Code (IaC);
* Automatizar a criação de recursos na AWS utilizando CloudFormation;
* Criar e implantar uma Stack;
* Documentar todo o processo de implementação;
* Utilizar o GitHub para versionamento da documentação.

---

# Tecnologias Utilizadas

* AWS CloudFormation
* AWS Management Console
* YAML
* Git
* GitHub

---

# Estrutura do Projeto

```text
templates/
    s3-stack.yaml

images/
    stack-created.png
    resources.png
    events.png

notes/
    aprendizados.md
```

---

# Template CloudFormation

Exemplo de criação de um Bucket S3 utilizando CloudFormation:

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: Criação de um Bucket S3 utilizando CloudFormation

Resources:

  MeuBucketS3:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: meu-primeiro-bucket-cloudformation-dio
```

---

# Etapas Executadas

1. Criação do template em YAML.
2. Acesso ao serviço AWS CloudFormation.
3. Criação de uma nova Stack.
4. Upload do template.
5. Validação do template.
6. Criação da Stack.
7. Verificação dos recursos criados.
8. Acompanhamento dos eventos da Stack.

---

# Conceitos Aprendidos

Durante o laboratório foi possível compreender:

* O funcionamento do AWS CloudFormation;
* O conceito de Infrastructure as Code (IaC);
* Como automatizar a criação de recursos na AWS;
* Como utilizar Templates em YAML;
* Como realizar atualizações de infraestrutura por meio de Stacks;
* Como acompanhar os eventos de criação e identificar possíveis erros.

---

# Aprendizados

O uso do CloudFormation reduz atividades manuais, facilita a padronização da infraestrutura e permite que ambientes sejam recriados de maneira rápida e confiável.

Além disso, o versionamento dos templates em um repositório GitHub torna possível controlar alterações e compartilhar a infraestrutura com outros desenvolvedores.

---

# Conclusão

A utilização do AWS CloudFormation é uma prática essencial para ambientes modernos de Cloud Computing e DevOps, proporcionando maior automação, controle e escalabilidade na criação de recursos em nuvem.

