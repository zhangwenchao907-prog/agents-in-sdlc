---
slug: pt-br/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** no VS Code traz o GitHub Copilot para o editor de código que você já usa. No Visual Studio Code (e no GitHub Codespaces), você orientará o Copilot Chat no modo de agente, conectará ferramentas externas pelo MCP e usará agentes personalizados — tudo sem sair do IDE, onde o Copilot tem acesso aos arquivos, ao terminal e aos problemas do projeto.

Você começará adicionando instruções personalizadas e observando como o Copilot as segue. Depois, usará o modo de agente para criar uma funcionalidade de filtragem que abrange a interface, a camada de dados e os testes. Em seguida, conectará o servidor MCP do Playwright e permitirá que o Copilot controle um navegador para testar a funcionalidade antes de abrir um pull request. Por fim, você revisará e usará um agente personalizado para tarefas de acessibilidade e monitorará, orientará e iterará sobre as alterações do Copilot — tudo sem sair do editor.

## Exercícios

| Exercício | Tópico | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie seu repositório e codespace e confirme se o Copilot Chat funciona no editor |
| [1. Instruções personalizadas][ex1] | Contexto | Explore e atualize as instruções e observe como elas afetam as sugestões do Copilot |
| [2. Modo de agente][ex2] | Geração de código | Crie uma funcionalidade de filtragem no modo de agente |
| [3. MCP com Playwright][ex3] | Ferramentas externas | Teste a funcionalidade em um navegador com o servidor MCP do Playwright |
| [4. Agentes personalizados][ex4] | Agentes especializados | Revise e use um agente personalizado de acessibilidade |
| [5. Monitorar e gerenciar agentes][ex5] | Monitoramento | Acompanhe e oriente uma sessão de agente em andamento |
| [6. Iterar][ex6] | Revisão | Revise o trabalho do Copilot localmente e escolha os próximos passos |
| [Opcional: Incorporar o Foundry][foundry-toolkit] | Agentes de IA | Prepare um modelo, implante um agente e conecte-o ao site usando o VS Code e o Foundry Toolkit |

## Pré-requisitos

Antes de participar deste workshop, verifique se você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] Acesso ao GitHub Codespaces

> [!TIP]
> Não tem um plano pago? Estudantes verificados podem obter o GitHub Copilot gratuitamente por meio do [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui os recursos de agente, MCP, revisão de código e Copilot CLI usados neste workshop — assim, você pode concluir todas as trilhas com esse plano.

[callout-student-plan-education]: https://github.com/education/students

## Começar

**[Comece pelo Exercício 0: Pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
