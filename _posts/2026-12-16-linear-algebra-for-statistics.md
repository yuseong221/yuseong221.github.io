---
layout: post
title: "[통계수학2] 회귀계수가 여러 개인데 적합값은 왜 하나일까?"
date: 2026-12-16 18:03:00 +0900
categories: [2026년 2학기, 통계수학2]
tags: [선형대수, SVD, 최소제곱]
math: true
toc: true
description: "열이 겹치는 행렬 하나로 사영, 대각화, 특이값 분해, 일반화역행렬, 행렬미분과 잔차의 자유도를 계산한다."
---

<nav class="series-nav" aria-label="2026년 2학기 노트">
  <strong>2026-2학기</strong>
  <a href="{% post_url 2026-12-16-fall-2026 %}">모아보기</a>
  <a href="{% post_url 2026-12-16-growth-models %}">경제성장</a>
  <a href="{% post_url 2026-12-16-probability-to-inference %}">수리통계</a>
  <span class="current-ep">통계수학2</span>
  <a href="{% post_url 2026-12-16-r-programming-lab %}">R실습</a>
  <a href="{% post_url 2026-12-16-time-series-models %}">시계열</a>
  <a href="{% post_url 2026-12-16-portfolio-risk-and-pricing %}">투자론</a>
  <a href="{% post_url 2026-12-16-gis-spatial-uncertainty %}">GIS</a>
</nav>

<div class="tldr-card">
  <div class="tldr-title">📌 통계수학2, 30초 핵심 요약</div>
  <ul>
    <li><strong>계수는 무수히 많아도 적합값은 하나</strong>: 열이 겹쳐 역행렬이 없어도, $y$를 열공간 위로 내린 직교사영 $\hat y = Hy$는 유일하다.</li>
    <li><strong>무어–펜로즈 역행렬($X^+$) &amp; SVD</strong>: 수많은 최소제곱해 직선 위에서 원점에 가장 가까운(노름 $\lVert\beta\rVert$ 최소) 해를 고른다.</li>
    <li><strong>자유도의 기하학</strong>: 멱등행렬 $M=I-H$의 랭크(고유값 1의 개수)가 정확히 $n-\operatorname{rank}(X)$여서 잔차제곱합이 $\chi^2_{n-r}$을 따른다.</li>
  </ul>
</div>

회귀분석에서 $$\hat\beta=(X^\top X)^{-1}X^\top y$$를 처음 보면 역행렬을 구하는 게 가장 중요한 일처럼 느껴진다. 그런데 설명변수 한 열을 복사해서 옆에 붙이기만 해도 역행렬이 사라진다. 데이터에 있던 정보가 줄어든 것도 아닌데 갑자기 예측을 못 하게 될까?

통계수학2에서 배운 벡터공간부터 이차형식까지, 다음 행렬 하나를 계속 사용해 보자.

$$
X=\begin{pmatrix}1&1\\1&1\\1&1\end{pmatrix},
\qquad y=\begin{pmatrix}1\\2\\6\end{pmatrix}.
$$

## 1. 선형변환을 먼저 보자

$$X$$는 두 계수를 받아 관측값 세 개로 보내는 선형변환이다. $$\mathbf1=(1,1,1)^\top$$이라 쓰면

$$
X\beta=(\beta_1+\beta_2)\mathbf1.
$$

입력 좌표는 두 개인데 실제로 출력에 영향을 미치는 것은 두 계수의 합 하나다.

| 공간 | 이 예에서의 모습 | 해석 |
|---|---|---|
| 열공간 | $$\operatorname{span}\{\mathbf1\}$$ | 표현 가능한 모든 적합값 |
| 영공간 | $$\operatorname{span}\{(1,-1)^\top\}$$ | 계수에 더해도 적합값이 그대로인 방향 |
| 열공간의 직교여공간 | $$r_1+r_2+r_3=0$$ | 적합하고 남는 잔차의 공간 |

$$X$$의 계수(랭크, rank)는 1이고 영공간의 차원도 1이다. 합이 입력 공간의 차원 2와 일치한다. 직사각행렬인 $$X$$에는 행렬식을 쓰지 않는다. 정사각행렬 $$X^\top X$$에 적용해 보면

$$
X^\top X=\begin{pmatrix}3&3\\3&3\end{pmatrix},\qquad
\det(X^\top X)=9-9=0.
$$

