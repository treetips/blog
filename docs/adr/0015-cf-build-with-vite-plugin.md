# ADR 0015 — `cf build` での BOS 生成を Vite プラグイン経由にする

- 日付: 2027-01-01
- 状態: Accepted
- 参照: ADR 0001、ADR 0014、公式ドキュメント
  https://developers.cloudflare.com/cf/projects/
  https://developers.cloudflare.com/cf/wrangler/migrate/

## 背景

ADR 0014 で BOS 生成を `cf build` に置き換えたが、GitHub Actions の
デプロイが「No Build Output found」で失敗した。ローカル検証では
従来の Wrangler 生成物が `.cloudflare/output` に残っており、
`cf build` が BOS を生成していないことに気付けなかった。

`cf build` はフレームワークを検出するとそのビルドコマンドを実行し、
生成物として `.cloudflare/output/v1/` の BOS を期待する。BOS を
出力するのはフレームワーク側の Cloudflare Vite プラグインであり、
プラグインの無い Astro ビルドでは BOS が生成されない。

## 決定

- `cf` を 1.4.0（GA）に更新し、`@cloudflare/vite-plugin` 2.x を
  devDependency に追加する
- `astro.config.ts` の `vite.plugins` に `cloudflare()` を追加し、
  `astro build` が BOS を出力するようにする
- `wrangler.config.ts` と `wrangler` パッケージは除去する
  （Vite プラグイン方式では不要で、クリーンな状態から
  `cf build` が BOS を生成することを確認した）
- デプロイ手順は `bun run build` → `cf build` →
  `cf deploy --prebuilt --dry-run` → `cf deploy --prebuilt` とする

## 結果

- `.cloudflare/output` と `dist` を消したクリーンな状態から
  `cf build` が BOS を生成し、`cf deploy --prebuilt --dry-run`
  が成功する（assets 4750 ファイル、`env.ASSETS` バインディング確認）
- BOS の `worker.config.json` は従来の Wrangler 生成物と
  設定項目が同一で、マニフェスト形式のみ異なる
  （`partial` / `entry.mjs`、アップロードサイズ 4.92 KiB）

## トレードオフ

- ビルド検証では古い BOS が残っていると生成失敗に気付けないため、
  クリーンな状態での確認が必須
- `@cloudflare/vite-plugin` のメジャー更新では Astro 連携の
  仕様変更に追従する必要がある
