![header](https://capsule-render.vercel.app/api?type=waving&color=0:0F766E,100:2563EB&height=180&section=header&text=Park%20Sungyun&fontSize=60&fontColor=ffffff&animation=fadeIn)

<div align="center">

### AI 풀스택 엔지니어입니다.

데이터가 들어와서 쓰이기까지의 길을 만들고, 그 길이 어디서 끊기는지 먼저 찾습니다.<br>
데이콘에서 서비스 기획, 풀스택 개발, QA를 함께 합니다.<br>
Python · FastAPI · LangChain · PyTorch · RAG 평가 · PostgreSQL · React

<a href="https://parksungyun0411.github.io"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-parksungyun0411.github.io-2563EB?style=for-the-badge"></a>

<a href="mailto:psyreo@naver.com"><img alt="Email" src="https://img.shields.io/badge/Email-psyreo%40naver.com-5B6770"></a>
<a href="https://parksungyun0411.github.io/cv/"><img alt="CV" src="https://img.shields.io/badge/CV-parksungyun0411.github.io%2Fcv-0F766E"></a>

</div>

> [!NOTE]
> 전체 프로젝트의 배경·접근·결과와 기술 노트는 [**포트폴리오 사이트**](https://parksungyun0411.github.io)에 정리되어 있습니다.

## 대표 프로젝트

실무에서 맡은 일 두 가지와, 실무에서 생긴 질문을 공개 데이터로 확인한 개인 프로젝트, 결과를 다시 검증한 졸업 프로젝트입니다. 설계 판단과 검증 과정은 각 저장소와 사이트의 프로젝트 상세에 있습니다.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://parksungyun0411.github.io/projects/driver-risk-platform/"><img src="assets/driver-risk-platform.svg" alt="교통사고 위험 예측 AI 플랫폼"></a>
      <h3><a href="https://parksungyun0411.github.io/projects/driver-risk-platform/">공공기관 납품 교통사고 위험 예측 AI 플랫폼</a></h3>
      검사 결과와 사고 이력으로 개인별 사고 위험도를 산출하고 SHAP으로 요인을 설명하는 납품 플랫폼입니다. 2026년 9월에 인수해 운영과 유지보수를 맡고 있습니다.<br>인수한 코드의 구조를 분석해 개선 항목의 우선순위를 정하고, 여러 화면이 함께 쓰는 대표 검사 선정 로직을 한 곳으로 모았습니다. 따로 계산한 결과와 대조한 뒤 배포본을 만들었습니다.<br><br>
      <a href="https://parksungyun0411.github.io/projects/driver-risk-platform/"><b>프로젝트 상세</b></a><br>
      <sub>FastAPI · LightGBM · SHAP · React · eGovFrame · Nginx</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://parksungyun0411.github.io/projects/hackathon-eval-system/"><img src="assets/hackathon-eval.svg" alt="해커톤 평가 시스템"></a>
      <h3><a href="https://parksungyun0411.github.io/projects/hackathon-eval-system/">해커톤 평가 시스템 기획·개발</a></h3>
      해커톤 평가 설정 화면을 평가일정·평가설정·공개설정으로 나누는 기획서를 먼저 쓰고, 그 구조대로 화면과 서버를 고쳤습니다.<br>참가자끼리 1:1로 비교하는 ELO 대중평가에서는 정규화 규칙 설계와 영역별 점검, 순위를 몇 매치부터 믿어도 되는지 계산하는 시뮬레이션을 맡았습니다. 본인 PR 3건이 동료 리뷰를 거쳐 운영에 반영됐습니다.<br><br>
      <a href="https://parksungyun0411.github.io/projects/hackathon-eval-system/"><b>프로젝트 상세</b></a><br>
      <sub>TypeScript · React · Node.js · PostgreSQL · 몬테카를로 시뮬레이션</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/parksungyun0411/rag-eval-harness"><img src="assets/rag-eval-harness-demo.png" alt="RAG 리더보드 순위 안정성 데모 화면(로컬 실행)"></a>
      <h3><a href="https://github.com/parksungyun0411/rag-eval-harness">RAG 리더보드 순위 안정성</a></h3>
      공개 한국어 RAG 리더보드의 순위가 질문 수에 따라 얼마나 흔들리는지 부트스트랩 10,000회로 재고, 시뮬레이션을 정확해로 검증했습니다.<br>300문항으로는 1위와 2위를 가를 수 없다는 결과를 얻었고, 역전 확률·필요 질문 수를 계산하는 계산기를 만들었습니다.<br><br>
      <a href="https://github.com/parksungyun0411/rag-eval-harness"><b>저장소</b></a> · <a href="https://parksungyun0411.github.io/projects/rag-eval-harness/">프로젝트 상세</a> · <a href="https://parksungyun0411.github.io/notes/rag-leaderboard-rank-stability/">기술 노트</a><br>
      <sub>Python · NumPy · SciPy · FastAPI · pytest</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/parksungyun0411/jeju-emotion-analysis"><img src="assets/jeju-emotion-leakage.svg" alt="재검증 결과: 행 단위 분할 test 행의 70%가 train에도 있는 문장, 문장 단위 재평가에서 macro-F1 0.84 → 0.52"></a>
      <h3><a href="https://github.com/parksungyun0411/jeju-emotion-analysis">제주어 다중감정분류 · 결과 재검증</a></h3>
      4인 팀 졸업 프로젝트에서 기술 파트를 맡아 감정 라벨이 없는 제주어 문장에 GPT-4o 라벨링을 자동화하고 KR-BERT·KoELECTRA 인코더 앙상블을 만들었습니다.<br>졸업 후 결과를 다시 검증해 test 행의 70%가 train에도 있는 문장이었던 분할 누수와 코드 속 감정 이름 두 개가 뒤바뀐 것을 찾았습니다. 문장 단위로 다시 나눈 분할에서 재평가하니 앙상블 macro-F1이 0.84에서 0.52로 내려갔습니다.<br><br>
      <a href="https://github.com/parksungyun0411/jeju-emotion-analysis"><b>저장소</b></a> · <a href="https://parksungyun0411.github.io/notes/jeju-emotion-stepwise/">기술 노트</a><br>
      <sub>PyTorch · HuggingFace · KR-BERT · KoELECTRA</sub>
    </td>
  </tr>
</table>

나머지 프로젝트는 [포트폴리오 사이트](https://parksungyun0411.github.io/projects/)에서 볼 수 있습니다.

## 경력

### 데이콘

**운영·개발 파트 · 서비스 기획 · 풀스택 개발 · QA** · `2026.04 – 현재`

AI 해커톤 플랫폼의 평가 기능을 기획서부터 구현까지 맡아 운영에 반영하고, 인수한 공공기관 납품 플랫폼 운영과 플랫폼 전반의 주간 QA, 경진대회 현장 운영 보조, 외부 주최 대회 세팅 안내를 함께 합니다.

#### ▎개발

| 프로젝트 | 기간 | 발주·주관 | 내용 |
| --- | --- | --- | --- |
| **교통사고 위험 예측 AI 플랫폼 개발·배포** | 2026.09&nbsp;–&nbsp;현재 | 공공기관 데이터 플랫폼 구축 사업 | 인수 후 운영·유지보수. 코드 구조를 분석하고 개선 항목의 우선순위를 정함. 여러 화면이 함께 쓰는 대표 검사 선정 로직을 한 곳으로 모으고 따로 계산한 결과와 대조한 뒤 배포본 빌드. 이후 수정 작업에서는 고칠 범위를 정하고 결과를 확인해 수정 버전 전달. 다루는 기술: 부스팅 모델 앙상블과 SHAP, 엑셀 적재, 오프라인 설치 패키지 |
| **해커톤 평가 설정 재설계** | 2026.04 | 자사 플랫폼 | 기존 제출·평가 단계 구조 위에서 평가일정·평가설정·공개설정을 나누는 기획서를 먼저 쓰고 그 구조대로 구현(동료 리뷰 수정을 거쳐 머지). 설정·가중치를 평가 단계에서 읽도록 맞춰 운영에 반영 |
| **ELO 대중평가 설계·점검·신뢰도 검증** | 2026.04&nbsp;–&nbsp;2026.11 | 자사 플랫폼 | 채널별 정규화 룰 설계(구현은 동료), 영역별 점검과 보강, 실제 투표 처리 코드와 대조한 합성 데이터 시뮬레이션으로 순위를 믿을 수 있는 비교 횟수 산출(제출물 300개 가정에서 총 3,000매치, 제출물당 평균 20회), 호혜 게이트·아레나 재설계 구현 후 운영 반영. 11월에는 실제로 운영한 대회의 기록으로 순위 신뢰도를 다시 확인 |

#### ▎QA · 운영

플랫폼 주간 QA(약 14주 동안 QA 티켓 최소 84건)와 QA 준비 자동화, 대학 연합 경진대회 본선 현장 운영 보조, 공공기관 경진대회 온라인 설명회 발표를 맡습니다. 외부 주최 측이 데이콘 플랫폼에서 여는 해커톤에는 설정 가이드와 안내 메일을 보내 세팅을 돕고, 고객사 행사에서는 현장 운영과 플랫폼 기술 지원을 했습니다.

### 자빅스

**클라우드·엔터프라이즈 서비스 운영팀 (인턴)** · `2025.05 – 2025.08`

| 프로젝트 | 내용 |
| --- | --- |
| **AWS 고객 요청 관리 · 과금 산정** | 재판매 고객사의 AWS 요청 사항 정리, 사용량 분석, 과금 산정 후 어드민 전달 |
| **공공 메신저 기능 기획** | 공공 메신저의 조직도 기반 사용자 조회·대화방 기능 기획 참여 |

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| LLM · Agent | ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C) ![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?logo=openai&logoColor=white) ![Neo4j](https://img.shields.io/badge/Neo4j-018BFF?logo=neo4j&logoColor=white) |
| ML · 데이터 | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?logo=huggingface&logoColor=black) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-2C5F2D) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1) |
| 서빙 · 인프라 | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white) |
| 웹 · 테스트 | ![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white) |

