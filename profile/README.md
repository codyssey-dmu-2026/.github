# 에이전틱 RAG 및 강화학습 기반 통합 자율 로보어드바이저

캡스톤 디자인 2026 팀 **codyssey-dmu-2026**의 로보어드바이저 프로젝트다.
강화학습(PPO) 모델이 12개 자산(미국 8개, 한국 4개)의 비중을 매일 정하고, 뉴스를 읽는 리서치 에이전트, 리스크 태그(RiskTag)로 비중을 줄이는 위험 규칙(Safe-Guard), SHAP 설명을 결합했다.
목표는 추천의 이유와 그 이유를 믿어도 되는지에 대한 근거를 함께 보여 주는 것이다.

<img src="https://raw.githubusercontent.com/codyssey-dmu-2026/.github/main/profile/images/overview.png" width="800" alt="프로젝트 소개 장표: 데이터 수집, 리서치 에이전트, 강화학습 엔진, 대시보드, 평가·설명으로 이어지는 흐름">

## 왜 만들었나

개인투자자는 자산배분을 스스로 하기 어렵다. 국내 개인 20만 명의 계좌를 분석한 연구에서는 오른 주식을 팔 확률이 내린 주식을 팔 확률의 두 배를 넘었고,
2020년에는 개인 ETF 거래의 60~70%가 레버리지·인버스 상품에 몰렸다. 알고리즘이 비중을 대신 정해 줘도 비중 숫자만 보여 주면 투자자는 따를지 판단할 근거가 없다.
그래서 추천마다 세 질문에 답하는 것을 목표로 삼았다.

1. **무엇이 바뀌었나**: 12개 자산의 비중과, 위험 규칙이 적용되기 전후의 비중을 보여 준다.
2. **왜 그렇게 정했나**: SHAP으로 모델의 결정 요인을 나누고, 위험 규칙이 비중을 줄인 이유와 원문 출처가 확인된 뉴스 근거를 붙인다.
3. **그 설명을 믿어도 되나**: 설명이 모델 계산과 같은지, 다시 계산해도 같은지, 모델마다 얼마나 다른지를 점검하고 불리한 수치도 함께 공개한다.

## 시스템 흐름

대시보드는 모델을 직접 읽지 않고, FastAPI API Gateway(8080)를 거쳐 각 서비스의 결과만 받아 온다.

```mermaid
flowchart LR
  D["데이터 수집<br/>data-pipeline"] --> A["리서치 에이전트<br/>agentic-research"]
  D --> R["강화학습 엔진<br/>rl-engine"]
  A -- "리스크 태그" --> G["위험 규칙<br/>Safe-Guard"]
  R -- "PPO 비중" --> G
  R --> E["평가 · 설명<br/>evaluation-xai"]
  G --> GW["API Gateway<br/>robo-advisor-platform"]
  A -- "인용 검증 리포트" --> GW
  E -- "백테스트 · ANOVA · SHAP" --> GW
  GW --> UI["대시보드"]
```

## 저장소

다섯 명이 한 파트씩 맡았고, `robo-advisor-platform`의 Docker Compose 한 번으로 전체가 실행된다.

