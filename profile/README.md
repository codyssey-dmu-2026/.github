# 에이전틱 RAG 및 강화학습 기반 통합 자율 로보어드바이저

2025년 4월 9일, 미국의 관세 유예 발표로 S&P500 ETF가 하루 만에 10.5% 급등했습니다. 그런데 이틀 뒤인 4월 11일, 저희 시스템은 오히려 S&P500 ETF 비중을 절반 가까이 줄였습니다. 이런 추천을 받았을 때 이유도 모른 채 따르기는 어렵습니다.

이 프로젝트는 캡스톤 디자인 2026 팀 **codyssey-dmu-2026**이 개발한 로보어드바이저입니다. 강화학습(PPO) 모델이 미국 8개와 한국 4개, 총 12개 자산의 비중을 매일 정하고, 뉴스와 공시를 읽는 리서치 에이전트, 리스크 태그(`RiskTag`)로 비중을 줄이는 위험 규칙(Safe-Guard), 그리고 SHAP 설명을 하나로 결합했습니다.

저희는 비중 숫자만 제시하는 데 그치지 않고, 추천마다 왜 그런 결정이 나왔는지와 그 설명을 믿어도 되는지까지 근거와 함께 보여 주는 것을 목표로 삼았습니다. 실제로 4월 11일 비중 축소 역시 규칙이 남긴 조정 이유를 통해 원인을 바로 확인할 수 있었고, 성과 검증에서 드러난 미달 항목과 한계도 숨기지 않고 함께 공개합니다.

<img src="https://raw.githubusercontent.com/codyssey-dmu-2026/.github/main/profile/images/overview.png" width="800" alt="프로젝트 전체 흐름: 데이터 수집, 리서치 에이전트, 강화학습 엔진, 대시보드, 평가 및 설명으로 이어지는 구조">

## 문제 배경과 목표

개인투자자는 자산배분을 스스로 결정하기 어렵습니다. 국내 개인 20만 명의 계좌를 분석한 연구에서는 오른 주식을 팔 확률이 내린 주식을 팔 확률의 두 배를 넘었고, 2020년에는 개인 ETF 거래의 60~70%가 레버리지·인버스 상품에 몰렸습니다. 알고리즘이 대신 비중을 정해 주더라도 비중 숫자만 보여 주면 투자자는 그 추천을 따를지 판단할 근거가 없습니다.

그래서 저희는 추천마다 아래 세 가지 질문에 답하는 것을 목표로 삼았습니다.

1. **무엇이 바뀌었는지**: 12개 자산의 비중과 함께, 위험 규칙을 적용하기 전과 후의 비중 변화를 보여 줍니다.
2. **왜 그렇게 정했는지**: SHAP으로 모델이 비중을 정한 요인을 나누어 보여 주고, 위험 규칙이 비중을 줄인 이유와 원문 출처가 확인된 뉴스 근거를 함께 붙입니다.
3. **그 설명을 믿어도 되는지**: 설명이 실제 모델 계산과 일치하는지, 다시 계산해도 같은 결과가 나오는지, 모델마다 답이 얼마나 다른지를 점검하고 불리한 수치도 함께 공개합니다.

## 대시보드 화면

로컬 환경에서 전체 스택을 실행해 직접 캡처한 대시보드 화면입니다. 포트폴리오 현황과 위험 규칙 조정 내역, SHAP 요인 분석, 출처가 달린 리서치 응답을 한 곳에서 확인할 수 있으며, 리서치 에이전트 화면은 키 없이 동작하는 규칙 기반 모드로 캡처했습니다.

| 포트폴리오 개요 | 위험 규칙이 비중을 줄인 날 (2025-04-11) |
| --- | --- |
| <img src="https://raw.githubusercontent.com/codyssey-dmu-2026/.github/main/profile/images/home.png" width="400" alt="포트폴리오 개요 화면"> | <img src="https://raw.githubusercontent.com/codyssey-dmu-2026/.github/main/profile/images/portfolio-safeguard.png" width="400" alt="리스크 태그로 9개 자산 비중을 줄인 포트폴리오 현황"> |

| SHAP: 비중을 올리고 내린 이유 | 리서치 에이전트: 출처가 달린 답 (규칙 기반 모드) |
| --- | --- |
| <img src="https://raw.githubusercontent.com/codyssey-dmu-2026/.github/main/profile/images/shap-waterfall.png" width="400" alt="SHAP 폭포 차트"> | <img src="https://raw.githubusercontent.com/codyssey-dmu-2026/.github/main/profile/images/research-claims.png" width="400" alt="인용 번호가 붙은 주장과 원문 출처"> |

## 성과와 검증 결과

아래 표는 학습에 쓰지 않은 2022~2025년(1,033거래일) 동안의 성과입니다. 거래비용(수수료 0.015%, 슬리피지 0.05%)을 뺀 값이며, 현재 대시보드가 서빙하는 모델(PPO 단순 수익률, seed 42)을 기준으로 계산했습니다.

| 과제 기준 | 결과 | 판정 |
| --- | --- | --- |
| 누적 수익률: S&P500 ETF 대비 +10%p 이상 | 64.9% vs 52.1% (+12.8%p) | 달성 |
| 샤프비율: 동일가중 대비 +0.2 이상 | 0.77 vs 1.15 (−0.38) | 미달 |
| 응답 시간: 요청 1건 5초 이내 | Gateway를 거친 5개 엔드포인트는 키 없는 규칙 모드에서 최대 0.08초입니다. OpenAI 모드 `/research`는 p95 4.17초, 최대 5.18초입니다. | 규칙 모드 달성, OpenAI 모드는 20건 중 1건 초과 |

