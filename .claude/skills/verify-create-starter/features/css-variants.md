# CSS の方式の差分

`--css tailwind` を選ぶと、`templates/<名前>/` の上に `variants/tailwind/<名前>/` を重ね、`.variant.json` の `remove` に挙がったファイルを消してから展開する。展開物に `.variant.json` は残らない。

## Sub-features

- `var-overlay`: 差分のファイル（`package.json`・lockfile・CSS・`docs/css.md` など）が共通部分を上書きする
- `var-remove`: `remove` のファイル（vite なら `src/assets/css/base/reset.css` と `docs/sass.md`）が消える
- `var-manifest`: `.variant.json` が展開物に残らない
- `var-vanilla`: `--css vanilla` は差分を重ねず、reset.css が残る

## How to get to it (user POV)

- `pnpm create @glanz-creative/starter <テンプレート名> <名前> --css tailwind`
- 対話の `CSS はどの方式で書きますか？` で Tailwind CSS を選ぶ

## Driving it with vcs

Preconditions:

- `$VCS doctor` が 0 で終わる
- 比べる `remove` の一覧を `variants/tailwind/<テンプレート名>/.variant.json` から読んでおく

- **Tailwind 版を展開する。** `$VCS run vite-tailwind -- vite site-tw --css tailwind`。`exit=0`
- **差分が効いたことを読む。** `$VCS inspect site-tw`。件名に `（Tailwind CSS）`、`.variant.json` が「なし」、reset.css の欄が空、追跡ファイルに `docs/sass.md` がない
- **Vanilla 版と比べる。** `$VCS run vite-vanilla -- vite site-vite --css vanilla` と `$VCS inspect site-vite`。reset.css の欄に `src/assets/css/base/reset.css`、追跡ファイルに `docs/sass.md` がある
- **依存が差分のものか。** `node -e 'const p=require(process.argv[1]);console.log(Object.keys({...p.dependencies,...p.devDependencies}).filter(n=>/tailwind/.test(n)))' "$TMPDIR/verify-create-starter/$RUN_ID/site-tw/package.json"` が Tailwind の包みを返す
- **証拠。** `.verify/create-starter/$RUN_ID/site-tw/inspect.txt` と `site-vite/inspect.txt` を並べる

## Gotchas

- `pnpm install --frozen-lockfile` は差分の lockfile を使う。共通部分の依存を変えて `pnpm lock:variants` を忘れると、Tailwind 版の展開だけが落ちる
- webapp の Tailwind の版は差分の `pnpm-workspace.yaml` の `catalog` にあり、`package.json` には出ない
- `extends` のファイルが共通部分の行を含むかは `pnpm check:shared` の領分。展開の確認では見えない
