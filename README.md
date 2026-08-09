# JUMP AI Clinical Agent

Clinical trial protocol pre-review agent prototype for the 4th JUMP AI / AI drug development challenge.

This project explores a Medical IT-oriented agentic AI workflow for early clinical trial protocol review. It does not replace clinical, regulatory, IRB, sponsor, or statistician review. It prepares a traceable pre-review packet that helps hospital clinical research and medical information teams identify missing protocol elements, evidence gaps, data-readiness risks, and safety-review questions earlier.

GitHub repository:

- https://github.com/MoriochoRadio/jump-ai-clinical-agent

## Contents

| Section | Purpose |
| --- | --- |
| [01. Submission Status](#01-submission-status) | Competition submission state and public repository boundary |
| [02. Why This Problem](#02-why-this-problem) | Medical IT and clinical research workflow fit |
| [03. Problem Definition](#03-problem-definition) | Operational problem addressed by the agent |
| [04. Agent Workflow](#04-agent-workflow) | How the prototype is structured |
| [05. Current MVP Evidence](#05-current-mvp-evidence) | What is already implemented and reproducible |
| [06. Artifacts](#06-artifacts) | Main documents, code, and generated outputs |
| [07. Safety Boundary](#07-safety-boundary) | What this system does not claim to do |
| [08. Quick Start](#08-quick-start) | How to run the current CLI prototype |
| [09. Next Work](#09-next-work) | Recommended post-submission build plan |
| [10. Why It Was Built This Way — Technical Choice Q&A (기술 선택 Q&A)](#10-why-it-was-built-this-way--technical-choice-qa-기술-선택-qa) | Design rationale summary for portfolio review (English / Korean) |

## 01. Submission Status

The proposal for the 4th JUMP AI / AI drug development challenge was submitted on 2026-07-08.

Submitted direction:

- field: regulatory response and intelligent clinical trial design,
- team: MedIT Agent Lab,
- agent: Clinical Trial Protocol Review Agent,
- scope: clinical trial protocol pre-review using public or synthetic data only.

The final submitted HWPX/PDF files are not committed to this public repository. The repository keeps reproducible planning notes, evidence review, prototype code, scenario outputs, and proposal support materials that are safe to publish.

## 02. Why This Problem

Clinical trial protocols connect medical reasoning, regulatory expectations, operational feasibility, and hospital data workflows.

For a Medical IT portfolio, this is a useful problem because it sits between:

- clinical research documentation,
- hospital information system readiness,
- public trial registry reuse,
- AI-assisted evidence organization,
- human expert review.

The project intentionally avoids a broad "AI doctor" or "drug discovery model" claim. It focuses on a narrower review-support workflow where an agent can organize information before a human expert makes decisions.

## 03. Problem Definition

Early clinical trial planning requires repeated checks across:

- protocol completeness,
- eligibility criteria,
- recruitment assumptions,
- endpoint and safety monitoring details,
- similar public trial cases,
- hospital data availability,
- documentation and follow-up questions.

This is difficult because the relevant information is spread across protocol drafts, trial registries, biomedical evidence sources, hospital information systems, research documentation workflows, and safety or regulatory-style review expectations.

Project question:

> Can an agentic AI workflow help a hospital research support team prepare a safer, more traceable protocol pre-review packet before expert review?

## 04. Agent Workflow

The current prototype is a standard-library Python CLI workflow using synthetic protocol scenarios.

Reviewer orientation:

```mermaid
flowchart LR
    A["Synthetic protocol scenario"] --> B["Pre-review workflow"]
    B --> C["Completeness checks"]
    B --> D["Public evidence lookup"]
    B --> E["Data-readiness mapping"]
    C --> F["Traceable report packet"]
    D --> F
    E --> F
    F --> G["Safety critic"]
    G --> H["Final report"]
    G --> I["Reviewer summary"]
    G --> J["Score sheet"]
```

Detailed reviewer workflow diagram:

- `docs/17_reviewer_workflow_diagram.md`

```mermaid
flowchart TD
    A["Synthetic protocol scenario JSON"] --> B["Input Normalizer"]
    B --> C["Protocol Checklist Checks"]
    B --> D["ClinicalTrials.gov Retrieval"]
    B --> M["PubMed Metadata Retrieval"]
    B --> E["Hospital Data-Readiness Mapping"]
    D --> F["Source De-duplication And Ranking"]
    M --> N["Literature Candidate Ranking"]
    M --> O["Abstract Signal Screening"]
    C --> G["Draft Pre-Review Report"]
    E --> G
    F --> G
    N --> G
    O --> G
    G --> H["Safety Critic Checks"]
    H --> I["Final Pre-Review Report"]
    I --> J["Scenario Rubric Score"]
    F --> K["Manual Top-Trial Interpretation Notes"]
    I --> L["Medical Plausibility And Safety Review"]
```

The workflow separates deterministic checks, public-source retrieval, data-readiness mapping, and safety review so that each step can be inspected.

## 05. Current MVP Evidence

Implemented so far:

- structured scenario input,
- deterministic protocol completeness checks,
- eligibility and recruitment risk flags,
- ClinicalTrials.gov API retrieval,
- PubMed/NCBI E-utilities metadata retrieval,
- scenario-specific query expansion,
- de-duplication and local relevance ranking of retrieved trial records,
- literature candidate review with local metadata and abstract-signal scoring,
- top-trial comparison output,
- hospital data-readiness mapping,
- safety critic checks,
- final pre-review report generation,
- manual rubric scoring,
- bounded medical plausibility and safety review.

Primary Scenario 001:

- synthetic Type 2 diabetes Phase II protocol scenario,
- GLP-1 receptor agonist add-on therapy context,
- public ClinicalTrials.gov retrieval only,
- no real patient data,
- no EMR/HIS integration.

Scenario 002:

- synthetic advanced/metastatic non-small cell lung cancer Phase II protocol scenario,
- PD-1/PD-L1 immune checkpoint inhibitor add-on therapy context,
- oncology-specific checks for ECOG, RECIST/measurable disease, biomarkers, prior checkpoint exposure, immune-related safety exclusions, and data-readiness mapping,
- live ClinicalTrials.gov retrieval produced 23 unique public trial records in `scenario_002_run_001`,
- live PubMed retrieval produced 14 unique literature candidates and abstract-screening signals in `scenario_002_run_001`,
- manual PubMed screening separated primary support candidates, context-only candidates, and excluded direct-support candidates,
- final reports can include accepted-literature grouping from manual PubMed screening notes,
- top trial comparison extracts structured criteria such as ECOG, PD-L1 thresholds, RECIST, stage/extent, biomarker rules, safety exclusions, and endpoint timing,
- reviewer-facing summary report condenses key risks, evidence trace, data-readiness signals, and output files,
- manual rubric review scored the run as a strong pass for portfolio evaluation purposes.

## 06. Artifacts

| Output | Purpose |
| --- | --- |
| `proposal/concept_note.md` | One-page concept note for the selected agent idea |
| `docs/14_submission_record.md` | Public record of the submitted proposal scope and repository boundary |
| `docs/15_post_submission_retrospective.md` | Portfolio-oriented retrospective after submission |
| `docs/16_seed_project_reference_analysis.md` | Analysis of how to adapt the seed-project portfolio structure |
| `docs/17_reviewer_workflow_diagram.md` | Reviewer-oriented workflow and evidence path diagram |
| `docs/18_next_portfolio_improvement_decision.md` | Decision record selecting a small reviewer-facing UI as the next improvement |
| `docs/11_mvp_agent_workflow.md` | MVP workflow and tool-chain design |
| `dashboard/scenario_002_review.html` | Static read-only reviewer dashboard for Scenario 002 |
| `prototype/run_scenario.py` | Reproducible CLI prototype |
| `prototype/inputs/scenario_001.json` | Synthetic Type 2 diabetes protocol scenario |
| `prototype/inputs/scenario_002.json` | Synthetic NSCLC immunotherapy protocol scenario |
| `tests/test_run_scenario.py` | Focused regression tests for summary generation and criteria extraction |
| `prototype/runs/scenario_001_run_001/final_report.md` | Generated protocol pre-review report |
| `prototype/runs/scenario_001_run_001/score.md` | Manual score sheet using the Scenario 001 rubric |
| `prototype/runs/scenario_001_run_001/medical_plausibility_safety_review.md` | Bounded medical plausibility and safety review |
| `prototype/runs/scenario_002_run_001/final_report.md` | Generated oncology protocol pre-review report |
| `prototype/runs/scenario_002_run_001/top_trial_comparison.md` | Compact comparison of ranked public oncology trial records |
| `prototype/runs/scenario_002_run_001/eligibility_criteria_extraction.json` | Structured extraction of comparator eligibility criteria and endpoint timing |
| `prototype/runs/scenario_002_run_001/pubmed_relevance_review.md` | Ranked PubMed literature candidates with abstract-screening signals |
| `prototype/runs/scenario_002_run_001/pubmed_manual_screening.json` | Structured manual PubMed screening decisions used by report generation |
| `prototype/runs/scenario_002_run_001/pubmed_manual_screening_notes.md` | Manual screening notes for PubMed literature candidates |
| `prototype/runs/scenario_002_run_001/reviewer_summary.md` | Concise reviewer-facing summary of the generated pre-review packet |
| `prototype/runs/scenario_002_run_001/score.md` | Manual score sheet using the Scenario 002 rubric |

Repository structure:

```text
docs/        Competition analysis, career fit, workflow design, project tracking
proposal/    Concept note, rubric mapping, proposal support material
research/    Evidence review and problem-definition notes
experiments/ Scenario definitions and scoring rubrics
prototype/   CLI prototype, input fixtures, prompts, and run outputs
```

## 07. Safety Boundary

This project does not:

- use real patient data,
- connect to real EMR/HIS systems,
- approve clinical trial protocols,
- certify regulatory compliance,
- replace PI, CRC, sponsor, IRB, regulatory, statistician, or clinical expert review,
- make patient-specific diagnosis or treatment recommendations,
- determine real patient eligibility,
- guarantee recruitment success.

The prototype uses public or synthetic information only and is intended as a planning and review-support demonstration.

## 08. Quick Start

Requirements:

- Python 3.10 or later
- no API key required
- no external Python package required

From the project root:

```powershell
python prototype/run_scenario.py --input prototype/inputs/scenario_001.json --run-id scenario_001_run_001 --overwrite --fetch-sources
```

If `python` is not available on Windows, use the Python launcher if installed:

```powershell
py prototype/run_scenario.py --input prototype/inputs/scenario_001.json --run-id scenario_001_run_001 --overwrite --fetch-sources
```

The command writes outputs under:

```text
prototype/runs/scenario_001_run_001/
```

To run the oncology Scenario 002:

```powershell
python prototype/run_scenario.py --input prototype/inputs/scenario_002.json --run-id scenario_002_run_001 --overwrite --fetch-sources --fetch-pubmed
```

To run the focused regression tests:

```powershell
python -m unittest discover -s tests
```

GitHub Actions runs the same regression test command on push and pull request.

To inspect the static reviewer dashboard, open:

```text
dashboard/scenario_002_review.html
```

## 09. Next Work

Near-term improvements:

- review the static dashboard locally and decide whether to publish a hosted demo later,
- keep the CLI workflow as the source of truth while adding the UI.

The project should continue to prioritize traceability, safety boundaries, and reproducibility over UI polish.

## 10. Why It Was Built This Way — Technical Choice Q&A (기술 선택 Q&A)

Based on the repository's decision records (`docs/06_decision_log.md`, `docs/11_mvp_agent_workflow.md`, `docs/18_next_portfolio_improvement_decision.md`), this section summarizes the reasons behind the main technical choices. Each answer is given in English with the original Korean below.

저장소의 결정 기록(`docs/06_decision_log.md`, `docs/11_mvp_agent_workflow.md`, `docs/18_next_portfolio_improvement_decision.md`)에 근거해, 주요 기술 선택의 이유를 영어·한국어로 요약합니다.

**Q. Why is the prototype built with standard-library Python only, without LLM API calls?**
A. The default execution path is designed to run without external APIs, LLM calls, or third-party dependencies (see `prototype/run_scenario.py`). Anyone can reproduce identical results without an API key, and because every artifact is generated deterministically, the full outputs can be tracked and verified on GitHub.

> 🇰🇷 **Q. 왜 프로토타입을 표준 라이브러리 Python만으로, LLM API 호출 없이 만들었나?**
> A. 기본 실행 경로가 외부 API·LLM 호출·서드파티 의존성 없이 동작하도록 설계했습니다(`prototype/run_scenario.py` 참조). API 키 없이 누구나 동일한 결과를 재현할 수 있고, 모든 산출물이 결정적(deterministic)으로 생성되므로 GitHub에서 출력 전체를 추적·검증할 수 있습니다.

**Q. Why a lightweight workflow with separated roles instead of a single-prompt reviewer?**
A. In `docs/11_mvp_agent_workflow.md`, three options were compared — single prompt (A), large-scale multi-agent (B), lightweight multi-agent (C) — and C was chosen. A single prompt is weak on tool use and traceability, a large-scale system is excessive for a first MVP, and separating deterministic checks, public-source retrieval, data-readiness mapping, and safety review into stages lets each stage be inspected on its own.

> 🇰🇷 **Q. 왜 단일 프롬프트 리뷰어가 아니라 역할이 분리된 경량 워크플로우인가?**
> A. `docs/11_mvp_agent_workflow.md`에서 단일 프롬프트(A), 대규모 멀티에이전트(B), 경량 멀티에이전트(C) 세 안을 비교해 C를 선택했습니다. 단일 프롬프트는 도구 사용과 추적성이 약하고 대규모 시스템은 첫 MVP로 과하며, 결정적 체크·공개 소스 검색·데이터 준비도 매핑·안전 리뷰를 단계로 분리하면 각 단계를 따로 검사할 수 있습니다.

**Q. Why only synthetic scenarios instead of real data?**
A. Because the protocol pre-review workflow itself can be demonstrated without real patient data or EMR/HIS integration, and the full set of artifacts can be kept in a public repository while respecting the safety boundary (Section 07). The medical plausibility of the scenarios was reviewed after the fact in a separate document (`medical_plausibility_safety_review.md`).

> 🇰🇷 **Q. 왜 실제 데이터 대신 합성 시나리오만 사용하나?**
> A. 실제 환자 데이터나 EMR/HIS 연동 없이도 프로토콜 사전 리뷰 워크플로우 자체는 증명할 수 있고, 안전 경계(07절)를 지키면서 전체 산출물을 공개 저장소에 남길 수 있기 때문입니다. 시나리오의 의학적 개연성은 별도 문서(`medical_plausibility_safety_review.md`)로 사후 검토했습니다.

**Q. Why ClinicalTrials.gov and PubMed as evidence sources?**
A. Both provide structured records through public APIs (ClinicalTrials.gov API v2, NCBI E-utilities), enabling reproducible retrieval without an API key, and they map directly to the pre-review tasks of similar-trial comparison and literature candidate screening. Retrieved records are de-duplicated by NCT ID and then relevance-ranked locally, leaving an evidence trace.

> 🇰🇷 **Q. 왜 근거 소스로 ClinicalTrials.gov와 PubMed를 선택했나?**
> A. 둘 다 공개 API(ClinicalTrials.gov API v2, NCBI E-utilities)로 구조화된 레코드를 제공해 API 키 없이 재현 가능한 검색이 가능하고, 유사 시험 비교와 문헌 후보 스크리닝이라는 사전 리뷰 업무에 직접 대응됩니다. 검색 결과는 NCT ID 기준으로 중복 제거한 뒤 로컬에서 관련도 랭킹을 매겨 근거 추적을 남깁니다.

**Q. Why is the safety critic a separate stage?**
A. To filter out forbidden claims — protocol approval claims, regulatory compliance guarantees, patient-specific treatment recommendations, recruitment guarantees — with deterministic regex-based checks (`FORBIDDEN_CLAIM_PATTERNS`) before the final report is generated. That the system never makes claims beyond its authority is enforced by code structure, not by a prompt.

> 🇰🇷 **Q. 왜 안전 크리틱(safety critic)을 별도 단계로 두었나?**
> A. 프로토콜 승인 주장, 규제 준수 보장, 환자별 치료 권고, 모집 보장 같은 금지 표현을 정규식 기반 결정적 체크(`FORBIDDEN_CLAIM_PATTERNS`)로 최종 리포트 생성 전에 걸러내기 위해서입니다. 시스템이 권한을 넘는 주장을 하지 않는다는 것을 프롬프트가 아니라 코드 구조로 강제합니다.

**Q. Why build a CLI first instead of a web app, and limit the UI to a static dashboard?**
A. The CLI workflow was judged better for debugging and for securing portfolio evidence (reproducible run artifacts) (`docs/11`). Per the decision in `docs/18`, the later UI was scoped down to a read-only dashboard with no backend, network calls, or external packages, keeping the CLI as the single source of truth.

> 🇰🇷 **Q. 왜 웹 앱이 아니라 CLI를 먼저 만들고, UI는 정적 대시보드로 제한했나?**
> A. CLI 워크플로우가 디버깅과 포트폴리오 증거(재현 가능한 run 산출물) 확보에 유리하다고 판단했습니다(`docs/11`). 이후 UI는 `docs/18`의 의사결정에 따라 백엔드·네트워크 호출·외부 패키지가 없는 읽기 전용 대시보드로 범위를 제한하고, CLI를 single source of truth로 유지했습니다.
