# ADR 0012 — Xカードの書き戻しをPR経由に変更する

- 日付: 2026-12-03
- 状態: Accepted
- 参照: ADR 0009 、`.github/workflows/deploy.yml` 、`scripts/generate-x-card-images.ts`

## 背景

ADR 0009 では、X カード生成などの書き込み系を `deploy.yml` (push to main) に一任していた。
しかし `main` には必須チェック `ci` が `strict: true` で設定されており、ワークフローが
生成したコミットを直接 push すると GitHub に拒否される (GH006)。
実際に PR #12 のマージ後のデプロイは `変更を push` で失敗し、デプロイまで到達しなかった。
過去の記事マージは必須チェックの設定前だったため問題が顕在化していなかった。

## 決定

- `deploy.yml` は X カード生成後、一時ブランチ `x-card/<run_id>` にコミットして PR を作成する
- PR は `gh pr merge --auto --squash` で auto-merge し、必須チェック `ci` の通過を待つ
- `ci.yml` に `workflow_dispatch` を追加し、`deploy.yml` から `gh workflow run ci.yml --ref <branch>`
  で CI を明示的に起動する。Why not: `GITHUB_TOKEN` で作成した PR は `pull_request` イベントが
  発火せず、必須チェックが付かないまま auto-merge が待機し続けるため
- PR 作成のため `deploy.yml` に `pull-requests: write` を付与する
- `scripts/generate-x-card-images.ts` は、タイトルが変わっていない既存 `cardImage` 付き記事を
  生成対象から除外する。Why not: 書き戻し PR のマージで frontmatter が変わるたびに
  カードが再生成され、PR が延々と作られ続けるため

## トレードオフ

- デプロイとリポジトリへの反映が非同期になる。PR の CI が失敗した場合、生成物はデプロイされるが
  リポジトリには反映されず、次回デプロイで再生成される
- リポジトリ設定の `allow_update_branch` が false のため、PR 作成後に `main` が進むと
  `strict: true` の都合で auto-merge が待機する
- タイトル変更時は既存カードを削除して再生成する。タイトル以外の本文変更ではカードは更新されない
- ADR 0009 の「CI は読み取り専用」という決定は維持し、書き込みは引き続き `deploy.yml` が担う
- 2026-12-14 追記: 上記の仕組みは、リポジトリ設定で Actions の PR 作成が無効な環境では
  PR を作成できず、`workflow_dispatch` のチェックも PR に紐付かず必須チェックを満たさない
  ことが判明した。PR 作成と auto-merge は ADR 0013 のとおり PAT で行う。
