<div align="center">

# 📦 Stock IA — Sistema Inteligente de Gestão de Estoque

**Plataforma web inteligente para controle de estoque, previsão de reposição e apoio à tomada de decisões em pequenos e médios comércios.**

Projeto acadêmico desenvolvido na Unidade Curricular de **Projeto e Engenharia de Software** — Curso de Ciência da Computação na **Universidade São Judas Tadeu (2026)**.

![Status](https://img.shields.io/badge/Status-Completo-2EA44F?style=for-the-badge)
![Metodologia](https://img.shields.io/badge/Metodologia-Scrum%20%26%20Kanban-0079BF?style=for-the-badge&logo=trello&logoColor=white)
![ODS 12](https://img.shields.io/badge/ONU-ODS%2012%20Consumo%20Respons%C3%A1vel-BF8B2E?style=for-the-badge)
![USJT](https://img.shields.io/badge/Universidade-S%C3%A3o%20Judas%20Tadeu-1B365D?style=for-the-badge)

[Sobre](#-sobre-o-projeto) •
[Implementação](#-implementação-do-sistema) •
[Escopo](#-escopo-do-projeto) •
[Requisitos](#-requisitos-do-sistema) •
[Protótipo](#-protótipo-de-interface) •
[Diagramas UML](#-diagramas-uml) •
[Equipe & Gestão](#-equipe-e-metodologia) •
[Documentação](#-documentação-completa) •
[Links](#-links-do-projeto)

</div>

> 💡 **Quer ver o sistema funcionando na prática?** Este repositório reúne toda a documentação, modelagem, requisitos, diagramas UML e prototipação do projeto. Para acessar o **código-fonte e a aplicação web funcional**, visite o repositório **[cauefragnan-byte/stock-ia](https://github.com/cauefragnan-byte/stock-ia)**.

---

## 📌 Sobre o Projeto

O **Stock IA** é um sistema web de gestão inteligente de estoque voltado a **pequenos e médios comércios**. A plataforma centraliza o acompanhamento de produtos, entradas, saídas e níveis de estoque, indo além de registros manuais ou planilhas ao utilizar **análise de dados e Inteligência Artificial** para identificar padrões de movimentação, estimar necessidades de reposição e prevenir desperdícios.

### 🎯 Problema & Objetivos

- **Problema identificado:** Pequenos e médios comércios frequentemente dependem de controles manuais, planilhas ou sistemas passivos que apenas registram dados sem apoiar a tomada de decisão, resultando em falta ou excesso de mercadorias, compras desnecessárias e desperdícios.
- **Objetivo geral:** Facilitar o controle de estoque e fornecer informações inteligentes que auxiliem os usuários na tomada de decisões, reduzindo desperdícios e evitando falta ou excesso de produtos.
- **Objetivos específicos:**
  - Melhorar o controle e a visibilidade dos produtos armazenados;
  - Reduzir o excesso de estoque e identificar itens com baixa movimentação;
  - Planejar reposições de forma mais eficiente com alertas e previsões;
  - Utilizar dados e Inteligência Artificial como apoio à decisão (mantendo a autonomia do usuário);
  - Contribuir com a **ODS 12 da ONU** (*Consumo e Produção Responsáveis*), no contexto de retomada pós-pandemia.

---

## 💻 Implementação do Sistema

A documentação e a modelagem apresentadas neste repositório foram concretizadas na aplicação web funcional do **Stock IA**, disponível em outro repositório:

- 🔗 **[cauefragnan-byte/stock-ia](https://github.com/cauefragnan-byte/stock-ia)** — Aplicação web completa em HTML5, CSS3 e JavaScript puro (com persistência em `localStorage` e integração opcional via Node.js com OpenAI), contendo Dashboard, gestão de produtos, entradas e saídas, central de alertas, análise inteligente e regras booleanas aplicadas ao estoque.

---

## 🎯 Escopo do Projeto

<details open>
<summary><b>✅ Funcionalidades dentro do escopo</b></summary>

- Cadastro, edição e exclusão de produtos (nome, categoria, quantidade, preço e estoque mínimo);
- Registro de entrada e saída de produtos;
- Consulta da quantidade disponível em estoque;
- Definição de estoque mínimo e emissão automática de alertas de estoque baixo;
- Histórico completo de movimentações;
- Dashboard com indicadores e gráficos gerenciais;
- Identificação de produtos com maior e menor saída;
- Previsão da necessidade de reposição baseada no histórico;
- Recomendações e assistente conversacional com auxílio de Inteligência Artificial;
- Controle de acesso ao sistema por autenticação de usuários.

</details>

<details>
<summary><b>🚫 Fora do escopo (versão inicial)</b></summary>

- Emissão de notas fiscais;
- Processamento de pagamentos;
- Integração com sistemas bancários;
- Funcionalidades completas de e-commerce.

</details>

---

## 📋 Requisitos do Sistema

A especificação completa reúne **14 Requisitos Funcionais (`RF001`–`RF014`)** e **9 Requisitos Não-Funcionais (`RNF001`–`RNF009`)**, cobrindo operações CRUD de produtos, movimentações, alertas, dashboard, análise/previsão com IA, autenticação, usabilidade, desempenho (operações em até 3 segundos), responsividade, integridade e persistência dos dados.

👉 Consulte a tabela detalhada em **[docs/requisitos.md](docs/requisitos.md)**.

---

## 🎨 Protótipo de Interface

O protótipo de interface web responsiva foi construído no **Figma** e contempla cinco telas principais: **Login**, **Dashboard**, **Produtos**, **Alertas de Estoque** e **Assistente Stock IA**.

| Tela de Login | Dashboard |
| :---: | :---: |
| <img src="docs/prototipo/01-login.png" alt="Tela de Login" width="420"> | <img src="docs/prototipo/02-dashboard.png" alt="Tela de Dashboard" width="420"> |

| Produtos | Alertas de Estoque |
| :---: | :---: |
| <img src="docs/prototipo/03-produtos.png" alt="Tela de Produtos" width="420"> | <img src="docs/prototipo/04-alertas.png" alt="Tela de Alertas de Estoque" width="420"> |

| Assistente Stock IA |
| :---: |
| <img src="docs/prototipo/05-stock-ia-assistente.png" alt="Tela do Assistente Stock IA" width="520"> |

👉 Veja a descrição de cada tela em **[docs/prototipo/README.md](docs/prototipo/README.md)** ou acesse o **[Protótipo Interativo no Figma](https://www.figma.com/make/v6Wq09nRqBJO6YYNZ8bVh4/Stock-IA-prot%C3%B3tipo-simples?t=WQMhngoh7csI2T9i-1)**.

---

## 🧩 Diagramas UML

A arquitetura e o comportamento do sistema foram modelados em três diagramas UML principais:

| Diagrama | Descrição |
| :--- | :--- |
| **Caso de Uso** | Representa as interações entre os atores **Usuário** e **Serviço de IA** com os casos de uso do sistema, incluindo relações `«include»` (atualização de estoque ao registrar entrada/saída) e `«extend»` (alerta de estoque e geração de relatório). |
| **Classes** | Modela a estrutura orientada a objetos: `Usuario`, `Produto`, `MovimentacaoEstoque`, `AlertaEstoque`, `DashBoard`, `PrevisãoReposição`, `ÁnaliseMovimentação` e `ServiçoIA`. |
| **Atividade** | Descreve o fluxo funcional em três raias (*swimlanes*): **Usuário**, **Sistema Stock IA** e **Módulo de IA**, evidenciando que a IA recomenda ações, mas o usuário mantém a decisão final. |

<p align="center">
  <img src="docs/diagramas/caso-de-uso.png" alt="Diagrama de Caso de Uso do Stock IA" width="680"><br>
  <em>Figura 1 — Diagrama de Caso de Uso</em>
</p>

<p align="center">
  <img src="docs/diagramas/diagrama-de-classes.png" alt="Diagrama de Classes do Stock IA" width="680"><br>
  <em>Figura 2 — Diagrama de Classes</em>
</p>

<p align="center">
  <img src="docs/diagramas/diagrama-de-atividade.png" alt="Diagrama de Atividade do Stock IA" width="540"><br>
  <em>Figura 3 — Diagrama de Atividade</em>
</p>

👉 Detalhamento completo em **[docs/diagramas/README.md](docs/diagramas/README.md)**.

---

## 👥 Equipe e Metodologia

O projeto adota uma abordagem ágil incremental baseada em **Scrum**, com apoio de um quadro **Kanban** no **Trello** organizado nas colunas: `Backlog → A Fazer → Em Andamento → Em Revisão → Concluído`.

| Integrante | Papel no Scrum | Responsabilidades |
| :--- | :--- | :--- |
| **Cauê Valim Fragnan** | Product Owner | Definição e priorização dos requisitos, organização do Product Backlog e alinhamento às necessidades dos usuários. |
| **Marcus Vinicius Bueno** | Scrum Master | Organização da equipe, acompanhamento das atividades e resolução de impedimentos. |
| **Evandro Quirino Colantuano Júnior** | Desenvolvedor | Implementação das funcionalidades, testes e decisões técnicas. |

> *Apesar da divisão de papéis, todos os integrantes participam da análise, documentação, desenvolvimento e validação do projeto.*

<p align="center">
  <img src="docs/gestao/trello-quadro.png" alt="Quadro Kanban do Stock IA no Trello" width="720"><br>
  <em>Quadro Kanban do Stock IA no Trello</em>
</p>

👉 Veja mais em **[docs/gestao/README.md](docs/gestao/README.md)**.

---

## 📄 Documentação Completa

Todo o planejamento, estudo de viabilidade e modelagem do projeto está organizado na pasta [`docs/`](docs/README.md):

| Documento | Descrição |
| :--- | :--- |
| 📘 [docs/README.md](docs/README.md) | Índice central da documentação |
| 🧭 [docs/visao-geral-e-viabilidade.md](docs/visao-geral-e-viabilidade.md) | Tema, objetivos, escopo, estudo de viabilidade e considerações finais |
| 📋 [docs/requisitos.md](docs/requisitos.md) | Requisitos Funcionais (`RF001`–`RF014`) e Não-Funcionais (`RNF001`–`RNF009`) |
| 🧩 [docs/diagramas/README.md](docs/diagramas/README.md) | Diagramas UML comentados (Caso de Uso, Classes e Atividade) |
| 🎨 [docs/prototipo/README.md](docs/prototipo/README.md) | Protótipos das telas e fluxos de interface |
| 📊 [docs/gestao/README.md](docs/gestao/README.md) | Modelo de processo ágil, equipe e acompanhamento no Trello |
| 📕 [Documentação Oficial (PDF)](docs/Stock_IA_Documentacao_do_Projeto.pdf) | Documento completo formatado em PDF |
| 📝 [Documentação Oficial (DOCX)](docs/Stock_IA_Documentacao_do_Projeto.docx) | Documento editável em Word |

---

## 🗂️ Estrutura do Repositório

```text
estoque-inteligente/
├── .gitignore
├── README.md
└── docs/
    ├── README.md
    ├── Stock_IA_Documentacao_do_Projeto.pdf
    ├── Stock_IA_Documentacao_do_Projeto.docx
    ├── visao-geral-e-viabilidade.md
    ├── requisitos.md
    ├── diagramas/
    │   ├── README.md
    │   ├── caso-de-uso.png
    │   ├── diagrama-de-classes.png
    │   └── diagrama-de-atividade.png
    ├── prototipo/
    │   ├── README.md
    │   ├── 01-login.png
    │   ├── 02-dashboard.png
    │   ├── 03-produtos.png
    │   ├── 04-alertas.png
    │   └── 05-stock-ia-assistente.png
    └── gestao/
        ├── README.md
        └── trello-quadro.png
```

---

## 🔗 Links do Projeto

- 🚀 **[Aplicação Web Funcional (Repositório `stock-ia`)](https://github.com/cauefragnan-byte/stock-ia)**
- 🎨 **[Protótipo no Figma](https://www.figma.com/make/v6Wq09nRqBJO6YYNZ8bVh4/Stock-IA-prot%C3%B3tipo-simples?t=WQMhngoh7csI2T9i-1)**
- 📋 **[Quadro Kanban no Trello](https://trello.com/invite/b/6aa333914aad18f2e2552dcc/ATTI78a18060b766c789578aa1fc10b752c00721CB9B/stock-ia-a3-projeto-e-engenharia-de-software)**
- 📝 **[Documentação no Notion](https://educated-beauty-f0b.notion.site/Stock-IA-Documenta-o-do-Projeto-3d7e1f04a01b80baafaef6cbb0b935b9)**
- 📚 **[Repositório da Documentação (`estoque-inteligente`)](https://github.com/cauefragnan-byte/estoque-inteligente)**

---

<div align="center">

**Stock IA** — *Projeto Acadêmico • Universidade São Judas Tadeu • 2026*

</div>
