<img src="docs/readme/banner.png" width="100%" alt="jump-ai-clinical-agent — 임상시험 프로토콜 사전검토 에이전트. 제4회 JUMP AI 신약개발 경진대회 참가작, 4인 팀, AI 코딩 도구로 구현. 폐암 합성 프로토콜에서 위험 6개를 찾고 공개 임상시험 23건을 비교, 테스트와 CI 통과">

<div align="center">

[![CI](https://github.com/MoriochoRadio/jump-ai-clinical-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/MoriochoRadio/jump-ai-clinical-agent/actions/workflows/ci.yml) ![Python](https://img.shields.io/badge/Python-표준_라이브러리-3776AB?logo=python&logoColor=white) ![ClinicalTrials.gov](https://img.shields.io/badge/ClinicalTrials.gov-API_v2-205493) ![PubMed](https://img.shields.io/badge/PubMed-E--utilities-326599) ![Data](https://img.shields.io/badge/데이터-공개_+_합성만-555555)

**한국어** | [English](README.en.md)

</div>

> [!IMPORTANT]
> 대회 참가를 계기로 만든 프로토타입입니다. 임상시험 프로토콜을 승인하거나 의료적 판단을 하지 않으며, 공개 자료와 합성 시나리오만 씁니다. 코드와 문서 초안은 AI 코딩 도구로 만들었고, 내가 한 일과 AI가 한 일은 [아래](#ai와-나눈-일)에 나눠 적었습니다.

## 한눈에 보기

<table>
<tr><th width="110" align="left">기획 의도</th><td>전문가가 보기 전에, 임상시험 프로토콜 초안의 빠진 항목 · 모집 위험 · 병원 데이터 준비도를 한 번에 정리해 주자</td></tr>
<tr><th align="left">기간 · 인원</th><td>2026.07 ~ 08 · 4인 팀 · 제4회 JUMP AI 신약개발 경진대회 (규제 대응 · 지능형 임상시험 설계 분야)</td></tr>
<tr><th align="left">기술</th><td>Python(표준 라이브러리만) · ClinicalTrials.gov API v2 · PubMed E-utilities · unittest · GitHub Actions</td></tr>
<tr><th align="left">내 역할</th><td><b>주제 선정 · 문제 정의, 에이전트 흐름 설계, 프로토타입 구현(AI 코딩 도구 활용), 공개 근거 확인</b></td></tr>
<tr><th align="left">주요 결과</th><td>합성 프로토콜 2건(당뇨 · 폐암)에서 빠진 항목과 위험을 찾아 사전검토 보고서로 정리<br>폐암 시나리오: <b>공개 임상시험 23건</b> 비교 · 문헌 후보 14건 판단 · 고위험 데이터 항목 7개<br>회귀 테스트와 <b>GitHub Actions CI 통과</b></td></tr>
</table>

<p align="center">
<a href="#1-왜-만들었나">왜 만들었나</a> ·
<a href="#2-무엇을-하나">무엇을 하나</a> ·
<a href="#3-어떻게-만들었나">어떻게 만들었나</a> ·
<a href="#4-결과와-한계">결과와 한계</a> ·
<a href="#5-리뷰">리뷰</a> ·
<a href="#코드와-실행">코드와 실행</a>
</p>

## 1. 왜 만들었나

임상시험 프로토콜은 대상자 기준, 평가 변수, 안전성 관리, 방문 일정, 수집할 데이터까지 정하는 문서입니다. 초안을 볼 때 확인할 정보가 문서 · 공개 등록 사이트 · 문헌 · 병원 시스템에 흩어져 있습니다.

| 문제 | 지금은 | 이 프로젝트는 |
|---|---|---|
| **빠진&nbsp;항목** | 기준이 모호하거나 빠진 곳을 사람이 하나씩 찾음 | 연구 설계 · 대상자 기준 · 평가 변수 · 안전성 항목을 점검표로 확인 |
| **비교&nbsp;근거** | 비슷한 공개 임상시험과 문헌을 따로 찾아야 함 | ClinicalTrials.gov · PubMed에서 찾아 식별 번호(NCT · PMID)와 함께 남김 |
| **병원&nbsp;데이터** | 필요한 정보가 병원 시스템에 있는지 늦게 알게 됨 | 데이터마다 예상 출처를 붙이고, 연구용으로 따로 모아야 할 항목을 구분 |

## 2. 무엇을 하나

합성 프로토콜(JSON)을 넣으면 점검 결과 · 공개 근거 · 데이터 준비도 · 후속 질문을 묶은 사전검토 보고서가 나옵니다. 아래는 폐암 시나리오 결과를 한 화면에 모은 읽기 전용 대시보드입니다.

<img src="docs/readme/dashboard.png" width="100%" alt="리뷰 대시보드. 위에는 입력, 점검, 공개 근거, 데이터 준비도, 보고서 다섯 단계. 아래 왼쪽에는 찾은 위험 6개(연구 설계 불명확, ECOG 기준, 측정 가능 병변 기준, 바이오마커 기준 4개는 높음, 모집 근거와 추적 방문 2개는 보통), 오른쪽에는 시나리오 범위(진행성 비소세포폐암, 면역항암제, 2상)">

| 쓰는 사람 | 할 수 있는 일 |
|---|---|
| **병원 임상연구지원팀 · CRC** | 전문가 검토 전에 초안의 빠진 항목과 후속 질문을 먼저 받아 봄 |
| **의료IT · 데이터 담당** | 프로토콜에 필요한 데이터가 병원 시스템 어디에 있을지, 따로 모아야 할지 미리 확인 |

## 3. 어떻게 만들었나

자동 단계는 모두 규칙과 공개 API로 돌아가고, 같은 입력이면 같은 결과가 나옵니다. 단계마다 결과가 파일로 남아 보고서의 판단을 거슬러 확인할 수 있습니다.

```mermaid
flowchart LR
    A[합성 프로토콜<br/>JSON] --> B[완성도 · 위험<br/>점검]
    A --> C[ClinicalTrials.gov<br/>유사 시험 검색]
    A --> D[PubMed<br/>문헌 후보 검색]
    A --> E[병원 데이터<br/>준비도 분류]
    D --> H[문헌 후보 판단<br/>근거 · 맥락 · 제외]
    C --> V[NCT · PMID<br/>실제 확인]
    B --> R[보고서 초안]
    E --> R
    H --> R
    V --> R
    R --> S[안전성 검사<br/>금지 표현 걸러냄] --> F[최종 보고서<br/>대시보드]
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class H,V mine
    class A,B,C,D,E,R,S,F plain
```

<p align="center"><sub>빨간 굵은 테두리 = 내가 판단한 단계 · 회색 = AI 코딩 도구로 만든 자동 단계</sub></p>

### AI와 나눈 일

| | 맡은 일 |
|---|---|
| **AI&nbsp;코딩&nbsp;도구** | 후보 주제 비교, 요구사항 · 사용자 시나리오 정리, 에이전트 역할 · 출력 형식 초안, 코드 · 테스트 · 문서 초안 |
| **나** | 대회 공고와 제출 양식 해석, 주제 범위 결정, NCT · PMID가 실제로 있는지 확인, 문헌 후보를 근거 · 맥락 · 제외로 판단, 보고서와 시나리오 대조, 공개 범위 결정 |

<table>
<tr><th width="70" align="left">상황</th><td>공개 API가 돌려준 임상시험 · 문헌에는 바로 근거로 쓸 것과 아닌 것이 섞여 있었고, AI가 제안한 문헌명이나 수치는 그대로 믿을 수 없었습니다.</td></tr>
<tr><th align="left">한 일</th><td>보고서에 들어가는 NCT · PMID가 실제로 있는지 확인하고, 폐암 시나리오의 PubMed 후보 14건을 <b>근거 · 맥락 · 제외</b>로 나눠 이유와 함께 기록했습니다.</td></tr>
<tr><th align="left">결과</th><td>근거 후보 5건 · 맥락 5건 · 제외 4건으로 보고서에 반영했고, 안전성 검사에서 <b>권한을 넘는 표현은 나오지 않았습니다</b>.</td></tr>
</table>

## 4. 결과와 한계

| 시나리오 | 찾은 것 | 공개 근거 |
|---|---|---|
| 제2형 당뇨병 · GLP-1 병용 · 2상 | HbA1c 범위 · 신장 기능 기준 · 무작위 배정 설계 · 안전성 관리 계획이 불명확, 80명 모집 근거 부족 | 공개 임상시험 21건 |
| 진행성 비소세포폐암 · 면역항암제 · 2상 | 연구 설계 · ECOG · 측정 가능 병변 · 바이오마커 기준 등 **위험 6개**, 고위험 데이터 항목 7개 | 공개 임상시험 **23건** · 문헌 후보 14건 |

회귀 테스트는 GitHub Actions에서 push마다 돌고 통과합니다. 프로젝트 안에서 정한 점검표 점수(당뇨 100 · 폐암 98)는 기대한 항목을 보고서가 찾았는지만 본 값입니다.

> [!WARNING]
> **한계** — 합성 시나리오 2건으로만 확인했고, 임상 전문가나 병원 사용자의 평가는 받지 않았습니다. 공개 자료에서 기준을 뽑는 부분은 키워드 · 정규식 방식입니다. 실제 EMR/HIS와 연결하지 않았고, 대시보드는 읽기 전용 화면입니다. 대회 결과는 이 저장소에 적지 않았습니다.

## 5. 리뷰

AI 코딩 도구로 빠르게 만들되, **AI가 낸 근거를 식별 번호로 하나씩 확인하는 일은 사람이 맡아야 한다**는 것을 배웠습니다. 의료 쪽 AI는 할 수 있는 일보다 **하지 않을 일(승인 · 진단 · 환자별 권고)을 먼저 정해야** 한다는 것도 익혔습니다.

**다시 한다면** 임상 전문가의 검토와 병원별 데이터 준비도 확인처럼, 점수가 아닌 바깥의 평가부터 받아 보겠습니다.

## 코드와 실행

| 위치 | 내용 |
|---|---|
| [`prototype/run_scenario.py`](prototype/run_scenario.py) | 실행 진입점 (CLI) |
| [`prototype/inputs/`](prototype/inputs/) · [`prototype/runs/`](prototype/runs/) | 합성 프로토콜 입력 · 실행 결과 |
| [`dashboard/`](dashboard/) | 폐암 시나리오 읽기 전용 대시보드 (서버 없이 브라우저로 열기) |
| [`tests/`](tests/) | 회귀 테스트 |

```powershell
python prototype/run_scenario.py --input prototype/inputs/scenario_002.json --run-id scenario_002_local --fetch-sources --fetch-pubmed
python -m unittest discover -s tests
```

Python 3.10 이상이면 되고, API 키나 외부 패키지는 필요 없습니다(공개 근거 조회에만 인터넷 필요).

## 더 보기

| 문서 | 내용 |
|---|---|
| [프로젝트&nbsp;기록&nbsp;전체](docs/프로젝트_기록.md) | 이전 README 전체 (단계별 산출물 · 시나리오별 결과 · 기술 선택 Q&A) |
| [리뷰어&nbsp;요약](prototype/runs/scenario_002_run_001/reviewer_summary.md) · [최종&nbsp;보고서](prototype/runs/scenario_002_run_001/final_report.md) | 폐암 시나리오 결과 (영어) |
| [문헌&nbsp;판단&nbsp;기록](prototype/runs/scenario_002_run_001/pubmed_manual_screening_notes.md) | PubMed 후보 14건을 나눈 이유 (영어) |
| [결정&nbsp;기록](docs/06_decision_log.md) · [회고](docs/15_project_retrospective.md) | 주제 선정부터 마무리까지 (영어) |
| [제안서&nbsp;작업본](proposal/) | 대회 제안서를 준비한 과정 |

## 팀

| 역할 | 맡은 일 |
|---|---|
| **김태경** | **주제 선정 · 문제 정의, 에이전트 흐름 설계, 프로토타입 구현 · 테스트, 공개 근거 확인, 제안서** |
| 팀원 3명 | 대회 자료 조사, 제안서 검토 |

<sub>팀 MedIT Agent Lab · 공개 · 합성 데이터만 사용 · 실제 환자 정보 없음</sub>
