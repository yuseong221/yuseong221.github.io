---
layout: post
title: "시계열분석 강의노트"
date: 2026-12-16 18:05:00 +0900
categories: [2026년 2학기, 시계열분석]
tags: [시계열분석, ARIMA, GARCH]
math: true
toc: true
description: "1·2장, 4–12장 필기 순서대로 정리했다. 6-1의 SACF·SPACF와 6-2의 단위근 검정을 구분하고 color 모형을 예측까지 이어서 계산한다."
---

<nav class="series-nav" aria-label="2026년 2학기 노트">
  <strong>2026-2학기</strong>
  <a href="{% post_url 2026-12-16-fall-2026 %}">모아보기</a>
  <a href="{% post_url 2026-12-16-growth-models %}">경제성장</a>
  <a href="{% post_url 2026-12-16-probability-to-inference %}">수리통계</a>
  <a href="{% post_url 2026-12-16-linear-algebra-for-statistics %}">통계수학2</a>
  <a href="{% post_url 2026-12-16-r-programming-lab %}">R실습</a>
  <span class="current-ep">시계열</span>
  <a href="{% post_url 2026-12-16-portfolio-risk-and-pricing %}">투자론</a>
  <a href="{% post_url 2026-12-16-gis-spatial-uncertainty %}">GIS</a>
</nav>

<div class="tldr-card">
  <div class="tldr-title">예측까지 가는 순서</div>
  <ul>
    <li>4·5장은 정상모형과 차분, 6-1·6-2는 잠정모형을 고르는 과정이다.</li>
    <li>7장에서 모수를 추정한 뒤 8장에서 잔차를 확인한다. color 자료의 추정값은 9장 예측식에 대입한다.</li>
    <li>10장은 계절성, 11장은 개입 효과, 12장은 조건부분산을 다룬다.</li>
  </ul>
</div>

## 1장. Introduction

시계열은 관측 순서를 유지한다. 시간첨자가 붙은 확률변수의 모임 $$\{X_t\}$$와 실제로 한 번 관측한 경로를 구분했다.

- TSA의 **larain**은 1878년부터 1992년까지 LA의 연간 강수량이다. 시계열 그림에서 유난히 큰 해와 전체 수준을 먼저 봤다.
- **color**는 생산 순서에 따른 색상 측정값이다. 가로축을 직전 배치, 세로축을 현재 배치로 두고 산점도를 그렸다. 이 그림의 한 점은 $$(X_{t-1},X_t)$$다.

원자료를 한 칸씩 밀어 비교하므로 관측값이 $$n$$개이면 시차 1의 쌍은 $$n-1$$개다. 이 두 자료는 6장에서 잠정모형을 고를 때 다시 나온다.

## 2장. Fundamental Concepts

### 확률과정의 평균과 공분산

시점 $$t$$를 하나 고정하고 여러 경로에서 그 시점의 값을 모으면 $$X_t$$의 분포를 생각할 수 있다. 실제로 관측한 한 경로에서 시간축을 따라 구한 평균과 구분한다.

$$
\mu_t=E(X_t),\qquad
\gamma_{t,s}=E[(X_t-\mu_t)(X_s-\mu_s)].
$$

약정상성이 성립하면 평균은 상수이고 유한한 공분산은 시차에만 의존한다. 이때 $$\gamma_k=\operatorname{Cov}(X_t,X_{t-k})$$, $$\rho_k=\gamma_k/\gamma_0$$다. $$\gamma_0$$는 분산이고 $$\rho_0=1$$이다.

### White noise와 random walk

평균 0, 분산 $$\sigma_e^2$$인 백색잡음 $$\{e_t\}$$를 누적한다. $$X_0=0$$으로 시작하면

$$
X_t=X_{t-1}+e_t=\sum_{j=1}^t e_j,\quad
\operatorname{Var}(X_t)=t\sigma_e^2,\quad
\operatorname{Cov}(X_t,X_s)=\min(t,s)\sigma_e^2.
$$

