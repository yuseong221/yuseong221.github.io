---
layout: post
title: "ARMA(1,1) 분산 유도: 강의노트 방식 vs 공분산 전개 방식"
date: 2026-10-10 12:00:00 +0900
categories: [Statistics, Time Series]
tags: [ARMA, variance, stationarity, autocovariance]
description: "ARMA(1,1) 모형의 분산을 강의노트 연립방정식 방식과 공분산 직접 전개 방식 두 가지로 유도하고, 교차항과 검산 포인트를 그래프로 정리합니다."
math: true
---

ARMA(1,1)의 분산을 두 가지 방법으로 유도한다. 각 방법을 **기본 버전**(평균 0, $Y_t$)과 **응용 버전**(평균 3, $X_t-3$)으로 나눠서 푼다.

<div class="tldr-card">
  <div class="tldr-title">📌 두 가지 풀이 트랙 한눈에 보기</div>
  <ul>
    <li><strong>Track 1 (강의노트 방식)</strong>: 모형에 $Y_t$, $Y_{t-1}$을 곱해 기댓값을 취한 뒤 $(\gamma_0, \gamma_1)$을 연립 → <em>ACF까지 한 번에 연결!</em></li>
    <li><strong>Track 2 (공분산 전개 방식)</strong>: 우변 세 덩어리($\phi Y_{t-1}, e_t, -\theta e_{t-1}$)의 분산·공분산을 바로 전개 → <em>검산에 최강!</em></li>
    <li><strong>핵심 공식</strong>: $\mathrm{Var}(Y_t) = \dfrac{1-2\phi\theta+\theta^2}{1-\phi^2}\,\sigma_e^2$ (평균이 3이어도 분산 공식은 완전히 동일!)</li>
  </ul>
</div>

---

## 0. 모형과 정상성

### 기본 버전

$$
Y_t = \phi Y_{t-1} + e_t - \theta e_{t-1}, \qquad e_t \sim \text{w.n.}(0, \sigma_e^2)
$$

### 응용 버전

$$
X_t - 3 = \phi (X_{t-1} - 3) + e_t - \theta e_{t-1}
$$

### 인과적 정상해와 가역성

여기서는 현재와 과거의 백색잡음으로 표현되는 해를 다룬다. 공통인수를 약분한 뒤 AR 다항식의 근이 단위원 밖에 있으면 이런 정상해가 존재한다. 아래 계산에서는 $$\lvert\phi\rvert<1$$을 가정한다. $$\phi=0$$이면 순수 MA 모형이다.

MA 항을 $$-\theta e_{t-1}$$로 쓰므로 공통인수가 없을 때 가역성 조건은 $$\lvert\theta\rvert<1$$이다. 분산을 구할 때는 가역성이 필요 없다. MA 항에 더하기 부호를 쓰는 교재와 비교할 때는 $$\theta$$의 부호를 바꿔 읽으면 된다.

### 평균

정상이므로 평균이 시점에 무관한 상수이다.

- 기본: $E Y_t = \mu$ 로 두면 $\mu = \phi\mu$, $\phi \ne 1$ 이므로 $\mu = 0$. 따라서 $\mathrm{Var}(Y_t) = E Y_t^2$.
- 응용: $E X_t = m$ 으로 두면 $m-3 = \phi(m-3)$, $\phi\ne1$ 이므로 $m = 3$. 따라서 $\mathrm{Var}(X_t) = E(X_t-3)^2$.

<div class="hand-note tip">
  <div class="hand-note-title">✏️ 왜 평균이 3이어도 분산은 똑같을까?</div>
  <p>$Y_t := X_t - 3$으로 치환해 보면 응용 버전의 식이 기본 버전과 <strong>글자 하나 틀리지 않고 똑같습니다</strong>. 데이터를 통째로 위로 3칸 들어 올려도(평행이동) 흔들림의 폭(분산)은 전혀 변하지 않기 때문이죠!</p>
</div>

### 공통으로 쓰는 사실

