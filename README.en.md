<img src="docs/readme/banner_en.png" width="100%" alt="jump-ai-clinical-agent — clinical trial protocol pre-review agent. Entry to the 4th JUMP AI Drug Development Challenge, team of 4, built with AI coding tools. Found 6 risks in a synthetic lung cancer protocol and compared 23 public trials, tests and CI pass">

<div align="center">

[![CI](https://github.com/MoriochoRadio/jump-ai-clinical-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/MoriochoRadio/jump-ai-clinical-agent/actions/workflows/ci.yml) ![Python](https://img.shields.io/badge/Python-standard_library-3776AB?logo=python&logoColor=white) ![ClinicalTrials.gov](https://img.shields.io/badge/ClinicalTrials.gov-API_v2-205493) ![PubMed](https://img.shields.io/badge/PubMed-E--utilities-326599) ![Data](https://img.shields.io/badge/data-public_+_synthetic_only-555555)

[한국어](README.md) | **English**

</div>

> [!IMPORTANT]
> A prototype built for a competition. It does not approve clinical trial protocols or make medical decisions, and uses only public sources and synthetic scenarios. The code and document drafts were made with AI coding tools; what I did and what AI did are listed [below](#work-split-with-ai).

## At a glance

<table>
<tr><th width="130" align="left">Intent</th><td>Before expert review, gather the missing items, recruitment risks and hospital data readiness of a clinical trial protocol draft in one place</td></tr>
<tr><th align="left">Period · Team</th><td>Jul – Aug 2026 · team of 4 · 4th JUMP AI Drug Development Challenge (regulatory response · intelligent clinical trial design track)</td></tr>
<tr><th align="left">Stack</th><td>Python (standard library only) · ClinicalTrials.gov API v2 · PubMed E-utilities · unittest · GitHub Actions</td></tr>
<tr><th align="left">My role</th><td><b>Topic choice · problem definition, agent workflow design, prototype (with AI coding tools), checking public evidence</b></td></tr>
<tr><th align="left">Key results</th><td>Found missing items and risks in 2 synthetic protocols (diabetes · lung cancer) and summed them up in a pre-review report<br>Lung cancer scenario: <b>23 public trials</b> compared · 14 literature candidates judged · 7 high-risk data items<br>Regression tests with <b>GitHub Actions CI passing</b></td></tr>
</table>

<p align="center">
<a href="#1-why-we-built-it">Why we built it</a> ·
<a href="#2-what-it-does">What it does</a> ·
<a href="#3-how-we-built-it">How we built it</a> ·
<a href="#4-results-and-limits">Results and limits</a> ·
<a href="#5-review">Review</a> ·
<a href="#code-and-running-it">Code and running it</a>
</p>

## 1. Why we built it

A clinical trial protocol sets out eligibility, endpoints, safety monitoring, visit schedules and the data to collect. When reviewing a draft, the information to check is scattered across documents, public registries, literature and hospital systems.

| Problem | Today | This project |
|---|---|---|
| **Missing&nbsp;items** | People look one by one for vague or missing criteria | Checks study design · eligibility · endpoints · safety items with a checklist |
| **Comparable&nbsp;evidence** | Similar public trials and papers must be searched separately | Searches ClinicalTrials.gov · PubMed and keeps the IDs (NCT · PMID) |
| **Hospital&nbsp;data** | Whether the needed data exists in hospital systems is found out late | Attaches a likely source to each data item and separates items needing research-only collection |

## 2. What it does

Feed in a synthetic protocol (JSON) and get a pre-review report that bundles check results, public evidence, data readiness and follow-up questions. Below is the read-only dashboard that puts the lung cancer scenario on one screen.

<img src="docs/readme/dashboard_en.png" width="100%" alt="Review dashboard. Top: five steps of input, checks, public evidence, data readiness and report. Bottom left: 6 risks found (study design, ECOG rule, measurable disease rule and biomarker rules are high; recruitment rationale and follow-up attendance are medium). Bottom right: scenario scope (advanced non-small cell lung cancer, immunotherapy, phase II)">

| User | What they can do |
|---|---|
| **Hospital clinical research support · CRC** | Get missing items and follow-up questions on a draft before expert review |
| **Medical IT · data staff** | See in advance where protocol data would live in hospital systems, or whether it must be collected separately |

## 3. How we built it

All automated steps run on rules and public APIs, and the same input gives the same output. Each step leaves its result in a file, so the report's judgments can be traced back.

```mermaid
flowchart LR
    A[Synthetic protocol<br/>JSON] --> B[Completeness · risk<br/>checks]
    A --> C[ClinicalTrials.gov<br/>similar trials]
    A --> D[PubMed<br/>literature candidates]
    A --> E[Hospital data<br/>readiness]
    D --> H[Judge candidates<br/>evidence · context · exclude]
    C --> V[Check that NCT · PMID<br/>really exist]
    B --> R[Report draft]
    E --> R
    H --> R
    V --> R
    R --> S[Safety check<br/>filter forbidden claims] --> F[Final report<br/>dashboard]
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class H,V mine
    class A,B,C,D,E,R,S,F plain
```

<p align="center"><sub>Thick red border = steps I judged · gray = automated steps built with AI coding tools</sub></p>

### Work split with AI

| | Work |
|---|---|
| **AI&nbsp;coding&nbsp;tools** | Comparing candidate topics, organizing requirements · user scenarios, drafting agent roles · output formats, drafting code · tests · documents |
| **Me** | Reading the competition notice and submission forms, deciding the scope, checking that NCT · PMID IDs really exist, judging literature candidates as evidence · context · exclude, matching reports against scenarios, deciding what to publish |

<table>
<tr><th width="90" align="left">Situation</th><td>The trials and papers returned by public APIs mixed usable evidence with unusable items, and paper titles or numbers suggested by AI could not be trusted as they were.</td></tr>
<tr><th align="left">Action</th><td>I checked that the NCT · PMID IDs going into the report really exist, and sorted the 14 PubMed candidates for the lung cancer scenario into <b>evidence · context · exclude</b>, recording the reason for each.</td></tr>
<tr><th align="left">Result</th><td>5 evidence candidates · 5 context · 4 excluded went into the report, and the safety check found <b>no claims beyond the system's authority</b>.</td></tr>
</table>

## 4. Results and limits

| Scenario | What it found | Public evidence |
|---|---|---|
| Type 2 diabetes · GLP-1 add-on · phase II | Unclear HbA1c range · kidney function threshold · randomization design · safety monitoring plan; weak basis for recruiting 80 people | 21 public trials |
| Advanced NSCLC · immunotherapy · phase II | **6 risks** incl. study design · ECOG · measurable disease · biomarker rules; 7 high-risk data items | **23 public trials** · 14 literature candidates |

The regression tests run on GitHub Actions on every push and pass. The project's own checklist scores (diabetes 100 · lung cancer 98) only show whether the report found the expected items.

> [!WARNING]
> **Limits** — Checked on only 2 synthetic scenarios, without evaluation by clinical experts or hospital users. Extracting criteria from public sources relies on keywords and regular expressions. There is no real EMR/HIS connection, and the dashboard is a read-only view. The competition result is not recorded in this repository.

## 5. Review

I learned that while AI coding tools speed things up, **a person must check AI-provided evidence one ID at a time**. I also learned that medical AI must **first define what it will not do (approval · diagnosis · patient-specific advice)**.

**If I did it again**, I would first seek outside evaluation rather than scores, such as review by clinical experts and checks of data readiness at real hospitals.

## Code and running it

| Location | Contents |
|---|---|
| [`prototype/run_scenario.py`](prototype/run_scenario.py) | Entry point (CLI) |
| [`prototype/inputs/`](prototype/inputs/) · [`prototype/runs/`](prototype/runs/) | Synthetic protocol inputs · run outputs |
| [`dashboard/`](dashboard/) | Read-only dashboard for the lung cancer scenario (open in a browser, no server) |
| [`tests/`](tests/) | Regression tests |

```powershell
python prototype/run_scenario.py --input prototype/inputs/scenario_002.json --run-id scenario_002_local --fetch-sources --fetch-pubmed
python -m unittest discover -s tests
```

Python 3.10 or later; no API key or third-party packages needed (internet is needed only to query public evidence).

## More

| Document | Contents |
|---|---|
| [Full&nbsp;project&nbsp;notes](docs/프로젝트_기록.md) | The entire previous README (step outputs · results per scenario · technical choices Q&A, in Korean) |
| [Reviewer&nbsp;summary](prototype/runs/scenario_002_run_001/reviewer_summary.md) · [Final&nbsp;report](prototype/runs/scenario_002_run_001/final_report.md) | Lung cancer scenario results |
| [Literature&nbsp;screening](prototype/runs/scenario_002_run_001/pubmed_manual_screening_notes.md) | Why each of the 14 PubMed candidates was sorted as it was |
| [Decision&nbsp;log](docs/06_decision_log.md) · [Retrospective](docs/15_project_retrospective.md) | From topic choice to closeout |
| [Proposal&nbsp;work](proposal/) | How the competition proposal was prepared (in Korean) |

## Team

| Role | Work |
|---|---|
| **Taekyoung Kim** | **Topic choice · problem definition, agent workflow design, prototype · tests, checking public evidence, proposal** |
| 3 teammates | Researching competition materials, reviewing the proposal |

<sub>Team MedIT Agent Lab · public and synthetic data only · no real patient information</sub>
