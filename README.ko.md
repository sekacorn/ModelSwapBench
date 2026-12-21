# ModelSwapBench

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <strong>한국어</strong> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**실제 AI 워크플로를 위한 오픈소스 모델 이식성 테스트.**

> 이 문서는 영어 [README](README.md)를 번역한 요약본이며, 내용은 영어판이 우선합니다. 마지막 동기화: 2026-12-21. 원어민의 번역 개선을 환영합니다.

Beta · Apache-2.0 · Python 3.11~3.13 · 최신 버전: [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/)

## 개요

벤더를 정하기 전에 같은 워크플로를 로컬, 오픈 웨이트, 자체 호스팅, 호스팅 모델에서 실행해 품질, 지연 시간, 정책 준수, 그리고 **성공한 결과당 비용**을 측정하세요. ModelSwapBench는 모델 교체를 위한 의사결정 지원 도구이며, 리더보드도 아니고 어떤 모델이 항상 더 낫다는 증명도 아닙니다. 빠른 시작 예제는 결정론적 제공자로 실행되므로 모델 다운로드나 유료 자격 증명이 필요 없습니다.

이 프로젝트는 [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) 생태계의 일부이며 단독으로도 사용할 수 있습니다. Linux of AI는 독립 오픈소스 프로젝트로, Linux Foundation과 제휴, 보증, 후원 관계가 없습니다.

## 기능

- 제공자 중립적이며 직접 소유하고 편집하는 YAML/JSON 벤치마크 정의
- 결정론적이고 증거 기반인 평가기. 필수 관문을 모두 통과할 때만 교체를 권장하며, 실패를 종합 점수 뒤에 숨기지 않습니다
- 성공한 결과당 비용(`cost_per_success`). 토큰 단가 또는 추정 컴퓨팅 비용으로 계산할 수 있으며 추정치는 항상 추정치로 표시됩니다
- 벤더 이탈 보고서(`exit-report`)와 작업별 모델 라우팅 계획(`route-plan`)
- 이식 가능한 JSON, CSV, Markdown, HTML 보고서와 재현성 매니페스트
- AI Infrastructure Suite용 `model-swap-evidence.v1` 증거 출력(`swap-evidence`)
- 로컬 우선: `--allow-hosted`를 지정하고 설정에서도 허용한 경우에만 호스팅 제공자를 사용

## 설치

```bash
python -m pip install modelswapbench
```

## 빠른 시작

```bash
modelswapbench doctor
modelswapbench validate examples/support-ticket-triage/benchmark.yaml
modelswapbench run examples/support-ticket-triage/benchmark.yaml
modelswapbench report latest --format markdown
modelswapbench compare latest
```

## 한계

- 결과는 교체 결정을 위한 증거일 뿐, 어떤 모델이 최고라는 증명이 아닙니다.
- 비용 수치는 추정치이며 실제 청구액이 아닙니다.
- 결정론적 제공자는 모의 동작이며, 실제 모델을 반영하는 것은 Ollama와 OpenAI 호환 엔드포인트 실행뿐입니다. 호스팅 엔드포인트는 CI에서 각 제공자 형태를 흉내 낸 오프라인 가짜 구현(provider-shaped offline fakes)으로 검증하며 실제 벤더 계정으로는 검증하지 않습니다.
- 사례 수가 적으면 신뢰도가 낮거나 증거가 부족하다는 판정이 나옵니다.
- Forge 어댑터는 제공자 계층만 다루며 에이전트 오케스트레이션 전체는 다루지 않습니다.

## 보안

| 권고 | 영향받는 버전 | 수정 버전 |
|---|---|---|
| [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5): 모델 `base_url`의 자격 증명과 토큰이 실행 산출물과 로그에 기록됨 | `<= 0.1.0b4` | `0.1.0b5` |

취약점은 Security 탭의 **Report a vulnerability**(GitHub 비공개 취약점 보고)로 알려 주세요. 공개 issue는 사용하지 마세요. 자세한 내용은 [SECURITY.md](SECURITY.md)를 참고하세요.

## 전체 문서 (영어)

명령어, 설정, API, 전체 한계 목록은 영어 [README](README.md)를 참고하세요.

## 라이선스

[Apache License 2.0](LICENSE)을 따릅니다.
