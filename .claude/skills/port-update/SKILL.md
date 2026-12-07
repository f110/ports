---
name: port-update
description: Portfile のソフトウェアを新しいバージョンにアップデートする。「新しい○○が出てるのでアップデートして」「○○をバージョンアップして」などの依頼で使う。
---

# バージョンアップ方法

Cargo や go のソフトウェアはアップデートツールを使用することができる。
アップデートツールは https://github.com/f110/mono/tree/master/go/cmd/port-updater

1. アップデートツールのリポジトリがローカルにclone済みかどうか探す
2. 対象ソフトウェアのアップデート先バージョンを決定する
3. バージョンを指定して port-updater を起動する
    - mono リポジトリで `go run ./go/cmd/port-updater --new-version <version> --write <Portfileの絶対パス>` を実行する
    - Cargo の場合は `cargo.crates` を修正する必要がある場合がある
    - 2カラム目のバージョン番号を右揃えにする
4. ソフトウェアごとにアップデートコミットを作成する