| 저장소 | 담당 | 역할 |
| --- | --- | --- |
| [data-pipeline](https://github.com/codyssey-dmu-2026/data-pipeline) | 김예종 ([@yejongkim](https://github.com/yejongkim)) | 12개 자산 가격(yfinance·pykrx)과 뉴스·공시(SEC, 한국경제 RSS, DART) 수집, 시점을 지키는 전처리 |
| [agentic-research](https://github.com/codyssey-dmu-2026/agentic-research) | 박희태 ([@HuitaePark](https://github.com/HuitaePark)) | LangGraph 리서치 에이전트, 원문 인용 검증, 리스크 태그 생성 |
| [rl-engine](https://github.com/codyssey-dmu-2026/rl-engine) | 조경진 ([@chokyungjin0504](https://github.com/chokyungjin0504)) | Gymnasium 거래 환경, PPO 자산배분 학습, 보상 함수 비교, Walk-Forward 백테스트 |
| [evaluation-xai](https://github.com/codyssey-dmu-2026/evaluation-xai) | 이재왕 ([@Leejaewang03](https://github.com/Leejaewang03)) | 성과 지표 12종, MVO·동일가중 비교, ANOVA 통계 검증, SHAP 해석 |
| [robo-advisor-platform](https://github.com/codyssey-dmu-2026/robo-advisor-platform) | 김현호 ([@rlagusgh2199](https://github.com/rlagusgh2199)) | API Gateway, RL 서빙과 위험 규칙, Streamlit 대시보드, MLflow, Docker Compose 통합 |

## 대시보드

로컬에서 전체 스택을 실행해 캡처한 화면이다.

| 포트폴리오 개요 | 위험 규칙이 비중을 줄인 날 (2025-04-11) |
| --- | --- |
| <img src="https://raw.githubusercontent.com/codyssey-dmu-2026/.github/main/profile/images/home.png" width="400" alt="포트폴리오 개요 화면"> | <img src="https://raw.githubusercontent.com/codyssey-dmu-2026/.github/main/profile/images/portfolio-safeguard.png" width="400" alt="리스크 태그로 9개 자산 비중을 줄인 포트폴리오 현황"> |

| SHAP: 비중을 올리고 내린 이유 | 리서치 에이전트: 출처가 달린 답 (규칙 기반 모드) |
| --- | --- |
| <img src="https://raw.githubusercontent.com/codyssey-dmu-2026/.github/main/profile/images/shap-waterfall.png" width="400" alt="SHAP 폭포 차트"> | <img src="https://raw.githubusercontent.com/codyssey-dmu-2026/.github/main/profile/images/research-claims.png" width="400" alt="인용 번호가 붙은 주장과 원문 출처"> |

## 결과

학습에 쓰지 않은 2022~2025년(1,033거래일) 성과다. 거래비용(수수료 0.015%, 슬리피지 0.05%)을 뺀 값이고, 대시보드가 서빙하는 모델(PPO 단순 수익률, seed 42) 기준이다.

| 과제 기준 | 결과 | 판정 |
| --- | --- | --- |
| 누적 수익률: S&P500 ETF 대비 +10%p 이상 | 64.9% vs 52.1% (+12.8%p) | 달성 |
| 샤프비율: 동일가중 대비 +0.2 이상 | 0.77 vs 1.15 (−0.38) | 미달 |
| 응답 시간: 요청 1건 5초 이내 | Gateway를 거친 5개 엔드포인트는 키 없는 규칙 모드에서 최대 0.08초다. OpenAI 모드 `/research`는 p95 4.17초, 최대 5.18초다 | 규칙 모드 달성, OpenAI 모드는 20건 중 1건 초과 |

- **샤프 미달의 원인**: 서빙 모델은 매일 보유 자산의 66%를 사고팔아 거래비용으로 1년에 10.8%p를 잃었다. rl-engine 개선 실험에서 하루에 목표 비중의 5%씩만 옮기고 모델 세 개를 평균 내자 샤프비율이 1.11로 올랐지만, 동일가중(1.15)에는 못 미쳤다. 개선 모델은 동일가중보다 약 1.25배 크게 오르내리며 그만큼만 더 벌었다. 이 개선 모델은 아직 대시보드에 반영하지 않았다.
- **통계 검증(잠정)**: 월 수익률 ANOVA에서 보상 함수 간 차이(p = 0.822)와 PPO·MVO·동일가중 간 차이(p = 0.581)는 유의하지 않았고, 시장 국면 효과만 유의했다(Holm 보정 p = 0.014).
- **설명 검증**: 2025년 4월 11일 서빙 모델의 추천 한 건을 기준으로 점검했다. SHAP 설명은 모델 출력과 1e-6 안에서 같았고, 세 번 다시 계산해도 가장 큰 이유 두 가지가 36개 비교 중 35개에서 같았다. 다만 같은 방식으로 학습한 모델 세 개가 미국 주식 비중을 36~50%로 다르게 냈다. 이 근거를 한 장에 모은 추천 카드는 설계안이며, 대시보드 SHAP 화면은 MDD 페널티 모델의 대표 결정 4건을 보여 준다.
- **위험 규칙**: 2025년 한 해를 같은 모델로 재생했을 때 규칙을 켜면 누적 수익률이 44.5%에서 46.2%로, 최대 낙폭이 16.8%에서 15.4%로 바뀌었다. 한 해, 한 모델의 결과라 일반화할 수 없다. 또한 2025년 4월 9일 S&P500 ETF의 +10.5% 급등까지 위험 신호로 잡힌 것을 규칙이 남긴 조정 이유에서 발견했다. 가격 급변 태그가 급등과 급락을 구분하지 않기 때문이다.
- **리서치 에이전트**: 초안 주장의 27~35%가 인용 검증에서 근거 부족으로 지워졌고, 최종 답에는 원문으로 확인되는 문장만 남는다.

## 실행

```bash
git clone https://github.com/codyssey-dmu-2026/robo-advisor-platform.git
cd robo-advisor-platform
cp .env.example .env        # 선택: OPENAI_API_KEY, DART 키, SEC 연락처 (비워 두면 키 없이 동작)
docker compose up --build   # Windows는 python scripts/build_images.py 후 docker compose up
```

첫 실행 때 bootstrap 컨테이너가 가격·뉴스 수집, 벡터 DB와 리스크 태그 생성, 평가 결과 준비를 자동으로 한다(수 분 소요).
대시보드는 <http://localhost:8501>, API 문서는 <http://localhost:8080/docs>, MLflow는 <http://localhost:5000>에서 볼 수 있다.

> 대학교 캡스톤 디자인 교육 목적으로 개발한 시스템이며, 실제 투자 조언이나 자문에 사용할 수 없다. 백테스트와 시뮬레이션 성과는 미래 수익을 보장하지 않는다.
