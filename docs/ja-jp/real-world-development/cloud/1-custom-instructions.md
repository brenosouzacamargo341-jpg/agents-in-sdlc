---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot が知っておくべき背景情報がある場合は、コンテキストを参照できるようにします。[命令ファイル][instruction-files]を使うと、Copilot にタスクの内容だけでなく、*どのように*実行するかも伝えられます。

この演習では、次の内容を学びます。

- リポジトリのカスタム命令とパス別の命令ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot にどのように渡されるかを確認します。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用する新しい標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更前後を比較するプロンプトは実行しません。Copilot cloud agent は GitHub Issue に対して非同期で作業するため、リアルタイムで影響を比較するのが難しいためです。このハーネスの後半で、cloud agent が作成したプルリクエストをレビューするときに命令ファイルの効果を確認します。

## 命令ファイル

### シナリオ

優れた開発会社である Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。内容は次のとおりです。

- データレイヤーには、必ずユニットテストを用意します。
- UI はダークモードにし、現代的な見た目にします。
- TSDoc のドキュメントコメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

命令ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを実行できるよう、適切な情報を提供します。

### カスタム命令

カスタム命令を使うと、コンテキストや設定を Copilot に提供し、コーディングスタイルや要件を理解しやすくできます。コーディング規則、ライブラリ、コメントの書き方などを指定でき、より適切な提案やコードスニペットを得るのに役立ちます。リポジトリ全体、または特定のファイル種別に対する命令ファイルを作成できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリの**すべて**のリクエストで Copilot に送られる、単一の命令ファイルです。Copilot へのチャットや CLI のほとんどのリクエストに関係する、プロジェクト全体の情報を記載します。技術スタック、構築しているものの概要、ベストプラクティス、全般的なガイダンスなどが含まれます。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル種別に対して作成できます。TypeScript や Astro などの特定言語や、UI コンポーネントまたはユニットテストの作成などのタスクに関するガイドラインを記載できます。

> [!NOTE]
> IDE では、命令ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの命令と、`applyTo` フロントマターを持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準に基づく命令ファイルにも対応しています。詳細は[カスタム命令のサポート][custom-instructions-support]を確認してください。

### 命令ファイルを管理するためのベストプラクティス

命令ファイルの作成について詳しく説明することは、このワークショップの範囲外です。ただし、サンプルプロジェクトには一般的な方法を示す例が含まれています。基本的な方針は次のとおりです。

- `copilot-instructions.md` には、構築しているものの説明、プロジェクトの構造、全般的なコーディング標準など、プロジェクトレベルのガイダンスを記載します。
- `*.instructions.md` ファイルには、ファイルの種類 (ユニットテスト、Astro コンポーネント、データレイヤーなど) や、特定のタスクに対する命令を記載します。
- 自然な言葉を使い、明確なガイダンスと、望ましいコードおよび望ましくないコードの例を示します。

命令ファイルの作り方に唯一の正解がないのと同じように、AI の使い方にも唯一の正解はありません。プロジェクトに合う方法は、試行錯誤を通じて見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトに、充実した命令ファイルを用意しましょう。このプロジェクトのファイルを確認すると、[UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの命令が含まれています。
>
> Copilot に命令ファイルを生成してもらうこともできます。各環境で手順は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。このワークショップでは、必要な箇所で各環境の手順を説明します。
>
> テンプレートや出発点を探している場合は、命令ファイル、カスタムエージェントなどのリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリに含まれる命令ファイルを読んでみましょう。中核となる `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** のガイダンスもあります。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどに関する命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、リポジトリのルートからの相対パスとして命令の適用対象を決める glob を指定しています。ここでは、`**/*.test.ts` に一致するファイルなど、TypeScript のテストファイルが対象です。
5. このプロジェクトでユニットテストを作成するための命令を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの命令ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きな命令セットを再利用しやすい小さなファイルに分割し、コード生成時の参考例を Copilot に示すことができます (リンク先はリポジトリのルートではなく、命令ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で、TSDoc のドキュメントコメントとファイルコメントのヘッダーに関するルールを追加します。

## リポジトリ全体に適用する標準を追加する

次の手順で、ここで行う唯一の編集を行います。コード内に TSDoc のドキュメントコメントとファイルレベルのコメントヘッダーを記載するプロジェクト全体のルールを追加します。cloud agent は、このハーネスの後半で割り当てる Issue に取り組むときに、このルールを適用します。

編集の前に、作業用のブランチを作成します (cloud agent は Issue の対象となるブランチから命令を読み込みますが、変更をきちんとコミットします)。

1. codespace のターミナルから、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前に説明したように、`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を提供するファイルです。コードの提案を改善するために、リポジトリのコーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準は記載されていますが、コード内のドキュメントに関するルールはありません。そのため、生成されたヘルパーにドキュメントコメントがありませんでした。
3. 既存の標準の直後に、次の Markdown 行を追加し、ファイルコメントのヘッダーと TSDoc のドキュメントコメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリレベル (`.github/copilot-instructions.md`) に全般的なガイダンスを記載したり、特定の言語、ファイル種別、タスクに対して `*.instructions.md` ファイルを作成したりできます。追加したドキュメントコメントのルールのように、プロジェクト全体に適用する標準はリポジトリレベルのファイルに記載します。

## 命令の更新をコミット、プッシュ、マージする

Cloud agent は、Issue の対象ブランチにある命令ファイルを読み込みます。次の演習で Issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。命令を cloud agent に適用させるには、変更を `main` にマージする必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で割り当てる Issue に取り組むとき、cloud agent はこの命令を読み込みます。

> [!TIP]
> このワークショップでは `main` で直接作業したい場合、ブランチの作成は省略して `main` に直接コミットできます。ここでは実際のプロジェクトで行う手順に近づけるために、ブランチを使っています。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加しました。このハーネスの残りの演習で、cloud agent が作成するプルリクエストをレビューするときに、その標準が適用されていることを確認できます。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [効果的なカスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
