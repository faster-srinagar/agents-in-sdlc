---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、簡単なチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェントを使った開発向けのデスクトップアプリケーションです。GitHub Copilot CLI を基盤として GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。自分ですべての作業を行う代わりに、複数のエージェントを並行して操作し、それぞれ独立したワークスペースで繰り返し作業を自動化するワークフロー向けに設計されています。Node.js のインストールとプロジェクトの準備ができたので、次は app をインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインする。
- GitHub リポジトリからプロジェクトを app に追加する。
- バックログなど、ワークスペースの構成を確認する。
- app について質問し、簡単なチャットを試す。

## シナリオ

チームでは、増え続けるバックログに対応するため、AI エージェントの導入を進めています。Copilot app を使うと、issue の選択、エージェントの実行、変更のレビュー、プルリクエストのマージなどを一か所で行えます。このレッスンでは、アプリをインストールしてリポジトリに接続し、プロジェクトに関する会話を始める方法を学びます。

> [!NOTE]
> 対象の Copilot プランが必要です。Copilot Free、Copilot Student、または有料プラン (Pro、Pro+、Business、Enterprise) が利用できます。Copilot Business または Copilot Enterprise の場合、管理者が **GitHub Copilot app** のポリシーを有効にしている必要があります。

## GitHub Copilot app をインストールして構成する

GitHub Copilot app を使うには、まずインストールします。Windows、macOS、Linux 用のバージョンが用意されています。app をインストールして認証し、Tailspin Toys リポジトリを追加しましょう。

1. ブラウザーで [GitHub Copilot app のランディングページ][download-app]を開きます。
2. 使用しているプラットフォーム向けの app をダウンロードし、ランディングページに記載された手順に従ってインストールします。
3. インストール後、app を開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com アカウントでサインインします。データレジデンシーを使用する GitHub Enterprise Cloud の場合は、**GitHub Enterprise Cloud** を選択し、プロンプトが表示されたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使用する場合は、最初にクラウドアカウントでオンボーディングを完了します。その後 **Settings** を開き、**Accounts**、**Add account** の順に選択し、**GitHub Enterprise Server** を選択します。[Enterprise Server のサインインガイド][ghes-sign-in]にあるように、ブラウザーで app を認証する手順に従います。

5. オンボーディングでリポジトリを選択する画面が表示されたら、テンプレートから作成した Tailspin Toys リポジトリを選択します。リポジトリの選択をスキップし、オンボーディング後にプロジェクトを追加することもできます。
6. プロンプトが表示されたらテーマを選択し、オンボーディングを完了します。
7. サイドバーの **Sessions** でリポジトリを探します。すでに一覧にある場合は、再度追加する必要はありません。
8. リポジトリがまだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで控えた所有者名とリポジトリ名を使います。
9. リポジトリがサイドバーに表示されていることを確認します。ここで使用するレイアウトでは、`tailspin-toys` などのリポジトリフォルダーが **Sessions** の下にグループ化され、各リポジトリの下に個別のセッションが表示されます。

## ワークスペースを確認する

プロジェクトを接続したら、アプリの構成を確認します。サイドバーには主に次の項目があります。

- **New** — Copilot との新しいチャットセッションを開始します。
- **Pull requests** — app に統合された GitHub 機能で、プルリクエストを一覧表示、フィルター、レビューできます。CI の状態も確認できます。
- **Issues** — issue を一覧表示、フィルターし、issue からセッションを開始できます。
- **Automations** — スケジュールまたはオンデマンドで実行するエージェントタスクを保存します。ToDo リスト、定期的なプロジェクトの保守、定型作業などに便利です。まとめでは次のステップとして紹介しますが、ワークショップ内で行う演習ではありません。
- **Customize** — MCP サーバー、プラグイン、スキルなどを追加して Copilot app の機能を拡張します。ここでは Playwright MCP を構成します。
- **Chats** — 独自のブランチやワークスペースが不要な質問やブレインストーミング向けの軽量な会話です。最初のチャットを開始すると表示されます。表示されない場合は **Sessions** の横にある **+** を選択して、最初のチャットを始めます。
- **Sessions** — リポジトリフォルダーと、そのエージェントセッションをまとめます。`tailspin-toys` などのリポジトリ名を選択するとリポジトリビューが開き、リポジトリの下にあるセッションを選択するとその会話に戻ります。セッションごとに独立したワークスペースがあるため、変更が競合せずに複数の作業を同時に進められます。最初のセッションは星評価を追加するときに開始します。

ワークショップを進めながら、ワークスペースの使い方を学びましょう。

> [!TIP]
> 迷ったときは Copilot に質問してください。操作方法が分からない場合や実現可能か分からない場合は、Copilot が案内します。

### 登録済みのバックログを確認する

バックログのないプロジェクトはほとんどありません。Tailspin Toys も同様です。テンプレートからプロジェクトを作成したときに用意されたバックログを確認しましょう。

1. サイドバーの **Sessions** で、個別のセッションではなく Tailspin Toys のリポジトリフォルダーを選択します。リポジトリの上部ナビゲーションで **Issues** を選択します。
2. issue 番号を前提とせず、タイトルで次の issue を探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. issue を選択して詳細を読みます。各 issue からエージェントセッションを開始できます。最初の小さな変更を完了した後、フィルター機能の issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが自動的に表示されます。他のリポジトリの作業項目を確認するには、そのリポジトリを app に追加してください。

## 簡単なチャットを試す

app に慣れるには、*app 自体*について質問するのがよいでしょう。**簡単なチャット**を使うと、ブランチや worktree を作らずに質問やブレインストーミングができます。セッションを作成する必要がない、短時間の質問に適しています。

1. サイドバーの **Chats** の横にある **+** を選択し、新しいチャットを開きます。**Chats** がまだ表示されない場合は、**Sessions** の横にある **+** を選択して最初のチャットを開始します。その後、**Chats** が表示されます。
2. app 自身のセッションについて質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで応答を読みます。各セッションが独立した Git worktree で実行されるため、変更が競合せずに複数のエージェントを実行できます。会話を続けることも、新しいチャットを始めることもできます。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続してワークスペースを確認しました。次のことを行いました。

- app をインストールし、GitHub にサインインした。
- GitHub リポジトリからプロジェクトを追加した。
- ワークスペースの使い方を確認し、**Issues** で登録済みのバックログを見つけた。
- 簡単なチャットで短い質問をした。

次は、[最初のエージェントセッション][next-lesson]を開始し、ゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app を使い始める][getting-started]
- [GitHub Copilot app のエージェントセッションを操作する][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
