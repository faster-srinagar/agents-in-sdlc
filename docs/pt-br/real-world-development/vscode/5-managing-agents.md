---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Aula anterior: Agentes personalizados][previous-lesson] |
|:--|

Quando você coloca o GitHub Copilot no modo de agente, ele explora o código, propõe alterações, edita arquivos e executa comandos. O Copilot Chat no VS Code mostra cada chamada de ferramenta e cada edição. Você pode revisar diffs, aceitar ou rejeitar alterações e orientar a conversa.

Nesta aula, você irá:

- monitorar o trabalho do agente de acessibilidade em tempo real.
- revisar e aceitar as alterações propostas.
- orientar o agente em meio à sessão para adicionar um modo claro.

## Cenário

O agente personalizado do [Exercício 4][previous-lesson] está implementando o modo de alto contraste. A equipe de design pediu também um modo claro para pessoas que acham o tema padrão muito escuro. Em vez de iniciar uma conversa nova, você continuará a sessão atual para ampliar o trabalho.

## Monitorar o progresso do Copilot

1. Retorne à visão do Copilot Chat do Exercício 4.
2. Percorra o chat e observe as chamadas de ferramentas, leituras e alterações.
3. Quando o agente propor uma edição:
   - selecione **Keep** para aceitar.
   - selecione **Undo** para reverter e pedir outra tentativa.
4. Abra o indicador **Files changed** para ver o conjunto completo de arquivos alterados.

> [!NOTE]
> Se uma chamada exigir permissão, aprova apenas os comandos que você considera seguros.

5. Aguarde o agente concluir o modo de alto contraste e revise a mensagem final.

## Orientar o agente para adicionar o modo claro

1. No campo de entrada do Copilot Chat, envie:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. O agente continuará a partir do trabalho já realizado e proporá alterações para o modo claro.
3. Revise cada nova edição e use **Keep** ou **Undo**.
4. Caso o agente tome uma direção indesejada, use o botão **Stop** e envie uma solicitação esclarecedora.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido que reiniciá-la. Use prompts para ajustar CSS, corrigir o curso ou ampliar o escopo.

## Revisar o conjunto de alterações

1. Abra a visão **Source Control**.
2. Revise todos os arquivos alterados.
3. Abra alguns diffs e confirme padrões de acessibilidade: atributos ARIA, navegação por teclado, HTML semântico e persistência no armazenamento local.
4. Quando estiver satisfeito, prepare e confirme as alterações. Elas serão publicadas na [próxima aula][next-lesson].

## Resumo e próximos passos

Você monitorou e orientou uma sessão em andamento, revisou cada alteração e enviou prompts de acompanhamento sem perder o contexto.

Nesta aula, você:

- monitorou o trabalho do agente em tempo real.
- aceitou ou rejeitou alterações individuais.
- orientou uma sessão em andamento.

Na [próxima aula][next-lesson], você publicará o trabalho de acessibilidade como pull request e revisará as alterações produzidas pelo agente.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Aula anterior: Agentes personalizados][previous-lesson] | [Próxima aula: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
