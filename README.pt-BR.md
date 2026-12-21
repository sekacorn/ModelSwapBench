# ModelSwapBench

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <strong>Português (Brasil)</strong> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Testes de portabilidade de modelos de código aberto para fluxos de trabalho de IA reais.**

> Este documento é um resumo traduzido do [README](README.md) em inglês; em caso de divergência, vale a versão em inglês. Última sincronização: 2026-12-21. Melhorias de falantes nativos são bem-vindas.

Beta · Apache-2.0 · Python 3.11 a 3.13 · Versão mais recente: [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/)

## Visão geral

Antes de se comprometer com um fornecedor, execute o mesmo fluxo de trabalho com modelos locais, de pesos abertos, auto-hospedados e hospedados, e meça qualidade, latência, conformidade com políticas e o **custo por resultado bem-sucedido**. O ModelSwapBench é uma ferramenta de apoio à decisão de substituir um modelo, não um ranking nem uma prova de que um modelo é melhor em geral. O exemplo de início rápido usa um provedor determinístico: não baixa modelos nem exige credenciais pagas.

Este projeto faz parte do ecossistema [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) e pode ser usado de forma independente. Linux of AI é um projeto independente e não é afiliado, endossado nem patrocinado pela Linux Foundation.

## Recursos

- Definições de benchmark neutras em relação a provedores, em YAML/JSON, que são suas e você pode editar
- Avaliadores determinísticos baseados em evidências; a substituição só é recomendada quando todos os portões obrigatórios passam, e as falhas nunca ficam escondidas atrás de uma pontuação agregada
- Custo por resultado bem-sucedido (`cost_per_success`), calculado por preço de tokens ou por computação estimada; estimativas são sempre identificadas como tal
- Relatório de saída de fornecedor (`exit-report`) e plano de roteamento de modelos por tarefa (`route-plan`)
- Relatórios portáveis em JSON, CSV, Markdown e HTML, e um manifesto de reprodutibilidade
- Evidência `model-swap-evidence.v1` para a AI Infrastructure Suite (`swap-evidence`)
- Local em primeiro lugar: provedores hospedados só são usados com `--allow-hosted` e se a configuração também permitir

## Instalação

```bash
python -m pip install modelswapbench
```

## Início rápido

```bash
modelswapbench doctor
modelswapbench validate examples/support-ticket-triage/benchmark.yaml
modelswapbench run examples/support-ticket-triage/benchmark.yaml
modelswapbench report latest --format markdown
modelswapbench compare latest
```

## Limitações

- Os resultados são evidência para uma decisão de substituição, não a prova de que um modelo é o melhor.
- Os valores de custo são estimativas, não faturamento medido.
- Provedores determinísticos simulam comportamento; apenas execuções com Ollama ou endpoints compatíveis com OpenAI refletem modelos reais. Endpoints hospedados são verificados no CI contra simulações offline com o formato de cada provedor (provider-shaped offline fakes), não contra contas reais.
- Com poucos casos, a decisão terá baixa confiança ou evidência insuficiente.
- O adaptador do Forge cobre a camada de provedores, não a orquestração completa de agentes.

## Segurança

| Aviso | Afetadas | Corrigido em |
|---|---|---|
| [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5): credenciais e tokens no `base_url` de um modelo eram gravados em artefatos de execução e logs | `<= 0.1.0b4` | `0.1.0b5` |

Para relatar uma vulnerabilidade, use **Report a vulnerability** na aba Security (relato privado de vulnerabilidades do GitHub), não uma issue pública. Veja [SECURITY.md](SECURITY.md).

## Documentação completa (em inglês)

Os comandos, a configuração, a API e a lista completa de limitações estão no [README](README.md) em inglês.

## Licença

Distribuído sob a [Apache License 2.0](LICENSE).
