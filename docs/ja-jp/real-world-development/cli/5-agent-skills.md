---
title: "レッスン 5 - quality-checks スキルをカスタマイズして使う"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズして、絞り込み機能の検証に使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことだけが開発ではありません。手動でコードの動作を確認し、指示ファイルを使ってコーディング標準に従うようにしました。では、テストや lint、継続的インテグレーション (CI) のほかの作業はどうでしょうか。

このようなタスクには、**エージェント スキル**が適しています。スキルを使うと、こうした作業を適切に実行する方法を Copilot に伝えられます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` スキルを確認します。
- 結果の形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys では、ユニットテスト、lint、型チェックに `quality-checks` スキルを使っています。結果を読みやすくするため、レポートを改善したいと考えています。

## 指示、スクリプト、リソース

エージェント スキルには、再利用可能なタスクの指示、実行可能なスクリプト、エージェントが必要に応じて読み込む補助リソースをまとめられます。基本的には、スキル名のフォルダーと、その中に置かれた `SKILL.md` で構成されます。Markdown ファイルには、スキルの名前と説明を定義する frontmatter、機能の概要、呼び出すタイミングの指針を記載します。スキルから実行するスクリプトや、ほかのリソースを含むサブフォルダーを追加することもできます。

> [!NOTE]
> スキルに追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルでは、プロジェクト内にある既存のコマンドを使うため、`SKILL.md` だけが含まれています。

チームで共有して再利用するため、スキルをプロジェクトの `.github/skills` フォルダーに置くことができます。また、ユーザーのスキル フォルダー `~/.copilot/skills` に置くこともできます。

## スキルを確認する

Tailspin Toys のチームがユニットテスト、lint、型チェックに使う `quality-checks` スキルを確認しましょう。

1. Codespace に戻ります。Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭にある `name` と `description` を読みます。説明によって、Copilot がスキルを呼び出すタイミングを判断します。
3. 指示を読み、テストと lint の手順を Copilot に伝える方法を確認します。
4. まだ **Results output formatting** セクションが含まれていないことを確認します。

## 変更を加える前にスキルを実行する

Copilot CLI から直接、または自然言語を使ってスキルを呼び出せます。まず、Copilot に 3 種類のチェックを実行してもらいます。

1. Interactive モードで絞り込みの会話に戻ります。
2. 次のプロンプトを使います。

   ```plaintext
   quality-checks スキルを使って、ユニットテスト、lint、型チェックを実行してください。
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

実行したチェック、成功したかどうか、ツールが報告した内容をまとめた、より分かりやすいレポートを作成します。スキルを更新しましょう。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## 結果レポートの形式

   完了後、実行したコマンドと、その結果が成功、失敗、ブロックのいずれかを報告します。ツールが報告した場合に限り、テスト件数、所要時間、エラー、警告、その他のメトリックを含めます。失敗やブロックがある場合は、次の対応を示します。スキップされたチェックや未完了のチェックを成功と記載しないでください。
   ```

3. ファイルは自動的に保存されます。

## 更新したスキルを実行する

更新した内容が反映されることを確認しましょう。Copilot CLI では、会話を再起動せずに編集後のスキルを再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 前とまったく同じプロンプトを使います。

   ```plaintext
   quality-checks スキルを使って、ユニットテスト、lint、型チェックを実行してください。
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比べます。

## まとめと次のステップ

既存のエージェント スキルをカスタマイズして使いました。このレッスンでは、次のことを行いました。

- ユニットテスト、lint、型チェックを実行する `quality-checks` スキルを確認しました。
- 結果の形式をカスタマイズしました。
- スキルを再読み込みして実行しました。

この変更は、機能の PR に含めます。次は、[Playwright MCP サーバーを使って][next-lesson] Copilot がサイトを直接操作できるようにします。

## スキルの例

次のコミュニティの例は参考資料であり、追加のタスクではありません。

- [Agent Skills の仕様][skill-spec]
- [コントリビューションのワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とスクリプトを含むエクスポートの例: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
