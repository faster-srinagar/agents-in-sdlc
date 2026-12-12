---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir agentes em arquivos Markdown na pasta `.github/agents` do repositório, você fornece instruções focadas, boas práticas e conhecimento do domínio.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents` ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com `name` e `description`, seguido de um prompt que define seu comportamento e suas instruções.

### Agentes personalizados comparados a skills

Os agentes personalizados e as [skills de agente][agent-skills-concept] podem ser definidos por arquivos Markdown. Uma distinção prática é: o **agente personalizado** é o executor e as **skills** são ferramentas. Um agente pode usar skills e até outros agentes para concluir seu trabalho.

> [!NOTE]
> Não existe uma única forma correta de criar um agente personalizado. Teste e itere para encontrar o que funciona nos ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

## Cenário

A Tailspin Toys quer garantir que sua plataforma seja acessível a todas as pessoas. Como feedback recente indicou dificuldade de leitura no tema escuro devido ao baixo contraste, a equipe pediu um modo de alto contraste que possa ser ativado e desativado.

Nesta aula, você irá:

- revisar um agente personalizado de acessibilidade existente.
- usar esse agente no Copilot Chat para implementar o modo de alto contraste.

## Revisar o agente personalizado de acessibilidade

1. Volte ao codespace.
2. Crie uma nova branch:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

3. Abra `.github/agents/accessibility.md`.
4. Observe o frontmatter YAML com `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios.

5. Revise as próximas seções:
   - responsabilidades principais.
   - boas práticas de acessibilidade.
   - exemplos de HTML, CSS e JavaScript.
   - armadilhas e erros comuns.

## Usar o agente personalizado no Copilot Chat

O VS Code apresenta os agentes definidos em `.github/agents` no seletor de agentes do Copilot Chat.

> [!TIP]
> **Abrir o Copilot Chat**
>
> Retorne ao codespace e selecione **New Chat**.

1. Se **Agent** não estiver selecionado, escolha-o no seletor.
2. Abra o seletor de agentes na parte inferior da janela.
3. Selecione **Accessibility agent**.
4. Envie:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. O Copilot Chat explorará o código, proporá alterações e editará o projeto.
6. Observe o indicador **Files changed** conforme os arquivos forem modificados.

> [!NOTE]
> O processo pode levar alguns minutos. O agente poderá editar componentes Astro, CSS e testes.

Você revisará e orientará esse trabalho no próximo exercício.

## Resumo e próximos passos

Você conheceu os agentes personalizados do GitHub Copilot e seus casos de uso. Em seguida, [monitore e oriente o trabalho do agente][next-lesson], revise as alterações e adicione um modo claro à mesma sessão.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]

---

| [← Aula anterior: Testar com o Playwright MCP][previous-lesson] | [Próxima aula: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
