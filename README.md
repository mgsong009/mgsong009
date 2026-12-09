# 송무근 (Mugeun Song)

청주대학교를 졸업하고 충북대학교 석사과정 진학을 앞두고 있습니다.
데이터와 머신러닝으로 문제를 정의하고, 모델과 화면까지 직접 만들어 확인합니다. 결과를 내는 것만큼 그 결과가 정말 맞는지 다시 검증하는 일을 중요하게 생각합니다.

## Projects

**[지식 증류 기반 경량 낙상 감지](https://github.com/mgsong009/kd-fall-detection)** · ICCC 2026 논문 코드
웨어러블용 초경량 CNN(2층·8필터)에 지식 증류를 적용할 때 교사 모델 구조와 입력 구성이 성능에 주는 영향을 비교했습니다. CNN 교사 + 자세 정보(KD-9)로 G-mean 98.35% → 98.91%.
`Python` `TensorFlow/Keras`

**[FAA 야생동물 충돌 항공기 손상 예측](https://github.com/mgsong009/faa-wildlife-strike-damage)** · [Demo](https://mgsong009.github.io/faa-wildlife-strike-damage/)
충돌 보고 4만여 건에서 손상 사고를 먼저 가려내는 분류 모델과 Vue 대시보드입니다. 사고 이후에만 기록되는 변수 19개를 누수로 판단해 제외했습니다. 팀 캡스톤이며 데이터 파이프라인부터 대시보드까지 시스템 전반을 구현했습니다.
`Python` `scikit-learn` `Vue 3` `TypeScript`

**[Survival-State 포트폴리오 리스크 제어](https://github.com/mgsong009/survival-portfolio-control)** · [Demo](https://mgsong009.github.io/survival-portfolio-control/)
ETF 전략의 포지션 크기를 4가지 시장 상태로 조절하는 리스크 관리 레이어입니다. 재검증 중 매매 신호의 look-ahead bias를 찾아 고쳤고, 수정된 결과를 그대로 공개했습니다. 2인 팀에서 생존 지표, 상태 분류, 순차 백테스트, 대시보드를 맡았습니다.
`Python` `Optuna` `Vue 3`

**[AIC Index · 생성형 AI 협업 역량 분석](https://github.com/mgsong009/aic-learning-analytics)** · [Demo](https://mgsong009.github.io/aic-learning-analytics/)
학생이 ChatGPT와 함께 쓴 글에서 AI 활용 역량을 PI·UI·OI·AIC 점수로 보여주는 교육용 웹 서비스입니다. 충북 인공지능 아이디어 공모전 대상 아이디어를 시스템으로 발전시켰고, 기획·구현 골격·발표를 맡았습니다.
`Vue 3` `FastAPI` `SBERT` `MySQL` `PostgreSQL`

## Publications & Awards

- **ICCC 2026** · Comparing Teacher Models for Knowledge Distillation-Based Lightweight Fall Detection (논문 링크 추가 예정)
- **충북 인공지능 아이디어 공모전 대상** · AIC Index (한국교육과정평가원 제시 주제)

## Tech Stack

Python (pandas, scikit-learn, TensorFlow/Keras) · Vue 3 / TypeScript · FastAPI · MySQL / PostgreSQL · GitHub Actions / Pages

## Contact

mgsong3196@gmail.com
