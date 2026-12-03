# 使う側の例

このフォルダは、アプリケーション側のリポジトリに置く `apm.yml` の見本です。

1. APM CLI を入れる（[公式のインストール手順](https://microsoft.github.io/apm/getting-started/installation/)）
2. 自分のプロジェクトのルートに、この `apm.yml` を置く（または同等の内容を書く）
3. そこで次を実行する

```bash
apm install
apm compile
```

Codex 向けには、スキルが `.agents/skills/php-security-review/SKILL.md` に、共通ルールがルートの `AGENTS.md` に入ります。詳しくはリポジトリ直下の README を見てください。
