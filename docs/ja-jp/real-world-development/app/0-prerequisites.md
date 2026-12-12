---
title: "レッスン 0 - 前提条件"
description: "GitHub Copilot app のレッスンに向けて、Tailspin Toys プロジェクト用に Node.js をインストールし、テンプレートからリポジトリのコピーを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot app は、Copilot と GitHub のためのデスクトップアプリケーションです。issue とプルリクエストにすばやくアクセスでき、GitHub Copilot を使った開発もできます。このワークショップでは、自分のコンピューターで GitHub Copilot app を使い、Astro で構築された Tailspin Toys アプリを更新します。始める前に、ローカル環境に Node.js をインストールし、Copilot app をセットアップします。

このレッスンでは、次のことを行います。

- プロジェクトのテストをコンピューターで実行できるように Node.js をインストールする。
- テンプレートから Tailspin Toys プロジェクトの自分用コピーを作成する。

## Node.js をインストールする

いくつかのレッスンでは、エージェントに機能を構築して、Tailspin Toys のテストスイートをローカルで実行するよう依頼します。プロジェクトに必要なランタイムは **[Node.js][nodejs]** だけです。現在の **LTS** リリースをインストールします。

どのプラットフォームでも、公式インストーラーを使うのが最も簡単です。

1. Windows Terminal、macOS のターミナルなど、普段使っているターミナルを開きます。
2. 次のコマンドを実行し、インストール済みの Node.js のバージョンを確認します。

    ```shell
    node --version
    npm --version
    ```

3. 両方のコマンドが成功し、Node.js のバージョンがプロジェクトの README と `package.json` に記載された要件を満たす場合は、次のセクションに進みます。

> [!TIP]
> Node.js がインストールされていない場合、または更新が必要な場合のみ、次の手順を行います。

4. [Node.js のダウンロードページ][node-download]を開きます。
5. 使用しているオペレーティングシステム向けの **LTS** ビルドをダウンロードします。
6. インストーラーを実行し、既定の設定を受け入れます。Windows では **Add to PATH** を選択したままにします。
7. インストール後、新しいターミナルウィンドウを開きます。
8. 新しいターミナルウィンドウで次のコマンドを実行し、インストールを確認します。

    ```bash
    node --version
    npm --version
    ```

9. インストール済みの Node.js と npm のバージョンが表示されます。

> [!IMPORTANT]
> Copilot app のエージェントも `node --version` と `npm --version` を実行できる必要があります。普段のターミナルで成功しても、app から使えるとは限りません。Node.js のインストールや PATH の変更後は、app を完全に終了して再起動してください。セッションでどちらかのコマンドが引き続き失敗する場合は、続行する前に[セッション環境のトラブルシューティング手順][session-environment]を確認してください。

> [!IMPORTANT]
> 各 worktree でも、E2E チェック用にプロジェクトの依存関係と Playwright Chromium が必要です。worktree を準備するときは Tailspin Toys リポジトリの README に従い、インストールの許可を求められた場合は内容を確認してください。

## ラボ用リポジトリをセットアップする

Tailspin Toys プロジェクトの自分用コピーを使います。[テンプレートリポジトリ][template-repository]から作成してください。新しいリポジトリにはラボに必要なファイルがすべて含まれており、app のインストール時に接続します。

1. 新しいブラウザーウィンドウで、このラボの GitHub リポジトリ `https://github.com/github-samples/tailspin-toys` に移動します。
2. ラボリポジトリのページで **Use this template** ボタンを選択し、次に **Create a new repository** を選択して、自分用のリポジトリを作成します。

    ![ドロップダウンで Create a new repository が選択された Use this template ボタン](../../../_images/app-0-use-template.png)

3. GitHub または Microsoft が主催するイベントでワークショップを受講している場合は、メンターの指示に従ってください。それ以外の場合は、GitHub Copilot を利用できる組織に新しいリポジトリを作成します。

    ![github-samples/tailspin-toys をテンプレートに指定し、リポジトリ名を入力した Create a new repository フォーム](../../../_images/app-0-create-repository.png)

4. 作成したリポジトリのパス (**organization-or-user-name/repository-name**) を控えてください。ラボの後半で使用します。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub issue のバックログが自動で作成されます。ワークショップではこの issue を使って作業します。自分で issue を登録する必要はありません。

新しいワークショップテンプレートを使ってください。リポジトリの指示、アプリケーションのコード、テスト、`quality-checks` スキル、既存のキャンバス拡張機能が含まれています。ワークショップ中にスキルをカスタマイズし、QA エージェントを作成します。古いコピーを使用する場合は、必要なファイルが含まれていることを進行役に確認してください。

## まとめと次のステップ

セットアップが完了しました。このレッスンでは、次のことを行いました。

- コンピューターでプロジェクトのビルドとテストを実行できるように Node.js をインストールした。
- テンプレートから Tailspin Toys リポジトリの自分用コピーを作成した。

次は、[GitHub Copilot app をインストール][next-lesson]し、作成したリポジトリを接続して、ワークスペースを確認します。

## リソース

- [Node.js をダウンロードする][node-download]
- [テンプレートからリポジトリを作成する][template-repository]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#issue-からセッションを開始する
