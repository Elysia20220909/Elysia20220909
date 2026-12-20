<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header.svg" width="100%" alt="Elysia. Curiosity, made useful.">
</picture>

日本語 / [English](./README.en.md) · [𝕏 @Elysia20210806](https://x.com/Elysia20210806)

エリシア（Chloe）です。<br>
**RustでOSを作っています。**

ゲームも好きで、Destiny 2の装備を見比べるWebアプリと、欲しいパーク（特殊効果）から武器を探せるiPhoneアプリを作りました。

## いま作っているもの

### ElysiaAI

AIが提案した操作を、OSは何を根拠に許可するのか。その仕組みをRustで作っています。今はUEFIからカーネルを起動し、QEMUでメモリ管理や操作ごとの権限を確かめています。

`Rust` `UEFI` `QEMU` · 非公開

### [Liminwall](https://github.com/Elysia20220909/liminwall)（旧Kurogaki・黒柿）

防御に重点を置いた日本語のセキュリティ運用ツールです。ログからインシデントを調べ、検知ルールの変更前後で見逃しや誤検知を比べられます（AegisLoop）。5段階の封じ込め機能（ICE）も備えています。

`Go` `Next.js` `PostgreSQL` · 公開 · AGPL-3.0

## 公開ツール

- **[PC Black Box](https://github.com/Elysia20220909/PC-Black-Box)**（StillLensへの改名を準備中） — Windowsに届いたファイルを実行もアップロードもせず、署名や入手元、実際の形式を手元で調べるC# / .NET製のツールです。
- **[Kryptos K4 Lab](https://github.com/Elysia20220909/kryptos-k4-lab)** — 暗号作品Kryptos K4の候補鍵をPython標準ライブラリのみで照合し、オフラインの同じ条件で仮説を試し直せる実験ツールです。

## ゲームと画像生成

Cyberpunk 2077では、追加するアイテムをゲーム内でプレビューできるMODをLuaで作りました。PythonではComfyUIの画像生成ワークフローを組んでいます。

<details>
<summary>アプリの実装とテスト環境</summary>

- **Web** — Destiny 2の装備比較画面はTypeScriptとSCSSで作り、JavaScriptでBungie APIと連携しました。画面操作はPlaywrightでテストしています。
- **iPhone** — SwiftとSwiftUIを使い、名前やパークで探した武器を評価順に並べられるようにしました。
- **開発環境** — PowerShellでCodexとClaude Codeの共通設定を同期しています。同期が止まったときの復旧はPesterとGitHub Actionsでテストしています。WSLではシェルスクリプト（`sh`）で一般ユーザーの権限や外部通信の制限を確かめています。

</details>

## 手元で試しているもの

ローカルAIと読みやすい日本語にも関心があります。気になるプロジェクトをフォークして試しています。リンク先はそれぞれの開発元です。

- [Strata](https://github.com/Niko1221/Strata) — 身近なハードウェアでローカルAIを動かす。
- [PS5LM-Plus](https://github.com/abhi245y/PS5LM-Plus) — PS5で言語モデルを動かす。
- [yomiyasu](https://github.com/nanaism/yomiyasu) — AIが書いた日本語を自然で読みやすく整える。
- [t3code](https://github.com/pingdotgg/t3code) — PCやスマートフォンからClaude CodeやCodexを操作する。
