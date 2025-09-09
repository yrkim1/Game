# Game Matchmaking Strategy & Win Prediction
🎮 4:4 팀 대전 게임 로그 데이터를 활용한 승리 예측 및 매칭 전략 제안

## 🔹 프로젝트 개요
- **목표**: 
  1. 팀 승리 예측 모델 개발
  2. 유저 특성 기반 매칭 전략 제안
- **데이터**: match_data.csv (비공개, 예시 구조만 공개)
- **기간**: 2025.03 ~ 2025.04
- **도구**: Python (pandas, scikit-learn, LightGBM), SQL

## 🔹 분석 과정
1. **EDA**
   - MMR 분포, 승률, 시간대별 매칭 패턴 분석
2. **Feature Engineering**
   - diff, absdiff, ratio, std 파생변수 생성
   - 시간대/요일 파생변수 추가
3. **Modeling**
   - LightGBM + K-Fold 교차검증
   - 성능 비교 및 Feature importance 분석
4. **매칭 전략**
   - MMR 차이 vs 매치 품질 분석
   - 시간대별 매칭 품질 차이
   - 탈주/기권 유저 영향 및 패널티 아이디어

## 🔹 결과
- 팀 승리 예측 성능: Accuracy **XX%**, AUC **XX**
- 매칭 전략: 새벽 시간대 매칭 풀 부족 → 범위 확장 필요
- 보조 지표 (recentwinprob, winstreak) 활용 가능성 확인

## 🔹 시각화
![ROC Curve](./images/roc_curve.png)
![Feature Importance](./images/feature_importance.png)
![시간대별 매칭 품질](./images/match_quality_by_time.png)

## 🔹 배운 점
- 게임 로그 데이터의 구조와 특성을 이해
- 피처 엔지니어링이 모델 성능에 큰 영향을 미침
- 데이터 기반으로 매칭 전략을 설계하는 접근 경험
