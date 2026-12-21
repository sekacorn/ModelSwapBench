# ModelSwapBench

<p align="center">
  <a href="README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**面向真实 AI 工作流的开源模型可移植性测试。**

> 本文是英文 [README](README.md) 的翻译摘要，内容以英文版为准。最后同步：2026-12-21。欢迎母语使用者改进译文。

Beta 版 · Apache-2.0 · Python 3.11–3.13 · 最新版本：[![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/)

## 概述

在决定采用某个供应商之前，用同一个工作流测试本地、开放权重、自托管和托管模型，衡量质量、延迟、策略合规以及**每次成功结果的成本**。ModelSwapBench 是模型替换的决策支持工具，不是排行榜，也不能证明某个模型普遍更好。快速开始示例使用确定性提供者，无需下载模型，也无需付费凭据。

本项目是 [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) 生态的一部分，可独立使用。Linux of AI 是独立的开源项目，与 Linux 基金会没有任何隶属、认可或赞助关系。

## 功能

- 与提供商无关、用 YAML/JSON 编写的基准定义，归你所有、可自行编辑
- 确定性、基于证据的评估器；只有所有必需关卡都通过时才推荐替换，失败不会被隐藏在汇总分数里
- 每次成功结果的成本（`cost_per_success`）；成本可按令牌定价或按估算算力计算，估算值始终明确标注
- 供应商退出报告（`exit-report`）和逐任务的模型路由计划（`route-plan`）
- 可移植的 JSON、CSV、Markdown 和 HTML 报告，以及可复现性清单
- 为 AI Infrastructure Suite 输出 `model-swap-evidence.v1` 证据（`swap-evidence`）
- 本地优先：只有在传入 `--allow-hosted` 并在配置中允许时才会使用托管提供者

## 安装

```bash
python -m pip install modelswapbench
```

## 快速开始

```bash
modelswapbench doctor
modelswapbench validate examples/support-ticket-triage/benchmark.yaml
modelswapbench run examples/support-ticket-triage/benchmark.yaml
modelswapbench report latest --format markdown
modelswapbench compare latest
```

## 局限与边界

- 结果是替换决策的证据，不能证明某个模型最好。
- 成本数字是估算，不是实际账单。
- 确定性提供者只是模拟；只有 Ollama 和 OpenAI 兼容端点的运行反映真实模型。托管端点在 CI 中针对离线的提供者形态模拟实现（provider-shaped offline fakes）验证，而非真实供应商账户。
- 用例数量少时会得出低置信度或证据不足的结论。
- Forge 适配器只覆盖提供者层，不覆盖完整的智能体编排。

## 安全

| 公告 | 受影响版本 | 修复版本 |
|---|---|---|
| [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5): 模型 `base_url` 中的凭据和令牌被写入运行产物和日志 | `<= 0.1.0b4` | `0.1.0b5` |

报告漏洞：请在 Security 标签页使用 **Report a vulnerability**（GitHub 私密漏洞报告），不要提交公开 issue。详见 [SECURITY.md](SECURITY.md)。

## 完整文档（英文）

命令、配置、API 和全部局限说明请见英文 [README](README.md)。

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。
