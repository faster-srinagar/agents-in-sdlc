---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Aula anterior: Pré-requisitos][previous-lesson] · [Próxima aula: Modo de agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa precisa ser realizada de uma maneira específica ou o Copilot precisa conhecer informações de fundo, esse contexto deve estar acessível. Os [arquivos de instruções][instruction-files] são a principal forma de fornecer orientação sobre geração de código.

Neste exercício, você irá:

- explorar como contexto específico do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções do repositório e arquivos com escopo por caminho.
- gerar a primeira fatia de dados para filtragem com as instruções atuais.
- adicionar um novo padrão global a `.github/copilot-instructions.md`.
- executar novamente o mesmo prompt e observar o código adotar o novo padrão.
- confirmar as alterações de instruções e a funcionalidade em `main`.

> [!CAUTION]
> O código gerado pode divergir dos padrões definidos, pois o Copilot não é determinístico. O objetivo é observar uma mudança de tendência após atualizar as instruções.

## Arquivos de instruções

### Cenário

Como em uma boa empresa de desenvolvimento, a Tailspin Toys mantém um conjunto de diretrizes:

- a camada de dados deve ter testes unitários.
- a interface deve usar tema escuro e uma aparência moderna.
- o código deve incluir comentários TSDoc.
- cada arquivo deve começar com um bloco de comentários que descreva sua finalidade.

## Instruções personalizadas

As instruções personalizadas fornecem contexto e preferências ao Copilot.

Há dois tipos principais:

- `.github/copilot-instructions.md`: arquivo único enviado ao Copilot em todas as solicitações do repositório. Contém informações de nível de projeto.
- `.github/instructions/*.instructions.md`: arquivos específicos para tipos de arquivo ou tarefas, definidos pelo campo `applyTo`.

> [!NOTE]
> No IDE, os arquivos de instruções são usados na geração de código pelo Copilot Chat, não em conclusões ou sugestões automáticas de próxima edição.

## Explorar os arquivos de instruções

1. Abra `.github/copilot-instructions.md`.
2. Observe a descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions`.
4. Observe os arquivos para Astro, Drizzle, testes e outros assuntos.
5. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
6. Abra `.github/instructions/drizzle.instructions.md` e observe como ele referencia outros arquivos e exemplos.

> [!NOTE]
> A seção **Code formatting requirements** ainda não exige documentação no código. Nas próximas etapas, você adicionará comentários TSDoc e cabeçalhos de arquivo.

## Criar uma branch

1. Retorne ao codespace.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie e selecione uma branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat antes da atualização

> [!TIP]
> **Abrir o Copilot Chat**
>
> Retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat**.

1. Feche abas abertas desnecessárias.
2. Abra `src/lib/publishers.ts`.
3. Selecione **Agent** no menu de agentes.
4. Envie:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Revise as alterações propostas.
6. Observe que o helper usa convenções da camada de dados, mas pode não incluir comentários TSDoc ou um cabeçalho no início do arquivo.

## Adicionar um novo padrão no repositório

1. Abra `.github/copilot-instructions.md`.
2. Localize **Code formatting requirements**.
3. Logo abaixo, adicione:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

## Executar novamente o prompt

1. Selecione **New Chat** no Copilot Chat.
2. Abra `src/lib/publishers.ts`.
3. Envie novamente o mesmo prompt usado antes.
4. Observe que o arquivo pode começar com um bloco semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Observe também que a função pode incluir um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

## Confirmar as instruções e enviar a branch

1. Execute `git status`.
2. Adicione os arquivos relevantes:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

## Criar e mesclar um pull request

1. Peça ao Copilot que encontre a issue relacionada às instruções e crie um PR associado:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

2. Autorize as ações solicitadas pelo Copilot.
3. Peça que mescle o PR e retorne localmente à `main`:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

## Resumo e próximos passos

Você observou como o Copilot usa arquivos de instruções e aplicou um novo padrão a um helper real. Em seguida, verá essas instruções em ação no [modo de agente][next-lesson].

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Melhores práticas para instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas][copilot-instructions-five-tips]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
