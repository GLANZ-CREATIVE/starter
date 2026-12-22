# 対話の展開と中止

端末で引数を省くと、CLI はプロジェクト名・テンプレート・CSS の方式を順に聞き、答えたとおりに展開する。どの質問でも Ctrl-C で中止でき、そのときは何も作らずに終了コード 0 で終わる。

## Sub-features

- `ia-name`: `プロジェクト名は？`（初期値 `my-site`。空や不正な名前は入力欄でエラー）
- `ia-template`: `どのテンプレートで始めますか？`（WordPress / Vite / Astro / Web アプリ）
- `ia-css`: `CSS はどの方式で書きますか？`（Vanilla CSS / Tailwind CSS）
- `ia-partial`: 一部の引数だけ渡すと、足りないものだけ聞く。不正なテンプレート名を渡すと `「<名前>」はありません。どのテンプレートで始めますか？` から始まる
- `ia-cancel`: Ctrl-C で `作成を中止しました。`

## How to get to it (user POV)

- 端末で `pnpm create @glanz-creative/starter` を引数なしで実行する
- `pnpm create @glanz-creative/starter vite`（名前と CSS だけ聞かれる）など、一部だけ渡して実行する

## Driving it with vcs

Preconditions:

- `$VCS doctor` で `expect: ok`
- 一時フォルダに使う名前のフォルダがない

- **全部答えて展開する。** `$VCS interactive interactive-vite-tailwind site-tw 1 1`。記録に `◇  プロジェクト名は？ │  site-tw`、`◇  どのテンプレートで始めますか？ │  Vite`、`◇  CSS はどの方式で書きますか？ │  Tailwind CSS` が順に出て、最後に `準備ができました。` と `exit=0`
- **結果を別に読む。** `$VCS inspect site-tw`。件名が `…vite テンプレート（Tailwind CSS）から作成`、name が `site-tw`
- **中止する。** `$VCS cancel cancel-first-prompt`。記録に `■  プロジェクト名は？` と `└  作成を中止しました。`、`exit=0`。一時フォルダに新しいフォルダができていない
- **一部だけ渡す。** `scripts/interactive.exp` は引数なしの起動だけを扱う。`ia-partial` を確かめるときは同じ形の expect スクリプトを書き、`spawn node $cli vite` のように引数を足す。表示される最初の質問がテンプレートを飛ばしていることを見る
- **証拠。** `.verify/create-starter/$RUN_ID/<label>/transcript.txt`

## Gotchas

- expect の PTY は幅 0 で起動する。`set stty_init "columns 120 rows 40"` がないと clack が 1 文字ずつ折り返し、日本語の照合がすべて外れる（同梱のスクリプトは設定済み）
- 名前の入力欄は初期値 `my-site` が入っている。同梱のスクリプトは Backspace を 20 回送ってから入力する。消し切ると placeholder の `my-site` が表示されるが、値は空
- 記録には ANSI のエスケープ（`[38;2;…m` など）が混ざる。照合は色を含まない文言で行う
- `vcs run` は stdin を閉じるので、対話にならない。対話を確かめるのに `run` を使わない