열이 종속이면 $$Xv=0$$인 0이 아닌 벡터가 존재한다. 곧 $$X^\top Xv=0$$이므로 정칙일 수 없다. 반대로 $$v^\top X^\top Xv=\lVert Xv\rVert^2$$이어서 두 행렬의 영공간은 정확히 같다.

## 2. 미분해서 얻는 답은 직선이다

잔차제곱합을 전개해 보자.

$$
\begin{aligned}
Q(\beta)&=(y-X\beta)^\top(y-X\beta)\\
&=y^\top y-2\beta^\top X^\top y+\beta^\top X^\top X\beta,\\
\nabla Q&=-2X^\top y+2X^\top X\beta,\\
\nabla^2Q&=2X^\top X.
\end{aligned}
$$

헤시안은 양의 준정부호다. 그래서 기울기가 0인 점은 전역 최솟값을 주지만, 한 점으로 정해질 필요는 없다. 정규방정식 $$X^\top X\hat\beta=X^\top y$$에 숫자를 대입하면 두 행에서 모두 같은 식이 나온다.

$$
3\hat\beta_1+3\hat\beta_2=9.
$$

$$(3,0)$$, $$(1,2)$$, $$(100,-97)$$은 모두 같은 최소제곱해의 집합에 속한다. 세 경우의 적합값은 $$(3,3,3)^\top$$이고 잔차는 $$(-2,-1,3)^\top$$이다. 잔차를 더하면 0이고 제곱해서 더하면 14다.

![계수 평면에 그린 최소제곱해의 직선과 원점에 가장 가까운 점](/assets/img/fall-2026/projection.png)
_주황색 직선 전체에서 잔차제곱합은 14다. 원점과 가장 가까운 점은 (1.5, 1.5)다._

## 3. 일반화역행렬은 어떤 해를 고를까?

일반화역행렬의 한 가지 정의는 $$AGA=A$$를 만족하는 $$G$$다. 이 조건만으로 $$G$$가 유일해지지는 않는다. 무어–펜로즈 역행렬 $$A^+$$는 여기에 $$GAG=G$$와 $$AG,GA$$의 대칭성까지 요구한다.

위의 $$X$$에 대해서는

$$
X^+=\frac16\begin{pmatrix}1&1&1\\1&1&1\end{pmatrix},\qquad
X^+y=\begin{pmatrix}1.5\\1.5\end{pmatrix}.
$$

왜 정확히 반씩 나눌까? 두 계수의 합을 3으로 유지한 채 $$\beta_1=1.5+t,\ \beta_2=1.5-t$$라 놓으면

$$
\lVert\beta\rVert^2=(1.5+t)^2+(1.5-t)^2=4.5+2t^2.
$$

따라서 $$t=0$$일 때 길이가 가장 짧다. 이 선택으로 두 변수의 효과가 실제로 같다는 사실을 알아낸 것은 아니다. 데이터가 식별하는 것은 여전히 합뿐이다.

<div class="hand-note tip">
  <div class="hand-note-title">✏️ 손글씨 직관 노트 — 자유도가 왜 $n - r$ 일까?</div>
  <p>잔차 행렬 $M = I - H$는 대칭·멱등($M^2=M$)이라 고유값이 오직 <strong>1 또는 0</strong>뿐입니다. 즉 $n$차원 오차 벡터 $\varepsilon$을 회전시켜 보면 <strong>$r$개 방향은 0으로 납작하게 눌리고, 살아남은 $n-r$개 독립 방향의 제곱합</strong>만 남아 정확히 $\chi^2_{n-r}$ 분포가 됩니다!</p>
</div>

### 새 관측치에서도 예측이 하나일까?

여기서 한 가지 함정이 있다. 새 행이 $$(2,2)$$라면 예측값은 언제나 6이다. 새 행이 $$(2,1)$$이면 $$(3,0)$$을 쓸 때 6, $$(1,2)$$를 쓸 때 4가 된다. 원래 설계행렬에서의 적합값이 유일해도 모든 새 입력의 예측이 유일하다는 뜻은 아니다. 새 행이 $$X$$의 영공간에 직교해야 계수를 바꿔도 예측이 유지된다.

## 4. 대각화와 SVD로 같은 결과 얻기

대칭행렬 $$X^\top X$$의 고유값은 6과 0이다. 합 방향 $$(1,1)^\top/\sqrt2$$에는 6을 곱하고 차이 방향 $$(1,-1)^\top/\sqrt2$$는 없앤다. 따라서 $$X$$의 유일한 양의 특이값은 $$\sqrt6$$이다.

