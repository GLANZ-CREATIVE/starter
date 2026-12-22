# 非対話の展開

テンプレート名・プロジェクト名・`--css` をすべて渡すと、CLI は質問せずにテンプレートを取得し、新しいフォルダに `git init`・依存のインストール・最初のコミットまで済ませ、次に打つコマンドを表示する。

## Sub-features

- `ni-fetch`: 作業ツリー（`CREATE_STARTER_LOCAL_DIR`）のテンプレートを `node_modules` を除いてコピーする
- `ni-name`: `TEMPLATES[...].nameFiles` の最初の name をプロジェクト名に書き換える（webapp は `apps/web/cloudflare.config.ts` も）
- `ni-setup`: `git init -b main`、`mise trust` / `mise install`、`pnpm install --frozen-lockfile`
- `ni-commit`: `chore: @glanz-creative/starter の <テンプレート> テンプレート（<CSS の方式>）から作成` を `--no-verify` でコミットする
- `ni-next`: 「次のコマンド」に `cd <名前>` と `TEMPLATES[...].commands`（wordpress は Docker の注記つき）を出す

## How to get to it (user POV)

- `pnpm create @glanz-creative/starter <テンプレート名> <プロジェクト名> --css <vanilla|tailwind>`
- `--ref <タグかブランチ>` で GitHub の取得元を変える（`CREATE_STARTER_LOCAL_DIR` があると無視される）

## Driving it with vcs

Preconditions:

- `$VCS doctor` が 0 で終わる
- 一時フォルダに同じ名前のフォルダがない

- **展開する。** `$VCS run vite-vanilla -- vite site-vite --css vanilla`。`exit=0`、出力の最後に `site-vite に展開しました`、`cd site-vite` / `pnpm dev` の枠、`準備ができました。GitHub にはまだ何も作っていません。`
- **状態を別に読む。** `$VCS inspect site-vite`。git log が 1 件で件名が `chore: @glanz-creative/starter の vite テンプレート（Vanilla CSS）から作成`、本文が `参照元: GLANZ-CREATIVE/starter@main`。`git status --porcelain` が空。name が `site-vite`。`.variant.json` が「なし」。pre-commit フックと node_modules が「あり」
- **ほかのテンプレート。** 同じ形で `astro` / `webapp` / `wordpress` を展開する。webapp は `inspect` のあと `grep -n name "$TMPDIR/verify-create-starter/$RUN_ID/<名前>/apps/web/cloudflare.config.ts"` で name の書き換えも見る。wordpress の「次のコマンド」は `pnpm start` と `Docker を起動してから実行してください。`
- **証拠。** `.verify/create-starter/$RUN_ID/vite-vanilla/`（CLI の出力と終了コード）と `site-vite/inspect.txt`

## Gotchas

- 標準出力はスピナーのコマ送りで長い。`vcs run` は末尾 15 行だけ表示し、全文は `stdout.txt` にある。エラー表示（`■`）も標準出力に出る
- `CREATE_STARTER_LOCAL_DIR` で展開してもコミットの本文は `参照元: ...@main` になり、コミット SHA は付かない。手元の作業ツリーを展開した印にはならない
- `mise exec -C <dir>` は cwd も移す。CLI を直接 `mise exec -C <リポジトリ> -- node ...` で動かすと、展開先がリポジトリ直下になる。必ず `vcs run` を使う
- `pnpm install --frozen-lockfile` は lockfile と `package.json` がずれていると失敗する。テンプレートの依存を変えたあとに落ちたら `pnpm install --lockfile-only` / `pnpm lock:variants` の漏れを疑う
- mise がない環境の警告（`mise が見つかりません。…`）はこの手順では再現しない。PATH から mise を外す必要がある
