# ADR 0013 — Xカード書き戻しPRをPATで自動化する

- 日付: 2026-12-14
- 状態: Accepted
- 参照: ADR 0009 、ADR 0012 、`.github/workflows/deploy.yml`

## 背景

ADR 0012 の仕組みは実際には2点で機能していなかった（PR #15 マージ後のデプロイで発覚）。

- リポジトリ設定で「GitHub Actions に PR の作成・承認を許可」が無効なため、
  `GITHUB_TOKEN` が PR を作成できなかった（`can_approve_pull_request_reviews: false`）。
- PR が作成できても、`gh workflow run ci.yml` による `workflow_dispatch` のチェックは
  PR に紐付かないため必須チェック `ci` を満たせず、auto-merge が永遠に発火しなかった。
  また `deploy.yml` に `actions: write` が無く dispatch 自体が 403 になった。

## 決定

- 書き戻し PR の作成と auto-merge は、fine-grained PAT をシークレット
  `X_CARD_WRITEBACK_TOKEN` に登録して `GH_TOKEN` に使う。
  対象リポジトリは本リポジトリのみ、権限は Contents（読み書き）と Pull requests（読み書き）。
- PAT で作成した PR は `pull_request` が発火して CI が必須チェックとして紐付くため、
  `workflow_dispatch` による明示起動は廃止する。
- トークン未設定・PR 作成失敗時は警告を出して書き戻しをスキップし、デプロイ自体は継続する。
  Why not: 書き戻しの成否でサイトのデプロイ全体を止めると、トークン期限切れ等の
  運用要因で記事公開がブロックされ続けるため。
- 一時ブランチ名に `run_attempt` を含め、再実行時のブランチ競合を避ける。
- リポジトリ設定「GitHub Actions に PR の作成・承認を許可」は有効化済みを維持する
  （`GITHUB_TOKEN` 側で PR を作る経路を残すためではなく、設定の前提条件を明示するため）。

## トレードオフ

- PAT の有効期限が切れると書き戻しだけがスキップされ（デプロイは継続）、
  生成カードがリポジトリに反映されない。警告アノテーションで気付けるようにする。
- PAT を保持するシークレットが増える。対象リポジトリと権限を最小化して漏洩時の影響を抑える。
