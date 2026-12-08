---
title: "演習 5 - GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスを改善し、機能を追加する複数のタスクで GitHub Copilot を使いました。コードへのドキュメント追加、デザイン チームが反復して改善する関連ゲーム機能、高コントラストとライト モードの切り替え機能を含むアクセシビリティ対応を Copilot に依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを送って改善しましょう。

### シナリオ

これまでに何度も説明したように、生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードを必ずレビューし、通常の DevOps プロセスに沿って作業します。ここでは、作成したドキュメント、関連ゲーム機能、アクセシビリティ機能に関する GitHub Copilot の提案をレビューしてから、チームのほかのメンバーにもレビューを依頼します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ監視されない状態でタスクを実行するため、安全性を保つためのセキュリティ制約があります。

- Copilot はリポジトリへの読み取りアクセス権だけを持ち、書き込みアクセス権は作業用のブランチに限られます。
- Cloud agent は GitHub Actions 内で動作し、作業用に分離された一時的な環境を作成します。
- GitHub Actions ワークフローを実行するには、人間による承認が必要です。
- MCP サーバーを含む[外部リソースへのアクセスは、既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

最初に、GitHub Copilot cloud agent が作成した 1 つ目のプルリクエスト (PR) を確認します。コードにドキュメントを追加するタスクです。GitHub.com の標準的な PR インターフェイスを使って確認します。

> [!NOTE]
> PR を開くと、GitHub Copilot がファイアウォールによってブロックされているという警告が表示される場合があります。Copilot は、外部 MCP サーバーへの接続を含む外部リソースへのアクセスが既定で制限されているため、この表示は**想定どおり**です。必要であれば、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、プルリクエストの一覧を開きます。
3. **不足しているドキュメントの追加** など、同様のタイトルが付いたプルリクエストを開きます。

> [!NOTE]
> Copilot がまだタスクに取り組んでいる場合、プルリクエストのタイトルに **[WIP]** が付いています。その場合は、Copilot の作業が完了するまで待ちます。数分かかることもあるので、休憩したり、これまでに学んだことを振り返ったりしてください。

4. プルリクエストの準備ができたら、**Files changed** タブを選択して変更をレビューします。

   ![変更されたファイルのタブ](../../../_images/shared-pr-files-changed.png)

5. 新しく更新されたコードを確認します。TSDoc のドキュメント コメントなどが追加されています。変更内容は状況によって異なります。

   変更を確認しながら、TSDoc のドキュメント コメント、TypeScript の規則、ファイル コメント ヘッダーを確認します。これらは演習 2 の最初に確認したカスタム指示ファイルによって追加されています。

6. 更新内容を確認して問題がなければ、**Conversation** タブに戻り、下にスクロールします。
7. 一部のワークフローで承認が必要であることを示す表示を探します。
8. ワークフローの承認が必要な場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する画面](../../../_images/shared-approve-workflows.png)

9. プルリクエストのチェック セクションにワークフローがキューに登録されたことが表示されます。問題がなければ、単一 Astro アプリのプロジェクト チェックに成功します。完了まで数分かかることがあります。

## GitHub Copilot に変更を依頼する

プルリクエストで Copilot とやり取りできるのは、作業を依頼するときだけではありません。チーム メンバーに依頼するのと同じように、プルリクエストのコメントやコードのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認し、対応するためのセッションを開始します。結果は確定的ではないため、必ず同じ結果になる依頼文は指定できません。Copilot に変更を依頼する例を次に示します。

