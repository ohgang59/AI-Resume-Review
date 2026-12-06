<div align="center">

# AIX

### AI Resume Evaluation & Cross-Validation

**이력서 평가부터 근거 설명, 교차 검증까지 연결한 AI 평가 시스템**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/LLM-GPT%20%2B%20Claude-6D5EF7?style=flat-square" alt="GPT and Claude">
</p>

이력서 업로드 · 5대 역량 평가 · 근거 기반 설명 · 신뢰도 비교 · PDF 리포트

</div>

---

> **현재 상태**  
> 기존 Render 배포 프로젝트의 소스 코드를 정리한 저장소입니다. 현재는 API 키를 사용할 수 없어 실시간 평가 서비스를 제공하지 않습니다. 실제 평가를 실행하려면 유효한 OpenAI·Anthropic API 키와 Flask 서버가 필요합니다.

## 프로젝트 소개


AIX는 이력서의 평가 점수와 함께 **판단의 근거와 평가 결과를 검토할 정보**를 제공하는 웹 애플리케이션입니다.

GPT가 다섯 가지 역량을 평가하고 설명을 생성한 뒤, Claude의 검증 의견과 규칙 기반 지표를 비교합니다. 결과는 웹 대시보드에서 확인하고 PDF 보고서로 내려받을 수 있도록 구현했습니다.

코드와 화면에서는 **JHD 이력서 평가 시스템**이라는 서비스명을 사용합니다.

<img width="510" height="321" alt="AIX" src="https://github.com/user-attachments/assets/f80e79ca-3850-4648-86ea-65ce3d9ef8df" />

## 주요 기능

| 기능 | 구현 내용 |
| --- | --- |
| 문서 업로드 | TXT, 텍스트 추출이 가능한 PDF, DOCX 파일에서 이력서 내용 추출 |
| 역량 평가 | 창의성·의사소통·전문지식·인성·열정의 항목별 점수와 근거 문장 생성 |
| 평가 설명 | 평가 요약, 강점과 보완점, 종합 의견 생성 |
| 교차 검증 | 규칙 기반 신뢰도 지표와 Claude의 평가를 비교해 항목별 차이와 일치도 산출 |
| 결과 대시보드 | 역량 레이더 차트, 항목별 점수와 근거, 신뢰도 지표 시각화 |
| PDF 보고서 | 평가 결과와 검증 내용을 한글 PDF 리포트로 제공 |

## 처리 흐름

```mermaid
flowchart TD
    A["이력서 업로드 · TXT / PDF / DOCX"] --> B["Flask API · 텍스트 추출"]
    B --> C["The Evaluator · GPT 역량 평가"]
    C --> D["The Explainer · GPT 평가 설명"]
    D --> E["LLM Judge · Claude 검증 및 규칙 기반 지표 비교"]
    E --> F["웹 대시보드 · 점수와 근거 시각화"]
    F --> G["PDF 리포트 다운로드"]
```

| 구성 요소 | 역할 |
| --- | --- |
| `TheEvaluator` | 역량별 점수와 근거 문장을 생성하고 총점·평균·등급 계산 |
| `TheExplainer` | 평가 요약과 종합 의견을 생성하고 강점·보완점 정리 |
| `LLMJudge` | Claude 검증 의견 생성, 규칙 기반 지표 계산, 두 결과의 차이 비교 |
| `ResumeEvaluationSystem` | 평가 → 설명 → 검증 순서로 전체 과정 실행 |

## 평가 기준

각 역량은 **0~20점**, 총점은 **100점**으로 계산합니다. 웹 차트에는 항목별 점수를 100점 척도로 변환해 표시합니다.

| 역량 | 평가 관점 |
| --- | --- |
| 창의성 | 문제 해결의 독창성, 새로운 아이디어 제시 경험 |
| 의사소통 | 협업, 발표·보고, 의견 조율 경험 |
| 전문지식 | 직무 관련 기술, 자격, 학습 및 프로젝트 경험 |
| 인성 | 성실성, 책임감, 윤리의식과 태도 |
| 열정 | 직무에 대한 관심, 자기계발과 도전 경험 |

신뢰도 비교에는 **근거정합성·안정성·강건성·편향위험**이라는 네 가지 지표를 사용합니다. 현재 규칙 기반 계산은 근거 문장 수, 역량 점수의 분산, 항목별 근거 포함 여부 등을 활용합니다. 반복 평가나 입력 변형 실험으로 검증한 성능 수치는 아닙니다.

## 기술 구성

