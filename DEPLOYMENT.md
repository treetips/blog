# デプロイ手順

## ビルド

```sh
ASTRO_TELEMETRY_DISABLED=1 bun run build
```

はてな移行用の再生成ツール (`content:generate` / `images:download`) は削除済みです。
必要になった場合は git 履歴から復旧してください (README.md も参照)。

ページング用のリダイレクトマップだけ再生成する場合は次を実行します。

```sh
bun run content:generate
```

## デプロイ

```sh
./deploy.sh
```

`bun` で同等の処理を実行する場合は次です。

```sh
bun run deploy
```

この手順で `dist/` に生成された静的サイトを Cloudflare Workers 経由で配信します。  
Worker は次の zone route に割り当てています。

- `bunkei-programmer.net/*`
- `www.bunkei-programmer.net/*`

Cloudflare へのログインが必要な場合は次を実行します。

```sh
bunx cf auth login
```

## GitHub Actions での自動デプロイ

`main` ブランチへの push を契機に GitHub Actions から自動デプロイします。  
実行前に GitHub の Secrets に次の 2 つを登録してください。

- `CLOUDFLARE_ACCOUNT_ID`
- `CLOUDFLARE_API_TOKEN`

ワークフロー定義は [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml) にあります。

## ホスト方針

- 正規ホスト: `https://bunkei-programmer.net/`
- リダイレクト:
  - `https://www.bunkei-programmer.net/*` -> `https://bunkei-programmer.net/*`
  - `http://bunkei-programmer.net/*` -> `https://bunkei-programmer.net/*`
  - `http://www.bunkei-programmer.net/*` -> `https://bunkei-programmer.net/*`
- ステータスコード: `301`

## 補足

- `treeapps.hatenablog.com` はこのリポジトリの管理外なので、Cloudflare Workers だけではリダイレクトできません。
- `/entry/entry/*` のパス補正は `public/_redirects` で処理しています。
- `deploy.sh` は `bun run build`（Astro）→ `cf build`
  （Build Output 生成）→ `cf deploy --prebuilt` の順で実行します。
  Build Output は `@cloudflare/vite-plugin` が Astro の
  `vite.plugins` 経由で出力します。Wrangler の設定ファイルと
  パッケージは使っていません（背景は ADR 0015 を参照）。
