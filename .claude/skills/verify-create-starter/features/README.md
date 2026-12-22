# create-starter の検証マップ

create-starter の利用者から見える振る舞いを確かめるための、保守する一覧。動かす前にこの索引を読み、該当する機能のファイルを手順として使う。

## 前提

- リポジトリ直下で `export RUN_ID=<英小文字・数字・->` を設定し、`VCS=.claude/skills/verify-create-starter/scripts/vcs` とする
- `$VCS doctor` の終了コードが 0 であること
- 展開先はすべて `${TMPDIR}/verify-create-starter/$RUN_ID/` の中。リポジトリの中に展開しない
- この回が起動していないサーバーやフォルダには触れない

## 動かし方の約束

- CLI は必ず `$VCS run` / `interactive` / `cancel` から動かす。`CREATE_STARTER_LOCAL_DIR` と cwd をそろえるため
- 文言（「〇〇はありません」など）は `lib/` の日本語そのまま照合する。言い換えない
- 状態の確認は CLI の表示ではなく、`$VCS inspect` で展開物を別に読む
- 後片付けは `$VCS cleanup`。証拠は消さない

## 証拠と未確認の報告

- 機能のファイル名と、使った入口（引数／対話）を証拠のラベルに含める
- 前提を満たせず動かせなかった入口は、試したコマンドと満たせなかった前提を書いて「未確認」と報告する。別の入口で確かめたものを代わりに「確認済み」としない

## 機能ファイルの形

H1 と、利用者から見た振る舞いの 1 段落のあと、次の 4 つの H2 をこの順に置く。

1. `Sub-features`: 短い ID と 1 行の説明
2. `How to get to it (user POV)`: 利用者の入口をすべて
3. `Driving it with vcs`: `Preconditions:` から始め、操作・コマンド・観察できる結果を組にする
4. `Gotchas`: 検証を無駄にする・無効にする罠

## 機能

- [非対話の展開](./create-noninteractive.md): 引数をそろえて展開し、git・依存・name・次のコマンドの表示まで
- [対話の展開と中止](./create-interactive.md): 名前・テンプレート・CSS を聞く流れと Ctrl-C の中止
- [引数のエラー](./argument-errors.md): 不正なテンプレート・CSS・名前・空でないフォルダ・未知のオプション・非 TTY の不足・`--help`
- [CSS の方式の差分](./css-variants.md): `--css tailwind` で差分を重ね、`.variant.json` の `remove` を適用する
- [展開したサイトを動かす](./expanded-site.md): 展開物の `pnpm dev` が応答し、CI と同じ lint / build が通る
