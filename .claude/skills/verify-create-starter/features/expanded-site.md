# 展開したサイトを動かす

展開した直後のプロジェクトで、「次のコマンド」どおりに `pnpm dev` を打つとサイトが開き、CI と同じ `pnpm lint` / `pnpm test` / `pnpm build` が通り、build のあとも追跡ファイルが変わらない。

## Sub-features

- `site-dev`: `pnpm dev` が起動し、`/` が 200 でテンプレートのページを返す
- `site-lint`: `pnpm lint` が 0 で終わる
- `site-test`: `pnpm run --if-present test` が 0 で終わる
- `site-build`: `pnpm build` が 0 で終わり、`git diff --exit-code` が 0（build が追跡ファイルを書き換えない）

## How to get to it (user POV)

- 展開後に `cd <名前>` して `pnpm dev`（wordpress は `pnpm start`）
- 仕上げに `pnpm lint` と `pnpm build`

## Driving it with vcs

Preconditions:

- `$VCS run` で展開済み（`exit=0`）。以下は `site-vite` の例。`D="$TMPDIR/verify-create-starter/$RUN_ID/site-vite"`、`E=".verify/create-starter/$RUN_ID/site-vite"`
- 使う port が空いている

- **dev を開く（vite / astro）。** `$VCS serve site-vite 5391`。`ready: http://localhost:5391/`。`$E/index.html` に vite なら `<h1>Vite Template</h1>`、`$E/dev.log` に `Local:   http://localhost:5391/`。終わったら `$VCS stop site-vite`
- **lint。** `mise exec -C "$D" -- pnpm lint >"$E/lint.txt" 2>&1; echo $? >"$E/lint.exit"`。`0`
- **test。** `mise exec -C "$D" -- pnpm run --if-present test >"$E/test.txt" 2>&1; echo $? >"$E/test.exit"`。`0`
- **build と差分なし。** `mise exec -C "$D" -- pnpm build >"$E/build.txt" 2>&1; echo $? >"$E/build.exit"` のあと `git -C "$D" diff --exit-code >"$E/build-diff.txt"; echo $? >"$E/build-diff.exit"`。どちらも `0`
- **証拠。** `$E/` の `index.html` `dev.log` `*.txt` `*.exit`

## Gotchas

- vite の `vite.config.js` は `server.open` でブラウザを開く。`vcs serve` は `BROWSER=none` で止めている。手で `pnpm dev` を打つと利用者の画面にタブが開く
- astro の dev は `--port` が使用中だと別の port に逃げることがある。`serve` は事前に空きを確かめるが、ログの `Local` の port を必ず見る
- webapp の `pnpm dev` は `vp run -r --parallel dev` で web と api の両方を起動し、`/` が使えるまで時間がかかる。Cloudflare の `cf` CLI を使う。`cf deploy` は本番公開なので検証では実行しない（`cf deploy --dry-run` まで）。`serve` での確認はまだ一度も通していない
- wordpress の `pnpm start` は Docker と wp-env が要り、`pnpm dev` 単体は Vite のアセットサーバーだけ。Docker が動いていない環境では「未確認」と報告し、`pnpm build` / `pnpm lint` までにとどめる。wp-env を起動したら `pnpm stop`、データを捨てるなら `pnpm destroy` で後片付けする
- `prepare`（lefthook / `vp config`）は展開先の `.git` にフックを入れる。展開先がリポジトリの外にある限り、このリポジトリには影響しない
