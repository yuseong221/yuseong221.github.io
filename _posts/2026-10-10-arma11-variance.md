---
layout: post
title: "ARMA(1,1) 분산 유도: 기본 버전과 평균이 있는 응용 버전"
date: 2026-10-10 12:00:00 +0900
categories: [time-series]
tags: [ARMA, variance, stationarity, autocovariance]
math: true
---

ARMA(1,1)의 분산을 **곱해서 기댓값 취하기** 방식으로 유도한다.
먼저 평균이 0인 기본 버전($$Y_t$$)을 풀고, 같은 흐름을 평균이 3인 응용 버전($$X_t - 3$$)에 적용한다.

---

## Track 1. 기본 버전: $$Y_t$$

### 모형과 가정

$$
Y_t = \phi Y_{t-1} + e_t - \theta e_{t-1}, \qquad e_t \sim \text{w.n.}(0, \sigma_e^2)
$$

$$\lvert\phi\rvert < 1$$ 이면 $$\{Y_t\}$$는 정상이다. (AR 특성방정식 $$1-\phi x = 0$$의 근 $$x=1/\phi$$가 단위원 밖)

**평균.** 정상이므로 $$E Y_t = E Y_s = \mu$$. 양변에 기댓값을 취하면

$$
\mu = \phi\mu \;\Rightarrow\; (1-\phi)\mu = 0 \;\Rightarrow\; \mu = 0
$$

($$\phi \ne 1$$ 이므로.) 따라서 $$\mathrm{Var}(Y_t) = E Y_t^2$$ 이다.

### Step 1. 필요한 기댓값 두 개

$$Y_t$$ 안에는 $$e_t$$가 계수 1로 들어 있다 ($$Y_t = e_t + \psi_1 e_{t-1} + \cdots$$). 그래서

$$
E(e_t Y_t) = E\big[e_t(\phi Y_{t-1} + e_t - \theta e_{t-1})\big] = \sigma_e^2
$$

($$e_t$$는 $$Y_{t-1}, e_{t-1}$$과 무상관.) 다음으로

$$
E(e_{t-1} Y_t) = E\big[e_{t-1}(\phi Y_{t-1} + e_t - \theta e_{t-1})\big] = \phi\sigma_e^2 - \theta\sigma_e^2 = (\phi-\theta)\sigma_e^2
$$

($$E(e_{t-1}Y_{t-1}) = \sigma_e^2$$ 이용.)

### Step 2. $$Y_t$$를 곱해서 $$\gamma_0$$ 식 만들기

$$
Y_t^2 = \phi Y_{t-1}Y_t + e_t Y_t - \theta e_{t-1} Y_t
$$

기댓값을 취하면

$$
\gamma_0 = \phi\,\gamma_1 + \sigma_e^2 - \theta(\phi-\theta)\sigma_e^2 \tag{1}
$$

여기서 $$\gamma_1 = \mathrm{Cov}(Y_{t-1}, Y_t)$$.

### Step 3. $$Y_{t-1}$$을 곱해서 $$\gamma_1$$ 식 만들기

$$
Y_t Y_{t-1} = \phi Y_{t-1}^2 + e_t Y_{t-1} - \theta e_{t-1} Y_{t-1}
$$

각 항의 기댓값:

- $$E(\phi Y_{t-1}^2) = \phi\gamma_0$$ (평균 0, 정상성)
- $$E(e_t Y_{t-1}) = 0$$ ($$Y_{t-1}$$은 과거 $$e$$로만 구성)
- $$E(e_{t-1} Y_{t-1}) = \sigma_e^2$$ 이므로 이 항은 $$-\theta\sigma_e^2$$

$$
\gamma_1 = \phi\,\gamma_0 - \theta\sigma_e^2 \tag{2}
$$

> AR(1)은 $$-\theta e_{t-1}$$ 항이 없어서 $$\gamma_1 = \phi\gamma_0$$로 끝난다.
> ARMA(1,1)에서는 $$e_{t-1}$$이 $$Y_{t-1}$$ 안에 들어 있어 $$-\theta\sigma_e^2$$가 추가로 남는다.

### Step 4. 연립

(2)를 (1)에 대입한다.

$$
\gamma_0 = \phi(\phi\gamma_0 - \theta\sigma_e^2) + \big(1 - \theta(\phi-\theta)\big)\sigma_e^2
= \phi^2\gamma_0 + (1 - 2\phi\theta + \theta^2)\sigma_e^2
$$

$$
\boxed{\;\mathrm{Var}(Y_t) = \frac{1 - 2\phi\theta + \theta^2}{1-\phi^2}\,\sigma_e^2\;}
$$

### 부산물: 1차 자기상관

(2)에 $$\gamma_0$$를 넣으면

