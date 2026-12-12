---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、ユーザーエクスペリエンスの改善や機能の追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業するよう設計されていますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。たとえば、GitHub.com の[エージェントページ][agents-page]を使うと、開いているプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。実行内容を調べたり、進行中のセッションに指示を追加したりできます。

このレッスンでは、次のことを行います。

- エージェントページで cloud agent のタスクを監視する。
- 実行中のセッションに指示を送り、機能を追加する。

## シナリオ

高コントラストモードの作成をエージェントに割り当てた後、チームはライトモードも追加する良い機会だと気づきました。サイトのスタイルを更新して切り替え機能を追加するため、どちらも一緒に実装するのが合理的です。高コントラストモードに加えてライトモードも追加するよう、エージェントの作業に指示を出します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインの両方にあるタスク一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
    - コードベースのドキュメントを更新する。
    - ゲーム変更用の API を生成する。
    - Web サイトに高コントラストモードを追加する。
3. 実行中のタスクを選択します。Copilot が実行した作業を確認できます。次のような処理が含まれます。
    - リポジトリからコードをチェックアウトする。
    - Copilot の作業環境を作成する。
    - MCP サーバーをセットアップする。
    - 割り当てられたタスクを完了するためのさまざまな処理を行う。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や実行方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認してください。PR と変更されたファイルを確認し、作業状況をさらに監視できます。

## cloud agent に指示を送る

実行中のタスクを確認できたので、高コントラストモードの作業中にライトモードの切り替えも追加するよう Copilot に依頼します。

1. 高コントラストモードの追加に関するセッションを選択します。Copilot が付けた名前や作業状態によって、タイトルは異なります。

    ![mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot が作業中のセッションに指示するダイアログが強調表示された、agents ページの cloud agent タスク画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に取り込む様子を確認します。

## Copilot に作業を続けてもらう

これまでと同様に、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中のステップが終わると、リクエストを取り込んで作業を続けます。

今回も数分かかります。休憩を取り、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent の監視と案内の中心となる Copilot agents ページを学びました。この mission control で、進行中と完了済みのタスクを追跡し、実行中の作業をレビューして、進行中のタスクに指示を追加できます。

次の概念を学びました。

- mission control とエージェントページで cloud agent のタスクを監視する。
- 進行中のセッションに追加機能を依頼する。

Copilot がアクセシビリティ機能を実装している間に、[Copilot が作成したプルリクエストを反復改善する][next-lesson]方法を学びましょう。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
