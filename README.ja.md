# ModelSwapBench

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <strong>日本語</strong> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**実際の AI ワークフローのための、オープンソースのモデル可搬性テスト。**

> この文書は英語版 [README](README.md) の翻訳による要約です。内容は英語版が優先されます。最終同期日：2026-12-21。ネイティブ話者による改善を歓迎します。

Beta · Apache-2.0 · Python 3.11〜3.13 · 最新版：[![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/)

## 概要

ベンダーを決める前に、同じワークフローをローカル、オープンウェイト、セルフホスト、ホスト型の各モデルで実行し、品質、レイテンシ、ポリシー準拠、そして**成功した成果あたりのコスト**を測定します。ModelSwapBench はモデル置き換えのための意思決定支援ツールであり、リーダーボードではなく、あるモデルが常に優れていることの証明でもありません。クイックスタートは決定論的なプロバイダで動き、モデルのダウンロードも有料の認証情報も不要です。

このプロジェクトは [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) エコシステムの一部で、単独でも利用できます。Linux of AI は独立したオープンソースプロジェクトであり、Linux Foundation との提携・承認・後援の関係はありません。

## 機能

- プロバイダ中立で、自分で所有・編集できる YAML / JSON のベンチマーク定義
- 決定論的で証拠に基づく評価器。必須のゲートがすべて通ったときだけ置き換えを推奨し、失敗を集計スコアの陰に隠しません
- 成功した成果あたりのコスト（`cost_per_success`）。トークン単価または推定計算コストで算出でき、推定値は常に推定と明記されます
- ベンダー離脱レポート（`exit-report`）とタスクごとのモデルルーティング計画（`route-plan`）
- ポータブルな JSON、CSV、Markdown、HTML のレポートと再現性マニフェスト
- AI Infrastructure Suite 向けの `model-swap-evidence.v1` 証拠の出力（`swap-evidence`）
- ローカルファースト：`--allow-hosted` を指定し、設定でも許可した場合にのみホスト型プロバイダを使用

## インストール

```bash
python -m pip install modelswapbench
```

## クイックスタート

```bash
modelswapbench doctor
modelswapbench validate examples/support-ticket-triage/benchmark.yaml
modelswapbench run examples/support-ticket-triage/benchmark.yaml
modelswapbench report latest --format markdown
modelswapbench compare latest
```

## 制限事項

- 結果は置き換え判断の証拠であり、あるモデルが最良であることの証明ではありません。
- コストの数値は推定であり、実際の請求額ではありません。
- 決定論的プロバイダは模擬であり、実際のモデルを反映するのは Ollama と OpenAI 互換エンドポイントでの実行だけです。ホスト型エンドポイントは CI で各プロバイダの形を模したオフラインのフェイク（provider-shaped offline fakes）に対して検証しており、実際のベンダーアカウントでは検証していません。
- ケース数が少ないと、信頼度が低いか証拠不十分という判定になります。
- Forge アダプタはプロバイダ層のみを対象とし、エージェントのオーケストレーション全体は対象外です。

## セキュリティ

| アドバイザリ | 影響を受けるバージョン | 修正バージョン |
|---|---|---|
| [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5): モデルの `base_url` に含まれる認証情報やトークンが実行成果物とログに書き込まれた | `<= 0.1.0b4` | `0.1.0b5` |

脆弱性は Security タブの **Report a vulnerability**（GitHub の非公開脆弱性報告）からご報告ください。公開 issue は使わないでください。詳しくは [SECURITY.md](SECURITY.md) をご覧ください。

## 完全なドキュメント（英語）

コマンド、設定、API、制限事項の全体は英語版 [README](README.md) をご覧ください。

## ライセンス

[Apache License 2.0](LICENSE) で提供されています。
