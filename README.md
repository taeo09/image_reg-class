# 🧠 이미지 분류(Image Classification) vs 회귀(Regression)

이미지 처리나 머신러닝 문제에서 자주 등장하는 **분류(Classification)** 와 **회귀(Regression)** 의 차이를 정리한 표입니다.

| 구분 | **이미지 분류 (Image Classification)** | **회귀 (Regression)** |
|------|-----------------------------------------|------------------------|
| **목표** | 이미지를 미리 정의된 여러 **클래스(범주)** 중 하나로 분류 | 입력 이미지로부터 **연속적인 수치 값**을 예측 |
| **출력 값** | 이산적(discrete) — 예: `고양이`, `개`, `자동차` | 연속적(continuous) — 예: `가격`, `온도`, `거리` |
| **출력층(Activation)** | `Softmax`, `Sigmoid` 등 확률 기반 함수 | `Linear` (활성화 함수 없음) |
| **손실 함수(Loss Function)** | `Cross Entropy Loss`, `Binary Cross Entropy` | `Mean Squared Error (MSE)`, `Mean Absolute Error (MAE)` |
| **대표 모델** | CNN, ResNet, EfficientNet, Vision Transformer(ViT) | CNN(회귀 버전), ResNet(회귀 형태), MLP, Linear Regression |
| **예시** | - 이미지 속 동물 종류 분류<br>- 손글씨 숫자 인식 (MNIST)<br>- 질병 진단 이미지 분류 | - 이미지 기반 집값 예측<br>- 얼굴 이미지로 나이 추정<br>- 차량 이미지로 주행 거리 예측 |
| **평가 지표** | 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), F1 Score 등 | 평균제곱오차(MSE), 평균절대오차(MAE), R² Score 등 |

---

## 📘 요약

- **분류(Classification)** → “이 이미지가 어느 클래스에 속하나요?”  
- **회귀(Regression)** → “이 이미지의 수치적 속성은 얼마인가요?”

두 방법 모두 **CNN** 등의 딥러닝 구조를 사용할 수 있지만,  
**출력 형태와 목적, 손실 함수**에서 명확한 차이가 있습니다.
