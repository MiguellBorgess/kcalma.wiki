## 📌 Visão Geral

O **KCALMA** é um sistema para acompanhamento alimentar que permite registrar refeições, acompanhar consumo calórico e visualizar evolução nutricional.

O desenvolvimento foi organizado utilizando **Scrum**, dividido em sprints com histórias de usuário e estimativas em **Story Points (SP)**.

---

# 🧾 Histórias do Projeto

| ID | História | Sprint | SP | Status |
|---|---|---|---|---|
| H1 | Cadastro de usuário | Sprint 2 | 11 | ✅ Entregue |
| H2 | Login do usuário | Sprint 2 | 11 | ✅ Entregue |
| H3 | Perfil do usuário e cálculo de IMC | Sprint 2 | 10 | ✅ Entregue |
| H4 | Registro manual de refeição | Sprint 3 | 15 | ✅ Entregue |
| H5 | Registro de refeição por foto com IA | Sprint 4 | 18 | ❌ Não entregue |
| H6 | Visualização do total calórico | Sprint 3 | 8 | ✅ Entregue |
| H7 | Calendário alimentar | Sprint 3 | 12 | ✅ Entregue |
| H8 | Definição de metas calóricas | Sprint 3 | 11 | ❌ Não entregue |
| H9 | Dashboard de evolução | Sprint 4 | 17 | ✅ Entregue |

---

# 🚀 Detalhamento das Histórias

---

# 🟩 Sprint 2 — Usuário e Perfil

Nesta sprint o sistema passa a ter **usuários reais e autenticação**.

## H1 — Cadastro de Usuário

**Status:** ✅ Entregue  
**Story Points:** 11

| Task | SP |
|---|---|
| Criar tela de cadastro | 2 |
| Criar endpoint de cadastro | 3 |
| Criar entidade Usuário | 2 |
| Validar campos obrigatórios | 1 |
| Persistir usuário no banco | 2 |
| Testar fluxo de cadastro | 1 |

---

## H2 — Login do Usuário

**Status:** ✅ Entregue  
**Story Points:** 11

| Task | SP |
|---|---|
| Criar tela de login | 2 |
| Criar endpoint de autenticação | 3 |
| Validar credenciais | 2 |
| Implementar sessão/token | 3 |
| Redirecionar usuário autenticado | 1 |

---

## H3 — Perfil do Usuário e IMC

**Status:** ✅ Entregue  
**Story Points:** 10

| Task | SP |
|---|---|
| Criar tela de perfil | 2 |
| Criar endpoint de atualização | 3 |
| Implementar cálculo de IMC | 2 |
| Exibir IMC no frontend | 1 |
| Persistir alterações | 2 |

---

**Total Sprint 2:** **32 SP**

---

# 🟨 Sprint 3 — Core do Sistema

Sprint responsável pelas **funcionalidades centrais do sistema**.

## H4 — Registro Manual de Refeição

**Status:** ✅ Entregue  
**Story Points:** 15

| Task | SP |
|---|---|
| Criar tela de registro de refeição | 3 |
| Criar entidade Refeição | 2 |
| Criar entidade Alimento | 2 |
| Criar endpoint de cadastro | 3 |
| Implementar cálculo de calorias | 3 |
| Persistir refeição no banco | 2 |

---

## H6 — Visualização do Total Calórico

**Status:** ✅ Entregue  
**Story Points:** 8

| Task | SP |
|---|---|
| Implementar cálculo dinâmico | 3 |
| Exibir total no frontend | 2 |
| Permitir edição da refeição | 2 |
| Salvar refeição confirmada | 1 |

---

## H7 — Calendário Alimentar

**Status:** ✅ Entregue  
**Story Points:** 12

| Task | SP |
|---|---|
| Criar tela de calendário | 3 |
| Criar endpoint por data | 3 |
| Listar refeições do dia | 2 |
| Calcular total diário | 2 |
| Calcular média diária | 2 |

---

## H8 — Metas Calóricas

**Status:** ❌ Não entregue  
**Story Points:** 11

| Task | SP |
|---|---|
| Criar tela de meta calórica | 2 |
| Criar entidade MetaCalorica | 2 |
| Criar endpoint de meta | 3 |
| Associar meta ao usuário | 2 |
| Comparar consumo × meta | 2 |

---

**Total Sprint 3:** **46 SP**

---

# 🟥 Sprint 4 — IA e Dashboard

Sprint focada em **funcionalidades avançadas e visualização de dados**.

## H5 — Refeição com Foto e IA

**Status:** ❌ Não entregue  
**Story Points:** 18

| Task | SP |
|---|---|
| Criar upload de imagem no frontend | 3 |
| Criar endpoint de imagem | 3 |
| Integrar serviço de IA | 5 |
| Retornar alimentos sugeridos | 3 |
| Permitir edição de quantidades | 2 |
| Persistir imagem associada | 2 |

---

## H9 — Dashboard de Evolução

**Status:** ✅ Entregue  
**Story Points:** 17

| Task | SP |
|---|---|
| Criar tela de dashboard | 3 |
| Criar endpoints consolidados | 3 |
| Gerar gráficos de consumo | 5 |
| Comparar consumo × meta | 3 |
| Filtrar por período | 3 |

---

**Total Sprint 4:** **35 SP**

---

# 📊 Resumo das Sprints

| Sprint | Story Points |
|---|---|
| Sprint 1 | 15 |
| Sprint 2 | 32 |
| Sprint 3 | 46 |
| Sprint 4 | 35 |

---

# ⚙️ Requisitos Não Funcionais

## 🔒 Segurança
- Autenticação de usuários via login e senha.
- Proteção de endpoints para acesso apenas de usuários autenticados.

## ⚡ Desempenho
- Consultas e cálculos calóricos devem responder em tempo inferior a **1 segundo**.

## 💾 Persistência
- Todas as informações devem ser armazenadas em **banco de dados relacional**.

## 📱 Usabilidade
- Interface simples e intuitiva para facilitar o registro de refeições.

## 🧩 Manutenibilidade
- Arquitetura baseada em **Spring Boot** com separação em camadas:
  - Controller
  - Service
  - Repository
  - Model