- **샤프비율 미달 원인과 개선 실험**: 현재 서빙 모델은 매일 보유 자산의 66%를 사고팔아 거래비용으로만 1년에 10.8%p를 잃었습니다. `rl-engine` 개선 실험에서 하루에 목표 비중의 5%씩만 옮기고 모델 세 개를 평균 내자 샤프비율이 1.11로 올랐지만, 동일가중(1.15)에는 여전히 못 미쳤습니다. 개선 모델은 동일가중보다 약 1.25배 크게 오르내리며 그만큼만 더 벌었기 때문입니다. 이 개선 모델은 아직 대시보드에 반영하지 않았습니다.
- **통계 검증(잠정)**: 월 수익률 ANOVA 분석에서 보상 함수 간 차이(p = 0.822)와 PPO·MVO·동일가중 간 차이(p = 0.581)는 통계적으로 유의하지 않았으며, 시장 국면 효과만 유의했습니다(Holm 보정 p = 0.014).
- **설명 검증**: 2025년 4월 11일 서빙 모델이 낸 추천 한 건을 기준으로 설명을 점검했습니다. SHAP 설명은 모델 출력과 1e-6 안에서 일치했고, 세 번 다시 계산해도 가장 큰 이유 두 가지가 36개 비교 중 35개에서 같았습니다. 다만 같은 방식으로 학습한 모델 세 개가 미국 주식 비중을 36~50%로 서로 다르게 냈습니다. 이러한 근거를 한 장에 모은 추천 카드는 아직 설계안이며, 현재 대시보드 SHAP 화면은 MDD 페널티 모델의 대표 결정 4건을 보여 줍니다.
- **위험 규칙(Safe-Guard) 검증**: 2025년 한 해를 같은 모델로 재생했을 때 위험 규칙을 켜면 누적 수익률이 44.5%에서 46.2%로, 최대 낙폭이 16.8%에서 15.4%로 바뀌었습니다. 다만 한 해, 한 모델에서 얻은 결과이므로 일반화할 수는 없습니다. 또한 2025년 4월 9일 S&P500 ETF가 +10.5% 급등한 날까지 위험 신호로 잡힌 사실을 규칙이 남긴 조정 이유에서 발견했습니다. 가격 급변 태그(`price_shock`)가 급등과 급락을 구분하지 않기 때문입니다.
- **리서치 에이전트 검증**: 인용 검증 단계에서 초안 주장의 27~35%가 근거 부족으로 지워졌으며, 최종 답에는 원문으로 확인할 수 있는 문장만 남습니다.

## 시스템 구조

대시보드는 모델을 직접 읽지 않고, FastAPI API Gateway(8080)를 거쳐 각 서비스의 결과만 받아 옵니다. 데이터 수집부터 강화학습, 리서치, 위험 규칙, 평가와 설명까지 이어지는 전체 흐름은 아래와 같습니다.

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

## 팀 구성과 저장소

팀원 다섯 명이 한 파트씩 맡아 다섯 개 저장소로 나누어 개발했습니다. 전체 시스템은 `robo-advisor-platform`의 Docker Compose 명령 한 번으로 함께 실행됩니다.

| 저장소 | 담당 | 역할 |
| --- | --- | --- |
| [data-pipeline](https://github.com/codyssey-dmu-2026/data-pipeline) | 김예종 ([@yejongkim](https://github.com/yejongkim)) | 12개 자산 가격(yfinance·pykrx)과 뉴스·공시(SEC, 한국경제 RSS, DART) 수집, 시점을 지키는 전처리 |
| [agentic-research](https://github.com/codyssey-dmu-2026/agentic-research) | 박희태 ([@HuitaePark](https://github.com/HuitaePark)) | LangGraph 리서치 에이전트, 원문 인용 검증, 리스크 태그 생성 |
| [rl-engine](https://github.com/codyssey-dmu-2026/rl-engine) | 조경진 ([@chokyungjin0504](https://github.com/chokyungjin0504)) | Gymnasium 거래 환경, PPO 자산배분 학습, 보상 함수 비교, Walk-Forward 백테스트 |
| [evaluation-xai](https://github.com/codyssey-dmu-2026/evaluation-xai) | 이재왕 ([@Leejaewang03](https://github.com/Leejaewang03)) | 성과 지표 12종, MVO·동일가중 비교, ANOVA 통계 검증, SHAP 해석 |
| [robo-advisor-platform](https://github.com/codyssey-dmu-2026/robo-advisor-platform) | 김현호 ([@rlagusgh2199](https://github.com/rlagusgh2199)) | API Gateway, RL 서빙과 위험 규칙, Streamlit 대시보드, MLflow, Docker Compose 통합 |

## 실행 방법

`robo-advisor-platform` 저장소를 내려받아 Docker Compose로 전체 스택을 한 번에 실행할 수 있습니다.

```bash
git clone https://github.com/codyssey-dmu-2026/robo-advisor-platform.git
cd robo-advisor-platform
cp .env.example .env        # 선택: OPENAI_API_KEY, DART 키, SEC 연락처 (비워 두면 키 없이 동작)
docker compose up --build   # Windows는 python scripts/build_images.py 후 docker compose up
```

처음 실행할 때는 bootstrap 컨테이너가 가격과 뉴스 수집, 벡터 DB 구축, 리스크 태그 생성, 평가 결과 준비를 자동으로 처리하며 수 분 정도 걸립니다. 실행이 끝나면 대시보드는 <http://localhost:8501>, API 문서는 <http://localhost:8080/docs>, MLflow는 <http://localhost:5000>에서 확인하실 수 있습니다.

> 이 시스템은 대학교 캡스톤 디자인 교육 목적으로 개발했으며, 실제 투자 조언이나 자문에 사용할 수 없습니다. 백테스트와 시뮬레이션 성과는 미래 수익을 보장하지 않습니다.
