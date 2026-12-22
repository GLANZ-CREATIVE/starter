# 引数のエラー

渡された値が使えないとき、CLI は何も展開せずに、何が使えないかと選べる値を日本語で示して終了コード 1 で終わる。`--help` は使い方を出して 0 で終わる。

## Sub-features

- `err-template`: `テンプレート「<名前>」はありません。選べるのは wordpress, vite, astro, webapp です。`
- `err-css`: `CSS の方式「<名前>」はありません。選べるのは vanilla, tailwind です。`
- `err-name`: `「<名前>」は package.json の name に使えません。小文字の英数字と - . _ だけにしてください。`
- `err-nonempty`: `フォルダ「<名前>」は空ではありません。別の名前にするか、中身を移してください。`
- `err-option`: `オプション「<--名前>」はありません。` と使い方
- `err-nontty`: 非 TTY で引数が足りないと `引数が足りません。` と使い方
- `help`: `--help` / `-h` で「使い方」の枠と `引数を省くと、対話で聞きます。`

## How to get to it (user POV)

- 誤った引数で `pnpm create @glanz-creative/starter ...` を実行する
- CI やスクリプトから、引数を省いて実行する（非 TTY）

## Driving it with vcs

Preconditions:

- `$VCS doctor` が 0 で終わる

- **テンプレート名の誤り。** `$VCS run err-template -- laravel site-x --css vanilla`。`exit=1` と `■  テンプレート「laravel」はありません。選べるのは wordpress, vite, astro, webapp です。`
- **CSS の誤り。** `$VCS run err-css -- vite site-x --css sass`。`exit=1` と `CSS の方式「sass」はありません。…`
- **名前の誤り。** `$VCS run err-name -- vite Site_X --css vanilla`。`exit=1` と `「Site_X」は package.json の name に使えません。…`
- **空でないフォルダ。** `mkdir -p "$TMPDIR/verify-create-starter/$RUN_ID/busy" && touch "$TMPDIR/verify-create-starter/$RUN_ID/busy/x"` のあと `$VCS run err-nonempty -- vite busy --css vanilla`。`exit=1` と `フォルダ「busy」は空ではありません。…`。`busy/` の中身が `x` だけのまま
- **未知のオプション。** `$VCS run err-option -- --foo vite site-x`。`exit=1` と `オプション「--foo」はありません。` の次の行に `使い方:`
- **非 TTY の不足。** `$VCS run err-nontty -- vite`。`exit=1` と `引数が足りません。`
- **使い方。** `$VCS run help -- --help`。`exit=0`、`使い方` の枠に `pnpm create @glanz-creative/starter <テンプレート名> <プロジェクト名> --css <vanilla / tailwind>`
- **何も作っていないこと。** 各エラーのあと `ls "$TMPDIR/verify-create-starter/$RUN_ID"` に `site-x` / `Site_X` がない
- **証拠。** `.verify/create-starter/$RUN_ID/err-*/` の `stdout.txt` と `exit-code.txt`

## Gotchas

- エラーは clack の `log.error` で標準出力に出る。`stderr.txt` は空でよい
- `CSS_METHODS` やテンプレートを足したら、選べる値の並びも変わる。文言は `lib/templates.js` から読み直してから照合する
- 名前の検査は最後のパス要素だけを見る。`sub/Site_X` も `Site_X` として弾かれる