공분산은 두 합에 공통으로 들어 있는 항의 개수로 구한다. 평균이 0으로 일정해도 분산이 시간에 따라 달라지므로 random walk는 약정상 과정이 아니다.

## 4장. Models for Stationary Time Series

### 선형과정과 MA(q)

이 장의 계열은 $$Y_t$$로 쓴다. $$\psi_0=1$$인 선형과정 $$Y_t=\sum_{j=0}^\infty\psi_je_{t-j}$$에서 두 시점에 같은 혁신이 들어가는 항끼리 묶으면

$$
\gamma_k=\sigma_e^2\sum_{j=0}^\infty\psi_j\psi_{j+k},\qquad k\ge0.
$$

강의의 이동평균 모형은 **빼기**로 적는다.

$$
Y_t=e_t-\theta_1e_{t-1}-\cdots-\theta_qe_{t-q}.
$$

따라서 $$\psi_j=-\theta_j$$이고 $$j>q$$에서는 0이다. MA(1)은 $$\gamma_0=(1+\theta^2)\sigma_e^2$$, $$\gamma_1=-\theta\sigma_e^2$$다. $$\theta$$와 $$1/\theta$$를 넣어도 $$\rho_1$$이 같아서 가역성 조건 $$\lvert\theta\rvert<1$$을 쓴다. R의 arima에서 출력하는 ma1은 이 식의 $$-\theta$$다.

<div class="hand-note tip">
  <div class="hand-note-title">MA 계수의 부호</div>
  <p>수업의 MA(1)에서 θ가 0.6이면 한 기 전 혁신의 계수는 −0.6이다. R 출력에서는 <code>ma1 = -0.6</code>으로 읽는다. 두 식에 같은 혁신을 대입하면 부호를 확인하기 쉽다.</p>
</div>

### AR(p)와 특성방정식

$$BY_t=Y_{t-1}$$로 놓는다. $$\Phi(B)Y_t=e_t$$에서 $$\Phi(x)=1-\phi_1x-\cdots-\phi_px^p$$의 근이 모두 단위원 밖에 있으면 과거와 현재의 혁신으로 정상해를 쓸 수 있다.

AR(1)에서는 $$Y_t=\phi Y_{t-1}+e_t$$를 계속 대입한다. $$\lvert\phi\rvert<1$$이면

$$
Y_t=\sum_{j=0}^\infty\phi^je_{t-j},\qquad
\gamma_0=\frac{\sigma_e^2}{1-\phi^2},\qquad \rho_k=\phi^k\quad(k\ge0).
$$

AR(2)는 $$1-\phi_1x-\phi_2x^2=0$$의 근을 확인한다. 정상영역은 $$-1<\phi_2<1$$, $$\phi_1+\phi_2<1$$, $$\phi_2-\phi_1<1$$의 교집합이다. 복소근이 나오면 감쇠하면서 진동하는 ACF가 나타날 수 있다.

### ARMA(1,1)

$$Y_t=\phi Y_{t-1}+e_t-\theta e_{t-1}$$에 $$Y_{t-1}$$을 곱해 평균을 취하면 $$\gamma_1=\phi\gamma_0-\theta\sigma_e^2$$이다. $$e_{t-1}$$이 $$Y_{t-1}$$에도 들어가므로 마지막 항이 남는다.

$$
\rho_1=\frac{(1-\theta\phi)(\phi-\theta)}{1-2\theta\phi+\theta^2},
\qquad \rho_k=\phi\rho_{k-1}\quad(k\ge2).
$$

[ARMA(1,1)의 분산 계산]({% post_url 2026-10-10-arma11-variance %})에서 중간 전개를 볼 수 있다.

## 5장. Models for Nonstationary Time Series

### 차분과 누적

$$\nabla Y_t=(1-B)Y_t=Y_t-Y_{t-1}$$. $$Y_t=Y_{t-1}+\mu+e_t$$이면 $$Y_t=Y_0+t\mu+\sum_{j=1}^te_j$$가 된다. 추세선을 빼면 누적 오차가 남는다. 한 번 차분하면 $$\mu+e_t$$만 남는다.

