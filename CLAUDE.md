# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

Astro + Tailwind CSS + TypeScript で構築された日本語の個人プロフィールサイト。ブログ、今期視聴アニメ、生息地（お気に入りの場所）ページを持つ静的サイト。

## コマンド

前提: Nix + direnv。`cd` すると `flake.nix` の devShell が有効になり、node / pnpm が入る（グローバルには入れない）。初回のみ `direnv allow`。

- `pnpm install` — Node パッケージのインストール（`pnpm-lock.yaml` で管理）
- `pnpm-workspace.yaml` の `allowBuilds` は pnpm 11 向け（esbuild / sharp の postinstall を許可）。`overrides` は推移依存の脆弱性対応で修正版を固定するもの。モノレポではない
- `pnpm dev` — 開発サーバー起動（http://localhost:4321）
- `pnpm build` — 本番ビルド（`dist/` に出力）
- `pnpm preview` — 本番ビルドのプレビュー
- `pnpm check` — `astro check` による型チェック
- `pnpm check:links` — ビルド成果物（`dist/`）の内部リンク切れ検査（`scripts/check-links.mjs`）
- `pnpm lint` — Biome による lint・フォーマット・import 整列の検査（`biome check .`）。`pnpm lint:fix` で安全な修正を自動適用
- `pnpm verify` — Biome→型チェック→ビルド→リンク検査。変更後はこれを通す
- パッケージマネージャー: **pnpm**

リンター・フォーマッターは Biome（`biome.json`。2スペース・シングルクォート・行幅100）。`.astro` は frontmatter しか解析されずテンプレート側の参照を見ないため、未使用変数・import 系のルールを `overrides` で外している。テストフレームワークは未設定。検証は `pnpm verify` と CI（`.github/workflows/ci.yml`）で行う。

## アーキテクチャ

### ルーティングとページ構造

Astro v7 のファイルベースルーティング。`src/pages/` が URL に直接対応する。

- `index.astro` — プロフィール写真・SNSリンク・ページリンクを表示するホームページ
- `blog.astro` / `blog/[slug].astro` — Content Collections（MDX）によるブログ一覧・詳細
- `watch-anime.astro` — 今期視聴アニメのラッパー。中身は `src/anime-list/watch-anime.astro` を描画するだけ（データ・描画の本体は `src/anime-list/`）
- `last-season-anime.astro` — 前期視聴アニメのラッパー。中身は `src/anime-list/last-season-anime.astro` を描画するだけ
- `old-watch-anime.astro` — 過去に視聴したアニメ・漫画一覧。`src/anime-list/anime-list.ts` の `OldWatchAnimes` を表示し、クライアントサイド JS でインクリメンタル検索フォームを提供
- `habitats.astro` — よく行く場所一覧（データはページ内に `Place[]` として定義）

### レイアウトとコンポーネントの階層

```
Layout.astro（HTML シェル・テーマ初期化・Google Fonts・SiteHeader・フッター）
├── SiteHeader.astro（サイト名 + ThemeToggle）
└── ListPageLayout.astro（タイトル・戻るリンク・説明文の共通レイアウト）
    └── PlacesSection.astro（セクション見出し + リンクリスト。Place 型を export）
        └── ListSectionTitle.astro（見出し）
```

ブログ以外のリストページ（アニメ・生息地）はすべて `ListPageLayout` → `PlacesSection` の構成。新しいリストページを追加する場合もこのパターンに従う。ただし `old-watch-anime.astro` は検索付きの単純リスト（`OldWatchAnimes` の `<ul>`）で、PlacesSection を使わない例外。

### データ管理

- **ブログ記事**: `src/content/blog/` に MDX（`.mdx`）。スキーマは `src/content.config.ts`（`title` 必須、`date` 任意、`draft` で非公開フィルタ）
- **MDX コンポーネント**: `src/components/mdx/` を `blog/[slug].astro` の `<Content components={...} />` に渡す。記事側で import せず `<Details summary="...">` のように使える。新しいブログ用コンポーネントも同じ場所に追加する
- **コードフェンス**: `json:package.json` のように `lang:filename` と書くと、Shiki の言語とファイル名表示に分解される（`src/lib/remark-code-filename.mjs`。remark プラグインを使うため `astro.config.mjs` で v7 の既定 Sätteri ではなく `unified()` パイプラインを指定している）
- **アニメリスト**: `src/anime-list/` に集約。`anime-list.ts` が過去視聴分を `OldWatchAnimes`（`string[]`）として export → `src/pages/old-watch-anime.astro` で使用。今期分は `src/anime-list/watch-anime.astro` 内に `Place[]` で定義（`src/pages/watch-anime.astro` はこれを描画するだけのラッパーで、Astro のルーティングのために `src/pages/` に置いている）。前期分は `src/anime-list/last-season-anime.astro` に同じ形で定義する
  - シーズンが変わったら `/season-change`（`.claude/skills/season-change/`）で今期分を前期へ移し（前期の旧一覧は置き換えで消える）、新シーズンの放送作品を公式サイト付きで調べて `src/anime-list/season-anime-list.md` に出力する
  - 新しく見たタイトルは `src/anime-list/anime-list.md`に1行1タイトルで書き、`/anime-list`（`.claude/skills/anime-list/`）で `OldWatchAnimes` 末尾へ転記する。転記後 md は空になる
