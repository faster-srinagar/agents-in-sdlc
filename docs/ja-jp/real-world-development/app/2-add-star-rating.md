---
title: "レッスン 2 - 星評価を追加する: すぐにできる改善"
description: "GitHub Copilot app で最初のエージェントセッションを開始し、ゲームカードに小さな変更を加えて、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

ワークスペースを確認して簡単なチャットを試しました。次は**エージェントセッション**を開始し、プロジェクトに最初の変更を加えます。小さな変更から始めましょう。ゲームのデータには星評価が含まれていますが、ホームページのゲームカードにはまだ表示されていません。エージェントに評価を表示するよう依頼し、変更をレビューして、最初のプルリクエストとしてマージします。

このレッスンでは、次のことを行います。

- エージェントセッションを開始し、セッションの構成を学ぶ。
- エージェントに小規模で範囲を絞った変更を依頼する。
- ワークスペースの差分ビューで変更をレビューする。
- アプリをローカルで実行し、ブラウザーで変更を確認する。
- 最初のプルリクエストを作成してマージする。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。しかし、ホームページのゲームカードにはタイトル、カテゴリ、発売元、説明しか表示されません。まず、エージェントに既存の評価を各カードに表示させます。これは小規模で独立した変更なので、最初のセッションにぴったりです。

## セッションの構成

**セッション**は、独立したワークスペースでエージェントと行う会話です。各セッションには専用の **Git worktree とブランチ**があります。このため、機能追加とバグ修正など複数の作業を同時に進めても、変更が競合しません。セッションはサイドバーにリポジトリごとに表示されます。セッションを選択すると、その会話に切り替わります。

セッションには、エージェントとの**会話**、ファイルを調査して編集するエージェントの**ツール操作**、差分を含む**変更されたファイル**の一覧が表示されます。

## セッションを開始して変更を依頼する

プロジェクトを確認して機能を実装するため、新しいセッションを開始します。[app のセットアップ][prior-lesson]で、GitHub リポジトリからプロジェクトを追加しました。そのリポジトリで新しいセッションを作成し、変更を依頼します。

1. GitHub Copilot app に戻るか、app を開きます。
2. サイドバーの上部にある **+** を選択してセッションを開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. プロンプトボックスの下で、新しい working tree と **Interactive** モードを選択します。次のプロンプトを使って変更を依頼します。

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. <kbd>Enter</kbd> を押して、プロンプトを Copilot に送信します。

Copilot app はまず新しい worktree (プロジェクトの分離されたコピー) を作成します。次にプロジェクトを調べ、新機能の追加に必要なファイルを見つけてコードを作成します。Copilot app を使った最初の機能追加が完了しました。

## 差分をレビューする

小さな変更でも、AI が生成した変更はすべてマージ前にレビューしてください。Copilot app で変更を確認しましょう。

1. app の右上にある **Toggle review panel** を選択します。開いたパネルで **Changes** を選択すると、変更されたファイルと差分が表示されます。

    ![Create PR の右側に Toggle review panel ボタンがある GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲーム詳細を表示する主要ファイルである `GameCard.astro` にコードが追加されていることを確認します。評価があれば表示し、`starRating` が `null` の場合は `No rating yet` を表示する小さなブロックです。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot を含むすべての生成 AI ツールは、確定的ではなく確率的に動作するため、生成されるコードは上記の例と異なる場合があります。大まかな動作が一致していることを確認してください。

## 変更を確認する

ブラウザーを開く前に、エージェントが実行した自動チェックの結果を確認します。数値の `starRating` と、`null` の場合の表示をテストで確認していることを確かめてください。前提条件が不足していたり、チェックがスキップされたりした場合、成功とは見なせません。インストールの許可を求められた場合は、承認前に内容を確認してください。

コードを読むだけで動作すると決めつけず、Copilot に Web サイトを開いてもらい、更新された UI を確認します。Copilot に Web サイトを起動させ、ブラウザーキャンバスで開きます。

> [!TIP]
> キャンバスは、Copilot app 内で使えるインタラクティブなウィジェットです。後でカスタムキャンバスを確認して作成しますが、ここでは組み込みのブラウザーキャンバスを使います。

1. 次のプロンプトを使って、Copilot にアプリを起動してブラウザーキャンバスで開くよう依頼します。

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. 少し待つとアプリが起動し、Copilot app 内にブラウザーウィンドウが表示されます。
3. 評価があるゲームカードに、5 段階の評価が表示されることを確認します。
4. 終了したら、次のプロンプトを使って Copilot に、このセッションで起動した開発サーバーを停止させます。

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 最初のプルリクエストを作成してマージする

機能が完成しました。新しいコードを既存のコードベースにマージするため、プルリクエスト (PR) を作成します。

1. 右上にある **Create PR** を選択します。
2. プロンプトが表示されたら、**Sign in with your browser** を選択し、認証手順に従います。
3. PR を作成する前に一致する issue が必要であると Copilot が説明した場合は、その手順に従うよう確認します。
4. Copilot が PR を作成します。
5. チャットのすぐ上にある **PR** バブルを選択すると、レビュー用のペインで PR を開けます。ここで必要に応じて内容をレビューします。
6. 問題がなければ **Ready to merge** を選択します。
7. 表示されたダイアログで **Merge pull request** を選択して PR をマージします。

## まとめと次のステップ

GitHub Copilot app を使って最初の変更を完了しました。具体的には、次のことを行いました。

- エージェントセッションを開始し、セッションの構成を学んだ。
- エージェントにゲームカードの小規模で範囲を絞った変更を依頼した。
- ワークスペースの差分ビューで変更をレビューした。
- アプリをローカルで実行し、ブラウザーで星評価を確認した。
- PR 1 を作成し、チェックをレビューして明示的にマージした。

次は、フィルター issue から始め、Plan と Autopilot モードを使って、より大きな機能を実装します。[次のレッスン][next-lesson]に進んでください。

## リソース

- [GitHub Copilot app のエージェントセッションを操作する][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして構成する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