## 개인 프로젝트 (2026.10 – 현재)

공개 데이터로 RAG, 평가, 에이전트·MCP, 파인튜닝·서빙, 쿠버네티스, 폐쇄망을 다룬 실험이 대부분이고, 데이콘에서 일하며 생긴 질문도 들어 있습니다. 회사의 코드와 데이터는 쓰지 않았습니다. 수치는 각 저장소의 README와 리포트에서 대표값만 옮겼고, 측정 조건과 한계는 저장소에 있습니다. 실험이 끝나지 않은 저장소는 질문 뒤에 "진행 중"으로 표시했습니다. 코드와 문서를 작성하고 고치는 데 AI 코딩 도구(Claude Code)를 썼습니다.

| 저장소 | 질문·내용 | 대표 수치 |
| --- | --- | --- |
| [rag-eval-harness](https://github.com/parksungyun0411/rag-eval-harness) | 리더보드 순위를 몇 문항부터 믿을 수 있는가 | 300문항을 다시 뽑아도 1위가 유지될 확률 0.744 |
| [airgap-egress-audit](https://github.com/parksungyun0411/airgap-egress-audit) | 폐쇄망에 반입한 LLM·RAG 스택이 밖으로 무엇을 보내려 하는가 | 게이트 실패 6개 항목 → 0건 (로컬 kind) |
| [k-mcp-qa](https://github.com/parksungyun0411/k-mcp-qa) | 공공데이터 MCP 서버 10개를 같은 시험으로 돌리면 무엇이 보이는가 | 관찰 유형 20종 중 서버 코드에서 10종 관찰 |
| [ko-judge-lora](https://github.com/parksungyun0411/ko-judge-lora) | 사람 점수로 학습한 소형 평가자가 사람과 얼마나 맞는가 | 31개 모델 순위 Kendall τ 0.874 (질문 부트스트랩 95% 구간 0.832~0.896) |
| [minwon-rag](https://github.com/parksungyun0411/minwon-rag) | 시민이 실제로 쓴 민원 질의에서 BM25, dense, 하이브리드, 리랭커 검색은 얼마나 다른가 | hit@10이 7개 설정 모두 0.827~0.847 (질의 150건으로는 차이를 가려내지 못함) |
| [vendor-check-agent](https://github.com/parksungyun0411/vendor-check-agent) | 공공 API가 실패할 때 에이전트는 고정 파이프라인보다 얼마나 더 복구하고 얼마나 조용히 틀리는가 (진행 중, 2026-10-27 시작) | 결과는 아직 없음 |
| [jeju-emotion-lora](https://github.com/parksungyun0411/jeju-emotion-lora) | LoRA 소형 LLM이 문장 단위로 다시 나눈 분할에서 인코더 앙상블을 따라잡는가 | macro-F1 LoRA 0.530, 앙상블 0.519 (차이의 95% 구간이 0을 포함) |
| [cpu-sllm-k8s](https://github.com/parksungyun0411/cpu-sllm-k8s) | GPU 없는 노드에서 CPU limit, 스레드 수, HPA가 소형 LLM 처리량을 얼마나 바꾸는가 | CPU limit 1에서 스레드 1 → 8개: 28.16 → 7.10 tokens/s (로컬 kind) |
| [assembly-rag-ci](https://github.com/parksungyun0411/assembly-rag-ci) | 바뀐 문서만 갱신한 검색 색인이 전체 재구축과 같은가, 평가 게이트는 망가진 변경을 얼마나 잡는가 | 일부러 망가뜨린 변경 10개 중 골든셋 v1로 5개, v2로 7개 검출 (로컬과 GitHub 러너가 같음) |
| [ko-char-throughput](https://github.com/parksungyun0411/ko-char-throughput) | 처리량을 토큰이 아니라 한국어 글자로 바꾸면 모델 비교가 얼마나 달라지는가 | tokens/s가 거의 같은 두 모델의 글자/s 차이가 민원 답변 비율로 환산하면 약 1.5배, 실제 생성 글자로 세면 1.10~1.17배 (RAG형, T4 한 장) |
| [kr-ownership-graphrag](https://github.com/parksungyun0411/kr-ownership-graphrag) | 기업집단 지분 질문에 그래프 검색, LLM 추출 그래프, vanilla RAG, Text2Cypher는 얼마나 맞히는가 | 60문항 정확도 그래프 검색 86.7%, LLM 추출 그래프 25.0%, vanilla RAG 33.3%(답 형식을 고친 뒤 다시 잰 값), Text2Cypher 30.0%. 그래프 검색과 Text2Cypher는 정답을 만든 그래프를 조회함 |
| [reshi](https://github.com/parksungyun0411/reshi) | 일본 여행 영수증을 품목별로 정리하고 일행과 정산하는 PWA | 테스트 296개 (실제 영수증 인식률은 아직 재지 않음) |
| [service-factory](https://github.com/parksungyun0411/service-factory) | 만들기 전에 수요부터 재 보려고 만든 랜딩 페이지와 브라우저 도구 5개 ([데모](https://parksungyun0411.github.io/service-factory/)) | 테스트 192개 (정적 페이지만 배포, AI 점검과 수요 측정은 아직) |

### 작은 게임

설치 없이 브라우저에서 바로 하는 게임 4개입니다. 규칙과 확인한 범위는 각 저장소의 README에 있습니다.

| 게임 | 내용 | 플레이 |
| --- | --- | --- |
| [늦게 온 편지](https://github.com/parksungyun0411/late-letters) | 편지 배달 순서만 골라 온 마을의 깃발을 하나로 맞추는 퍼즐 | [플레이](https://parksungyun0411.github.io/late-letters/) |
| [말길](https://github.com/parksungyun0411/malgil) | 한글의 조합 원리가 그대로 이동 규칙이 되는 퍼즐 | [플레이](https://parksungyun0411.github.io/malgil/) |
| [시선보다 먼저](https://github.com/parksungyun0411/rerank-rush) | 시선이 닿기 전에 좋은 글을 위로 올리며 검색 평가 지표 nDCG를 알게 되는 게임 | [플레이](https://parksungyun0411.github.io/rerank-rush/) |
| [되돌리기만](https://github.com/parksungyun0411/only-undo) | GAME OVER에서 시작해 되돌리기만으로 이기는 퍼즐 | [플레이](https://parksungyun0411.github.io/only-undo/) |

## 학부 프로젝트

| 기간 | 과목 | 프로젝트 |
| --- | :---: | --- |
| 2025.09 – 2025.12 | 졸업 프로젝트 | [제주어 다중감정분류 · 라벨링 자동화와 누수 재검증](https://github.com/parksungyun0411/jeju-emotion-analysis): 4인 팀, 기술 파트(GPT-4o 라벨링 자동화, 인코더 앙상블) 담당. 졸업 후 재검증으로 분할 누수를 찾아 문장 단위로 재평가(앙상블 macro-F1 0.84 → 0.52) |
| 2024.03 – 2024.05 | 네트워크 프로그래밍 | [라이어 게임 · Java 소켓 멀티플레이어](https://github.com/parksungyun0411/liar-game): 3인 팀, 서버 멀티스레드·게임 로직 담당 |
| 2020 – 2025 | 여러 과목 | [학부 과제 코드 모음](https://github.com/parksungyun0411/university-coursework): 자료구조·알고리즘·DB 내부 구조·시스템 프로그래밍·통계전산·회귀·비모수·다변량. 과제와 별개로 2026년에 새로 만든 [B+Tree 저장 엔진](https://github.com/parksungyun0411/university-coursework/tree/main/2-2-database-advanced)(C++17, WAL 복구·동시성, 테스트 34개 항목)도 있음 |

## 학력

| 기간 | 학교 | 전공 | 학위 |
| --- | --- | --- | :---: |
| 2020.03 – 2026.02 | 건국대학교 | 스마트ICT융합공학과 (주전공) · 응용통계학과 (복수전공) · 평점 4.10 / 4.5 | 학사 졸업 |

## 자격증 · 어학

| 자격증 | 발급 기관 | 취득일 |
| --- | --- | --- |
| **AWS Certified AI Practitioner** | Amazon Web Services | 2026.11 |
| **정보처리기사** | 한국산업인력공단 | 2025.12 |
| **빅데이터분석기사** | 한국데이터산업진흥원 | 2025.12 |
| **데이터분석 준전문가 (ADsP)** | 한국데이터산업진흥원 | 2025.06 |
| **SQL 개발자 (SQLD)** | 한국데이터산업진흥원 | 2024.09 |
| **컴퓨터활용능력 1급** | 대한상공회의소 | 2024.04 |
| **한국사능력검정시험 1급** | 국사편찬위원회 | 2023.08 |

| 시험 | 등급·점수 | 응시일 |
| --- | --- | --- |
| TOEIC Speaking Test | **Intermediate Mid 3 (130점)** | 2026.03 |
| TOEIC | **885점** | 2024.08 |

## 활동

| 기간 | 기관 | 프로그램 | 역할 |
| --- | --- | --- | :---: |
| 2025.04 – 2025.11 | 정보통신기획평가원 ICT 멘토링 | 한이음 드림업 · 너드수학 AI 수학 학습 플랫폼 (4인 팀) | AI 백엔드 개발 |
| 2019.12 – 2026.04 | 갈매 시그마 수학학원 | 초등 ~ 고3 수학 지도 (군 복무 기간 제외) | 강사 |
