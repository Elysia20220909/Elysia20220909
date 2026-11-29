<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header.svg" width="100%" alt="Elysia. Curiosity, made useful.">
</picture>

こんにちは、エリシア（Chloe）です。RustでOSを作っています。Windowsに届いたファイルを調べる道具や、好きなゲームの装備を見比べるアプリも開発しています。ローカルAIと、読みやすい日本語にも関心があります。

## Featured projects

### ElysiaAI

AIが「この操作をしたい」と提案したとき、OSは何を根拠に許可するのか。その仕組みをRustで作っています。今はUEFIからカーネルを起動し、メモリ管理や操作の権限をQEMUで確かめています。  
<sub>Rust · UEFI · QEMU　／　非公開</sub>

### AegisLoop

ARTEXの韓国語版を土台にした、日本語の防御検証ツールです。ログからインシデントを調べ、検知ルールを変えたあとで、見逃しや誤検知がどう変わったかを比較できます。  
<sub>Go · Next.js · PostgreSQL　／　非公開</sub>

### 公開しているツール

- **[PC-Black-Box](https://github.com/Elysia20220909/PC-Black-Box)**　Windowsに届いたファイルを実行せず、署名・入手元・形式を調べるC# / .NET製のツールです。
- **[Kryptos K4 Lab](https://github.com/Elysia20220909/kryptos-k4-lab)**　暗号作品Kryptos K4の候補鍵をPythonで照合し、同じ条件で仮説を試し直せる実験ツールです。

## 使ってきた言語とスキル

**WebとiPhone**  
Destiny 2の装備比較画面はTypeScriptとSCSSで作り、JavaScriptでBungie APIと連携させています。画面操作のテストにはPlaywrightを使用。iPhone版ではSwiftとSwiftUIを使い、武器を名前やパーク（特殊効果）で探して、評価順に並べられるようにしました。

**ゲームと画像生成**  
LuaでCyberpunk 2077のMODを作り、追加するアイテムをゲーム内で事前に確認できるようにしました。PythonではComfyUIの画像生成ワークフローを組み立てています。

**開発環境とテスト**  
PowerShellでCodexとClaude Codeの共通設定を同期し、途中で止まった場合の復旧をPesterとGitHub Actionsでテストしています。WSLではシェルスクリプト（sh）を使い、一般ユーザーの権限や外部通信の制限を確かめています。

## Exploring open source

気になるプロジェクトをフォークして、手元で試しています。リンク先はそれぞれの開発元です。

- [Strata](https://github.com/Niko1221/Strata) — 身近なハードウェアでローカルAIを動かす。
- [PS5LM-Plus](https://github.com/abhi245y/PS5LM-Plus) — PS5で言語モデルを動かす。
- [yomiyasu](https://github.com/nanaism/yomiyasu) — AIが生成した日本語を、自然で読みやすい文章に整える。
