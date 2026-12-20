<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header.svg" width="100%" alt="Elysia. Curiosity, made useful.">
</picture>

日本語 / [English](./README.en.md) · [𝕏 @Elysia20210806](https://x.com/Elysia20210806)

こんにちは、エリシア（Chloe）です。RustでOSを作っています。Windowsに届いたファイルを調べる道具や、好きなゲームの装備を見比べるアプリも開発しています。ローカルAIと、読みやすい日本語にも関心があります。

## 注目のプロジェクト

### ElysiaAI

AIが「この操作をしたい」と提案したとき、OSは何を根拠に許可するのか。その仕組みをRustで作っています。今はUEFIからカーネルを起動し、メモリ管理や操作の権限をQEMUで確かめています。

Rust · UEFI · QEMU ／ 非公開

### [Kurogaki（黒柿）](https://github.com/Elysia20220909/kurogaki)

防御を優先したセキュリティ運用と、閉ループの検知検証（AegisLoop）・5段階のアクティブ封じ込め（ICE）を備えた日本語の検証基盤です。ログからインシデントを調べ、検知ルールを変えたあとで、見逃しや誤検知がどう変わったかを比較できます。

Go · Next.js · PostgreSQL ／ AGPL-3.0・公開

## 公開しているツール

- **[PC-Black-Box](https://github.com/Elysia20220909/PC-Black-Box)**（StillLensへ名称移行準備中） — Windowsに届いたファイルを実行・アップロードせず、署名・入手元・実際の形式をローカルで調べるC# / .NET製のツールです。
- **[Kryptos K4 Lab](https://github.com/Elysia20220909/kryptos-k4-lab)** — 暗号作品Kryptos K4の候補鍵をPython標準ライブラリのみで照合し、オフラインの同じ条件で仮説を試し直せる実験ツールです。

## 使ってきた言語とスキル

### WebとiPhone

Destiny 2の装備比較画面はTypeScriptとSCSSで作り、JavaScriptでBungie APIと連携させています。画面操作のテストにはPlaywrightを使用。iPhone版ではSwiftとSwiftUIを使い、武器を名前やパーク（特殊効果）で探して、評価順に並べられるようにしました。

### ゲームと画像生成

LuaでCyberpunk 2077のMODを作り、追加するアイテムをゲーム内で事前に確認できるようにしました。PythonではComfyUIの画像生成ワークフローを組み立てています。

### 開発環境とテスト

PowerShellでCodexとClaude Codeの共通設定を同期し、途中で止まった場合の復旧をPesterとGitHub Actionsでテストしています。WSLではシェルスクリプト（sh）を使い、一般ユーザーの権限や外部通信の制限を確かめています。

## 試しているオープンソース

気になるプロジェクトをフォークして、手元で試しています。リンク先はそれぞれの開発元です。

- [Strata](https://github.com/niko1221/strata) — 身近なハードウェアでローカルAIを動かす。
- [PS5LM-Plus](https://github.com/abhi245y/PS5LM-Plus) — PS5で言語モデルを動かす。
- [yomiyasu](https://github.com/nanaism/yomiyasu) — AIが生成した日本語を、自然で読みやすい文章に整える。
- [t3code](https://github.com/pingdotgg/t3code) — PCやスマートフォンからClaude CodeやCodexを操作する。
