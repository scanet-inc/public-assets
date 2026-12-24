# public-assets

社内プロダクトから参照する公開ファイル置き場。

このリポジトリのファイルの権利はスキャネット株式会社に帰属する。閲覧は自由だが、無断での複製・再配布・再利用は禁止する。

Copyright © 2026 SCANET Inc. All Rights Reserved.

## ルール

- このリポジトリの内容は誰でも閲覧できる。公開してよいファイルだけを置く
- 削除しても履歴に残るため、機密情報・個人情報・顧客情報は置かない
- 変更はプルリクエストで行う
- 長期ブランチは master のみ。作業ブランチ（例: feat/add-xxx）から master へのPRで変更する。main / dev / develop / next は作成できない
- ファイルはプロダクトごとのフォルダに置く（例: coa-la/icon.png）。サイト共通の favicon.ico は例外としてルート直下に置く。公開URLは https://assets.scanet.app/ の後ろにパスを続けたもの

## 運用メモ

- 公開はGitHub Pages（master、/ (root)）。カスタムドメイン `assets.scanet.app` は、ルート直下の `CNAME` ファイルと、AWS Route 53（`scanet.app` のホストゾーン）の次のレコードで成り立っている。どちらかを消すとURLが開けなくなる
  - `assets` のCNAME: `scanet-inc.github.io`
  - `_github-pages-challenge-scanet-inc` のTXT: 組織でのドメイン検証用（削除しない）
- `CNAME` ファイルは削除・変更しない。ドメインを変える場合は、参照元のURLを全て切り替えてから行う
