# apm-modules-public

複数のリポジトリで使う APM モジュールです。

- `common/`：Conventional Commits、PR、実際に参加したエージェントの共同作者表記。
- `codex/`：Codex 専用の作業・検証ルール。

## 取り込み方

```sh
apm install https://github.com/di-molto-mitaka/apm-modules-public/tree/common-v0.0.1/common
apm install --target codex https://github.com/di-molto-mitaka/apm-modules-public/tree/codex-v0.0.1/codex
apm compile --target codex
```

Codex を使わない場合は `common/` のみで構いません。配布元は公開リポジトリなので、読み取り権限の追加設定は不要です。利用側の apm.yml とロックファイルで参照先を固定します。

## リリース

初回リポジトリリリースは `0.0.1`。モジュールを更新するときはその apm.yml の version を変え、マージ後に `<名前>-v<バージョン>` のタグを付けます。タグは付け替えません。
