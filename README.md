# template_rust_egui

ZedのDev Container機能を使った、eguiの最小テンプレート

## 概要

[egui](https://github.com/emilk/egui) を使ったGUIアプリを、すぐに開発を始められるようにした最小限のテンプレートです。"Hello World!!!" とだけ表示されます。ZedのDev Container機能を利用しており、ビルドはコンテナ内で行います。※Debian系Linuxでの開発を想定しており、WindowsやmacOSには対応していません。

## プロジェクト構成

| 項目 | 内容 |
| ---- | ---- |
| エディタ | Zed |
| 使用言語 | Rust |
| GUIフレームワーク | egui (eframe) v0.38.1 |
| 仮想化 | Docker |
| ベースイメージ | rust:1.101.0-trixie |

## セットアップ

1. リポジトリをクローンする

   ```bash
   git clone https://github.com/takayoshi-dev/template_rust_egui.git
   cd template_rust_egui
   ```

2. コンテナのUID/GIDをホスト側と合わせる

   ホスト側で以下のコマンドを実行し、UIDとGIDを確認します。

   ```bash
   id -u
   id -g
   ```

   確認した値を `devcontainer.json` の `DEV_UID` と `DEV_GID` に設定します。

3. Dev Containerを起動する

   Zedで「Open Remote Folder」を選択し、「Connect Dev Container」をクリックします。

4. Zedの制限モードを解除する

   Zedの左上に黄色い文字で「Restricted Mode」と表示されます。これをクリックし、確認メッセージで「Trust and Continue」を選択すると解除できます。

以上でセットアップは完了です。

## 使い方

### コマンド一覧（エイリアス付き）

| 操作 | コマンド | エイリアス | 出力パス |
| ---- | -------- | ---------- | ------ |
| ビルド | `cargo build` | `cb` | `target/<ターゲット名>/debug/template_rust_egui` |
| リリースビルド | `cargo build --release` | `cbr` | `target/<ターゲット名>/release/template_rust_egui` |
| テスト | `cargo test` | `ct` | |
| ドキュメント生成 | `cargo doc --no-deps` | `cdoc` | |
| クリーン（ビルド成果物の削除） | `cargo clean` | `ccl` | |

エイリアスの詳細は [.aliases](./.devcontainer/.aliases) を参照してください。

### ビルドターゲットの切り替え

ターゲットは `.cargo/config.toml` の `target` フィールドで変更できます。  
変更後、`cargo build` を実行すると指定したターゲット向けにビルドされます。

| 対象 | ターゲット名 | 実行ファイル名 |
| ------ | ------------ | -------------- |
| Linux | `x86_64-unknown-linux-gnu` | `template_rust_egui` |
| Windows | `x86_64-pc-windows-gnu` | `template_rust_egui.exe` |

### 実行方法（動作確認）

- ホストPC上でバイナリファイルを直接実行してください
- バイナリ名は `Cargo.toml` の `name` で変更できます（デフォルトは `template_rust_egui`）
- 念のため `ls -l` で、ユーザーに実行権限があることを確認してください

## 更新履歴

詳細は [CHANGELOG.md](./CHANGELOG.md) を参照してください。
