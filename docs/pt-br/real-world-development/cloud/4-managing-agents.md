---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você pediu ao agente do GitHub Copilot na nuvem que assumisse três tarefas relacionadas à experiência do usuário e à adição de funcionalidades. O agente foi criado para operar de forma assíncrona e autônoma, mas acompanhar essas tarefas continua importante.

Há várias ferramentas para gerenciar tarefas atribuídas ao agente na nuvem, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse Mission Control, você pode ver todas as tarefas com pull requests abertos, explorar as operações realizadas e até orientar uma sessão em andamento.

Nesta aula, você irá:

- explorar a página de agentes para monitorar tarefas do agente na nuvem.
- orientar uma sessão em execução para solicitar outra funcionalidade.

## Cenário

Após atribuir ao agente a criação do modo de alto contraste, a equipe decidiu que seria apropriado adicionar também um modo claro. Como o agente já atualizaria os estilos e incluiria opções de alternância, parecia lógico incorporar esse recurso. Você orientará o trabalho para que o agente inclua o modo claro além do alto contraste.

## Revisar as tarefas do agente do GitHub Copilot na nuvem

Veja o estado atual de todas as tarefas atribuídas ao agente.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas nos painéis principal e lateral. Você deverá ver as tarefas atribuídas, incluindo:
   - atualização da documentação do código.
   - geração de APIs para modificar jogos.
   - adição do modo de alto contraste ao site.
3. Selecione uma tarefa em execução e revise o que o Copilot realizou:
   - checkout do código.
   - criação do ambiente.
   - configuração de servidores MCP.
   - execução das etapas necessárias.

> [!NOTE]
> Os passos exatos variam conforme o estado do trabalho e a abordagem usada pelo Copilot.

4. Observe também o painel de pull request à direita, que permite acompanhar o PR e os arquivos alterados.

## Orientar o agente na nuvem

Agora que você conhece as tarefas ativas, peça ao Copilot que inclua o modo claro enquanto implementa o modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste. O título exato pode variar.

   ![Sessão de acessibilidade no Mission Control](../../../_images/ex6-accessibility-session.png)

2. Aguarde até a sessão indicar que a configuração foi concluída e que o trabalho começou.
3. No diálogo **Steer active session while Copilot is working**, adicione o prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de tela da tarefa do agente na nuvem com o diálogo de orientação destacado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece a solicitação e a incorpora ao fluxo.

## Deixar o Copilot concluir o trabalho

Como antes, o Copilot continuará trabalhando na tarefa atualizada e incorporará a nova solicitação ao fluxo após concluir a etapa em andamento.

## Resumo e próximos passos

Este exercício apresentou a página de agentes do Copilot, seu centro de monitoramento e orientação das tarefas do agente na nuvem. Com esse Mission Control, você acompanha tarefas ativas e concluídas, revisa o trabalho realizado e pode redirecionar sessões em andamento.

Você explorou:

- o Mission Control e a página de agentes para monitorar o agente na nuvem.
- como redirecionar uma sessão em andamento para solicitar outra funcionalidade.

Com o Copilot concluindo os recursos de acessibilidade, podemos agora voltar a atenção para [iterar nos pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Aula anterior: Agentes personalizados][previous-lesson] | [Próxima aula: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
