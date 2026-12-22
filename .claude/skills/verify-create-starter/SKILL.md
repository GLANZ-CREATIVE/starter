---
name: verify-create-starter
description: 展開コマンド create-starter（CLI。非対話の引数と clack の対話プロンプト）と、それが展開したサイトの dev サーバーを、このリポジトリの作業ツリーから実物で動かして証拠を残す。create-starter・テンプレート・variants/tailwind・shared を直したあと、「展開して確かめて」「実物で動作確認して」と言われたとき、または CI の展開ジョブの失敗を手元で再現するときに使う。
---

# verify-create-starter

利用者が触るのは `pnpm create @glanz-creative/starter` の CLI と、それが作ったプロジェクト（`pnpm dev` で開くサイト）。このスキルは CLI を `CREATE_STARTER_LOCAL_DIR` で作業ツリーに向けて動かし、展開物とその dev サーバーを確かめる。ユニットテスト（`pnpm test`）の代わりではなく、その先の実物の確認に使う。

ヘルパーは `scripts/vcs`（このファイルの隣）。以下 `VCS=.claude/skills/verify-create-starter/scripts/vcs` とし、リポジトリ直下から実行する。

## 起動

CLI は短命なのでサーバーを常駐させない。回ごとに ID を決めて、その回の一時フォルダの中に展開する。

```sh
export RUN_ID=$(date +%Y%m%d-%H%M%S)   # 英小文字・数字・- だけにする（展開先の名前に使う）
$VCS doctor                            # 下の「診断」
$VCS run vite-vanilla -- vite site-vite --css vanilla
```

- 一時フォルダ: `${TMPDIR}/verify-create-starter/$RUN_ID/`。CLI はここを cwd にして動くので、`<プロジェクト名>` は相対名で渡す
- 1 回の展開で `git init`、`mise install`、`pnpm install --frozen-lockfile`（ネットワークか pnpm のストアが要る）、`git commit` まで走る。30 秒〜数分かかる
- 完了の印は終了コード `0` と、標準出力の最後の行 `準備ができました。GitHub にはまだ何も作っていません。`
- 初回だけ、リポジトリ直下に CLI の依存が要る: `mise exec -- pnpm install --frozen-lockfile`（このリポジトリのルートだけ。テンプレートのフォルダでは実行しない）

展開したサイトを動かすときだけサーバーを起動する。

```sh
$VCS serve site-vite 5391    # pnpm dev --port 5391 を起動し、/ が 200 を返すまで待つ
$VCS stop site-vite
```

`ready: http://localhost:5391/` が出れば使える状態。60 秒で 200 が返らなければ dev のログを出して失敗する。

## 診断

何かおかしいときは最初にこれを実行する。読むだけで何も変えない。

```sh
$VCS doctor
```

確かめる内容: リポジトリの HEAD と未コミットの変更数（展開されるのはコミットではなく作業ツリー）、`.mise.toml` どおりの Node / pnpm、CLI の依存、git の利用者設定（ないと展開の最後の commit で落ちる）、`expect` の有無、リポジトリ直下に展開物（`.git` を持つ未追跡フォルダ）が混入していないか、この回が起動した dev サーバーの pid・port・HTTP の状態。終了コードが 0 でなければ、表示された項目を直してから動かす。

## 動かし方

| 目的 | コマンド | 証拠 |
| --- | --- | --- |
| 非対話で展開する・引数のエラーを見る | `$VCS run <label> -- <CLI の引数...>` | `<label>/command.txt` `stdout.txt` `stderr.txt` `exit-code.txt` |
| 対話で展開する | `$VCS interactive <label> <名前> <テンプレートの↓回数> <CSS の↓回数>` | `<label>/transcript.txt` |
| 対話を Ctrl-C で中止する | `$VCS cancel <label>` | `<label>/transcript.txt` |
| 展開物の状態を見る | `$VCS inspect <名前>` | `<名前>/inspect.txt` |
| 展開物の dev サーバーを開く | `$VCS serve <名前> <port>` / `$VCS stop <名前>` | `<名前>/dev.log` `index.html` `index.headers.txt` |

- `run` は stdin を閉じて実行するので、CLI は非 TTY として振る舞う（足りない引数を聞かずにエラーにする）
- 対話の選択肢の並びは `lib/templates.js` の `TEMPLATES` と `CSS_METHODS` の順: テンプレートは wordpress=0, vite=1, astro=2, webapp=3、CSS は vanilla=0, tailwind=1
- 展開物の中でほかのコマンドを打つときは `mise exec -C "$TMPDIR/verify-create-starter/$RUN_ID/<名前>" -- pnpm <script>` の形にし、出力を証拠のフォルダへ保存する

機能ごとの手順は `features/README.md` から辿る。

## 証拠

- 置き場: `<リポジトリ>/.verify/create-starter/$RUN_ID/`（`.gitignore` 済み）。cleanup では消えない
- 求める水準:
  - 利用者と同じ入口を使う。`create()` を直接呼ぶ、テスト用の注入（`fetchTemplate` や `run` の差し替え）で済ませるのは証拠にならない
  - 操作と結果の両方を残す。CLI の出力だけでなく、展開物の git の履歴・ファイル・`package.json` の name を `inspect` で別に読む
  - 副作用を見る: 展開先に `.git` とコミットがあり、`git status` が空、`.variant.json` が残っていない、フックが展開先の `.git/hooks` に入りリポジトリの `.git/hooks` は `*.sample` だけのまま
  - `CREATE_STARTER_LOCAL_DIR` を付けると GitHub からは取らない（`resolveCommit` も呼ばれない）。ただし `pnpm install` はレジストリへ出る。付けずに動かすと GitHub の `main` を展開するので、手元の変更の確認にはならない

## 後片付け

```sh
$VCS cleanup
```

この回の `*.pid` に記録した dev サーバーをプロセスグループごと止め、`${TMPDIR}/verify-create-starter/$RUN_ID/` を消す。証拠のフォルダは残し、そのパスを表示する。プロセス名で kill しない。失敗した回のあとも必ず実行する。

## 同時に動かすとき

`RUN_ID` が違えば一時フォルダと証拠は分かれる。dev サーバーの port は回ごとに違う番号を渡す（`serve` は使用中の port を拒む）。ほかの回や利用者が起動したサーバーは操作しない。
