---
title: "Exercício 3 - Testar a funcionalidade com o servidor MCP do Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Aula anterior: Modo de agente][previous-lesson] · [Próxima aula: Agentes personalizados →][next-lesson]

Você acabou de criar a funcionalidade de filtragem com o modo de agente. Antes de abrir um pull request, confirme que ela funciona no navegador. Em vez de navegar manualmente, você conectará o **servidor MCP do Playwright** e permitirá que o Copilot controle um navegador real.

Nesta aula, você irá:

- aprender o que é o Model Context Protocol (MCP).
- adicionar o servidor MCP do Playwright ao workspace.
- pedir ao Copilot que teste a filtragem em um navegador.
- publicar a branch e abrir um pull request.

## O que é o Model Context Protocol (MCP)?

O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) permite que o Copilot se comunique com ferramentas e serviços externos por meio de um padrão.

![Diagrama do modo de agente, contexto, LLM e ferramentas fornecidas por servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

O MCP oferece aos agentes de IA uma forma de acessar informações atualizadas e executar ações por meio de recursos e ferramentas. Um servidor MCP funciona como ponte entre o agente e as ferramentas externas.

Servidores MCP populares incluem:

- **[Servidor MCP do GitHub](https://github.com/github/github-mcp-server)**: gerencia repositórios, issues e pull requests.
- **[Servidor MCP do Playwright](https://github.com/microsoft/playwright-mcp)**: controla o navegador e executa navegação, formulários e interações.

> [!CAUTION]
> Trate servidores MCP como dependências. Revise o código-fonte, verifique o publicador e considere as implicações de segurança antes de conceder acesso.

## Revisar a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores disponíveis no workspace.

1. Abra `.vscode/mcp.json`.
2. Confirme que o servidor `github` já está configurado:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

Esse servidor remoto permite que o Copilot leia o backlog. Na primeira utilização, o VS Code solicitará autenticação no GitHub.

## Adicionar o servidor MCP do Playwright

1. No arquivo `.vscode/mcp.json`, adicione `playwright` ao lado de `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Salve o arquivo.

O servidor `playwright` é local e será iniciado pelo VS Code. A opção `--headless` evita abrir uma janela visível, necessária em um codespace.

> [!NOTE]
> Se o navegador estiver ausente, peça ao Copilot que execute `npx playwright install chromium`.

## Iniciar e confiar no servidor

1. No arquivo `.vscode/mcp.json`, selecione a ação **Start** acima de `playwright`.
2. Se o VS Code solicitar confirmação de confiança, revise a configuração e aprove o servidor.

## Testar a filtragem

Com o servidor conectado e o aplicativo em execução, peça ao Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Leia o resumo contra os critérios de aceitação da issue. Se algo estiver incorreto, peça correções antes de abrir o PR.

## Publicar a branch e criar o pull request

1. Abra o painel **Source Control**.
2. Selecione o ícone **+** para preparar alterações.
3. Use o botão **Sparkle** para gerar uma mensagem de commit.
4. Selecione **Publish** para enviar `filtering-vscode`.

Depois, abra o Copilot Chat em uma nova conversa, selecione **Agent** e peça:

```plaintext
Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
```

Revise o link do PR gerado, mas não o mescle ainda.

## Resumo e próximos passos

Nesta aula, você:

- aprendeu o que é MCP.
- adicionou o servidor MCP do Playwright.
- testou a funcionalidade em um navegador.
- publicou a branch e abriu um PR.

Em seguida, [crie um agente personalizado][next-lesson] para agilizar tarefas específicas como revisões de acessibilidade.

## Recursos

- [O que é MCP?][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
