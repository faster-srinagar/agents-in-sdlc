---
title: "Exercício 2 - Agente do GitHub Copilot na nuvem"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Aula anterior: Instruções personalizadas][previous-lesson] |
|:--|

Poucas organizações não enfrentam dívidas técnicas. Isso pode incluir vulnerabilidades não resolvidas, código legado que precisa ser atualizado ou solicitações de funcionalidades abandonadas no backlog por falta de tempo. O agente do GitHub Copilot na nuvem foi criado para realizar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Quando o agente conclui o trabalho, gera um rascunho de PR para revisão por uma pessoa desenvolvedora. Assim, tarefas tediosas podem ser delegadas e o desenvolvimento ganha velocidade, liberando pessoas desenvolvedoras para se concentrar em prioridades maiores.

Você explorará os seguintes pontos com o agente do GitHub Copilot na nuvem:

- personalizar o ambiente usado para gerar código.
- garantir que as operações sejam executadas com segurança.
- a importância de definir issues com escopo claro.
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys quer resolver parte de sua dívida técnica. Os contratados que criaram a primeira versão do site deixaram a documentação incompleta — na prática, ela não existe. Como primeira etapa, a equipe quer comentários TSDoc adicionados a todas as funções exportadas da aplicação.

Além disso, a equipe de design quer melhorar a descoberta de jogos. Ela deseja que a página de detalhes de cada jogo mostre outros jogos relacionados — títulos da mesma categoria — para que as pessoas possam continuar navegando. Por enquanto, não é necessária uma implementação completa; basta algo utilizável para testes de aceitação da experiência de usuário. Isso é um bloqueio, mas há issues com prioridade maior no momento.

Esses são exemplos de tarefas que podem ser adiadas por pouco tempo e são boas candidatas ao agente do GitHub Copilot na nuvem. Ele poderá trabalhar nelas de forma assíncrona, permitindo que a pessoa desenvolvedora cuide de outras tarefas e depois revise o trabalho do Copilot.

## Apresentando o agente do GitHub Copilot na nuvem

O [agente do GitHub Copilot na nuvem](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, como faria uma pessoa desenvolvedora humana. Esse trabalho pode assumir várias formas, inclusive [atribuir uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Após a atribuição, o Copilot cria um rascunho de pull request para acompanhar o progresso, configura um ambiente e começa a trabalhar. Você pode acompanhar a sessão durante a execução ou depois de concluída. Quando a solução estiver pronta para revisão, o Copilot será mencionado no pull request.

## A importância de instruções com escopo adequado

Não há mágica no GitHub Copilot: você não pode ignorar o planejamento. Mesmo operações aparentemente simples ganham complexidade conforme os detalhes são examinados. Portanto, [defina o escopo das tarefas com cuidado para o agente do GitHub Copilot na nuvem][cloud-agent-best-practices]. Trate-o como uma pessoa programadora parceira de IA: trabalhe por etapas, aprenda, faça experimentos e adapte o trabalho.

## Instruções personalizadas neste repositório

Exercícios anteriores apresentaram as instruções personalizadas e como elas orientam o Copilot. Se você já realizou o exercício de instruções personalizadas, viu `.github/copilot-instructions.md` em ação. Caso contrário, este é um bom momento para examiná-lo. Antes de atribuir trabalho ao agente na nuvem, revise apenas os arquivos de instruções já incluídos no repositório.

Abra os arquivos a seguir na interface web do GitHub ou em um codespace:

- `.github/copilot-instructions.md` - revise a seção **Code standards**, especialmente as expectativas para convenções de TypeScript e comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` - observe o frontmatter `applyTo`, que delimita estas instruções a arquivos `**/*.test.ts`.

Quando você atribuir a issue `Code lacks documentation` na próxima seção, observe no pull request resultante os comentários TSDoc, as convenções de TypeScript e os cabeçalhos de comentários.

## Configurar o ambiente de desenvolvimento do agente

Criar código normalmente exige um ambiente específico e scripts de configuração. Isso também vale para tarefas atribuídas ao Copilot. O agente na nuvem usa o [GitHub Actions][github-actions] para preparar o ambiente por meio do [workflow de configuração especial][setup-workflow], definido em `.github/workflows/copilot-setup-steps.yml` e executado antes do trabalho começar.

Este fluxo já foi configurado no laboratório para garantir acesso ao Node.js, às dependências do projeto, aos navegadores Playwright para testes ponta a ponta e ao banco SQLite migrado e populado:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

O arquivo contém um único job chamado `copilot-setup-steps`, executado pelo GitHub Actions antes de o Copilot começar a trabalhar no pull request. O gatilho `workflow_dispatch` permite executá-lo manualmente na aba **Actions**.

## Adicionar documentação

A documentação desatualizada ou ausente é um tipo comum de dívida técnica que dificulta a produtividade e a entrada de novas pessoas no projeto. O Copilot é adequado para essa tarefa e pode executá-la em segundo plano.

1. Abra seu repositório em github.com em uma nova aba.
2. Selecione a aba **Issues**.
3. Selecione **New issue**.
4. Defina o **Title** como `Code lacks documentation`.
5. Defina a **Description** como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Selecione **Create**.
7. No painel direito, selecione **Assign to Copilot**.

   ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

8. Selecione **Assign**.
9. Abra o pull request gerado na aba **Pull Requests**, cujo título pode ser algo como `[WIP]: Code lacks documentation`.
10. Aguarde alguns minutos até que o Copilot crie uma lista de tarefas.
11. Revise a lista e as tarefas planejadas.
12. Selecione **View session** para acompanhar o trabalho.

   ![Visão da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Atualize a página caso o indicador demore a mudar.

O agente poderá explorar o código, criar um plano e gerar alterações enquanto você trabalha em outra tarefa.

## Adicionar uma seção de jogos relacionados à página de detalhes

Vamos atribuir outra tarefa ao agente na nuvem enquanto ele trabalha em documentação.

1. Volte ao repositório em github.com.
2. Abra uma issue em branco.
3. Defina o **Title** como `Show related games on the game details page`.
4. Defina a **Description** como:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

5. Selecione **Create**.
6. Selecione **Assign to Copilot** e depois **Assign**.

Em seguida, o Copilot começará a trabalhar na segunda solicitação. Agora vamos concentrar-nos em agentes personalizados.

## Resumo e próximos passos

Este exercício apresentou o [agente do GitHub Copilot na nuvem][copilot-agents]. Com ele, você pode atribuir issues para serem executadas de forma assíncrona, resolver dívidas técnicas, criar funcionalidades ou migrar código.

Você explorou:

- personalização do ambiente usado para gerar código.
- operações seguras.
- a importância de issues com escopo claro.
- atribuição de issues ao Copilot.

Com o agente trabalhando em segundo plano, podemos voltar a atenção para criar e usar agentes personalizados.

## Recursos

- [Sobre o agente do Copilot na nuvem][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas do workflow de configuração do agente na nuvem][cloud-agent-best-practices]

| [Próxima aula: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
