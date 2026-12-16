---
layout: post
title: "수리통계학 강의노트"
date: 2026-12-16 18:02:00 +0900
categories: [2026년 2학기, 수리통계학]
tags: [확률분포, 변수변환, 통계적추론]
math: true
toc: true
description: "1-1 확률공간과 확률변수부터 4-2 가설검정까지, 수리통계학 I 강의자료 9개 순서로 정리했다."
---

<nav class="series-nav" aria-label="2026년 2학기 노트">
  <strong>2026-2학기</strong>
  <a href="{% post_url 2026-12-16-fall-2026 %}">모아보기</a>
  <a href="{% post_url 2026-12-16-growth-models %}">경제성장</a>
  <span class="current-ep">수리통계</span>
  <a href="{% post_url 2026-12-16-linear-algebra-for-statistics %}">통계수학2</a>
  <a href="{% post_url 2026-12-16-r-programming-lab %}">R실습</a>
  <a href="{% post_url 2026-12-16-time-series-models %}">시계열</a>
  <a href="{% post_url 2026-12-16-portfolio-risk-and-pricing %}">투자론</a>
  <a href="{% post_url 2026-12-16-gis-spatial-uncertainty %}">GIS</a>
</nav>

<div class="tldr-card">
  <div class="tldr-title">확률변수와 모수</div>
  <ul>
    <li>1-1에서는 결과, 사건, 확률변수를 구별한다. 1-2에서는 확률변수의 분포로 평균과 분산을 구한다.</li>
    <li>2-1의 야코비안은 역변환에서 구한다. 변환한 부등식까지 적어야 밀도의 범위가 정해진다.</li>
    <li>3-1 감마분포의 β는 척도이고, 4-2의 β(θ)는 검정력함수다.</li>
  </ul>
</div>

## 1-1. Probability and Distribution, Part 1

### 1.1–1.3 실험, 집합, 확률공간

실험에서 가능한 결과 하나를 $$c$$, 가능한 결과 전체를 $$\mathcal C$$로 썼다. 사건 $$C$$는 $$\mathcal C$$의 부분집합이다. 확률을 줄 수 있는 사건을 모은 $$\mathcal B$$는 여집합과 가산합집합에 대해 닫혀 있는 σ-field다.

확률공간은 $$(\mathcal C,\mathcal B,P)$$. $$P$$의 입력은 사건이다. $$P(C)\ge 0$$, $$P(\mathcal C)=1$$이고 서로소인 $$C_1,C_2,\ldots$$에 대해 가산가법성이 성립한다.

$$
P\left(\bigcup_{i=1}^\infty C_i\right)=\sum_{i=1}^\infty P(C_i).
$$

서로소 조건을 빼면 등호가 깨질 수 있다. 두 사건일 때는 두 번 센 교집합을 한 번 뺀다. $$C_n\uparrow C$$이면 $$C_1,C_2-C_1,\ldots$$로 쪼개서 $$P(C_n)\to P(C)$$도 보일 수 있다.

### 1.4 조건부확률과 독립

$$P(C_2)>0$$일 때 $$P(C_1\mid C_2)=P(C_1\cap C_2)/P(C_2)$$. 분할 $$C_1,\ldots,C_k$$를 먼저 잡아 놓으면 베이즈 정리 분모가 어디서 나오는지 보인다.

$$
P(C_i\mid C)=\frac{P(C\mid C_i)P(C_i)}
{\sum_{j=1}^k P(C\mid C_j)P(C_j)}.
$$

쌍별 독립과 상호 독립은 구분한다. 공정한 동전을 독립적으로 두 번 던져 첫째가 앞면, 둘째가 앞면, 두 면이 같다는 사건 세 개를 잡으면 어느 두 사건의 교집합 확률도 1/4이다. 세 사건의 교집합은 HH 하나라서 1/4이고, 세 확률을 곱한 1/8과 다르다.

### 1.5 Random Variables

