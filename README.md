# Yuk! — Journal

読書・旅行・写真をMarkdownで追加する個人サイト。

https://ukithub.github.io

## 記事の追加

`_posts/YYYY-MM-DD-slug.md` を作成します。公開ブランチへの保存は公開操作です。本人が最終原稿を承認してから追加します。

```yaml
---
layout: post
title: "記事タイトル"
categories: [reading]
---
```

本文をMarkdownで書きます。categoriesは reading / travel / photos のいずれか。日付は実際の投稿日を使います。読書には確認できた book_title / book_author / read_date / tags / spoilers を追加できます。不明な項目は省略します。

写真は assets/photos/ に保存し、本文に `![写真の内容を説明する代替テキスト](/assets/photos/filename.jpg)` と記述します。写真は本人が公開を許可したものだけを使用し、必要に応じて位置情報を削除してから追加します。

トップの新着とカテゴリページには投稿が自動表示されます。旅行地図と年別の写真はルートの index.html で管理します。

GitHub PagesはmainブランチのルートからJekyllでビルドする設定を使用します。既存の外部ビルド設定がある場合は調整してください。

`assets/botanical-hero.webp` はサイト装飾用に生成した植物のイメージです。実際の旅行写真や撮影記録には含めません。
