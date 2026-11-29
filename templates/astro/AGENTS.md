# AGENTS.md

Astro 7 ベースの SSG スターター。

## 作業の流れ

- 作業を終える前に `pnpm check`（Prettier + ESLint + Stylelint + Markuplint）と `pnpm build` を実行する
- 見た目を変えたら PC 幅と 375px 幅で確認し、横スクロールが出ないことを確かめる

## 規約

- コメントは「why」「why not」のみ。意図的負債は `FIXME` + 理由

## Astro

- 画像は `astro:assets` の `<Image>`。動的・外部 URL は `getImage()`

## スタイリング

- `docs/css.md` に従う
