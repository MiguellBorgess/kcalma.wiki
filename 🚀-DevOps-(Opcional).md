```markdown
# 🚀 DevOps

## Processo de Implantação

O projeto **KCALMA** utiliza um fluxo automatizado de **Integração Contínua (CI)** e **Entrega Contínua (CD)** utilizando **GitHub Actions**. O objetivo é garantir organização no desenvolvimento, padronização de entregas e maior confiabilidade no processo de integração de código.

O fluxo de desenvolvimento segue uma estratégia baseada em múltiplas branches:

```

feature/* → develop → homolog → main

```

---

## 🔹 Desenvolvimento de Funcionalidades

Cada nova funcionalidade deve ser desenvolvida em uma branch específica seguindo o padrão:

```

feature/nome-da-feature

```

Quando um **push** é realizado em uma branch `feature/*`, o sistema cria automaticamente uma **Pull Request para a branch `develop`**, permitindo a integração da funcionalidade ao ambiente de desenvolvimento.

---

## 🔹 Integração

A branch **`develop`** funciona como o ambiente de integração do projeto.

Nela são reunidas todas as funcionalidades desenvolvidas nas branches de feature. Após um push nessa branch, o pipeline cria automaticamente uma **Pull Request para a branch `homolog`**.

---

## 🔹 Homologação

A branch **`homolog`** representa o ambiente de **validação e testes finais**.

Nesta etapa são verificadas possíveis inconsistências antes da liberação oficial do sistema. Após a validação, é criada automaticamente uma **Pull Request para a branch `main`**.

---

## 🔹 Produção

A branch **`main`** contém a versão **estável e oficial da aplicação**, considerada pronta para publicação ou deploy.

---

# 🔄 Práticas de CI/CD

O projeto utiliza **GitHub Actions** para automatizar o fluxo de integração entre as branches.

As automações incluem:

- criação automática de Pull Requests
- padronização do fluxo de desenvolvimento
- redução de erros manuais no processo de merge

---

## 📌 Fluxo Automatizado

```

feature/* → develop → homolog → main

```

---

## 📌 Pipeline de desenvolvimento por sprint

```

Desenvolvedor cria feature
↓
push em feature/*
↓
PR automático → develop
↓
integração das funcionalidades
↓
PR automático → homolog
↓
validação e testes
↓
PR automático → main
↓
versão final do sistema

```

---

# 📝 Padrão de Commits

Para manter o histórico do projeto organizado e facilitar o entendimento das mudanças realizadas, o projeto adota um padrão de commits.

---

## 📌 Formato

```

[TIPO] - descrição curta e objetiva

```

---

## ✔ Exemplos

```

ADD - criação da entidade usuário
FIX - correção do erro no login
UPD - melhoria na validação de formulário
DOC - atualização da documentação da API
CFG - configuração do banco de dados

```

---

## 🏷️ Tipos de commit

| Código | Uso |
|---|---|
| `ADD` | Nova funcionalidade |
| `FIX` | Correção de bug |
| `UPD` | Melhoria ou ajuste |
| `DEL` | Remoção de código |
| `DOC` | Documentação |
| `CFG` | Configuração de ambiente/projeto |

---

## 🎯 Objetivo da Padronização

A padronização de commits permite:

- facilitar a leitura do histórico do projeto
- identificar rapidamente o tipo de alteração realizada
- melhorar a organização das contribuições
- auxiliar na manutenção e evolução do sistema
```