$$
u=\frac1{\sqrt3}\begin{pmatrix}1\\1\\1\end{pmatrix},\quad
v=\frac1{\sqrt2}\begin{pmatrix}1\\1\end{pmatrix},\quad
X=u\sqrt6\,v^\top,\qquad X^+=v\frac1{\sqrt6}u^\top.
$$

특이값 분해에서는 0이 아닌 특이값만 뒤집으면 된다. 거의 중복된 열이 있다면 아주 작은 특이값으로 나누면서 관측오차가 커질 수 있다. 역행렬이 존재하는 문제에서도 수치적으로 얼마나 안정적인지 따져야 한다.

같은 분해를 주성분분석에도 쓴다. 열평균을 뺀 자료행렬이 $$Z=UDV^\top$$이면 표본공분산은 $$VD^2V^\top/(n-1)$$이다. $$V$$의 열은 주성분 방향이고 관측값을 그 방향으로 보낸 점수는 $$ZV=UD$$다. 위의 상수열 예제는 중심화하면 모두 0이 되므로, 중심화 전의 특이값을 그대로 주성분 분산으로 쓰면 안 된다.

## 5. 사영행렬에서 자유도가 나온다

적합값과 잔차를 만드는 두 행렬을 정의하자.

$$
H=XX^+=\frac13\mathbf1\mathbf1^\top,\qquad M=I_3-H.
$$

$$H$$는 세 값의 평균을 각 자리에 복사하고 $$M$$은 각 값에서 평균을 뺀다. 한 번 평균을 빼면 다시 빼도 달라지지 않는다. 행렬로 쓰면 $$M^2=M$$이다. 두 행렬은 대칭이고 멱등이며 $$HM=0$$이다.

멱등행렬의 고유값에는 $$\lambda^2=\lambda$$가 성립한다. 그러므로 고유값은 0 또는 1이고, 대각합과 계수는 모두 고유값 1의 개수다. 평균 방향 하나를 남기는 $$H$$의 계수는 1, 그 방향을 제외한 $$M$$의 계수는 2다.

### 잔차제곱합은 왜 카이제곱분포일까?

일반적인 선형모형 $$y=X\beta+\varepsilon$$에서 $$\varepsilon\sim N_n(0,\sigma^2 I_n)$$이라고 하자. $$r=\operatorname{rank}(X)$$이면 $$M$$은 정규직교기저에서 1이 $$n-r$$개, 0이 $$r$$개인 대각행렬이 된다. $$MX=0$$이므로

$$
\frac{y^\top My}{\sigma^2}
=\frac{\varepsilon^\top M\varepsilon}{\sigma^2}
=\sum_{j=1}^{n-r} Z_j^2\sim\chi^2_{n-r}.
$$

직교변환한 표준정규벡터의 성분들이 다시 독립 표준정규라는 성질을 썼다. 여기서 자유도를 결정하는 것은 열의 개수보다 **서로 독립인 열의 개수**다. 예제에서는 $$3-1=2$$이므로 오차분산의 불편추정값은 $$14/2=7$$이다.

정규성 없이도 오차의 평균과 공분산 가정이 유지되면 $$E[\varepsilon^\top M\varepsilon]=\sigma^2\operatorname{tr}(M)$$이다. 정확한 카이제곱분포를 얻는 단계에서 정규성이 쓰인다.

## R로 검산하기

~~~r
X <- matrix(1, 3, 2)
y <- c(1, 2, 6)
d <- svd(X)
keep <- d$d > max(d$d) * 1e-12
Xp <- d$v[, keep, drop = FALSE] %*%
      sweep(t(d$u[, keep, drop = FALSE]), 1, d$d[keep], "/")
H <- X %*% Xp
M <- diag(3) - H
drop(Xp %*% y)
sum(diag(M))
drop(crossprod(y, M %*% y))
stopifnot(max(abs(H %*% H - H)) < 1e-10)
~~~

첫 출력은 1.5와 1.5, 다음 두 출력은 2와 14다. 회귀계수에서 시작한 계산이 결국 표본분산의 분모를 설명한다.

*수업 범위* · 통계수학2 1–10장의 선형변환, 행렬식, 특수행렬, 고유치, 대각화, 일반화역행렬, 행렬미분과 이차형식. [최소제곱의 여러 풀이](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/resources/lecture-9-four-ways-to-solve-least-squares-problems/)
