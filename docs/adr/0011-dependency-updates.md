# ADR 0011 — 依存の最新化と TypeScript 6 の維持

- 日付: 2026-12-02
- 状態: Accepted
- 参照: `package.json`、`bunfig.toml`、`bun.lock`

## 背景

2026-12-02 に「package.json の依存を極力最新バージョンにアップデート」という依頼があった。
npm の `latest` と実際に導入できるバージョンは一致しない。
`bunfig.toml` の `minimumReleaseAge = 259200` (3 日) により、直近 3 日以内に公開された
バージョンは `bun install` で解決できない。

また TypeScript の `latest` は 7.0.2 だが、Astro 7.4.13 の `astro check` は
「astro check does not currently support TypeScript 7.0」と明示しており、実測でも失敗した。
(`@astrojs/check` の peerDependencies も `^5.0.0 || ^6.0.0` であり、7 は想定外)

## 決定

- 3 日ルールを維持し、導入可能な中で最新のバージョンへ更新する
  - astro 7.4.13、sharp ^0.35.6、@astrojs/check 0.9.12、
    @astrojs/markdown-satteri ^0.4.10、@tailwindcss/vite ^4.3.5、
    cf ^1.0.0-rc.6、tailwindcss ^4.3.5、vite-plus 1.8.0、wrangler ^4.169.0、
    packageManager bun@1.4.5
  - 公開直後で除外したもの: astro 7.4.14 (2026-12-01)、wrangler 4.170.0 (2026-12-01)、
    cf 1.0.0-rc.7 (2026-11-30)。3 日経過後に別途更新する
- TypeScript は 6.0.3 に据え置く (6.x の最終版)。7.0.2 には上げない
  - `astro check` を継続利用する要件が優先。7.1+ の実験的サポート
    (`@astrojs/ts-content-mapper`) に乗り換える場合は別途 ADR で判断する
- ローカル検証は Node 26.13.1 (mise) を使用する。Astro 7.4.13 は Node >=22.23.4 を要求し、
  既定の Node 22.22.3 では check / build が起動しない (`engines` >=24 の方針と整合)

## トレードオフ

- 絶対最新ではなく、3 日待機ポリシーに沿った「利用可能最新」にとどまる
- TypeScript 7 の新機能 (ネイティブコンパイラ) は当面利用しない
- cf は beta から rc へ上がったが、ADR 0001 の実験的フラグ
  (`--x-new-config --x-cf-build-output`) 依存は変わらない。デプロイ経路の再検証は未実施
