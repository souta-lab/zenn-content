# zenn-content

Zenn（@s0u7a）の記事を Git 管理するためのリポジトリ。Zenn の GitHub 連携用。

## 運用メモ

- このリポジトリを Zenn のダッシュボード（設定 → GitHub 連携）で連携すると、`main` ブランチへの push がそのまま Zenn 側に同期される。
- 記事は `articles/<slug>.md` に置く。ファイル名（拡張子を除く）がそのまま記事の slug になる。
- 本（books）は `books/` 配下に置く。
- 公開状態はフロントマターの `published` で決まる。
  - `published: false` … 下書きとして同期される（公開されない）
  - `published: true` … 公開される
- ローカルでのプレビューは `npx zenn preview`（要 zenn-cli）。執筆開始は `npx zenn new:article` でもよいが、形式さえ合っていれば手でファイルを作っても連携は効く。

## 現在の記事

- `articles/muse-board-46-languages.md` — 「招待コード掲示板を46言語で公開した。コードは投稿から1分で使われていた」（下書き、`published: false`）