$$
\Phi(B)(1-B)^dY_t=\Theta(B)e_t
$$

가 상수항을 생략한 ARIMA$$(p,d,q)$$다. 필기의 IMA(2,2)에서는 $$\nabla^2 Y_t=Y_t-2Y_{t-1}+Y_{t-2}$$이고 우변은 $$e_t-\theta_1e_{t-1}-\theta_2e_{t-2}$$다. 이미 백색잡음인 계열을 한 번 더 차분하면 시차 1의 상관이 −0.5인 MA(1)이 된다.

### 5.4 Other Transformations

수준이 올라갈 때 변동 폭도 커지는 양의 자료에는 로그변환을 생각한다. $$\nabla\log Y_t=\log(Y_t/Y_{t-1})$$이므로 전기 대비 비율을 읽게 된다. 분산을 안정시키는 변환과 확률적 추세를 제거하는 차분은 목적이 다르다.

## 6-1. Model Specification

### SACF와 SPACF

관측값에서 구하는 표본자기상관은

$$
r_k=\frac{\sum_{t=k+1}^n(Y_t-\bar Y)(Y_{t-k}-\bar Y)}
{\sum_{t=1}^n(Y_t-\bar Y)^2}.
$$

이론 PACF $$\phi_{kk}$$는 중간 시차의 선형효과를 제거한 뒤 남는 양 끝의 상관이다. $$k$$개 과거값으로 예측하는 식에서 마지막 계수로도 구한다. 강의의 연립방정식을 $$k=2$$에서 풀면

$$
\rho_1=\phi_{21}+\phi_{22}\rho_1,\qquad
\rho_2=\phi_{21}\rho_1+\phi_{22},
\qquad
\phi_{22}=\frac{\rho_2-\rho_1^2}{1-\rho_1^2}.
$$

AR(1)은 $$\rho_2=\rho_1^2$$라서 $$\phi_{22}=0$$이다. 표본에서는 $$\rho_k$$ 대신 $$r_k$$를 넣는다.

| 후보 | 이론 ACF | 이론 PACF |
|---|---|---|
| AR(p) | 감쇠 | p 이후 절단 |
| MA(q) | q 이후 절단 | 감쇠 |
| ARMA(p,q) | 대체로 감쇠 | 대체로 감쇠 |

표본 막대는 이론처럼 정확히 끊기지 않는다. 백색잡음 아래에서 흔히 쓰는 한계선은 대략 $$\pm1.96/\sqrt n$$이다. MA(1)에서 시차 1 이후를 검사할 때는 Bartlett 근사로 표준오차에 $$\sqrt{1+2\rho_1^2}$$가 추가된다. 강의 그림 6.6에서 한계선을 다르게 그린 이유다.

## 6-2. 단위근 검정과 잠정모형 선택

SACF가 천천히 내려가는 계열을 보면 장기기억과 비정상 추세가 구분되지 않을 수 있다. 먼저 $$Y_t=\alpha Y_{t-1}+c+X_t$$에서 $$\alpha=1$$이면 어떤 일이 생기는지 본다. 양변에서 $$Y_{t-1}$$을 빼면 지연 수준항의 계수는 $$a=\alpha-1$$이다.

$$
\nabla Y_t=c+bt+aY_{t-1}+\sum_{j=1}^k b_j\nabla Y_{t-j}+e_t.
$$

ADF의 $$H_0:a=0$$은 단위근이 있다는 뜻이다. 강의에서는 아래 세 회귀식을 구분했다.

1. **none**은 상수와 추세를 모두 뺀다.
2. **drift**는 상수만 포함한다.
3. **trend**는 상수와 선형 시간추세를 함께 넣는다.

원계열의 추세와 차분한 계열의 평균을 확인하고 모형에 맞는 임계값을 읽는다. k는 추가한 차분 지연항 수다. 회귀 잔차에 자기상관이 남는지 확인하면서 조정한다. 일반 회귀표의 t검정 p값을 단위근 검정의 p값으로 읽지 않도록 주의한다.

