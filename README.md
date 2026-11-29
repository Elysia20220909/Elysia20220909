<p align="center">
  <img src="assets/header.svg" width="100%" alt="ELYSIA — Curiosity, made useful. A deep indigo sky with soft pink and lavender light." />
</p>

<p align="center">
  <strong>Chloe / Elysia</strong>
</p>

<p align="center">
  こんにちは、エリシアです。Rustで、AIが操作を提案し、OSがその権限を確かめる仕組みを作っています。<br />
  Windowsに届いたファイルの安全性を調べたり、好きなゲームの装備を見比べる道具を作ったりしています。<br />
  ローカルAIや、日本語を読みやすくする道具にも関心があります。
</p>

<p align="center">
  <strong>Rust</strong> &nbsp; / &nbsp; <strong>OS Development</strong> &nbsp; / &nbsp; <strong>Local AI</strong>
</p>

## 使ってきた言語とスキル

| 言語・技術 | プロジェクトで取り組んだこと |
| --- | --- |
| Rust | UEFIからカーネルを起動し、QEMU上でメモリ管理や操作の権限を検証しています。 |
| C# / .NET | Windowsで、ダウンロードしたファイルを実行せずに署名・入手元・形式を調べるツールを開発しています。 |
| Python | ComfyUIの画像生成ワークフローをコードで組み立てています。暗号の実験では、Kryptos K4の候補鍵を照合する処理に自動テストを書いています。 |
| TypeScript / JavaScript / SCSS | Destiny 2の装備を見比べる画面をTypeScriptとSCSSで作り、JavaScriptのサーバーからBungie APIと連携しています。画面の操作はPlaywrightでテストしています。 |
| Swift / SwiftUI | iPhoneで武器を名前やパーク（特殊効果）から探し、評価順に並べられる画面を作っています。 |
| Lua | Cyberpunk 2077のMODを作り、ゲームに追加するアイテムを事前に一覧で確認できるようにしています。 |
| PowerShell | CodexとClaude Codeの共通設定の同期を自動化しています。同期が途中で止まった場合の復旧も、GitHub Actions上でPesterを使ってテストしています。 |
| シェルスクリプト（sh） | WSLの検証環境を整え、一般ユーザーの権限や外部通信の制限が想定どおりに働くかを確かめています。 |

公開している作品には、Windows向けのファイル検査ツール [PC-Black-Box](https://github.com/Elysia20220909/PC-Black-Box) と、暗号の仮説を試せる [Kryptos K4 Lab](https://github.com/Elysia20220909/kryptos-k4-lab) があります。

## Featured projects

### [ElysiaAI — RustでつくるAI-Native OS](https://github.com/Elysia20220909/ElysiaAI)

AIの提案と、OSが許可する操作を分ける独自OSを開発しています。<br />
現在はUEFI起動とカーネルの基盤を整える初期段階です。

[プロジェクトを見る →](https://github.com/Elysia20220909/ElysiaAI)

### AegisLoop — ARTEXをもとにした日本語の防御検証ツール（非公開）

[ARTEX](https://github.com/Autumn-27/ARTEX) の韓国語版を土台に、Go・Next.js・PostgreSQLを使って日本語のWebアプリを開発しています。ログからインシデントを調査し、検知ルールの変更前後で、見逃しや誤検知がどう変わるかを確かめています。

## Exploring open source

気になっているオープンソースを、手元で探るためのforkです。

| Project | 気になっていること |
| :--- | :--- |
| [Strata](https://github.com/Elysia20220909/Strata) | 身近なハードウェアで動かすローカルAI<br /><sub>Forked from [Niko1221/Strata](https://github.com/Niko1221/Strata)</sub> |
| [ps5lm](https://github.com/Elysia20220909/ps5lm) | PS5でのLLM実行を探るプロジェクト<br /><sub>Forked from [abhi245y/PS5LM-Plus](https://github.com/abhi245y/PS5LM-Plus)</sub> |
| [yomiyasu](https://github.com/Elysia20220909/yomiyasu) | AIが生成した日本語を、自然で読みやすく<br /><sub>Forked from [nanaism/yomiyasu](https://github.com/nanaism/yomiyasu)</sub> |