$\gamma_k=\mathrm{Cov}(Y_t,Y_{t-k})$로 둔다. 인과적 표현 $Y_t=e_t+(\phi-\theta)e_{t-1}+\cdots$에서 $Y_{t-1}$은 과거 충격만 포함한다. 백색잡음은 서로 다른 시점에서 무상관이므로 다음 두 식을 얻는다. 평균을 뺀 $X_t-3$에도 똑같이 적용된다.

- $E(e_t Y_{t-1}) = 0$ (오늘 충격 $e_t$는 어제 값 $Y_{t-1}$과 무상관)
- $E(e_{t-1} Y_{t-1}) = \sigma_e^2$ ($Y_{t-1}$ 안에 $e_{t-1}$이 계수 $1$로 들어 있음)

---

## Track 1. 강의노트 방식 (곱해서 기댓값)

### 1-A. 기본 버전: $Y_t$

**Step 1. 필요한 기댓값**

$$
E(e_t Y_t) = E\big[e_t(\phi Y_{t-1} + e_t - \theta e_{t-1})\big] = \sigma_e^2
$$

$$
E(e_{t-1} Y_t) = E\big[e_{t-1}(\phi Y_{t-1} + e_t - \theta e_{t-1})\big] = (\phi-\theta)\sigma_e^2
$$

**Step 2. $$Y_t$$를 곱한다**

$$
Y_t^2 = \phi Y_{t-1}Y_t + e_t Y_t - \theta e_{t-1} Y_t
$$

$$
\gamma_0 = \phi\,\gamma_1 + \sigma_e^2 - \theta(\phi-\theta)\sigma_e^2 \tag{1}
$$

**Step 3. $$Y_{t-1}$$을 곱한다**

$$
Y_t Y_{t-1} = \phi Y_{t-1}^2 + e_t Y_{t-1} - \theta e_{t-1} Y_{t-1}
$$

$$
\gamma_1 = \phi\,\gamma_0 + 0 - \theta\sigma_e^2 \tag{2}
$$

> AR(1)은 $$-\theta e_{t-1}$$ 항이 없어 $$\gamma_1=\phi\gamma_0$$ 로 끝난다.
> ARMA(1,1)은 $$e_{t-1}$$이 $$Y_{t-1}$$ 안에 있어 $$-\theta\sigma_e^2$$ 가 남는다.

**Step 4. 연립**

(2)를 (1)에 대입한다.

$$
\gamma_0 = \phi(\phi\gamma_0 - \theta\sigma_e^2) + \big(1-\theta(\phi-\theta)\big)\sigma_e^2
= \phi^2\gamma_0 + (1-2\phi\theta+\theta^2)\sigma_e^2
$$

$$
\boxed{\;\mathrm{Var}(Y_t) = \frac{1-2\phi\theta+\theta^2}{1-\phi^2}\,\sigma_e^2\;}
$$

**부산물: 1차 자기상관.** (2)에 $$\gamma_0$$를 넣으면

$$
\gamma_1 = \frac{(\phi-\theta)(1-\phi\theta)}{1-\phi^2}\sigma_e^2, \qquad
\rho_1 = \frac{(\phi-\theta)(1-\phi\theta)}{1-2\phi\theta+\theta^2}
$$

시차가 2 이상이면 두 오차항 모두 $$Y_{t-k}$$와 무상관이다. 따라서 $$\gamma_k=\phi\gamma_{k-1}$$이고, $$\rho_k=\phi^{k-1}\rho_1$$이다. [ACF와 PACF]({% post_url 2026-07-09-acf-pacf %})에서 본 감쇠 패턴을 식으로 확인할 수 있다.

### 1-B. 응용 버전: $X_t - 3$

표기를 간단히 하기 위해 $$\gamma_0 = \mathrm{Var}(X_t)$$, $$\gamma_1 = \mathrm{Cov}(X_t, X_{t-1})$$ 로 둔다. 평균을 빼도 분산과 공분산은 변하지 않는다.

**Step 1. 필요한 기댓값**

$$
E\big[e_t (X_t-3)\big] = E\Big[e_t\big(\phi(X_{t-1}-3) + e_t - \theta e_{t-1}\big)\Big] = \sigma_e^2
$$

