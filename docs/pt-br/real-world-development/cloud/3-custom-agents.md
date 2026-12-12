---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Ao defini-los em arquivos Markdown na pasta `.github/agents` do repositório, você fornece ao Copilot instruções focadas, boas práticas, padrões de código e conhecimento do domínio. Equipes podem transformar sua experiência em agentes reutilizáveis — um agente de acessibilidade que aplica a [WCAG][wcag], um agente de segurança que segue práticas seguras de código ou um agente de testes que mantém padrões consistentes.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents` ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a expertise e as instruções do agente.

### Agentes personalizados comparados a skills de agente

Há certa sobreposição entre agentes personalizados e [skills de agente][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e instruem uma IA sobre como executar operações. Uma distinção prática é: o **agente personalizado** é o executor, e as **skills** são ferramentas.

Os agentes personalizados têm uma janela de contexto própria e podem orquestrar skills e até outros agentes. Neste laboratório, o agente de acessibilidade revisa e atualiza o site conforme diretrizes de acessibilidade.

> [!NOTE]
> Não existe uma única forma correta de criar um agente personalizado. Como em qualquer recurso de IA, teste e itere para encontrar o que funciona melhor nos ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Você explorará:

- como os agentes personalizados são definidos.
- como atribuir uma tarefa a um agente personalizado.

## Cenário

A Tailspin Toys quer garantir que sua plataforma de financiamento coletivo seja acessível a todas as pessoas, independentemente das capacidades ou preferências visuais. Comentários recentes indicaram que algumas pessoas acham o tema escuro atual difícil de ler devido ao contraste insuficiente entre texto e fundo. Para resolver essa questão, a equipe de design pediu a implementação de um modo de alto contraste que possa ser ativado e desativado.

Como a acessibilidade é essencial, você deseja implementar a melhoria rapidamente e utilizará um agente personalizado para gerar a funcionalidade.

## Revisar o agente personalizado de acessibilidade

Um agente personalizado de acessibilidade já foi criado para você. Revise seu conteúdo para entender como ele orientará o Copilot.

Volte ao codespace e revise o arquivo:

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Percorra as próximas seções e observe:
   - responsabilidades principais ao gerar código acessível.
   - boas práticas de acessibilidade.
   - exemplos de HTML, CSS e JavaScript.
   - uma lista de armadilhas e erros comuns.

## Criar e atribuir uma issue

O Mission Control é o ponto central para trabalhar com todos os agentes do ambiente. Você pode atribuir tarefas ao agente na nuvem, monitorar o progresso e redirecionar o trabalho.

1. Acesse seu repositório.
2. Selecione a aba Issues.
3. Selecione **New issue**.
4. Defina o **Title** como `Add high contrast mode to website`.
5. Defina a **Description** como:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

6. Selecione **Create**.
7. No painel direito, selecione **Assign to Copilot**.
8. Selecione **Accessibility agent** na lista.

   ![Captura de tela da atribuição ao agente na nuvem com o agente personalizado destacado](../../../_images/ex5-select-custom-agent.png)

9. Selecione **Assign**.
10. O Copilot começará a trabalhar na tarefa em segundo plano.

## Resumo e próximos passos

Este exercício apresentou os [agentes personalizados][custom-agents] do GitHub Copilot, assistentes especializados em tarefas ou áreas específicas. Com eles, você pode codificar a experiência e os padrões da equipe em agentes reutilizáveis que orientam o Copilot.

Você explorou:

- como os agentes personalizados são definidos.
- como atribuir uma tarefa a um agente personalizado.

Com o Copilot implementando o modo de alto contraste, podemos agora acompanhar e orientar a sessão pelo Mission Control.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar o uso de agentes personalizados na organização][org-custom-agents]
- [Preparar o uso de agentes personalizados na empresa][enterprise-custom-agents]

---

| [← Aula anterior: Agente do GitHub Copilot na nuvem][previous-lesson] | [Próxima aula: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
