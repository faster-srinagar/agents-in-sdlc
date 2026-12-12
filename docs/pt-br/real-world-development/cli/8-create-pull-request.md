---
title: "Aula 8 - Criar e mesclar o PR da funcionalidade"
description: "Revise a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes; depois, crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

A implementação da filtragem, as atualizações das instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma branch. Agora é hora de revisar tudo em conjunto e abrir um pull request. Você mesclou o pull request (PR) da avaliação por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, separaríamos a funcionalidade, as atualizações das instruções, a atualização da skill e o agente de QA em vários PRs. Para simplificar o workshop, todo o fluxo de filtragem e qualidade foi mantido em uma conversa e uma branch, e todo esse trabalho será enviado neste PR.

Nesta aula, você irá:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem.
- inspecionar a alteração completa da funcionalidade e as evidências de verificação.
- criar o PR de filtragem.
- habilitar o Agent Merge somente depois da revisão e confirmar a mesclagem do PR.

## Cenário

Ao longo do fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar uma funcionalidade. Agora, a Tailspin Toys quer automatizar o restante do trabalho do PR, mantendo a autorização da mesclagem sob controle do desenvolvedor.

## Apresentando o Agent Merge

O **Agent Merge** automatiza o trabalho necessário para integrar um pull request. Ao habilitá-lo, o Copilot resolve os bloqueios do PR — corrige verificações contínuas de CI com falha, responde a comentários de revisão e faz rebase quando necessário — e habilita o merge automático do GitHub quando o repositório permite.

Até agora, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade. Revise o trabalho e confirme que ele está pronto antes de habilitar o Agent Merge.

## Usar o Agent Merge para gerenciar o PR

Com todo o código criado, revise-o em conjunto, crie o PR e permita que o Agent Merge gerencie o restante do processo.

1. Volte ao Codespace.
2. Abra o diálogo de agentes com `/agent`.
3. Selecione **Default** na lista e pressione <kbd>Enter</kbd>.
4. Crie um novo PR com o comando `/pr create`.
5. Ative o merge de agentes com `/pr agentmerge`.
6. O Copilot acompanhará o processo de integração contínua do PR. Quando tudo passar, ele realizará a mesclagem.
7. Confirme que aparece uma mensagem semelhante a “PR #14 was squash-merged successfully.”

> [!IMPORTANT]
> O Agent Merge não contorna aprovações obrigatórias, proteções de branch, filas de mesclagem, configurações do repositório ou permissões ausentes. Se estiver bloqueado, leia o motivo informado e conclua manualmente a mesclagem revisada, quando o repositório permitir.

## Resumo e próximos passos

Você automatizou várias partes do processo de desenvolvimento, incluindo a geração de código, testes e validação, além do processo de pull request. Você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem.
- inspecionou a alteração completa da funcionalidade e as evidências de verificação.
- criou o PR de filtragem.
- habilitou o Agent Merge somente após a revisão e confirmou a mesclagem do PR.

Em seguida, você [explorará outros comandos slash úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional para a nuvem.

## Recursos

- [Gerenciar pull requests com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