$$
E\big[e_{t-1} (X_t-3)\big] = \phi\sigma_e^2 - \theta\sigma_e^2 = (\phi-\theta)\sigma_e^2
$$

**Step 2. $$(X_t-3)$$를 곱한다**

$$
(X_t-3)^2 = \phi (X_{t-1}-3)(X_t-3) + e_t (X_t-3) - \theta e_{t-1}(X_t-3)
$$

$$
\gamma_0 = \phi\,\gamma_1 + \sigma_e^2 - \theta(\phi-\theta)\sigma_e^2 \tag{1'}
$$

**Step 3. $$(X_{t-1}-3)$$를 곱한다**

$$
(X_t-3)(X_{t-1}-3) = \phi (X_{t-1}-3)^2 + e_t (X_{t-1}-3) - \theta e_{t-1}(X_{t-1}-3)
$$

$$
\gamma_1 = \phi\,\gamma_0 - \theta\sigma_e^2 \tag{2'}
$$

**Step 4. 연립**

$$
\boxed{\;\mathrm{Var}(X_t) = \frac{1-2\phi\theta+\theta^2}{1-\phi^2}\,\sigma_e^2\;}
$$

기본 버전과 식 (1)(2)가 동일하다. 평균 3은 결과에 나타나지 않는다.

---

## Track 2. 공분산 전개 방식

{::nomarkdown}
<figure class="sketch-figure">
{% include sketches/arma11-shock-map.svg %}
<figcaption>그림 1. 우변의 세 덩어리(A, B, C) 중 오직 A와 C만이 과거 충격 e(t-1)을 공유해 교차항 -2φθσ²를 만든다.</figcaption>
</figure>
{:/nomarkdown}

### 2-A. 기본 버전: $Y_t$

**Step 1. 우변을 세 덩어리로 나눈다**

$$
A = \phi Y_{t-1}, \qquad B = e_t, \qquad C = -\theta e_{t-1}
$$

$$
\gamma_0 = \mathrm{Var}(A)+\mathrm{Var}(B)+\mathrm{Var}(C)+2\mathrm{Cov}(A,B)+2\mathrm{Cov}(A,C)+2\mathrm{Cov}(B,C)
$$

**Step 2. 분산 항**

- $\mathrm{Var}(A) = \phi^2\gamma_0$ (정상성)
- $\mathrm{Var}(B) = \sigma_e^2$
- $\mathrm{Var}(C) = (-\theta)^2\sigma_e^2 = +\theta^2\sigma_e^2$ (부호와 무관하게 제곱이라 더해진다)

**Step 3. 공분산 항**

- $\mathrm{Cov}(A,B) = \phi\,\mathrm{Cov}(Y_{t-1}, e_t) = 0$
- $\mathrm{Cov}(B,C) = -\theta\,\mathrm{Cov}(e_t, e_{t-1}) = 0$
- $\mathrm{Cov}(A,C) = -\phi\theta\,\mathrm{Cov}(Y_{t-1}, e_{t-1}) = -\phi\theta\,\sigma_e^2$

마지막 항이 ARMA(1,1)만의 항이다.

**Step 4. 합치기**

$$
\gamma_0 = \phi^2\gamma_0 + \sigma_e^2 + \theta^2\sigma_e^2 - 2\phi\theta\sigma_e^2
$$

$$
(1-\phi^2)\gamma_0 = (1-2\phi\theta+\theta^2)\sigma_e^2
$$

$$
\boxed{\;\mathrm{Var}(Y_t) = \frac{1-2\phi\theta+\theta^2}{1-\phi^2}\,\sigma_e^2\;}
$$

### 2-B. 응용 버전: $X_t - 3$

분산은 상수를 빼도 변하지 않으므로 $$\mathrm{Var}(X_t) = \mathrm{Var}(X_t - 3)$$ 이다. 따라서

$$
\mathrm{Var}(X_t) = \mathrm{Var}\big(\phi(X_{t-1}-3) + e_t - \theta e_{t-1}\big)
$$

**Step 1. 세 덩어리**

$$
A = \phi(X_{t-1}-3), \qquad B = e_t, \qquad C = -\theta e_{t-1}
$$

**Step 2. 분산 항**

$$
\mathrm{Var}(A) = \phi^2\gamma_0, \qquad \mathrm{Var}(B) = \sigma_e^2, \qquad \mathrm{Var}(C) = \theta^2\sigma_e^2
$$

**Step 3. 공분산 항**

$$X_{t-1}-3$$ 안에 $$e_{t-1}$$이 계수 1로 들어 있으므로

$$
\mathrm{Cov}(A,B)=0, \qquad \mathrm{Cov}(B,C)=0, \qquad
\mathrm{Cov}(A,C) = -\phi\theta\,\mathrm{Cov}(X_{t-1}-3,\ e_{t-1}) = -\phi\theta\sigma_e^2
$$

**Step 4. 합치기**

$$
\boxed{\;\mathrm{Var}(X_t) = \frac{1-2\phi\theta+\theta^2}{1-\phi^2}\,\sigma_e^2\;}
$$

---

## 두 방법 비교

| | Track 1. 강의노트 방식 | Track 2. 공분산 전개 방식 |
|---|---|---|
| 방법 | 모형에 $$Y_t$$, $$Y_{t-1}$$ 곱해 기댓값, 연립 | 세 항의 분산과 공분산 나열 |
| 장점 | 계산이 기계적, $$\gamma_1$$과 ACF까지 이어짐, AR(p)/ARMA(p,q)로 확장 쉬움 | 한 번에 $$\gamma_0$$만 구함, 짧음 |
| 단점 | $$\gamma_0, \gamma_1$$ 연립을 풀어야 함 | 어느 쌍이 상관있는지 직접 판단해야 해서 공분산 항 누락 위험 |
| 추천 | 시험, 일반화 | 검산 |

### 흔한 실수

<div class="hand-note warn">
  <div class="hand-note-title">⚠️ 시험장 부호 함정 2가지!</div>
  <ol>
    <li><strong>제곱 부호 함정</strong>: $-\theta e_{t-1}$의 분산에는 계수가 제곱되므로 반드시 <strong>$+\theta^2\sigma_e^2$</strong>가 들어갑니다.</li>
    <li><strong>교차항 누락 함정</strong>: $\phi Y_{t-1}$과 $-\theta e_{t-1}$은 같은 충격 $e_{t-1}$을 공유하므로 교차항 <strong>$-2\phi\theta\sigma_e^2$</strong>를 절대 빼먹으면 안 됩니다.</li>
  </ol>
</div>

### 검산

{::nomarkdown}
<figure class="sketch-figure">
{% include sketches/arma11-variance-heatmap.svg %}
<figcaption>그림 2. MA 계수 θ와 AR 계수 φ의 조합에 따른 분산 배수 변화. θ = φ가 되면 AR과 MA가 정확히 상쇄되어 분산 배수가 1(백색잡음)이 된다.</figcaption>
</figure>
{:/nomarkdown}

| 경우 | 결과 | 기대값 |
|---|---|---|
| $\theta=0$ (AR(1)) | $\sigma_e^2/(1-\phi^2)$ | AR(1) 분산 ✓ |
| $\phi=0$ (MA(1)) | $(1+\theta^2)\sigma_e^2$ | MA(1) 분산 ✓ |
| $\phi=\theta$ (상쇄) | $\sigma_e^2$ | $Y_t=e_t$ ✓ |

---

## 부록: MA($\infty$) 표현으로 확인

$$\psi_0=1$$, $$\psi_i=\phi^{i-1}(\phi-\theta)$$ ($$i\ge1$$) 이므로

$$
\mathrm{Var}(Y_t) = \sigma_e^2\sum_{i=0}^{\infty}\psi_i^2
= \sigma_e^2\left[1+\frac{(\phi-\theta)^2}{1-\phi^2}\right]
= \sigma_e^2\,\frac{1-2\phi\theta+\theta^2}{1-\phi^2}
$$

두 Track의 결과와 일치한다.
