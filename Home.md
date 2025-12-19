# 🏠 Wiki – Home

## Bem-vindo à Wiki do Projeto CAMAAR

Esta Wiki documenta o desenvolvimento do **CAMAAR – Sistema de Avaliação de Atividades Acadêmicas Remotas do CIC**, descrevendo o planejamento, a implementação e a consolidação da qualidade do projeto ao longo das sprints.

O objetivo principal desta documentação é registrar **decisões técnicas**, **regras de negócio**, **responsabilidades da equipe** e **evidências de qualidade de software**, servindo tanto como material de acompanhamento do projeto quanto como entrega acadêmica.

---

## 📌 Visão Geral do Projeto

O CAMAAR é um sistema web que apoia a avaliação acadêmica remota, permitindo:

* Criação e gerenciamento de templates de formulários  
* Criação de formulários de avaliação por turma  
* Resposta de formulários por participantes  
* Importação e sincronização de dados do SIGAA  
* Visualização e exportação de resultados  
* Controle de acesso por perfil e departamento  

O desenvolvimento seguiu práticas de **Engenharia de Software Ágil**, com foco em **qualidade**, **testabilidade** e **manutenibilidade**.

---

## 🧩 Organização da Wiki

A Wiki está organizada por sprints, refletindo a evolução incremental do projeto:

### 📘 Sprint 1 – Planejamento e Especificação

* Definição do escopo do projeto  
* Especificação das User Stories  
* Criação dos cenários BDD (Happy Path e Sad Path)  
* Definição detalhada das regras de negócio  

➡️ Página: [Sprint 1 – Planejamento e Especificação](Sprint-1)

---

### 📗 Sprint 2 – Implementação

* Implementação das User Stories especificadas  
* Desenvolvimento dos testes automatizados (RSpec)  
* Implementação dos cenários BDD (Cucumber)  
* Atualização do Kanban e documentação das features  

➡️ Página: [Sprint 2 – Implementação](Sprint-2)

---

### 📙 Sprint 3 – Qualidade e Refatoração

* Refatoração do código-fonte  
* Redução do ABC Score e da Complexidade Ciclomática  
* Garantia de cobertura de testes acima de 90%  
* Documentação completa do código com RDoc  

➡️ Página: [Sprint 3 – Qualidade e Refatoração](Sprint-3)

---

## 📊 Critérios Técnicos Adotados

* **ABC Score < 20** por método  
* **Cobertura de testes (RSpec) > 90%**  
* Presença de **Happy Path** e **Sad Path** em todos os testes  
* Código documentado com **RDoc**  
* Uso de métricas (Rubycritic e Flog) para avaliação contínua da qualidade  

---

## 👥 Equipe

**Grupo 1 – Engenharia de Software**

| Nome        | Matrícula |
|------------|-----------|
| Caroline    | 232050975 |
| Célio       | 211010350 |
| Luís Filipe | 190091975 |
| Mário       | 231035778 |

---

## 🔗 Links Importantes

* 📦 Repositório do Projeto: [GitHub – CAMAAR-G1](https://github.com/mariosantos-05/CAMAAR-G1)  
* 📄 Guia de Uso do Sistema: [Como Usar.md](https://github.com/mariosantos-05/CAMAAR-G1/blob/main/Como%20Usar.md)  
* 📊 Issues e Kanban: [GitHub Projects](https://github.com/users/mariosantos-05/projects/4)  

---

📌 **Observação:** Esta Wiki reflete fielmente o processo de desenvolvimento adotado pelo grupo, garantindo rastreabilidade entre requisitos, implementação e qualidade de software.
