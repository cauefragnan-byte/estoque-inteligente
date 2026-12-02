# 🧩 Diagramas da UML — Stock IA

Esta pasta reúne os diagramas utilizados na modelagem estrutural e comportamental do **Stock IA**.

---

## 1. Diagrama de Caso de Uso

Representa as principais funcionalidades disponíveis no sistema e a forma como os atores interagem com elas:

- **Usuário:** realiza login/logout, gerencia produtos, consulta estoque, registra entradas e saídas, acompanha histórico, visualiza o dashboard, consulta alertas e acessa análises e recomendações.
- **Serviço de IA:** ator externo que apoia as funcionalidades inteligentes (análise de movimentação, previsão de reposição e recomendações de estoque).
- **Relações `«include»`:** ao registrar entrada ou saída de produtos, o sistema obrigatoriamente executa **Atualizar Estoque**.
- **Relações `«extend»`:** **Gerar Alerta de Estoque** estende a atualização do estoque quando a quantidade atinge ou fica abaixo do mínimo definido; **Gerar Relatório** estende a visualização dos alertas de estoque.

<p align="center">
  <img src="caso-de-uso.png" alt="Diagrama de Caso de Uso do Stock IA" width="750">
</p>

---

## 2. Diagrama de Classes

Representa a estrutura estática do sistema, com suas principais classes, atributos, métodos e relacionamentos:

- `Usuario`: autenticação (`fazerLogin()`, `sair()`) e dados de acesso.
- `Produto`: dados cadastrais, quantidade atual, estoque mínimo e operações de CRUD/consulta.
- `MovimentacaoEstoque`: registro de entradas, saídas e consulta de histórico.
- `AlertaEstoque`: geração e visualização de alertas vinculados a produtos.
- `DashBoard`: consolidação de total de produtos, estoque baixo, itens sem estoque e atualização de dados.
- `PrevisãoReposição` e `ÁnaliseMovimentação`: cálculos preditivos e relatórios analíticos.
- `ServiçoIA`: integração com modelo de IA para análise de estoque, geração de recomendações e resposta a perguntas.

<p align="center">
  <img src="diagrama-de-classes.png" alt="Diagrama de Classes do Stock IA" width="750">
</p>

---

## 3. Diagrama de Atividade

Representa o fluxo funcional do sistema organizado em **três raias (*swimlanes*)**: **Usuário**, **Sistema Stock IA** e **Módulo de IA**:

1. **Autenticação:** o usuário informa credenciais; em caso de erro retorna ao login, e quando válidas libera o acesso ao sistema.
2. **Movimentação e Análise:** o usuário registra uma entrada ou saída, o sistema salva no banco de dados e envia os dados atualizados ao Módulo de IA.
3. **Recomendação e Resposta:** se houver necessidade de reposição ou risco de desperdício, a IA gera uma recomendação repassada via notificação. O usuário decide se aceita (registrando reposição/ajuste) ou ignora.
4. **Consolidação:** em ambos os caminhos, o fluxo converge para a atualização do dashboard e dos relatórios.

> O diagrama evidencia o papel da Inteligência Artificial como **apoio à tomada de decisão**, preservando a autonomia final do usuário.

<p align="center">
  <img src="diagrama-de-atividade.png" alt="Diagrama de Atividade do Stock IA" width="580">
</p>