$$X$$는 결과 $$c$$에 실수를 대응시키는 함수다. $$B\in\mathcal B_0$$에 대해 역상 $$X^{-1}(B)$$가 $$\mathcal B$$에 속해야 $$P_X(B)=P(\{c:X(c)\in B\})$$를 정의할 수 있다.

두 동전에서 앞면 수를 세면 $$\mathcal C=\{HH,HT,TH,TT\}$$이고 $$X$$의 값의 범위는 $$\mathcal D=\{0,1,2\}$$다. $$F_X(x)=P(X\le x)$$는 오른쪽에서 연속이고 점프 크기 $$F_X(x)-F_X(x-)$$가 그 점의 확률이다.

## 1-2. Probability and Distribution, Part 2

### 1.6–1.7 이산형과 연속형의 변수변환

이산형에서는 $$p_X(x)=P(X=x)$$. $$Y=u(X)$$이면 같은 $$y$$로 가는 $$x$$를 전부 모아 확률을 더한다. 연속형에서 일대일 변환의 역함수를 $$x=w(y)$$라 쓰면

$$
f_Y(y)=f_X(w(y))\left|w'(y)\right|.
$$

예를 들어 $$Y=X^2$$이고 $$X$$가 양수와 음수를 모두 가질 수 있다면 처음부터 CDF를 쓴다. $$y>0$$에서

$$
F_Y(y)=F_X(\sqrt y)-F_X(-\sqrt y),\quad
f_Y(y)=\frac{f_X(\sqrt y)+f_X(-\sqrt y)}{2\sqrt y}.
$$

음의 가지를 빼먹으면 대칭분포에서는 밀도의 절반이 사라진다.

### 1.8–1.10 기댓값, 적률, 부등식

$$Y=g(X)$$의 분포를 따로 구하지 않아도 연속형이면 $$E[g(X)]=\int g(x)f_X(x)\,dx$$다. 이산형에서는 적분을 합으로 바꾼다. $$\mu=E(X)$$, $$\sigma^2=E(X^2)-\mu^2$$.

- 원점에 대한 $$r$$차 적률은 $$E(X^r)$$, 중심적률은 $$E[(X-\mu)^r]$$이다.
- $$M_X(t)=E(e^{tX})$$가 0의 열린 근방에서 유한하면 $$M_X^{(r)}(0)=E(X^r)$$다. 누율생성함수 $$\psi_X(t)=\log M_X(t)$$는 0에서 한 번 미분하면 평균, 두 번 미분하면 분산이 나온다.
- $$X\ge0$$이면 $$P(X\ge a)\le E(X)/a$$다. 여기에 $$(X-\mu)^2$$와 $$a=k^2\sigma^2>0$$을 대입하면 체비쇼프 부등식 $$P(\lvert X-\mu\rvert\ge k\sigma)\le1/k^2$$이 된다.
- 볼록함수 $$g$$에 대해 $$g(E(X))\le E[g(X)]$$. 로그는 오목하므로 양수인 $$X$$에서 부등호가 반대다.

## 2-1. Multivariate Distributions, Part 1

### 2.1 결합분포와 주변분포

$$F_{X_1,X_2}(x_1,x_2)=P(X_1\le x_1,X_2\le x_2)$$. 결합밀도에서 $$X_1$$의 주변밀도를 구할 때 적분하는 변수는 $$x_2$$다. 특히 지지집합이 삼각형이면 적분한계도 같이 움직인다.

$$
f_{X_1,X_2}(x_1,x_2)=2I(0<x_1<x_2<1)
\quad\Rightarrow\quad
f_{X_1}(x_1)=\int_{x_1}^1 2\,dx_2=2(1-x_1)
$$

마지막 식은 $$0<x_1<1$$에서 성립한다. 같은 방식으로 $$f_{X_2}(x_2)=2x_2$$다.

### 2.2 이변량 변수변환

강의 예제 2.2.4에서 $$Y_1=(X_1-X_2)/2,\ Y_2=X_2$$로 바꿨다. 역변환 $$x_i=w_i(y_1,y_2)$$를 먼저 구한다.

$$
x_1=2y_1+y_2,\quad x_2=y_2,\quad
J=\det\begin{pmatrix}2&1\\0&1\end{pmatrix}=2.
$$

