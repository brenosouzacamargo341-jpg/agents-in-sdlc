---
slug: pt-br/real-world-development/cli
title: "CLI do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** coloca o GitHub Copilot no seu terminal como um assistente de programação baseado em agentes. Ele explora bases de código, gera código, executa comandos e se conecta a ferramentas externas — tudo pela linha de comando, para que você mantenha o foco sem alternar para um editor gráfico.

Ao longo destas lições, você instalará e autenticará o Copilot CLI, depois fornecerá contexto do projeto com instruções personalizadas antes de usar os modos Plan e Autopilot para desenvolver um recurso de forma deliberada. Você conectará o servidor MCP do Playwright para testar esse recurso em um navegador real, ampliará o Copilot com skills de agente reutilizáveis e agentes personalizados e, por fim, usará o Agent Merge para integrar o PR do recurso. Você também explorará comandos de barra para gerenciar contexto, modelos, compartilhamento e delegação opcional ao agente de nuvem. Você pode ainda seguir uma [série opcional de três módulos com GitHub Copilot CLI e Foundry][foundry] para preparar um modelo, criar e implantar um agente hospedado e integrá-lo ao site.

## Lições

| Lição | Tópico | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie seu repositório e seu codespace |
| [1. Instalar o Copilot CLI][ex1] | Instalação | Instale e autentique o Copilot CLI |
| [2. Adicionar avaliações por estrelas][ex2] | Primeira alteração | Adicione avaliações aos cards de jogos e faça merge do seu primeiro PR |
| [3. Modos de agente][ex3] | Plan e Autopilot | Planeje e implemente a filtragem do catálogo |
| [4. Instruções personalizadas][ex4] | Contexto | Oriente o Copilot com padrões do projeto |
| [5. Skills de agente][ex5] | Skills | Personalize uma skill reutilizável de verificação de qualidade |
| [6. MCP do Playwright][ex6] | Ferramentas externas | Teste a filtragem com o servidor MCP do Playwright |
| [7. Agente de QA][ex7] | Agentes | Crie um agente personalizado para revisão de qualidade |
| [8. Criar e fazer merge do PR][ex8] | Integração | Revise o recurso e use o Agent Merge |
| [9. Ferramentas da CLI][ex9] | Recursos da CLI | Explore contexto, modelos, compartilhamento e delegação opcional ao agente de nuvem |
| [10. Encerramento e próximas etapas][ex10] | Resumo | Recapitule os principais conceitos e os próximos passos |
| [Opcional: Incorpore o Foundry][foundry] | Agentes hospedados | Prepare um modelo, crie e implante um Backer Concierge baseado no catálogo e conecte-o ao site |

## Pré-requisitos

Antes de participar deste workshop, verifique se você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] Familiaridade básica com operações de terminal e linha de comando
- [ ] O Git instalado e configurado

> [!TIP]
> Não tem um plano pago? Estudantes verificados podem obter o GitHub Copilot gratuitamente por meio do [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui os recursos de agente, MCP, revisão de código e Copilot CLI usados neste workshop. Portanto, você pode concluir todas as trilhas com esse plano.

> [!NOTE]
> Se você usa o Copilot Business ou o Copilot Enterprise, verifique se o administrador habilitou o Copilot CLI.

## Começar

[**Comece pela Lição 0: Pré-requisitos →**][ex0]

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
[callout-student-plan-education]: https://github.com/education/students
