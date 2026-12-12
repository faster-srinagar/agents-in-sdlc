---
title: "Aula 9 - Comandos slash no GitHub Copilot CLI"
description: "Explore comandos slash para gerenciar contexto, selecionar modelos, compartilhar sessões e delegar opcionalmente tarefas à nuvem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como em qualquer boa ferramenta de CLI, o GitHub Copilot CLI inclui vários comandos slash para interagir com ele. Esses comandos expõem funcionalidades avançadas, informações internas e opções adicionais de configuração. Você já usou `/diff`, `/mcp`, `/skills`, `/agent` e `/pr`. Agora vamos explorar alguns outros úteis.

Nesta aula, você irá:

- usar `/context` e `/compact` para entender como o Copilot gerencia o contexto da conversa.
- usar `/model` para conhecer os modelos disponíveis.
- aprender como `/share` pode exportar ou compartilhar uma sessão.
- explorar comandos opcionais para trabalho paralelo, worktrees e delegação ao agente de nuvem.

## Cenário

Você concluiu o fluxo principal do CLI. Agora veremos capacidades adicionais: gerenciamento de contexto, troca de modelos, compartilhamento de sessões e delegação opcional ao [Copilot cloud agent][about-cloud-agent].

## Explorar o contexto do Copilot CLI

Ao trabalhar em tarefas maiores ou mais complexas, você pode atingir o limite da janela de contexto do modelo. O Copilot CLI compacta automaticamente a conversa quando necessário, e você pode inspecioná-la ou compactá-la com comandos slash.

1. Volte ao Codespace e, se necessário, abra o Copilot CLI na raiz do repositório.
2. Digite:

   ```plaintext
   /context
   ```

3. Observe o modelo, o uso atual de tokens e como o contexto está dividido entre instruções do sistema, ferramentas, mensagens e espaço livre.
4. Compacte a conversa:

   ```plaintext
   /compact
   ```

5. Digite `/context` novamente e compare o resultado. Pode não haver uma mudança significativa se a conversa já estiver curta.

> [!NOTE]
> O Copilot CLI compacta automaticamente o contexto quando a janela fica cheia. Use `/compact` quando quiser escolher o momento. Use `/clear` ou `/new` ao mudar para uma tarefa não relacionada e iniciar uma conversa limpa.

## Escolher o modelo

Modelos diferentes têm pontos fortes diferentes, e desenvolvedores diferentes têm preferências diferentes. O Copilot CLI permite listar e selecionar o modelo desejado.

1. Digite:

   ```plaintext
   /model
   ```

2. Explore os modelos disponíveis e suas informações de uso.
3. Mantenha o modelo atual, selecione outro ou pressione <kbd>Esc</kbd> para fechar a lista.

## Compartilhar uma sessão

Trabalhar em equipe e compartilhar aprendizados ajuda todos a melhorar o uso das ferramentas de IA. O comando `/share` pode exportar uma sessão para um arquivo Markdown ou HTML, criar um link compartilhável ou publicar um gist no GitHub.

1. Digite `/help` e revise as opções de `/share` disponíveis na versão instalada.
2. Se quiser compartilhar esta sessão, escolha o destino adequado às suas necessidades, como `/share file` para uma exportação local em Markdown.
3. Revise o conteúdo exportado antes de enviá-lo a outras pessoas ou publicá-lo. Exportações de sessão podem incluir prompts, respostas e detalhes do projeto.

A publicação de link ou gist é opcional. Não publique conteúdo do repositório ou da conversa que sua equipe não pretenda compartilhar.

## Opcional: ampliar o trabalho ou delegar

O workshop principal está concluído. O Copilot CLI também oferece comandos para tarefas maiores:

- `/fleet` pode dividir subtarefas independentes entre subagentes e executá-las em paralelo.
- `/worktree` pode criar um worktree isolado do Git para uma tarefa separada.
- `/delegate` pode enviar uma tarefa ao Copilot cloud agent, que trabalha de forma assíncrona e pode abrir um pull request.

Esses comandos são opcionais porque podem criar worktrees ou trabalho remoto adicionais. Comece uma tarefa nova e bem definida antes de usá-los e revise o resultado pelo fluxo normal. Se quiser aprofundar o trabalho assíncrono com agentes, continue pelo [workshop do agente de nuvem][cloud-workshop].

## Resumo e próximos passos

Usar comandos slash no Copilot CLI permite configurar a ferramenta, compartilhar sessões e acompanhar o que ocorre nos bastidores. Nesta aula, você:

- usou `/context` e `/compact` para entender o gerenciamento de contexto.
- usou `/model` para explorar os modelos disponíveis.
- aprendeu como `/share` pode exportar ou compartilhar uma sessão.
- explorou comandos opcionais para trabalho paralelo, worktrees e delegação ao agente de nuvem.

Há mais comandos slash e muito mais para explorar com o Copilot CLI. Vamos concluir esta jornada [revisando o que aprendemos][next-lesson] e algumas próximas etapas.

## Recursos

- [Referência de comandos do Copilot CLI][cli-reference]
- [Gerenciamento de contexto no Copilot CLI][context-management]
- [Sobre o Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
