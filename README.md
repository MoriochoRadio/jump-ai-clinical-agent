# Clinical Trial Protocol Review Agent

병원 임상연구팀이 전문가 검토 전에 프로토콜 초안의 누락 항목, 공개 근거, 모집 위험, 병원 데이터 준비도를 한 번에 살펴볼 수 있도록 만든 추적 가능한 사전검토 에이전트 프로토타입입니다.

[![CI](https://github.com/MoriochoRadio/jump-ai-clinical-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/MoriochoRadio/jump-ai-clinical-agent/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11-3776AB)
![Data](https://img.shields.io/badge/Data-Public%20%2B%20Synthetic-2E7D32)
![Safety](https://img.shields.io/badge/Scope-Pre--review%20Support-B3261E)

> 제4회 JUMP AI 신약개발 경진대회 참가를 계기로 기획·개발한 의료IT 포트폴리오 프로젝트입니다. 대회 요구사항을 바탕으로 문제정의, 근거 조사, 제안서 작성, 프로토타입 구현, 시나리오 기반 검증까지 수행했습니다.

이 시스템은 임상시험 프로토콜을 승인하거나 의료적 결정을 내리지 않습니다. 공개·합성 데이터만 사용해 사람이 검토할 질문과 근거 후보를 정리합니다.

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 해결하려는 문제 | 초기 임상시험 프로토콜 검토 정보가 문서, 공개 레지스트리, 문헌, 병원 데이터 관점에 흩어져 있음 |
| 주요 사용자 | 병원 임상연구지원팀, CRC, 의료IT·데이터 지원 담당자 |
| 입력 | 실제 환자정보가 없는 합성 임상시험 프로토콜 시나리오 |
| 공개 근거 | ClinicalTrials.gov API v2, PubMed/NCBI E-utilities |
| 주요 출력 | 완성도 점검, 위험 플래그, 유사시험 비교, 문헌 후보, 병원 데이터 준비도, 후속 질문, 안전성 검토 |
| 구현 형태 | 표준 라이브러리 기반 Python CLI + 읽기 전용 정적 리뷰 대시보드 |
| 검증 범위 | 당뇨병·비소세포폐암 합성 시나리오 2건, 회귀 테스트, GitHub Actions CI |
| 명확한 한계 | 임상적 타당성 검증, 규제 인증, 실제 EMR/HIS 연동, 환자별 판단은 범위 밖 |

빠르게 결과부터 보려면 다음 산출물을 확인하면 됩니다.

- [Scenario 002 리뷰 대시보드](dashboard/scenario_002_review.html)
- [Scenario 002 리뷰어 요약](prototype/runs/scenario_002_run_001/reviewer_summary.md)
- [Scenario 002 최종 사전검토 보고서](prototype/runs/scenario_002_run_001/final_report.md)
- [Scenario 002 평가 기록](prototype/runs/scenario_002_run_001/score.md)

## 목차

1. [왜 이 문제를 선택했나](#왜-이-문제를-선택했나)
2. [무엇을 만들었나](#무엇을-만들었나)
3. [어떻게 동작하나](#어떻게-동작하나)
4. [어떤 결과가 나왔나](#어떤-결과가-나왔나)
5. [AI를 어떻게 활용하고 검증했나](#ai를-어떻게-활용하고-검증했나)
6. [주요 산출물](#주요-산출물)
7. [실행 방법](#실행-방법)
8. [프로젝트 구조](#프로젝트-구조)
9. [기술 선택 Q&A](#기술-선택-qa)
10. [안전 경계와 한계](#안전-경계와-한계)

## 왜 이 문제를 선택했나

임상시험 프로토콜은 연구 목적과 설계만 적는 문서가 아닙니다. 대상자 선정·제외 기준, 평가변수, 안전성 모니터링, 방문 일정, 모집 가정, 수집 데이터까지 실제 연구 운영을 함께 정의합니다.

초기 초안에는 다음 관점이 동시에 필요합니다.

- 임상적으로 필요한 항목이 빠지지 않았는가
- 유사한 공개 임상시험은 어떤 기준과 평가변수를 사용했는가
- 포함·제외 기준이 지나치게 모호하거나 모집을 어렵게 만들지 않는가
- 필요한 정보가 병원 시스템에 있는가, 연구용으로 별도 수집해야 하는가
- 근거와 가정, 한계가 구분되어 있는가

이 정보는 한 문서나 한 시스템에 모여 있지 않습니다. PI, CRC, 의뢰자, 통계·규제 담당자, 의료IT 인력이 서로 다른 관점에서 반복 확인해야 합니다.

프로젝트의 질문은 다음과 같습니다.

> 에이전틱 AI 워크플로우가 전문가 검토 전에 누락 항목과 근거 후보, 병원 데이터 준비도, 후속 질문을 추적 가능한 하나의 사전검토 패킷으로 정리할 수 있을까?

### 의료IT 진로와의 연결

이 프로젝트는 의료진을 대체하는 AI보다 병원 업무를 안전하게 지원하는 시스템에 초점을 맞췄습니다.

- 프로토콜의 자유서술 조건을 구조화된 점검 항목으로 변환합니다.
- 검사, 투약, 영상, 병리, 동의서 등 필요한 데이터를 예상 출처와 연결합니다.
- 일상 진료 데이터와 연구 전용·수기 수집 항목을 구분합니다.
- 실제 연동 전에 데이터 가용성과 책임 경계를 검토할 질문을 만듭니다.

따라서 이 프로젝트의 핵심은 신약 후보 생성이나 새로운 의료 모델 학습이 아니라, 임상연구 문서와 병원 데이터 현실 사이를 연결하는 검토 워크플로우입니다.

## 무엇을 만들었나

합성 프로토콜을 입력하면 다음 산출물을 생성하는 재현 가능한 CLI를 구현했습니다.

| 단계 | 역할 | 생성되는 증거 |
| --- | --- | --- |
| 입력 정규화 | 필수 필드와 자유서술 메모를 구조화 | `normalized_input.json` |
| 완성도 점검 | 연구설계, 적격성, 평가변수, 안전성 항목의 누락·모호성 탐지 | `checklist_findings.json` |
| 공개 시험 검색 | ClinicalTrials.gov에서 유사시험 검색·중복 제거·관련도 정렬 | `sources.json`, `sources_ranked.json` |
| 문헌 후보 검색 | PubMed 메타데이터 검색과 초록 신호 기반 후보 선별 | `pubmed_sources.json`, `pubmed_relevance_review.md` |
| 기준 추출 | ECOG, RECIST, 바이오마커, 단계, 평가시점 등 비교 신호 추출 | `eligibility_criteria_extraction.json` |
| 데이터 준비도 | 필요한 데이터의 예상 병원 출처와 연구 전용 수집 위험 분류 | `data_readiness_table.md` |
| 안전성 비평 | 승인·규제 보장·환자별 권고·근거 조작 등 금지 표현 검사 | `critic_review.md` |
| 보고서 합성 | 발견사항, 근거 후보, 한계, 전문가 후속 질문 정리 | `final_report.md`, `reviewer_summary.md` |

구현된 범위는 다음과 같습니다.

- Python 표준 라이브러리만 사용하는 결정론적 CLI
- ClinicalTrials.gov API v2 실시간 조회
- PubMed/NCBI E-utilities 메타데이터 조회
- 질환·중재별 검색어 확장과 중복 제거
- 키워드 기반 로컬 관련도 점수와 비교표 생성
- 수동 문헌 스크리닝 결과를 구조화 JSON으로 반영
- 병원 데이터 준비도 매핑
- 안전 경계 검사와 추적 가능한 Markdown/JSON 출력
- 읽기 전용 정적 리뷰 대시보드
- `unittest` 회귀 테스트와 GitHub Actions CI

## 어떻게 동작하나

```mermaid
flowchart TD
    A["합성 프로토콜 JSON"] --> B["입력 정규화"]
    B --> C["프로토콜 완성도·위험 점검"]
    B --> D["ClinicalTrials.gov 검색"]
    B --> E["PubMed 문헌 후보 검색"]
    B --> F["병원 데이터 준비도 매핑"]
    D --> G["중복 제거·관련도 정렬·기준 추출"]
    E --> H["초록 신호·수동 스크리닝"]
    C --> I["사전검토 보고서 초안"]
    F --> I
    G --> I
    H --> I
    I --> J["안전성 비평"]
    J --> K["최종 보고서·리뷰어 요약·평가 기록"]
```

각 단계는 서로 다른 파일로 남습니다. 최종 보고서만 보여주는 대신 어떤 입력과 공개 자료가 어떤 판단 후보로 이어졌는지 역추적할 수 있도록 설계했습니다.

### 왜 모델을 새로 학습하지 않았나

이 문제에서 먼저 검증해야 할 것은 큰 모델의 성능보다 다음 질문이라고 판단했습니다.

- 필요한 검토 항목을 일관되게 찾을 수 있는가
- 공개 근거를 실제 식별자와 함께 남길 수 있는가
- 병원 데이터 관점의 질문을 생성할 수 있는가
- 의료·규제 권한을 넘지 않는가
- 같은 입력으로 결과를 다시 만들 수 있는가

그래서 초기 버전은 규칙 기반 검사, 공개 API 도구 사용, 구조화된 추적 기록에 집중했습니다. 이는 LLM 학습 성능을 입증하는 프로젝트가 아니라 에이전트 역할 분리와 검증 가능한 도구 사용을 시험하는 프로토타입입니다.

## 어떤 결과가 나왔나

두 합성 시나리오에 같은 워크플로우를 적용했습니다.

| 시나리오 | 임상 맥락 | 공개 시험 | PubMed 후보 | 내부 루브릭 |
| --- | --- | ---: | ---: | ---: |
| Scenario 001 | 제2형 당뇨병, GLP-1 병용요법, Phase II | 21건 | 미적용 | 100/100 |
| Scenario 002 | 진행성·전이성 비소세포폐암, 면역항암제 병용요법, Phase II | 23건 | 14건 | 98/100 |

이 점수는 합성 시나리오에서 기대한 누락·위험·안전 경계를 보고서가 탐지했는지 확인한 **프로젝트 내부 루브릭 점수**입니다. 임상적 정확도, 실제 프로토콜 품질, 규제 적합성 또는 병원 배포 가능성을 의미하지 않습니다.

### Scenario 001: 제2형 당뇨병

의도적으로 불완전하게 만든 GLP-1 병용요법 프로토콜에서 다음 문제를 탐지했습니다.

- HbA1c 기준의 수치 범위가 불명확함
- 신장기능 제외 기준에 임계값이 없음
- 무작위배정·눈가림·대조군 설계가 명시되지 않음
- 안전성 모니터링 계획이 부족함
- 단일기관 6개월 80명 모집 가정의 근거가 부족함

ClinicalTrials.gov에서 21개 공개 레코드를 수집해 상위 비교시험과 차이점을 정리하고, 일상 병원 데이터와 연구 전용 수집 항목을 분리했습니다.

### Scenario 002: 비소세포폐암

다른 질환에서도 같은 구조가 작동하는지 확인하기 위해 종양학 시나리오를 추가했습니다.

주요 탐지 결과:

- ECOG 수행상태 허용 범위가 정의되지 않음
- RECIST 및 측정 가능한 병변 조건이 불명확함
- PD-L1, EGFR, ALK, ROS1 등 바이오마커 규칙이 부족함
- 이전 면역관문억제제 노출과 면역 관련 안전성 제외기준이 불명확함
- 모집 가능성과 추적 방문 이행 기준의 근거가 부족함

공개 근거와 데이터 준비도 결과:

- ClinicalTrials.gov 고유 레코드 23건
- PubMed 문헌 후보 14건
- 수동 검토 후 직접 지원 후보 5건, 맥락 후보 5건, 직접 근거 제외 4건
- 병원 데이터 매핑 15개 항목 중 고위험·연구 중심 항목 7개
- 안전성 비평 결과 명백한 권한 초과 표현 없음

특히 분자검사, PD-L1, ECOG, CT 영상, RECIST 평가, 동의서, 이상반응은 실제 병원별 시스템 구성과 연구 문서 흐름을 확인해야 하는 항목으로 분류했습니다.

## AI를 어떻게 활용하고 검증했나

이 프로젝트에서는 AI를 정답 생성기가 아니라 연구·개발 동료로 사용했습니다.

### AI가 도운 작업

- 후보 주제 비교와 문제 범위 축소
- 요구사항 및 사용자 시나리오 구조화
- 근거 조사에서 확인할 질문과 출처 후보 정리
- 에이전트 역할과 출력 형식 설계
- 코드·테스트·문서 초안 작성 및 검토
- 과장된 의료 주장과 안전 경계 점검

### 사람이 확인한 작업

- 대회 공고와 제출 양식 해석
- 문헌·가이드라인·공개 API의 실제 존재 여부
- ClinicalTrials.gov NCT ID와 PubMed PMID
- 상위 시험 비교의 사용 가능 범위
- PubMed 후보의 직접 근거·맥락 근거·제외 판단
- 합성 시나리오와 생성 보고서의 일치 여부
- 의료적 판단을 대신하지 않는 표현과 공개 범위

AI가 제안한 문헌명이나 수치를 그대로 신뢰하지 않고, 확인 가능한 공개 식별자와 로컬 산출물을 남기는 것을 원칙으로 삼았습니다. 주요 결정 과정은 [의사결정 기록](docs/06_decision_log.md), [문제정의 근거 검토](research/problem_definition_evidence_review.md), [프로젝트 회고](docs/15_project_retrospective.md)에 정리했습니다.

## 주요 산출물

| 처음 보는 사람이 확인할 파일 | 설명 |
| --- | --- |
| [리뷰 대시보드](dashboard/scenario_002_review.html) | Scenario 002의 위험, 근거, 데이터 준비도, 안전 경계를 한 화면에 요약 |
| [리뷰어 요약](prototype/runs/scenario_002_run_001/reviewer_summary.md) | 전체 산출물을 읽기 전 보는 5분 요약 |
| [최종 보고서](prototype/runs/scenario_002_run_001/final_report.md) | 프로토콜 점검, 공개 근거, 한계, 후속 질문을 합친 결과 |
| [유사시험 비교](prototype/runs/scenario_002_run_001/top_trial_comparison.md) | 관련도가 높은 공개 임상시험 비교 |
| [적격성 기준 추출](prototype/runs/scenario_002_run_001/eligibility_criteria_extraction.json) | ECOG, RECIST, 단계, 바이오마커, 시점 등 구조화 결과 |
| [문헌 스크리닝](prototype/runs/scenario_002_run_001/pubmed_manual_screening_notes.md) | PubMed 후보를 직접 근거·맥락·제외로 구분한 기록 |
| [데이터 준비도](prototype/runs/scenario_002_run_001/data_readiness_table.md) | 병원시스템 데이터와 연구 전용 수집 항목 구분 |
| [평가 기록](prototype/runs/scenario_002_run_001/score.md) | 내부 루브릭 점수와 해석상의 제한 |
| [워크플로우 설계](docs/11_mvp_agent_workflow.md) | 에이전트 역할, 입출력, 실패 처리 원칙 |
| [대회 참여 기록](docs/14_competition_participation_record.md) | 프로젝트가 시작된 배경과 공개 저장소 범위 |

## 실행 방법

### 요구사항

- Python 3.10 이상
- API 키 불필요
- 외부 Python 패키지 불필요
- 실시간 공개 근거 조회 시 인터넷 연결 필요

### Scenario 001 실행

```powershell
python prototype/run_scenario.py `
  --input prototype/inputs/scenario_001.json `
  --run-id scenario_001_local `
  --fetch-sources
```

### Scenario 002 실행

```powershell
python prototype/run_scenario.py `
  --input prototype/inputs/scenario_002.json `
  --run-id scenario_002_local `
  --fetch-sources `
  --fetch-pubmed
```

기존 실행 폴더를 덮어써야 할 때만 `--overwrite`를 추가합니다. 결과는 `prototype/runs/<run-id>/`에 저장됩니다.

### 테스트

```powershell
python -m unittest discover -s tests
```

GitHub Actions도 push와 pull request마다 같은 회귀 테스트를 실행합니다.

### 정적 대시보드

별도 서버 없이 다음 파일을 브라우저에서 열 수 있습니다.

```text
dashboard/scenario_002_review.html
```

대시보드는 읽기 전용 요약 화면이며, 원본은 `prototype/runs/scenario_002_run_001/`의 Markdown·JSON 산출물입니다.

## 프로젝트 구조

```text
jump-ai-clinical-agent/
├── dashboard/              # Scenario 002 읽기 전용 리뷰 화면
├── docs/                   # 문제선정, 요구사항, 설계, 의사결정, 회고
├── experiments/            # 합성 시나리오 정의와 내부 평가 루브릭
├── proposal/               # 대회 제안서 준비 과정과 공개 가능한 작업본
├── prototype/
│   ├── inputs/             # 합성 프로토콜 JSON
│   ├── prompts/            # 에이전트 역할·출력 명세
│   ├── runs/               # 재현 가능한 실행 산출물
│   └── run_scenario.py     # CLI 진입점
├── research/               # 문제정의 근거와 출처 검토
├── scripts/                # 제안서 작업본 생성 보조 도구
├── tests/                  # 회귀 테스트
└── README.md
```

## 기술 선택 Q&A

Based on the repository's decision records (`docs/06_decision_log.md`, `docs/11_mvp_agent_workflow.md`, `docs/18_next_portfolio_improvement_decision.md`), this section summarizes the reasons behind the main technical choices. Each answer is given in English with the original Korean below.

저장소의 결정 기록(`docs/06_decision_log.md`, `docs/11_mvp_agent_workflow.md`, `docs/18_next_portfolio_improvement_decision.md`)에 근거해, 주요 기술 선택의 이유를 영어·한국어로 요약합니다.

**Q. Why is the prototype built with standard-library Python only, without LLM API calls?**
A. The default execution path is designed to run without external APIs, LLM calls, or third-party dependencies (see `prototype/run_scenario.py`). Anyone can reproduce identical results without an API key, and because every artifact is generated deterministically, the full outputs can be tracked and verified on GitHub.

> **한국어 Q. 왜 프로토타입을 표준 라이브러리 Python만으로, LLM API 호출 없이 만들었나?**
> A. 기본 실행 경로가 외부 API·LLM 호출·서드파티 의존성 없이 동작하도록 설계했습니다(`prototype/run_scenario.py` 참조). API 키 없이 누구나 동일한 결과를 재현할 수 있고, 모든 산출물이 결정적(deterministic)으로 생성되므로 GitHub에서 출력 전체를 추적·검증할 수 있습니다.

**Q. Why a lightweight workflow with separated roles instead of a single-prompt reviewer?**
A. In `docs/11_mvp_agent_workflow.md`, three options were compared — single prompt (A), large-scale multi-agent (B), lightweight multi-agent (C) — and C was chosen. A single prompt is weak on tool use and traceability, a large-scale system is excessive for a first MVP, and separating deterministic checks, public-source retrieval, data-readiness mapping, and safety review into stages lets each stage be inspected on its own.

> **한국어 Q. 왜 단일 프롬프트 리뷰어가 아니라 역할이 분리된 경량 워크플로우인가?**
> A. `docs/11_mvp_agent_workflow.md`에서 단일 프롬프트(A), 대규모 멀티에이전트(B), 경량 멀티에이전트(C) 세 안을 비교해 C를 선택했습니다. 단일 프롬프트는 도구 사용과 추적성이 약하고 대규모 시스템은 첫 MVP로 과하며, 결정적 체크·공개 소스 검색·데이터 준비도 매핑·안전 리뷰를 단계로 분리하면 각 단계를 따로 검사할 수 있습니다.

**Q. Why only synthetic scenarios instead of real data?**
A. Because the protocol pre-review workflow itself can be demonstrated without real patient data or EMR/HIS integration, and the full set of artifacts can be kept in a public repository while respecting the safety boundary (Section 07). The medical plausibility of the scenarios was reviewed after the fact in a separate document (`medical_plausibility_safety_review.md`).

> **한국어 Q. 왜 실제 데이터 대신 합성 시나리오만 사용하나?**
> A. 실제 환자 데이터나 EMR/HIS 연동 없이도 프로토콜 사전 리뷰 워크플로우 자체는 증명할 수 있고, 안전 경계(07절)를 지키면서 전체 산출물을 공개 저장소에 남길 수 있기 때문입니다. 시나리오의 의학적 개연성은 별도 문서(`medical_plausibility_safety_review.md`)로 사후 검토했습니다.

**Q. Why ClinicalTrials.gov and PubMed as evidence sources?**
A. Both provide structured records through public APIs (ClinicalTrials.gov API v2, NCBI E-utilities), enabling reproducible retrieval without an API key, and they map directly to the pre-review tasks of similar-trial comparison and literature candidate screening. Retrieved records are de-duplicated by NCT ID and then relevance-ranked locally, leaving an evidence trace.

> **한국어 Q. 왜 근거 소스로 ClinicalTrials.gov와 PubMed를 선택했나?**
> A. 둘 다 공개 API(ClinicalTrials.gov API v2, NCBI E-utilities)로 구조화된 레코드를 제공해 API 키 없이 재현 가능한 검색이 가능하고, 유사 시험 비교와 문헌 후보 스크리닝이라는 사전 리뷰 업무에 직접 대응됩니다. 검색 결과는 NCT ID 기준으로 중복 제거한 뒤 로컬에서 관련도 랭킹을 매겨 근거 추적을 남깁니다.

**Q. Why is the safety critic a separate stage?**
A. To filter out forbidden claims — protocol approval claims, regulatory compliance guarantees, patient-specific treatment recommendations, recruitment guarantees — with deterministic regex-based checks (`FORBIDDEN_CLAIM_PATTERNS`) before the final report is generated. That the system never makes claims beyond its authority is enforced by code structure, not by a prompt.

> **한국어 Q. 왜 안전 크리틱(safety critic)을 별도 단계로 두었나?**
> A. 프로토콜 승인 주장, 규제 준수 보장, 환자별 치료 권고, 모집 보장 같은 금지 표현을 정규식 기반 결정적 체크(`FORBIDDEN_CLAIM_PATTERNS`)로 최종 리포트 생성 전에 걸러내기 위해서입니다. 시스템이 권한을 넘는 주장을 하지 않는다는 것을 프롬프트가 아니라 코드 구조로 강제합니다.

**Q. Why build a CLI first instead of a web app, and limit the UI to a static dashboard?**
A. The CLI workflow was judged better for debugging and for securing portfolio evidence (reproducible run artifacts) (`docs/11`). Per the decision in `docs/18`, the later UI was scoped down to a read-only dashboard with no backend, network calls, or external packages, keeping the CLI as the single source of truth.

> **한국어 Q. 왜 웹 앱이 아니라 CLI를 먼저 만들고, UI는 정적 대시보드로 제한했나?**
> A. CLI 워크플로우가 디버깅과 포트폴리오 증거(재현 가능한 run 산출물) 확보에 유리하다고 판단했습니다(`docs/11`). 이후 UI는 `docs/18`의 의사결정에 따라 백엔드·네트워크 호출·외부 패키지가 없는 읽기 전용 대시보드로 범위를 제한하고, CLI를 single source of truth로 유지했습니다.

## 안전 경계와 한계

이 프로젝트는 다음 작업을 하지 않습니다.

- 실제 환자 데이터 사용
- 실제 EMR/HIS 접속 또는 데이터 추출
- 프로토콜 승인·거절 판단
- IRB 또는 규제 준수 인증
- 환자별 임상시험 적격성 판정
- 진단·치료·투약 권고
- 모집 성공 또는 임상적 유효성 보장

현재 방식의 기술적 한계도 명확합니다.

- 키워드와 정규표현식 추출은 조건을 놓치거나 과도하게 잡을 수 있습니다.
- 공개 레지스트리와 PubMed 메타데이터는 전문가가 원문과 함께 재검토해야 합니다.
- 내부 루브릭 점수는 합성 시나리오에서 기대한 동작을 확인한 값입니다.
- 병원 데이터 준비도는 일반적인 예상이며 실제 기관의 시스템 구성과 다를 수 있습니다.
- 임상 전문가, CRC, 통계·규제 담당자의 실제 사용성 평가는 아직 수행하지 않았습니다.

따라서 현재 결과물은 배포 가능한 의료 소프트웨어가 아니라, 의료IT 관점에서 안전하고 추적 가능한 임상시험 프로토콜 사전검토 흐름을 검증한 포트폴리오 프로토타입입니다.

## 프로젝트 상태

포트폴리오 프로토타입의 계획된 핵심 범위는 완료했습니다.

- 문제정의와 공개 근거 검토 완료
- 합성 시나리오 2건 구현·실행 완료
- ClinicalTrials.gov와 PubMed 연동 완료
- 구조화된 실행 기록과 리뷰어 요약 완료
- 회귀 테스트와 CI 구성 완료
- 읽기 전용 리뷰 대시보드 완료

향후 확장은 실제 임상연구 전문가 검토, 기관별 데이터 가용성 검증, 추출 로직 정밀도 평가가 확보될 때 진행하는 것이 적절합니다.

---

Repository: [MoriochoRadio/jump-ai-clinical-agent](https://github.com/MoriochoRadio/jump-ai-clinical-agent)
