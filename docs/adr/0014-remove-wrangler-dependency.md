# ADR 0014 — Wrangler 依存を除去し `cf build` に移行する

- 日付: 2027-01-01
- 状態: Superseded by 0015
- 参照: ADR 0001、公式ドキュメント https://developers.cloudflare.com/cf/wrangler/migrate/

## 背景

ADR 0001 で `cloudflare.config.ts` への移行を行ったが、Build Output (BOS) 生成は `wrangler build --x-new-config --x-cf-build-output` に依存し、`wrangler.jsonc` / `wrangler.config.ts` と `wrangler` パッケージが残っていた。ADR 0001 で「本番デプロイ成功確認後に削除する」とした `wrangler.jsonc` も残存していた。

## 決定

- BOS 生成を `cf build` に置き換える（Astro の自動検出で
  `astro build` を実行して BOS を生成する。生成物の
  `worker.config.json` が従来の Wrangler 生成物と一致することを確認した）
- `wrangler.jsonc` / `wrangler.config.ts` を削除し、設定は `cloudflare.config.ts` に一本化する
- `wrangler` devDependency を除去する（`cf build` と
  `cf deploy --prebuilt` が単独で動作することを確認した）
- デプロイ手順は `bun run build` → `cf build` → `cf deploy --prebuilt --dry-run` → `cf deploy --prebuilt` とする

## 結果

- `cf build` 成功（988 ページ）、`cf deploy --prebuilt --dry-run`
  成功（assets 4750 ファイル、`env.ASSETS` バインディング確認、
  生成物は従来と同一）
- Wrangler 関連の設定ファイルと依存はリポジトリから無くなった

## トレードオフ

- `cf build` の Astro 自動検出に依存するため、フレームワーク検出の仕様が変わった場合はビルド経路の見直しが必要
- `cf` は Bun ランタイムをサポートしないため、引き続き `bunx` 経由で Node の shebang で実行する（ADR 0001 と同じ）