원래 밀도가 양의 사분면에서 $$e^{-(x_1+x_2)/2}/4$$이므로 새 밀도는 $$e^{-(y_1+y_2)}/2$$다. 여기까지 계산하고 끝내기 쉽다. 원래 부등식을 대입하면 새 영역은 $$\mathcal T=\{y_2>0,\ y_1>-y_2/2\}$$. 차이를 취했으므로 $$Y_1$$은 음수도 된다.

### 2.3 조건부분포와 조건부기댓값

주변밀도가 양수인 곳에서 $$f_{X_2\mid X_1}(x_2\mid x_1)=f_{X_1,X_2}(x_1,x_2)/f_{X_1}(x_1)$$. 2.1의 삼각형 예제에 쓰면 $$X_2\mid X_1=x_1$$은 $$(x_1,1)$$의 균등분포다. 따라서 $$E(X_2\mid X_1)=(1+X_1)/2$$이고 다시 기댓값을 취하면 $$E(X_2)=2/3$$이다.

$$
\operatorname{Var}(X_2)=E[\operatorname{Var}(X_2\mid X_1)]
+\operatorname{Var}[E(X_2\mid X_1)].
$$

첫 항은 $$X_1$$을 고정한 안에서의 변동, 둘째 항은 고정한 값에 따라 조건부평균이 달라지는 정도다.

<div class="hand-note formula">
  <div class="hand-note-title">전체분산을 쪼개는 순서</div>
  <p>예를 들어 반별 시험 점수라면 먼저 각 반 안에서의 분산을 학생 수에 비례해 평균 낸다. 여기에 각 학생을 자기 반 평균으로 대체했을 때의 분산을 더한다. 반마다 학생 수가 다를 때 단순히 반별 분산을 더해 반 수로 나누면 안 된다.</p>
</div>

## 2-2. Correlation and Independence

**2.4**  $$\operatorname{Cov}(X,Y)=E(XY)-\mu_X\mu_Y$$를 $$\sigma_X\sigma_Y$$로 나누면 상관계수 $$\rho$$다. 두 표준편차가 양수이고 유한할 때 $$-1\le\rho\le1$$이며 등호는 두 변수 사이에 정확한 일차관계가 있을 때 성립한다.

**2.5**  독립이면 결합분포가 주변분포의 곱으로 분해된다. 적률이 존재하면 $$E(XY)=E(X)E(Y)$$도 따라온다. 역은 성립하지 않는다. $$X$$가 $$(-1,1)$$에서 균등하고 $$Y=X^2$$이면 $$E(X^3)=E(X)=0$$이라 공분산은 0이지만 $$X$$를 알면 $$Y$$가 정해진다.

## 2-3. 여러 확률변수로 확장

**2.6–2.7**  $$\mathbf X=(X_1,\ldots,X_n)^\top$$으로 묶는다. 일대일 변환에서는 $$n\times n$$ 역변환 미분행렬의 행렬식 절댓값을 곱한다. 예를 들어 $$Y_i=X_1+\cdots+X_i$$이면 역변환은 $$X_i=Y_i-Y_{i-1}$$이고 $$Y_0=0$$이다. 삼각행렬의 대각원소가 모두 1이라 $$J=1$$이다. 양의 대기시간을 더했다면 $$0<y_1<\cdots<y_n$$도 함께 남는다.

**2.8**  $$Y=\sum_i a_iX_i$$이면

$$
E(Y)=\sum_i a_i\mu_i,\qquad
\operatorname{Var}(Y)=\sum_i a_i^2\sigma_i^2+
2\sum_{i<j}a_i a_j\operatorname{Cov}(X_i,X_j).
$$

독립이고 적률생성함수가 존재하면 $$M_Y(t)=\prod_i M_{X_i}(a_it)$$. 다음 장에서 독립인 이항변수나 감마변수의 합을 구할 때 이 식을 쓴다.

## 3-1. Some Special Distributions, Part 1

### 3.0–3.2 균등분포와 베르누이 시행, 포아송분포

