---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、Copilot cloud agent にユーザー体験の向上や機能追加を目的とする 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。[GitHub.com のエージェント ページ][agents-page]もその 1 つです。このミッション コントロールでは、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに指示を出して作業の方向を導いたりできます。

このレッスンでは、次の内容を学びます。

- エージェント ページで cloud agent のタスクを監視します。
- 進行中のセッションに追加機能を依頼します。

## シナリオ

ハイコントラスト モードの作成をエージェントに割り当てた後、チームはライトモードも追加する良い機会だと考えました。サイトのスタイルと切り替え機能をすでに変更しているため、併せて実装するのが合理的です。ハイコントラストに加えてライトモードも実装するよう、エージェントの作業を調整します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン領域と左側の領域にあるタスク一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
   - コードのドキュメントを更新する
   - ゲームを変更する API を生成する
   - Web サイトにハイコントラスト モードを追加する
3. 実行中のタスクを 1 つ選択します。Copilot が行った操作を確認します。次のような手順が含まれます。
   - リポジトリからコードをチェックアウトする
   - Copilot が作業する環境を作成する
   - MCP サーバーをセットアップする
   - 割り当てられたタスクを完了するため、さまざまな操作を実行する

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) の領域も確認します。ここから PR と変更されたファイルを確認し、作業をさらに監視できます。

## Cloud agent に指示を出す

実行中のタスクを確認できたので、Copilot がハイコントラスト モードに取り組んでいる間に、ライトモードの切り替えも追加するよう依頼します。

1. ハイコントラスト モードを追加するセッションを選択します。Copilot が付けた名前や作業状況によって、正確なタイトルは異なります。

   ![ミッション コントロールのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを追加します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![agents ページの cloud agent タスクで、作業中のセッションに指示を出すダイアログが強調表示されたスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に取り込むことを確認します。

## Copilot に作業を任せる

前と同じように、Copilot は更新されたタスクに取りかかります。プロンプトを送信した時点で実行中だった手順を完了した後、新しい依頼を作業の流れに取り込みます。

前回と同じく、完了まで数分かかります。その間に、ここまでに学んだことや確認したことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して案内する中心的な場所である Copilot agents ページを確認しました。このミッション コントロールでは、実行中および完了したタスクを追跡し、作業内容をレビューして、進行中のタスクに指示を出して範囲を調整したり追加のガイダンスを提供したりできます。

次の内容を確認しました。

- ミッション コントロールとエージェント ページを使って、cloud agent のタスクを監視しました。
- 進行中のセッションに指示を出し、追加機能を依頼しました。

Copilot がアクセシビリティ機能の作業を終えたら、[作成されたプルリクエストを改善します][next-lesson]。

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