| 영역 | 사용 기술 |
| --- | --- |
| 화면 | HTML, CSS, JavaScript, Canvas |
| API 서버 | Python, Flask, Flask-CORS |
| 평가·설명 | OpenAI API — 코드 기본 모델: `gpt-4o` |
| 검증 의견 | Anthropic API — 코드 기본 모델: `claude-sonnet-4-20250514` |
| 문서 처리 | PyPDF2, python-docx |
| PDF 생성 | ReportLab, 마루부리 글꼴 |
| 환경 설정 | python-dotenv |
| 기존 서버 배포 | Render, Gunicorn |

## 프로젝트 구조

```text
AIX-main/
├── index.html                                  # 업로드 화면과 결과 대시보드
├── flask_api_server.py                         # 문서 처리 및 평가·PDF API
├── resume_evaluation_system_cross_validation.py # 평가·설명·검증 로직
├── requirements.txt                            # Python 의존성
├── MaruBuri-Bold.ttf                            # PDF 한글 출력용 글꼴
└── README.md
```

## API 구성

| Method | Endpoint | 설명 |
| --- | --- | --- |
| `GET` | `/health` | 서버 상태 확인 |
| `POST` | `/api/review` | 이력서 파일을 받아 평가 결과 JSON 반환 |
| `POST` | `/api/report/pdf` | 평가 결과 JSON을 받아 PDF 보고서 반환 |

`/api/review`는 `multipart/form-data`로 `file`, `doc_type`, `job_role`을 받습니다. `/api/report/pdf`는 같은 방식으로 `payload_json` 필드를 받습니다.

## 로컬 실행

<details>
<summary><strong>API 사용이 가능한 환경에서 실행하는 방법</strong></summary>

아래 명령은 프로젝트 폴더에서 실행합니다. Python 가상환경을 사용하고, OpenAI와 Anthropic 양쪽에서 사용할 수 있는 API 키와 모델을 준비합니다.

### 1. 패키지 설치

```bash
python -m pip install -r requirements.txt
```

### 2. 환경 변수 설정

프로젝트 루트에 `.env`를 만들고 다음 값을 입력합니다.

```dotenv
OPENAI_API_KEY=your_openai_api_key
ANTHROPIC_API_KEY=your_anthropic_api_key

# 선택 사항: 생략하면 코드의 기본 모델을 사용합니다.
GPT_MODEL=gpt-4o
CLAUDE_MODEL=claude-sonnet-4-20250514
```

모델 ID는 사용하는 계정의 접근 권한에 맞게 설정합니다. 실제 키를 담은 `.env`는 GitHub에 올리지 않습니다. 로컬에서 실행할 때 `.gitignore`에 다음 항목을 추가하세요.

```gitignore
.env
.env.*
!.env.example
.venv/
__pycache__/
*.pyc
```

### 3. API 서버 실행

```bash
python flask_api_server.py
```

기본 API 주소는 `http://127.0.0.1:5001`입니다.

### 4. 웹 화면 실행

별도 터미널에서 같은 프로젝트 폴더로 이동한 뒤 실행합니다.

```bash
python -m http.server 8000 --bind 127.0.0.1
```

브라우저에서 [로컬 웹 화면](http://127.0.0.1:8000/index.html)을 엽니다. 이력서 파일을 선택한 뒤 **평가 실행**을 누르면 결과를 확인할 수 있습니다.

프론트엔드의 `API_BASE`는 `http://127.0.0.1:5001`로 설정되어 있습니다. API 서버의 주소나 포트를 변경하면 이 값도 맞춰야 합니다.

</details>

## 현재 구현 범위

- **실행 조건:** 웹 화면과 Python API 서버가 분리되어 있습니다. HTML만 열면 화면은 볼 수 있지만, 평가와 PDF 생성에는 서버가 필요합니다.
- **지원 문서:** 서버는 `.txt`, `.pdf`, `.docx`를 지원합니다. `.doc`와 OCR이 필요한 이미지 PDF는 지원하지 않으며, 서버 요청 크기 제한은 16MB입니다.
- **직무 선택:** 선택한 직무는 결과 메타데이터에 기록됩니다. 현재 모델 평가는 코드에 정의된 공통 5대 역량 기준을 사용합니다.
- **지표 해석:** 신뢰도와 교차 검증 점수는 구현된 규칙과 모델 응답을 바탕으로 한 참고 지표입니다. 별도의 정확도·공정성 검증 결과를 의미하지 않습니다.
- **API 오류:** 일부 모델 호출 실패 시 기본값이나 오류 안내가 반환됩니다. 화면에 결과가 표시되었다는 사실만으로 모든 모델 호출이 성공했다고 판단할 수는 없습니다.