균등분포는 지지집합에서 질량 또는 밀도가 일정하다. 베르누이 시행에서는 $$q=1-p$$로 놓고 **무엇을 세는지** 먼저 적는다.

| 확률변수 | 분포 | 평균 |
|---|---|---|
| 독립인 시행 $$n$$번 중 성공 횟수 | $$\mathrm{Bin}(n,p)$$ | $$np$$ |
| 첫 성공 전 실패 횟수 $$W$$ | $$\mathrm{Geometric}(p)$$ | $$q/p$$ |
| $$r$$번째 성공 전 실패 횟수 $$Y$$ | $$\mathrm{NB}(r,p)$$ | $$rq/p$$ |
| 일정 구간의 발생 건수 | $$\mathrm{Poisson}(\lambda)$$ | $$\lambda$$ |

여기서는 $$P(W=w)=pq^w$$이고 $$w=0,1,\ldots$$다. 시행 횟수가 필요하면 $$W+1$$로 바꾼다. 음이항변수는 독립인 $$W_1+\cdots+W_r$$로 쓸 수 있다. 복원 없이 유한모집단에서 뽑으면 초기하분포를, 한 시행의 범주가 여러 개면 다항분포를 쓴다.

$$n\to\infty,\ np_n\to\lambda$$일 때 이항분포의 적률생성함수 $$[1+p_n(e^t-1)]^n$$은 포아송분포의 $$\exp\{\lambda(e^t-1)\}$$로 수렴한다.

### 3.3 Gamma, Chi-square, Beta

강의의 $$\mathrm{Gamma}(\alpha,\beta)$$에서 **$$\beta$$는 척도**다.

$$
f(x\mid\alpha,\beta)=\frac{x^{\alpha-1}e^{-x/\beta}}{\Gamma(\alpha)\beta^\alpha}I(x>0),
\quad E(X)=\alpha\beta,\quad\operatorname{Var}(X)=\alpha\beta^2.
$$

$$\mathrm{Exp}(\beta)=\mathrm{Gamma}(1,\beta)$$, $$\chi^2(r)=\mathrm{Gamma}(r/2,2)$$. R에서는 지수분포에 rate를 넣을 때 $$1/\beta$$를 쓴다.

$$X_1\sim\mathrm{Gamma}(\alpha,\tau)$$, $$X_2\sim\mathrm{Gamma}(\beta,\tau)$$가 독립이면 $$X_1/(X_1+X_2)\sim\mathrm{Beta}(\alpha,\beta)$$. 이 식에서는 공통 척도가 $$\tau$$이고 $$\beta$$는 두 번째 모양모수다.

두 대기시간이 같은 척도의 독립 지수변수라면 비율은 $$\mathrm{Beta}(1,1)$$이다. 합과 비율로 변환하면 야코비안 절댓값이 합과 같고, 결합밀도는 합의 감마밀도와 비율의 균등밀도의 곱으로 나뉜다. 합이 10분일 때 첫 대기시간이 8분을 넘길 조건부확률은 2/10이다.

![두 대기시간의 합이 10분일 때 첫 대기시간의 조건부밀도](/assets/img/fall-2026/wait.png)

## 3-2. Some Special Distributions, Part 2

**3.4**  $$X\sim N(\mu,\sigma^2)$$이면 $$Z=(X-\mu)/\sigma\sim N(0,1)$$이고 $$M_X(t)=\exp(\mu t+\sigma^2t^2/2)$$이다.

**3.5**  다변량 정규벡터를 $$\mathbf X_1,\mathbf X_2$$로 나눠 평균과 공분산도 같은 위치에서 분할한다. $$\Sigma_{22}$$가 가역일 때 조건부 정규분포의 평균과 분산은

$$
\begin{aligned}
E(\mathbf X_1\mid\mathbf X_2=\mathbf x_2)
&=\boldsymbol\mu_1+\Sigma_{12}\Sigma_{22}^{-1}(\mathbf x_2-\boldsymbol\mu_2),\\
\operatorname{Var}(\mathbf X_1\mid\mathbf X_2)
&=\Sigma_{11}-\Sigma_{12}\Sigma_{22}^{-1}\Sigma_{21}.
\end{aligned}
$$