**6.6 실제 자료**에서는 larain과 color의 시계열 그림, SACF, SPACF를 다시 봤다. color는 첫 시차의 표본상관이 커서 AR(1)과 MA(1)을 후보에 올렸다. [ACF와 PACF 별도 정리]({% post_url 2026-07-09-acf-pacf %})도 연결해 둔다.

## 7장. Parameter Estimation

평균이 $$\mu$$인 AR(1)에서 세 추정 방식을 비교했다.

- **적률법**은 $$\rho_1=\phi$$에 표본값을 대입해 $$\hat\phi=r_1$$을 얻는다.
- **조건부 최소제곱법**은 첫 관측값을 주어진 값으로 놓고 2기부터 한 기 예측오차를 제곱해 더한다.
- **정규 최대우도법**에서 정확우도는 $$f(Y_1)\prod_{t=2}^n f(Y_t\mid Y_{t-1})$$다. 정상일 때 $$Y_1\sim N(\mu,\sigma_e^2/(1-\phi^2))$$라서 첫 항에도 모수가 들어간다.

평균을 $$\bar Y$$로 대체한 최소제곱 추정량은

$$
\hat\phi^{LSE}=
\frac{\sum_{t=2}^n(Y_t-\bar Y)(Y_{t-1}-\bar Y)}
{\sum_{t=2}^n(Y_{t-1}-\bar Y)^2}.
$$

6-1의 $$r_1$$과 분자가 같다. 분모에서 마지막 관측값의 제곱편차가 빠져 있어 유한표본에서는 두 값이 다를 수 있다.

## 8장. Model Diagnostics

잔차 그림에서 평균이 0 근처인지, 시간에 따라 폭이 달라지는지 본다. 이어 잔차의 SACF·SPACF, Ljung–Box 검정, 정규 Q–Q plot 순으로 살폈다.

$$
Q=n(n+2)\sum_{k=1}^m\frac{r_k^2(\hat e)}{n-k}.
$$

비계절 ARMA에서 평균모형의 AR·MA 계수 $$p+q$$개를 추정했다면 흔히 자유도 $$m-p-q$$인 카이제곱 근사를 쓴다. 큰 p값이 잔차의 독립성 전체를 보장하지는 않는다.

강의안의 **color 최종모형**은 $$(1-\phi B)(Y_t-\mu)=e_t$$다. 출력값은 $$\hat\phi=0.5705,\ \hat\mu=74.33,\ \hat\sigma_e^2=24.83$$이다. R 출력의 intercept는 이 식의 평균 $$\mu$$이고, $$Y_t$$만 왼쪽에 남긴 식의 상수는 $$(1-\phi)\mu$$다. oil.price 예제에서는 로그변환 전후 표준화잔차의 폭을 비교했다.

## 9장. Forecasting

$$Y_n(\ell)$$은 $$Y_1,\ldots,Y_n$$을 관측했을 때의 $$Y_{n+\ell}$$을 나타내고, 예측값은 $$\hat Y_n(\ell)$$로 구분한다. AR(1)에서 한 기씩 조건부기댓값을 취하면

$$
\hat Y_n(\ell)=\mu+\phi^\ell(Y_n-\mu),\qquad
\operatorname{Var}[Y_{n+\ell}-\hat Y_n(\ell)]
=\sigma_e^2\sum_{j=0}^{\ell-1}\phi^{2j}.
$$

8장의 반올림된 추정값으로 마지막 값이 평균보다 5 높다고 가정해 계산해 보자.

~~~r
phi <- 0.5705
mu <- 74.33
sigma2 <- 24.83
Yn <- mu + 5
ell <- 1:5
pred <- mu + phi^ell*(Yn - mu)
se <- sqrt(sigma2*(1-phi^(2*ell))/(1-phi^2))
round(cbind(ell, pred, lower = pred-1.96*se, upper = pred+1.96*se), 2)
~~~

한 기 예측은 77.18이고, 정규 혁신을 가정하고 모수 추정의 불확실성을 생략한 95% 예측구간은 약 67.42에서 86.95까지다.