$$
\gamma_1 = \frac{(\phi-\theta)(1-\phi\theta)}{1-\phi^2}\,\sigma_e^2,
\qquad
\rho_1 = \frac{(\phi-\theta)(1-\phi\theta)}{1-2\phi\theta+\theta^2}
$$

### 검산

| 경우 | 결과 | 기대값 |
|---|---|---|
| $$\theta = 0$$ (AR(1)) | $$\sigma_e^2/(1-\phi^2)$$ | AR(1) 분산 ✓ |
| $$\phi = 0$$ (MA(1)) | $$(1+\theta^2)\sigma_e^2$$ | MA(1) 분산 ✓ |
| $$\phi = \theta$$ (상쇄) | $$\sigma_e^2$$ | $$Y_t = e_t$$ ✓ |

---

## Track 2. 응용 버전: $$X_t - 3$$

### 모형

$$
X_t - 3 = \phi (X_{t-1} - 3) + e_t - \theta e_{t-1}
$$

### 평균 확인

정상이라 $$E X_t = m$$ (상수)로 두고 양변에 기댓값을 취하면

$$
m - 3 = \phi(m - 3) \;\Rightarrow\; (1-\phi)(m-3) = 0 \;\Rightarrow\; m = 3
$$

$$\lvert\phi\rvert<1$$ 이므로 $$1-\phi \ne 0$$ 이다. 즉 $$E X_t = 3$$ 이고, $$E(X_t - 3) = 0$$ 이다.

### 핵심 아이디어

$$Z_t = X_t - 3$$ 으로 두면

$$
Z_t = \phi Z_{t-1} + e_t - \theta e_{t-1}
$$

로 Track 1과 **완전히 같은 식**이다. 상수 3을 빼서 평균 0 문제로 바꾼 것이다.
이때 $$\mathrm{Var}(X_t) = \mathrm{Var}(Z_t) = E Z_t^2$$ 이다. 상수를 더하거나 빼도 분산은 변하지 않는다.

### Track 1과의 대응

| Track 1 | Track 2 |
|---|---|
| $$Y_t$$ | $$Z_t = X_t - 3$$ |
| $$E(e_t Y_t) = \sigma_e^2$$ | $$E(e_t Z_t) = \sigma_e^2$$ |
| $$E(e_{t-1} Y_t) = (\phi-\theta)\sigma_e^2$$ | $$E(e_{t-1} Z_t) = (\phi-\theta)\sigma_e^2$$ |
| $$\gamma_1 = \phi\gamma_0 - \theta\sigma_e^2$$ | $$\gamma_1 = \phi\gamma_0 - \theta\sigma_e^2$$ |

### 유도 (요약)

$$Z_t$$를 곱해서

$$
\gamma_0 = \phi\gamma_1 + \sigma_e^2 - \theta(\phi-\theta)\sigma_e^2
$$

$$Z_{t-1}$$을 곱해서

$$
\gamma_1 = \phi\gamma_0 - \theta\sigma_e^2
$$

연립하면

$$
\boxed{\;\mathrm{Var}(X_t) = \frac{1 - 2\phi\theta + \theta^2}{1-\phi^2}\,\sigma_e^2\;}
$$

평균 3은 분산 결과에 전혀 나타나지 않는다.

---

## 주의: 흔한 실수

$$\mathrm{Var}(Z_t)$$를 세 항의 분산 합으로 바로 쓰면 틀린다.

$$
\mathrm{Var}(Z_t) \ne \phi^2\gamma_0 + \sigma_e^2 - \theta^2\sigma_e^2
$$

1. $$-\theta e_{t-1}$$의 분산 기여는 제곱이라 $$+\theta^2\sigma_e^2$$ 이다.
2. $$\phi Z_{t-1}$$ 과 $$\theta e_{t-1}$$ 은 무상관이 아니다. $$Z_{t-1}$$ 안에 $$e_{t-1}$$이 있어서 공분산 항 $$-2\phi\theta\sigma_e^2$$ 가 남는다.

곱해서 기댓값을 취하는 방식은 확인할 기댓값이 정해져 있어서 이런 누락이 생기기 어렵다.

---

## 부록: MA($$\infty$$) 표현으로 확인

$$\psi_0 = 1$$, $$\psi_i = \phi^{i-1}(\phi-\theta)$$ ($$i \ge 1$$) 이므로

$$
\mathrm{Var} = \sigma_e^2\sum_{i=0}^{\infty}\psi_i^2
= \sigma_e^2\left[1 + \frac{(\phi-\theta)^2}{1-\phi^2}\right]
= \sigma_e^2\,\frac{1-2\phi\theta+\theta^2}{1-\phi^2}
$$

위 결과와 일치한다.
