---
title: "レッスン 4 - カスタム命令で Copilot を導く"
description: "リポジトリの命令を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行する必要があるなら、その指針を Copilot が参照できるようにします。[命令ファイル][instruction-files]では、どのコードを書くかだけでなく、*どのように*構成するかも説明できます。フィルタリングを構築したので、Copilot が使った命令を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次の内容を学びます。

- リポジトリの命令とパス別の命令ファイルがエージェントにどのように渡されるかを確認します。
- コーディング標準を守るために命令ファイルを更新します。
- 命令ファイルがコードに与える影響を確認します。

## シナリオ

優れた開発会社である Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。内容は次のとおりです。

- コメントでは、コードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数では、目的、パラメーター、戻り値を TSDoc/JSDoc で説明します。該当する場合は、注入可能な `db` 引数も含めます。
- 再利用可能な Astro コンポーネントでは `Props` の契約を説明し、関連するコードの変更時にはコメントを最新の状態に保ちます。
- 既存の書式設定と lint のガイダンスを維持します。

命令ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを実行できるよう、適切な情報を提供します。

## 命令ファイル

カスタム命令を使うと、コンテキストや設定を Copilot に提供し、コーディングスタイルや要件を理解しやすくできます。コーディング規則、ライブラリ、コメントの書き方などを指定でき、より適切な提案やコードスニペットを得るのに役立ちます。リポジトリ全体、または特定のファイル種別に対する命令ファイルを作成できます。

命令ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリに関する**すべての**リクエストで Copilot に送られる、リポジトリ全体の命令ファイルです。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種別、タスクに対するガイドラインを記述します。

> [!NOTE]
> その他の命令形式やサポート状況は、環境によって異なります。特定の形式を使う前に、[カスタム命令のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム命令ファイルを確認する

この作業を始めやすくするため、スタータープロジェクトには命令ファイルがすでに含まれています。変更を加える前に、既存のファイルを確認し、影響を把握しましょう。

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイダンスを確認します。この命令は、リポジトリでの Copilot とのやり取りすべてに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データレイヤー、テストなどに関する命令があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、命令の適用対象を決める glob を指定しています。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの命令ファイルや既存プロジェクトファイルへのリンクを確認します。これにより、大きな命令セットを再利用しやすい小さなファイルに分割し、参考にする例を示せます。

## チームのガイダンスに合わせて命令ファイルを更新する

既存ファイルは良い出発点ですが、まだ不足があります。新しく生成する TypeScript に TSDoc コメントを追加するよう、中心となる `copilot-instructions.md` ファイルを変更します。

1. `.github/copilot-instructions.md` で **Code formatting guidance** というセクションを探します。およそ 35 行目にあります。
2. 最後の箇条書きとして、次を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの命令を読み込みます。更新した命令を読み込ませるには、会話のコンテキストを保持したまま終了して再開します。

1. フィルタリングの会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートから `game-filters-cli` ブランチにいることを確認し、保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたら、フィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスを適用するよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しく生成された TSDoc コメントがあり、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI がコンテキストを読み込む方法を確認し、機能に新しい標準を適用しました。このレッスンでは、次のことを行いました。

- リポジトリの命令とパス別の命令ファイルがエージェントにどのように渡されるかを確認しました。
- コーディング標準を守るために命令ファイルを更新しました。
- 命令ファイルがコードに与える影響を確認しました。

次は、再利用可能な `quality-checks` スキルを[カスタマイズして実行し][next-lesson]、lint とテストを一貫して実行できるようにします。

## リソース

- [Copilot CLI にカスタム命令を追加する][instruction-files]
- [カスタム命令のサポート][custom-instructions-support]
- [効果的なカスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