상수항이 $$\theta$$인 random walk라면 중심은 $$Y_n+\ell\theta$$이고 오차분산은 $$\ell\sigma_e^2$$다. 아래는 두 식을 비교하기 위해 마지막 값을 5, 혁신분산을 1로 맞추고 AR의 평균과 random walk의 상수항을 0으로 둔 별도 계산이다.

![자기회귀계수 0.8인 과정과 무작위보행의 시점별 예측구간](/assets/img/fall-2026/forecast.png)

## 10장. Seasonal Models

계절주기 $$s$$만큼 떨어진 항을 묶는다. 계절 MA(1)이면 $$X_t=\mu+e_t-\Theta_1e_{t-s}$$다. 월별 자료의 시차 12에 상관이 생긴다. 계절차분은 $$(1-B^s)X_t$$다.

강의 22쪽의 ARMA$$(1,0)(1,0)_{12}$$ 예제를 전개한다.

$$
(1-0.4B)(1-0.8B^{12})(X_t-100)=e_t.
$$

$$Y_t=X_t-100$$으로 잠시 놓으면 $$Y_t=0.4Y_{t-1}+0.8Y_{t-12}-0.32Y_{t-13}+e_t$$다. 시차 13의 계수는 따로 추정하지 않는다. 두 다항식을 곱할 때 생기는 항이며 우변으로 옮기면서 부호가 바뀐다.

## 11장. Time Series Regression Models

**11.1 Intervention Analysis**  사건이 발생한 시점을 $$T$$로 둔다. 펄스 $$P_t^{(T)}$$는 그 시점만 1, 계단 $$S_t^{(T)}$$는 그때부터 계속 1이다. $$P_t^{(T)}=(1-B)S_t^{(T)}$$가 성립한다.

airmiles 예제에서는 로그 계열의 잡음 모형에 다음과 같은 개입항을 더했다.

$$
\omega_0P_t^{(T)}+\frac{\omega_1}{1-\delta B}P_t^{(T)}.
$$

사건 당일의 효과는 $$\omega_0+\omega_1$$이고 다음 기부터 $$\omega_1\delta,\omega_1\delta^2,\ldots$$로 남는다. 출력의 두 계수 −0.1298과 −0.2419를 더하면 첫 효과는 약 −0.372다. 로그 단위여서 원자료의 변화율은 $$e^{-0.372}-1$$, 약 −31%다.

## 12장. Time Series Models of Heteroscedasticity

여기서는 $$X_t=\sigma_te_t$$, $$\{e_t\}\sim iid(0,1)$$로 둔다. $$\sigma_t$$가 직전까지의 정보 $$\mathcal F_{t-1}$$로 결정되면 조건부평균은 0이고 조건부분산은 $$\sigma_t^2$$이다.

강의의 GARCH$$(p,q)$$에서 p는 과거 제곱 관측값의 개수, q는 과거 조건부분산의 개수다.

$$
\sigma_t^2=\omega+\sum_{i=1}^p\alpha_iX_{t-i}^2+
\sum_{j=1}^q\beta_j\sigma_{t-j}^2.
$$

$$q=0$$이면 ARCH$$(p)$$다. $$\omega>0$$이고 계수들이 비음수일 때 $$\sum_i\alpha_i+\sum_j\beta_j<1$$이면 정상해에서 유한한 무조건부분산을 얻는다. GARCH(1,1)의 경우 양변의 기댓값을 취하고 $$E(X_t^2)=E(\sigma_t^2)$$를 써서 $$\omega/(1-\alpha_1-\beta_1)$$을 얻는다.

회귀모형을 다룬 필기처럼 추세회귀의 오차에 이 모형을 붙이면 $$X_t=\beta_0+\beta_1t+e_t$$, $$e_t=\sigma_t\eta_t$$다. 앞 식의 표준화 혁신 역할을 여기서는 $$\eta_t$$가 맡는다. 평균을 적합한 뒤에는 잔차뿐 아니라 제곱잔차의 자기상관도 확인한다.

[2026년 2학기 공부 노트 모아보기]({% post_url 2026-12-16-fall-2026 %})
