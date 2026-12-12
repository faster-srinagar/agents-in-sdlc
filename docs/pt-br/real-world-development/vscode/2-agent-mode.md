---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Mesmo uma atualização simples pode exigir alterações em vários arquivos e a execução de testes. O modo de agente do Copilot foi criado para agir de forma mais autônoma no IDE: explorar a estrutura do projeto, executar alterações coordenadas, testar e corrigir erros encontrados.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo de agente e o agente na nuvem oferecem experiências diferentes. O modo de agente executa o trabalho no IDE para ciclos rápidos de feedback. O agente na nuvem trabalha de forma assíncrona por issues e pull requests.

Neste exercício, você aprenderá como:

- o modo de agente explora o projeto e identifica arquivos relevantes.
- ele implementa funcionalidades na interface e na camada de dados.
- revisar as alterações e os testes antes da mesclagem.

## Cenário

À medida que a lista de jogos cresce, você deseja permitir que as pessoas filtrem por categoria e publicadora. O helper de publicadoras já foi criado no exercício anterior; agora, você concluirá o trabalho de dados, interface e testes.

## Executar o site da Tailspin Toys

1. Volte ao codespace e confirme que está de volta à branch `main`.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie uma branch:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

5. Depois que o servidor estiver pronto, abra `http://localhost:4321` pelo terminal. Ao usar Codespaces, o link pode redirecionar para `https://<nome-do-codespace>-4321.app.github.dev/`.

> [!NOTE]
> O site é uma única aplicação Astro. Os dados são consultados diretamente pelas páginas por meio do Drizzle ORM; não há uma API separada ou framework de interface no cliente.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abrir o Copilot Chat**
>
> Selecione **New Chat** no painel do Copilot Chat.

1. Selecione **Agent** no seletor de agentes.
2. Selecione **Claude Sonnet 4.5** entre os modelos disponíveis.
3. Peça ao Copilot que liste e priorize o backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** e revise a lista gerada.

> [!CAUTION]
> Os autores não indicam preferência por modelos específicos. O modelo usado ao criar o workshop foi mencionado para ajudar a manter consistência, mas os resultados podem variar.

## Revisar o arquivo de instruções

1. Abra `.github/instructions/ui.instructions.md`.
2. Observe a arquitetura, os princípios de componentes, testes e acessibilidade e os links para arquivos específicos de Astro, Tailwind CSS e Drizzle.

## Implementar a filtragem

Para concluir a filtragem, serão necessários:

- atualizar a lógica de dados em `src/lib/`.
- adicionar ou atualizar testes.
- atualizar a página de jogos com a interface de filtragem.

1. Continue na conversa atual ou abra uma nova.
2. Selecione **Add Context**, depois **Instructions** e o arquivo **ui**.
3. Confirme que **Agent** está selecionado.
4. Confirme que **Claude Sonnet 4.5** está selecionado.
5. Envie o prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe o Copilot explorar o projeto, localizar os arquivos e executar testes.
7. Selecione **Continue** quando solicitado.
8. Revise o código gerado.

> [!CAUTION]
> Sempre revise o código produzido por ferramentas de IA.

9. Volte ao navegador e teste a funcionalidade.
10. Se estiver correto, selecione **Keep** no Copilot Chat.

## Resumo e próximos passos

Neste exercício, você viu como o modo de agente pode adicionar funcionalidades coordenadas à interface e à camada de dados. Agora [teste a funcionalidade com o servidor MCP do Playwright][next-lesson] e abra um pull request.

### Exploração bônus - implementar paginação

Quando a lista de jogos crescer, a paginação poderá ser necessária. Peça ao Copilot que implemente paginação seguindo as instruções existentes. Decida se o usuário poderá escolher o tamanho da página ou se ele será fixo.

## Recursos

- [Modos Ask, Edit e Agent do Copilot: usos][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
