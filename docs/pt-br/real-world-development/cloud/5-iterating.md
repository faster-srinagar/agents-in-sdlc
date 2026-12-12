---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Aula anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Neste laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas à experiência do usuário e à adição de funcionalidades. Pediu ao Copilot que adicionasse documentação, criasse uma funcionalidade de jogos relacionados e implementasse recursos de acessibilidade, incluindo modos de alto contraste e claro. Agora vamos revisar as alterações e, se necessário, fornecer feedback ao Copilot.

### Cenário

Como foi destacado várias vezes, os fundamentos do design de software e do DevOps não mudam com a IA generativa. Sempre devemos revisar o código gerado e seguir o processo normal de DevOps. Vamos revisar as sugestões do GitHub Copilot para documentação, jogos relacionados e recursos de acessibilidade antes de solicitar revisões da equipe.

## Segurança e agente do GitHub Copilot na nuvem

Como o agente executa tarefas de forma assíncrona e sem supervisão direta, existem restrições de segurança:

- o Copilot tem acesso somente de leitura ao repositório e acesso de escrita apenas à branch usada para o código.
- o agente na nuvem é executado no GitHub Actions em um ambiente separado e temporário.
- workflows do GitHub Actions exigem aprovação humana antes da execução.
- o [acesso a recursos externos é limitado por padrão][agent-firewall], inclusive servidores MCP.

## Revisar a documentação gerada

Comece explorando o primeiro pull request gerado pelo agente na nuvem: a documentação do código.

> [!NOTE]
> Ao explorar o PR, você pode ver um aviso informando que o GitHub Copilot foi bloqueado pelo firewall. Isso é esperado, pois o Copilot tem acesso limitado a recursos externos por padrão.

1. Volte ao repositório em github.com.
2. Selecione **Pull Requests**.
3. Abra o PR cujo título seja semelhante a **Add missing documentation**.
4. Aguarde, se necessário, até o Copilot concluir o trabalho.
5. Selecione a aba **Files changed** e revise as alterações.

   ![Aba Files changed](../../../_images/shared-pr-files-changed.png)

6. Explore o código atualizado, incluindo comentários TSDoc e outras documentações. As alterações exatas podem variar.
7. Procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentários definidos pelas instruções do projeto.
8. Quando a revisão estiver concluída, volte à aba **Conversation**.
9. Se workflows estiverem aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

## Solicitar alterações ao GitHub Copilot

O trabalho com o Copilot em um PR não precisa ser unilateral. Você pode mencionar o Copilot em comentários gerais ou em comentários de linha. Ele iniciará outra sessão para tratar da solicitação.

Ideias de alterações:

- adicionar cabeçalhos de comentário no início de cada arquivo.
- adicionar comentários TSDoc a arquivos TypeScript e Astro.
- criar um README com a descrição da estrutura da aplicação Astro.

1. Adicione um comentário solicitando uma alteração e mencione **@copilot**, como faria com outra pessoa da equipe.
2. Selecione **View Session** para acompanhar o trabalho.
3. Após concluir as alterações, o Copilot fará um novo commit no PR.
4. Revise novamente a aba **Files changed**.
5. Continue iterando até ficar satisfeito. Depois, converta o rascunho em PR pronto para revisão e mescle-o na branch principal.

## Revisar a funcionalidade de jogos relacionados

Volte ao PR criado para mostrar jogos relacionados na página de detalhes.

1. Acesse o repositório no GitHub.com.
2. Selecione **Pull Requests**.
3. Abra o PR com título semelhante a **Show related games on the game details page**.
4. Selecione **Files changed** e revise o código.
5. Quando estiver tudo correto, volte a **Conversation** e aprove os workflows aguardando, se necessário.
6. Opcionalmente, alterne para a branch no Codespace e teste manualmente:

   ```bash
   git fetch origin
   git checkout <nome-da-branch>
   ```

O Copilot pode continuar iterando sobre o recurso com novas solicitações em comentários.

## Revisar os recursos de acessibilidade

Por fim, revise os recursos implementados pelo agente personalizado de acessibilidade. O PR deverá incluir o modo de alto contraste e o modo claro solicitado.

1. Volte ao repositório no GitHub.com.
2. Selecione **Pull Requests**.
3. Abra o PR com título semelhante a **Add high contrast mode to website**.
4. Selecione **Files changed** e revise o código.
5. Confira especialmente:
   - componentes da interface para alternar modos.
   - uso do armazenamento local para persistir preferências.
   - alterações de CSS para os modos claro e alto contraste.
   - atributos de acessibilidade, como rótulos ARIA e navegação por teclado.
   - código JavaScript/TypeScript que gerencia a troca de modo.

6. Aprove workflows pendentes e execute os testes.
7. Opcionalmente, teste os modos no Codespace e confirme que as preferências persistem após recarregar a página.

## Exercício opcional - continuar delegando

O agente na nuvem funciona melhor quando recebe itens reais do backlog. Crie algumas issues e atribua-as ao Copilot:

- criar um formulário de interesse de apoiadores na página de detalhes.
- implementar paginação na lista de jogos.
- adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o fluxo do agente na nuvem. Ao longo destas aulas, você:

- **inspecionou os arquivos de instruções personalizadas** e observou seu efeito no resultado.
- **atribuiu issues ao agente na nuvem** e acompanhou sua configuração, planejamento e execução assíncrona.
- **criou e usou um agente personalizado** para acessibilidade.
- **usou a página de agentes** como Mission Control para monitorar e orientar uma sessão.
- **revisou e iterou sobre os pull requests**, solicitando alterações ao `@copilot` e aprovando workflows.

## Revisão e próximos passos

Você concluiu este fluxo. Os outros ambientes complementam o que você praticou:

- 🖥️ **[Roteiro do VS Code](../../vscode/)**
- 💻 **[Roteiro do CLI](../../cli/)**

No seu próprio repositório, experimente:

- atribuir uma issue de refatoração ou cobertura de testes ao agente na nuvem.
- criar um agente personalizado para outra área.
- configurar `copilot-setup-steps.yml` para uma pilha diferente.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas do agente na nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente na nuvem][agent-firewall]

---

| [← Aula anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
