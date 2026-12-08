---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシ コード、実装する時間がなくバックログに残ったままの機能リクエストなどがあります。GitHub Copilot の cloud agent は、コードの更新や機能の追加などのタスクを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。これにより、時間のかかるタスクを委任して開発を加速し、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次のことを学びます。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- 範囲を明確に定義した Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys では、解決したい技術的負債があります。最初のサイトを作成した開発者がドキュメントを十分に整備しなかったため、ドキュメントがほとんどありません。まず、アプリケーションのエクスポート済み関数すべてに TSDoc のドキュメント コメントを追加したいと考えています。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリーの別のゲームを関連ゲームとして表示し、閲覧を続けられるようにします。まだ仕上げる必要はありませんが、ユーザー エクスペリエンス (UX) の受け入れテストに使える状態にしたいと考えています。この作業は現在ブロックされていますが、より優先度の高い Issue がほかにあります。

どちらも、優先度が下がりやすいタスクの例です。Copilot cloud agent に割り当てれば、非同期で作業を進めてもらい、開発者は別のタスクに集中できます。その後、戻って作業内容をレビューし、期待どおりであることを確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じように、バックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、いくつかの方法で作業を依頼できます。割り当てると、Copilot は進行状況を追跡するドラフト プルリクエストを作成し、環境を準備してタスクに取り組みます。作業中でも、完了後でも Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を適切に定めた指示の重要性

GitHub Copilot は魔法ではありません。考える作業を省略できるわけではありません。一見簡単そうな操作にも、詳しく調べると複雑な面があります。そのため、Copilot cloud agent に依頼するタスクの範囲を[慎重に定めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に進めて学び、試し、調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot の動作への影響を確認しました。カスタム指示の演習をすでに終えている場合は、`.github/copilot-instructions.md` を使ったことがあるでしょう。まだの場合は、ここで簡単に確認します。Copilot cloud agent に作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読むだけで確認し、後からその影響を見つけられるようにします。

GitHub の Web UI でリポジトリを開くか、起動済みの Codespace で次のファイルを確認します。

- `.github/copilot-instructions.md` — **Code standards** セクションを確認します。特に、TypeScript の規則と TSDoc のドキュメント コメントに関する指針に注目してください。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter を確認します。この指示は `**/*.test.ts` ファイルに適用されます。

次のセクションで `Code lacks documentation` という Issue を cloud agent に割り当てると、作成されたプルリクエストで、これらの指示ファイルから適用される TSDoc のドキュメント コメント、TypeScript の規則、ファイル コメント ヘッダーを確認できます。後の演習で PR をレビューするときに、改めて説明します。

## Copilot cloud agent 用の開発環境をセットアップする

誰がコードを書く場合でも、通常は適切な環境とセットアップ スクリプトが必要です。依存関係やツールがそろった状態で始めるためです。タスクを Copilot に割り当てる場合も同じです。Copilot はソフトウェア エンジニアのように作業を進めます。

Cloud agent は、作業環境に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定する[専用のセットアップ ワークフロー][setup-workflow]を作成し、作業開始前に実行することで、必要な開発ツールや依存関係を利用できるようにします。この演習では、ワークショップを進めやすくし、この仕組みを学べるように事前設定しています。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、単一 Astro アプリの移行とシードが済んだ SQLite データベースを Copilot が利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Copilot には操作用の独自トークンが付与されます。セットアップ手順に必要な最小限の権限を設定してください。
    permissions:
      # セットアップ手順の一部としてリポジトリをクローンする場合 (依存関係のインストールなど) は、`contents: read` 権限が必要です。クローンしない場合は、手順の完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL になりました)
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

      # ビルドとテスト用に、ローカル SQLite データベースを移行してシードします。
      - name: Set up the database
        run: npm run db:setup
```

GitHub Actions のほかのワークフローと同じ形式ですが、いくつか重要な点があります。

- `copilot-setup-steps` という名前のジョブが 1 つあります。このジョブは、Copilot がプルリクエストで作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot が実行するまで待たずに、正常に動作するかテストするのに便利です。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、多くのプロジェクトでは情報が古かったり、十分に整備されていなかったりします。こうした技術的負債は放置されがちで、生産性を下げ、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成が得意なので、このタスクを Copilot cloud agent に割り当ててみましょう。Copilot はバックグラウンドで必要なドキュメントを作成します。後の演習で作業内容をレビューします。

1. ブラウザーの新しいタブで、github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択して、新しい Issue を作成します。
5. **Title** に `コードのドキュメントが不足している` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   関数やメソッドの動作を明確にするうえで有用な場合は、TSDoc のドキュメント コメントを含めることが組織の要件です。しかし、最近の更新ではこの標準が守られていません。動作を理解するのに役立つ既存コードに、ドキュメント コメントを追加してください。
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

   ![Copilot を Issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: コードのドキュメントが不足している` のような内容です。新しい PR が一覧に表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot がタスク リストを作成したことを確認します。

> [!NOTE]
> Copilot のタスク リストが PR に表示されるまで、数分かかる場合があります。Copilot は事前に説明したワークフローを実行して環境を準備し、プロジェクトを分析して、問題に取り組む方法を決めています。

13. タスクリストと、実行予定の作業を確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot のセッションを表示する画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が確認できるよう、ブラウザーを更新する必要がある場合があります。

16. 実行中のセッションをスクロールして、Copilot の作業を確認します。コードを調べて状態を理解し、方針を考えるために作業を一時停止し、計画を決めてコードを作成する様子を確認できます。

この作業には数分かかる場合があります。Copilot cloud agent の主な目的の 1 つは、タスクを非同期で実行し、開発者が別の作業に集中できるようにすることです。この機能を活用するため、もう 1 つタスクを Copilot cloud agent に割り当ててから、アプリへの機能追加に取り組みます。

## ゲームの詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の大きな利点は、作業を分担できることです。デザイン チームのために関連ゲームのセクションを追加する作業にそれほど時間がかからないとしても、その時間を別のタスクに使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `ゲームの詳細ページに関連ゲームを表示する` と入力します。
6. **Description** に次の内容を入力します。

   ```markdown
   ゲームの詳細ページに関連ゲームを表示して、ユーザーがより多くのゲームを見つけられるようにします。デザイン チームは UX を検討し、受け入れテストを行いたいと考えています。要件は次のとおりです。

   - `src/lib/` にデータ アクセス ヘルパーを追加します。このヘルパーは指定されたゲームと同じカテゴリーのほかのゲームを返し、指定されたゲーム自体は除外します。
   - ヘルパーを使って、ゲームの詳細ページに「関連ゲーム」セクションを表示します。
   - 関連ゲームがない場合にも対応します。
   - 新しいヘルパー用のユニットテストを作成します。
   - PR を作成する前に、すべてのテストが成功することを確認します。
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

   ![Copilot を Issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

Issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことが分かります。

![目の絵文字で Copilot が Issue に取り組んでいることを示す画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot cloud agent はソフトウェア エンジニアと同じように作業するので、常に監視する必要はありません。作業の完了後にレビューできます。次は、カスタムエージェントの作成と使用に取り組みます。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。cloud agent に Issue を割り当てると、非同期で作業を進められます。技術的負債への対応、新しい機能の作成、別のフレームワークからのコード移行などに活用できます。

次の概念を学びました。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- 範囲を明確に定義した Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

cloud agent がバックグラウンドで作業している間に、カスタムエージェントの作成と使用に進みます。[Copilot cloud agent では MCP サーバー][cloud-agent-mcp]と、前のモジュールで学んだカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
