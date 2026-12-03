# catorce-apm-sample

チームの Codex 用スキルと共通ルールを、[APM (Agent Package Manager)](https://microsoft.github.io/apm/) で配布する研修用サンプルです。

公開パッケージとして、スキル `php-security-review` とチーム共通ルール（使う側で `apm compile` すると `AGENTS.md` になる）を配ります。

## 何ができるか

- スキルと共通ルールを git リポジトリに一度定義する
- 各プロジェクトの `apm.yml` でそのパッケージを依存関係として宣言する
- `apm install` で、Codex が読む場所に同じファイルを再現する
- `apm.lock.yaml` がコミットとファイルのハッシュを固定するので、メンバーと CI で同じ内容になる

APM はファイルの配置までを担当します。エージェントの実行そのものは Codex 側の話です。

## 配る側の構成

```
apm.yml                                          # パッケージのマニフェスト
.apm/skills/php-security-review/SKILL.md         # スキル本体
.apm/instructions/team-rules.instructions.md     # チーム共通ルール
consumer-example/apm.yml                         # 使う側のマニフェスト例
```

配布用パッケージでは `targets:` を書いていません。公式の案内どおり、書くと使う側のハーネスがそれに制限されるためです。`includes: auto` により、`.apm/` 以下がパッケージの中身になります。

ローカル確認（このリポジトリで）:

```bash
apm install --target codex
apm compile --target codex
apm audit
```

スキルは `.agents/skills/php-security-review/` に、共通ルールはルートの `AGENTS.md` に出ます。これらは生成物なので、このリポジトリにはコミットしていません。使う側が自分のプロジェクトで生成します。

バージョンを出すときは、`apm.yml` の `version:` と同じタグを付けます。

```bash
git tag -a v1.0.0 -m "v1.0.0"
git push --follow-tags
```

## 使う側の手順

1. [APM CLI を入れる](https://microsoft.github.io/apm/getting-started/installation/)。例:

   ```bash
   # macOS
   brew install apm

   # Linux / macOS（Homebrew なし）
   curl -sSL https://aka.ms/apm-unix | sh

   # pip（Python 3.11+）
   pip install apm-cli
   ```

   入れたら `apm --version` で確認する。

2. アプリケーションのリポジトリで、Codex 向けのマニフェストを用意する（見本は [`consumer-example/apm.yml`](consumer-example/apm.yml)）。

   ```yaml
   name: your-project
   version: 1.0.0
   targets:
     - codex
   dependencies:
     apm:
       - kazukiizutani-spacedata/catorce-apm-sample#v1.0.0
   ```

   まだ `apm.yml` がなければ `apm init -y --target codex` でも作れます。そのあと依存を追加してください。

3. インストールして、共通ルールを `AGENTS.md` にまとめる。

   ```bash
   apm install
   apm compile
   ```

   `apm.yml` と `apm.lock.yaml` をコミットする。`apm_modules/` は gitignore される。

4. Codex が読む場所（プロジェクトルートからの相対パス）:

   | 内容 | 場所 |
   | --- | --- |
   | スキル | `.agents/skills/php-security-review/SKILL.md` |
   | チーム共通ルール | `AGENTS.md`（`apm compile` のあと） |

   新しいセッションを開始すると、Codex がこれらを読みます。

## 運用（更新・バージョン・レビュー）

- **固定**: `#v1.0.0` のようにタグを書くと、そのリリースに留まります。動かすには `apm.yml` のタグを書き換えて `apm install` します。
- **範囲指定**: `#^1.0.0` のように書くと、`apm update` で許可された範囲の新しいタグに進めます。先に `apm outdated` や `apm update --dry-run` で確認できます。
- **ロックファイル**: `apm.lock.yaml` が解決したコミットと、配置したファイルの SHA-256 を記録します。差分は通常のコードと同じようにレビューしてください。ロックファイルは「何が入ったか」を示すだけで、安全であることの証明ではありません。
- **再現**: ロックファイルを変えたあとは、各自が `apm install` します。CI では `apm install --frozen` を使います。指示を変えたあとはもう一度 `apm compile` します。
- **プライベートリポジトリ**: このサンプルは公開リポジトリなので、インストールにトークンは不要です。社内のプライベートリポジトリを配布元にする場合は、GitHub の読み取り権限がある PAT を `GITHUB_APM_PAT` に設定するか、`gh auth login` 済みの環境を使います。トークンはリポジトリに置かないでください。詳細は公式の [Install failures（認証）](https://microsoft.github.io/apm/troubleshooting/install-failures/) と、[Use skills, plugins and MCP servers](https://microsoft.github.io/apm/consumer/) から辿れる「Use private sources」を見てください。

## ライセンス

[MIT](LICENSE)