- 各コード ファイルの先頭に、ファイルの役割を説明するコメント ヘッダーを追加する。
- TypeScript と Astro のファイルに TSDoc のドキュメント コメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. 上の例などを参考に、コードのドキュメントについて Copilot に変更を依頼するコメントを追加します。通常のユーザーと同じように **@copilot** をメンションします。
2. **View Session** を選択して、Copilot が作業する様子を確認します。Copilot は変更のために新しいセッションを開始します。
3. **Back to pull request** を選択すると、プルリクエストに戻れます。

   ![プルリクエストに戻る画面](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が完了すると、プルリクエストに新しいコミットが表示されます。
5. **Files changed** タブを選択して変更を確認します。

満足するまで繰り返し改善できます。問題がなければ、PR をドラフトからレビュー可能な状態に変更して、`main` ブランチにマージします。

![PR をレビュー可能な状態に変更する画面](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲームの詳細ページに関連ゲームを表示する Issue を解決するため、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、同様のタイトルが付いた PR を選択します。
4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 更新内容を確認して問題がなければ、**Conversation** タブに戻り、下にスクロールします。
6. 一部のワークフローで承認が必要であることを示す表示を探します。
7. ワークフローの承認が必要な場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する画面](../../../_images/shared-approve-workflows.png)

8. プルリクエストのチェック セクションにワークフローがキューに登録されたことが表示されます。問題がなければ、単一 Astro アプリのプロジェクト チェックに成功します。完了まで数分かかることがあります。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストすることもできます。Codespace に移動してターミナルを開き、次のコマンドを実行します (`<branch-name>` は Copilot が作成したブランチ名に置き換えます。例: **copilot/fix-8**)。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot が関連ゲーム機能を作成しました。前と同じように、Copilot cloud agent に追加の変更を依頼して反復できます。たとえば、表示する関連ゲームの数を調整したり、コメント ヘッダーと TSDoc のドキュメント コメントを追加したりできます (このタスクはカスタム指示を更新する前に割り当てたことを思い出してください)。**Conversation** タブに新しいコメントを追加すると、Copilot が内容を確認し、新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタムエージェントを使って実装した機能を確認します。この PR には、演習 3 で依頼した高コントラスト モードと、演習 4 のミッション コントロールから追加を依頼したライト モードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、同様のタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだタスクに取り組んでいる場合、プルリクエストのタイトルに **[WIP]** が付いています。その場合は、Copilot の作業が完了するまで数分待ちます。

4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注意します。
   - モード切り替え用の UI コンポーネント。
   - ユーザー設定を保存するためのローカル ストレージの使用方法。
   - 高コントラスト モードとライト モードの CSS またはスタイルの変更。
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)。
   - モードの切り替えを管理する JavaScript/TypeScript コード。

6. 更新内容を確認して問題がなければ、**Conversation** タブに戻り、下にスクロールします。
7. 一部のワークフローで承認が必要であることを示す表示を探します。
8. ワークフローの承認が必要な場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する画面](../../../_images/shared-approve-workflows.png)

9. プルリクエストのチェック セクションにワークフローがキューに登録されたことが表示されます。問題がなければ、単一 Astro アプリのプロジェクト チェックに成功します。完了まで数分かかることがあります。
10. **任意:** Codespace でこのブランチに切り替え、アクセシビリティ機能を手動でテストできます。Codespace に移動してターミナルを開き、次のコマンドを実行します (`<branch-name>` は Copilot が作成したブランチ名に置き換えます)。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    その後、アプリケーションを起動し、ブラウザーで高コントラスト モードとライト モードの切り替えを試します。ページを再読み込みしても設定が保存されることを確認します。

アクセシビリティ カスタムエージェントによって、Copilot がアクセシビリティのベスト プラクティスに沿って機能を実装できたことを確認してください。アクセシビリティに関する懸念や改善点があれば、前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 委任を続ける

cloud agent に実際のバックログ項目を渡して別の作業に取り組むと、cloud agent の効果を活用できます。習慣にするため、さらにいくつか Issue を作成して Copilot に割り当ててみましょう。次のような案があります。

- ゲームの詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent のハーネスを完了しました。これらのレッスンを通じて、次のことを行いました。

- **リポジトリに含まれるカスタム指示ファイルを確認し、cloud agent の出力に指示が反映されることを後から確かめました。**
- **Issue を Copilot cloud agent に割り当て、非同期で環境を準備し、計画して、作業する様子を確認しました。**
- **アクセシビリティ用のカスタムエージェントを作成して使用し、高コントラスト モードとライト モードの切り替え機能を追加しました。**
- **Copilot エージェント ページをミッション コントロールとして使い、アクセシビリティ セッションを監視して指示しました。**
- **cloud agent のプルリクエストをレビューして反復し、変更を依頼するために `@copilot` をメンションし、ワークフローを承認しました。**

## レビューと次のステップ

Cloud agent のハーネスを完了しました。ほかのハーネスでは、今回学んだ内容を別の環境で実践できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat のエージェント モードと MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan モードと Autopilot モード、エージェント スキル、QA カスタムエージェント、Playwright MCP、Agent Merge、任意の `/delegate` による cloud agent への連携を使い、ターミナルから 2 つの変更をレビューして反映します。

自分のリポジトリでも、次のような取り組みを試してください。

- リファクタリングやテスト範囲の拡大に関する Issue を cloud agent に割り当てる。
- 別の分野向けのカスタムエージェントを作成する。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