- **生息地データ**: `habitats.astro` 内に `Place[]` で直接定義

### デザイン方針

アニメ公式サイト風。部品のスタイルは `global.css` にある。

- 色は写真の部屋の明かりから取った 4 色（`--night` / `--violet` / `--pink` / `--amber`）をベタ塗りで使う。光のにじみやぼかしは使わない
- 斜めの角度は `--slant` に揃える。札は `.slant`、中身は `.unslant` で正立に戻す。網点は `.tone`
- 欧文の大見出しと数字は `.display`（Barlow Condensed の斜体 800）、日本語は Noto Sans JP
- ホームのキービジュアル（`.kv`）と下層の見出し帯（`.page-head`）は、テーマによらず同じ配色で固定
- `public/kv.webp` はプロフィール写真を拡大して網点加工したもの（元が 256px のため、粗さをトーンで見せている）
- ホームの件数と作品名は各ページのデータを import して出す（`pages-link.astro`）

### テーマシステム

- `<html data-theme="dark"|"light">` 属性で制御、localStorage に保存
- デフォルトはダークモード（夜の紫のトークン。色は `global.css` の CSS 変数）
- FOUC 防止のため `Layout.astro` の `<head>` 内にインラインスクリプトでテーマを即時適用
- Tailwind のダークモードは `tailwind.config.mjs` で `[data-theme="dark"]` セレクター戦略を使用
- フォントは Google Fonts の Noto Sans JP（400 / 700 / 900）と、欧文見出し用の Barlow Condensed（斜体 800）。serif は使わない

### Tailwind CSS

- **Tailwind v4** を使用（`@tailwindcss/vite` プラグイン経由）
- `global.css` で `@import "tailwindcss"` + `@config` でレガシー設定ファイルを参照
- `@theme inline` で `background` / `foreground` / `muted` / `subtle` / `border` / `surface` / `accent` をユーティリティ化
- カスタム: `font-semibold` を 700 にマッピング（Noto Sans JP に 600 がないため）
- ブログ本文用の `.prose` スタイルは `global.css` に手書き（Tailwind Typography 未使用）

### ビルド設定

`astro.config.mjs` でパフォーマンス最適化を明示している。

- `build.inlineStylesheets: "always"` — CSS を常に HTML へインライン化し、クリティカルパスから外す

### デプロイ・配信

- Vercel（Hobby）に静的出力（adapter なし）でデプロイ
- `vercel.json` で `headers` のみ定義（キャッシュとセキュリティヘッダー）。`/_astro/*` は immutable、`*.webp` は1週間、HTML は Vercel 既定
- CSP は Astro の `security.csp` でページごとのスクリプト・スタイルのハッシュを自動生成する。インラインイベント属性は使わず、外部フォントは Google Fonts だけを許可。Shiki 等の style 属性だけを別のディレクティブで許可する。meta では効かない `frame-ancestors` は `vercel.json` のヘッダーで拒否する
- `astro.config.mjs` に `site: "https://katoline.com"` を設定している（canonical と OGP の絶対 URL の基点）。`Layout.astro` が全ページに canonical・OGP・Twitter カードのメタを出す。OGP 画像は `public/og.png`（1200×630、英数字のみ。日本語フォントが無い環境でも化けないため）
- Dependabot が依存更新 PR を出し、CI（`.github/workflows/ci.yml`）が通ったものをマージする

## 規約

- **コミットメッセージ**: 日本語で記述
- **TypeScript**: strict モード。コンポーネントは Props インターフェースを定義
- **Place 型**: `PlacesSection.astro` から export される `{ label: string; href?: string }` 型がリスト系ページ全体で共有される。空の `href` はリンクにしない。件数サフィックスは `countSuffix`（デフォルト `"件"`）