결합정규일 때는 $$\Sigma_{12}=0$$이면 독립이다. 2-2의 반례와 비교할 부분이다.

**3.6**  독립인 $$Z\sim N(0,1), U\sim\chi^2(r), V\sim\chi^2(s)$$에서 $$Z/\sqrt{U/r}\sim t_r$$, $$(U/r)/(V/s)\sim F_{r,s}$$를 얻는다. 정규표본에서는 $$\bar X$$와 $$S^2$$가 독립이고 $$(n-1)S^2/\sigma^2\sim\chi^2(n-1)$$이므로

$$
T=\frac{\bar X-\mu}{S/\sqrt n}\sim t_{n-1}.
$$

## 4-1. Sampling, Confidence Intervals, Order Statistics

**4.1**  표본만의 함수를 통계량이라 한다. 독립인 표본의 우도 $$L(\theta)=\prod_i f(x_i;\theta)$$를 최대화한다. 예를 들어 3.3의 지수분포에서는 $$\ell(\beta)=-n\log\beta-\sum_i x_i/\beta$$라서 $$\hat\beta=\bar X$$다. 모수가 지지집합에도 들어가는 균등분포에서는 미분하기 전에 가능한 모수 범위를 먼저 본다.

**4.2**  $$P_\theta(L<\theta<U)=1-\alpha$$가 되게 두 통계량을 잡는다. 강의의 $$t_{\alpha/2,n-1}$$는 **오른쪽 꼬리**가 $$\alpha/2$$인 값이다. 정규모집단에서 모분산 미지일 때 모평균 구간은 $$\bar X\pm t_{\alpha/2,n-1}S/\sqrt n$$이다. 독립인 두 정규표본의 공통 모분산을 가정하면

$$
S_p^2=\frac{(n_1-1)S_1^2+(n_2-1)S_2^2}{n_1+n_2-2},\quad
\hat\Delta=\bar X-\bar Y
$$

를 쓰고 표준오차는 $$S_p\sqrt{1/n_1+1/n_2}$$다.

**4.4**  작은 순서로 정렬해 $$Y_1\le\cdots\le Y_n$$으로 쓴다. $$R=Y_n-Y_1$$은 범위다. $$Y_k\le y$$이면 적어도 $$k$$개가 $$y$$ 이하라서

$$
P(Y_k\le y)=\sum_{j=k}^n {n\choose j} F(y)^j[1-F(y)]^{n-j}.
$$

$$k=1$$과 $$k=n$$을 넣으면 각각 $$1-[1-F(y)]^n$$과 $$F(y)^n$$이다. Q–Q plot에서는 정렬된 표본값을 대응하는 이론 분위수와 짝짓는다.

## 4-2. Hypothesis Testing

**4.5**  $$H_0:\theta\in\Theta_0$$와 $$H_a:\theta\in\Theta_0^c$$를 두고 기각역을 $$R$$이라 쓴다. 강의의 검정력함수는 $$\beta(\theta)=P_\theta(\mathbf X\in R)$$이다. 귀무가설 아래에서는 제1종 오류 확률이고 대립가설 아래에서는 $$1-\beta(\theta)$$가 제2종 오류 확률이다. 귀무가설 영역에서 검정력의 상한이 검정의 크기다.

**4.6**  모분산을 모르는 정규모집단의 양측검정에서는 $$\lvert T\rvert>t_{\alpha/2,n-1}$$이면 기각한다. 같은 유의수준에서 4.2의 신뢰구간이 $$\mu_0$$를 포함하는지와 연결된다. 실제 자료에서 양측 p값을 계산할 때는 관측된 절댓값보다 큰 양쪽 꼬리를 더한다. [R 실습의 한 표본·두 표본 검정]({% post_url 2026-12-16-r-programming-lab %})에서 이어서 계산한다.

[2026년 2학기 공부 노트 모아보기]({% post_url 2026-12-16-fall-2026 %})
