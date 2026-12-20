---
layout: post
title: "[스펙트럴 그래프 이론 #5] 기본 그래프들의 고유값을 직접 계산해보기"
date: 2026-07-21
categories: [Mathematics, Graph Theory]
tags: [spectral-graph-theory, laplacian, eigenvalues]
description: "완전그래프, 별그래프, 하이퍼큐브, 링그래프, 경로그래프의 라플라시안 고유값과 등주비율, 그리고 링을 접어 경로를 구하는 몫 트릭을 손그림과 함께 정리합니다."
math: true
---

> Daniel Spielman의 [Spectral and Algebraic Graph Theory](https://www.cs.yale.edu/homes/spielman/sagt/sagt.pdf) 강의노트를 공부하며 제 나름대로 재구성한 글입니다.

<nav class="series-nav" aria-label="스펙트럴 그래프 이론 연재">
  <strong>스펙트럴 시리즈</strong>
  <a href="{% post_url 2026-07-21-라플라시안-행렬-ch1-introduction %}">1. 그래프와 행렬</a>
  <a href="{% post_url 2026-07-21-라플라시안-행렬-ch2-courant-fischer %}">2. 레일리 몫</a>
  <a href="{% post_url 2026-07-21-라플라시안-행렬-ch3-laplacian-drawing %}">3. 그래프 그리기</a>
  <a href="{% post_url 2026-07-21-라플라시안-행렬-ch4-adjacency-perron-frobenius %}">4. 인접행렬</a>
  <span class="current-ep">5. 기본 그래프</span>
</nav>

<div class="tldr-card">
  <div class="tldr-title">📌 5편 핵심 요약 — 5대 기본 그래프 스펙트럼 지도</div>
  <ul>
    <li><strong>완전그래프 $K_n$</strong>: $0$, $n$(중복 $n-1$) / <strong>별그래프 $S_n$</strong>: $0$, $1$(중복 $n-2$), $n$.</li>
    <li><strong>곱 그래프 &amp; 하이퍼큐브 $H_d$</strong>: 고유값은 각 성분의 <em>쌍별 합</em> → $2i$ (중복 $\binom{d}{i}$).</li>
    <li><strong>링 $R_n$ → 경로 $P_n$</strong>: $R_{2n}$을 반으로 포개는 <em>종이접기(quotient) 트릭</em>으로 $2(1-\cos(\pi k/n))$을 깔끔하게 유도!</li>
  </ul>
</div>

이론을 아무리 익혀도, 실제로 손에 잡히는 예제 몇 개를 직접 계산해보지 않으면 감이 잘 안 잡힙니다. 이번 글에서는 완전그래프, 별그래프, 그래프의 곱(격자·하이퍼큐브), 링그래프, 경로그래프의 라플라시안 고유값을 하나씩 구해봅니다. 이 그래프들은 모두 연결그래프이므로 고유값 0은 항상 중복도 1입니다.

![기본 그래프들](/assets/img/posts/라플라시안-행렬-ch5-fundamental-graphs/ch5_fundamental_graphs.png)

## 등주비율(isoperimetric ratio) 복습

계산에 들어가기 전에, 뒤에서 계속 등장할 개념 하나를 미리 정의해둡니다. 정점 집합 $S$의 **경계** $\partial(S)$는 정확히 한쪽 끝만 $S$에 속하는 간선들의 집합이고, **등주비율**은

$$\theta(S) \stackrel{\text{def}}{=} \frac{|\partial(S)|}{|S|}$$

입니다. 여기서 $S$는 비어 있지 않은 진부분집합입니다. $$s=\lvert S\rvert/n$$이라 두고 $x=\mathbf 1_S-s\mathbf 1$을 택하면 성분의 합이 0입니다. 경계를 가로지르는 간선만 에너지에 1씩 기여하므로

$$
\lambda_2\le\frac{x^TLx}{x^Tx}=\frac{|\partial(S)|}{|S|(1-s)}.
$$

따라서 $\theta(S)\ge\lambda_2(1-s)$입니다. 이 부등식을 아래 예제들에 적용해 봅시다.

## 완전그래프 $K_n$

모든 정점 쌍이 간선으로 이어진 그래프입니다.

**고유값: $0$(중복도 1), $n$(중복도 $n-1$).**

가장 쉬운 방법은 $L_{K_n} = nI - \mathbf1\mathbf1^T$라는 관찰입니다. 상수벡터에 직교하는 임의의 벡터 $x$에 대해 $\mathbf1^Tx=0$이므로 $L_{K_n}x = nx - \mathbf1(\mathbf1^Tx) = nx$가 바로 나옵니다.

완전그래프는 등주부등식이 **꽉 차는(tight)** 경우이기도 합니다. $$S\subset[n]$$이면 $$\theta(S) = n-\lvert S\rvert = \lambda_2(1-s)$$가 정확히 성립하는데, 이는 $S$ 안의 모든 정점이 $S$ 밖의 모든 정점과 연결되어 있어 경계가 최대한 "빽빽"하기 때문입니다.

## 별그래프 $S_n$

정점 1이 중심이고, 나머지 $2,\dots,n$이 모두 정점 1에만 연결된 그래프입니다.

**고유값: $0$(중복도 1), $1$(중복도 $n-2$), $n$(중복도 1).**

핵심 관찰은 다음 보조정리입니다.

> 차수가 1인 두 정점 $a,b$가 같은 이웃을 공유하면, $\delta_a-\delta_b$는 항상 고유값 1의 고유벡터다.

별그래프의 잎(leaf) 정점들은 모두 중심을 공유 이웃으로 가지므로, 임의의 두 잎 $i,i+1$에 대해 $\delta_i-\delta_{i+1}$이 고유값 1의 고유벡터가 되고, 이런 식으로 서로 독립인 $n-2$개의 고유벡터를 얻습니다. 나머지 고유값은 트레이스(대각합 = 고유값의 합)를 이용해서 구합니다: $\text{tr}(L_{S_n}) = 2n-2$이고 이미 찾은 $n-1$개 고유값의 합이 $n-2$이므로, 남은 고유값은 $n$이어야 합니다.

## 그래프의 곱: 격자와 하이퍼큐브

두 그래프 $G=(V,E,v), H=(W,F,w)$의 **데카르트 곱(Cartesian product)** $G\times H$는 정점집합이 $V\times W$이고, 한쪽 좌표가 고정된 채 다른 쪽 좌표만 $G$ 또는 $H$의 간선을 따라 바뀌는 그래프입니다. 경로 두 개를 곱하면 격자가, 한 개의 간선을 반복해서 곱하면 하이퍼큐브가 나옵니다.

**정리.** $G,H$의 라플라시안 고유값/고유벡터가 각각 $(\lambda_i,\alpha_i)$, $(\mu_j,\beta_j)$라면, $G\times H$는 고유값 $\lambda_i+\mu_j$를 갖는 고유벡터 $\gamma_{i,j}(a,b)=\alpha_i(a)\beta_j(b)$를 갖습니다.

즉 **곱 그래프의 고유값은 두 원래 그래프의 고유값의 모든 쌍별 합**이고, 고유벡터는 두 원래 고유벡터의 크로네커 곱입니다. 증명은 라플라시안을 연산자로 직접 적용해서 항을 정리하면 나옵니다 (부록 A). 크로네커 곱을 써서 $L_{G\times H} = L_G\otimes I_W + I_V\otimes L_H$로 표현할 수도 있습니다.

### 하이퍼큐브 $H_d$

한 개의 간선 그래프 $H_1$을 자기 자신과 $d-1$번 곱하면 $d$차원 하이퍼큐브 $H_d$가 나옵니다. $H_1$의 고유값은 $0, 2$이므로, 곱 정리를 반복 적용하면:

- $H_d$는 고유값 $2i$ ($0\le i\le d$)를 중복도 $\binom{d}{i}$로 가집니다.
- 각 고유벡터는 $$y\in\{0,1\}^d$$로 인덱싱되며 $\psi_y(x) = (-1)^{y^Tx}$의 형태를 갖습니다.

$\lambda_2(H_d)=2$라는 사실과 앞에서 구한 등주부등식을 결합하면 다음 따름정리가 즉시 나옵니다.

**따름정리.** 하이퍼큐브에서 $\theta_{H_d}\ge 1$, 즉 전체 정점의 절반 이하인 임의의 정점 집합에 대해, 경계 간선의 수는 그 집합의 크기보다 작지 않다.

이 부등식은 정점 전체의 절반, 즉 "한쪽 면"(예: 라벨이 0으로 시작하는 모든 정점)을 잡으면 등호가 성립할 정도로 꽉 찬 결과입니다.

## 테스트 벡터로 $\lambda_2$의 상한 구하기

Courant-Fischer 정리에 의해, $1$에 직교하는 **0이 아닌 벡터를** 하나 넣으면 $\lambda_2$의 상한을 얻습니다 ($\lambda_2 \le v^TLv/v^Tv$). 이런 용도로 쓰는 벡터를 **테스트 벡터**라 부릅니다.

경로그래프 $P_n$에서, "정점 번호 자체"를 테스트 벡터로 쓰고 싶지만 그건 $1$에 직교하지 않으므로, 대신 $x(a) = (n+1)-2a$를 사용합니다. 이 벡터는 정점 번호에 선형이면서 $1^Tx=0$을 만족합니다. 계산하면

$$\lambda_2(P_n) \le \frac{\sum_{a<n}(x(a)-x(a+1))^2}{\sum_a x(a)^2} = \frac{4(n-1)}{(n+1)n(n-1)/3} = \frac{12}{n(n+1)}$$

아래 그림은 이 상한과 실제 $\lambda_2$ 값을 $n$을 늘려가며 비교한 것입니다. 상한이 실제 값과 같은 $O(1/n^2)$ 오더를 정확히 잡아내는 것을 볼 수 있습니다.

![경로그래프의 λ2: 실제값과 테스트 벡터 상한](/assets/img/posts/라플라시안-행렬-ch5-fundamental-graphs/ch5_path_lambda2_bound.png)

짝수 $n$에 대해 경로의 앞 절반을 $S$로 잡으면 경계 간선은 하나이므로 $\theta(S)=2/n$입니다. 앞에서 얻은 부등식으로는 $\lambda_2\le4/n$까지만 알 수 있습니다. 위의 선형 테스트 벡터는 이보다 작은 $$12/[n(n+1)]$$을 주고, 실제 고유값과 같은 차수로 작아집니다.

한편 Courant-Fischer의 다른 절반(최댓값-최솟값 형태)은 $\lambda_2$의 **하한**을 증명할 때는 별 도움이 안 됩니다. $n-1$차원 부분공간 위에서의 최솟값의 최댓값이라는 형태는 다루기가 훨씬 어렵기 때문입니다. 이런 하한은 대개 다른 기법(비교 논증 등, 6장에서 다룸)으로 증명합니다.

## 링그래프 $R_n$

정점을 $0,\dots,n-1$로 보고 $\pmod n$으로 인접한 링(사이클) 그래프입니다.

**정리.** $R_n$의 라플라시안은 다음 고유벡터를 갖는다.

$$x_k(a)=\cos(2\pi ka/n),\ 0\le k\le n/2, \qquad y_k(a)=\sin(2\pi ka/n),\ 1\le k<n/2$$

각각 고유값 $2-2\cos(2\pi k/n)$을 갖습니다.

원 위에 정점을 등간격으로 놓고 $k=1$인 경우를 생각해 봅시다. 양옆 두 점의 위치벡터를 평균하면 가운데 점의 위치벡터에 $\cos(2\pi/n)$을 곱한 결과가 됩니다. 이 계수는 삼각형에서는 음수이고 정사각형에서는 0입니다. 두 좌표에 각각 라플라시안을 적용하면 고유값 $2-2\cos(2\pi/n)$을 얻습니다.

## 경로그래프 $P_n$을 링그래프로부터 유도하기

마지막으로, 경로그래프의 정확한 고유값·고유벡터를 (테스트 벡터의 근사가 아니라) 완전히 계산해봅니다. 트릭은 $P_n$을 $R_{2n}$의 "몫(quotient)"으로 보는 것입니다.

사이클의 정점을 둘레를 따라 $1,\ldots,2n$으로 매기고 $a$와 $2n+1-a$를 포갭니다. 예를 들어 $n=3$이면 $(1,6),(2,5),(3,4)$가 한 쌍씩입니다. 접는 선을 가로지르는 두 간선은 양 끝의 값이 같아지고 나머지는 경로의 간선마다 두 번씩 나타납니다.

**정리.** $P_n$의 라플라시안은 고유값 $2(1-\cos(\pi k/n))$, $$0\le k<n$$을 가지며, 대응 고유벡터는

$$v_k(a) = \cos\!\left(\frac{\pi ka}{n}-\frac{\pi k}{2n}\right)$$

여기서 $a=1,\ldots,n$입니다. 코사인의 위상을 반 칸 옮긴 이유는 바로 이 반사 대칭을 맞추기 위해서입니다. 부록 C에서 끝점까지 확인해 봅시다.

{::nomarkdown}
<figure class="sketch-figure">
{% include sketches/laplacian-ring-fold-path.svg %}
<figcaption>그림. 링그래프 R₆을 대칭축으로 반 접어 경로그래프 P₃의 라플라시안 고유값·고유벡터를 얻는 몫(quotient) 트릭</figcaption>
</figure>
{:/nomarkdown}

<div class="hand-note">
  <div class="hand-note-title">✏️ 손글씨 직관 노트 — 왜 코사인을 반 칸($a - \tfrac{1}{2}$) 옮겼을까?</div>
  <p>링을 접을 때 꼭짓점이 아니라 <strong>간선의 한가운데</strong>를 지나도록 접기 때문입니다! 그래야 $(1,6)$과 $(3,4)$가 정확히 거울 대칭을 이루어 끝점의 여분 간선이 차이 $0$으로 깔끔하게 증발합니다.</p>
</div>

---

## 부록: 증명 모음

### 부록 A. 그래프 곱의 고유값 정리 증명

$\alpha$가 $L_G$의 고유값 $\lambda$의 고유벡터, $\beta$가 $L_H$의 고유값 $\mu$의 고유벡터일 때, $\gamma(a,b)=\alpha(a)\beta(b)$가 $L_{G\times H}$의 고유값 $\lambda+\mu$의 고유벡터임을 보입니다.

$$
\begin{aligned}
(L_{G\times H}\gamma)(a,b) &= \sum_{(a,\hat a)\in E} v_{a,\hat a}(\gamma(a,b)-\gamma(\hat a,b)) + \sum_{(b,\hat b)\in F} w_{b,\hat b}(\gamma(a,b)-\gamma(a,\hat b))\\
&= \sum_{(a,\hat a)\in E} v_{a,\hat a}\beta(b)(\alpha(a)-\alpha(\hat a)) + \sum_{(b,\hat b)\in F} w_{b,\hat b}\alpha(a)(\beta(b)-\beta(\hat b))\\
&= \beta(b)\cdot\lambda\alpha(a) + \alpha(a)\cdot\mu\beta(b)\\
&= (\lambda+\mu)\,\alpha(a)\beta(b)
\end{aligned}
$$

세 번째 줄에서 $\sum_{(a,\hat a)\in E}v_{a,\hat a}(\alpha(a)-\alpha(\hat a)) = (L_G\alpha)(a) = \lambda\alpha(a)$라는 라플라시안 연산자의 정의를 그대로 사용했습니다. $\blacksquare$

### 부록 B. 링그래프 고유벡터의 대수적 검증

삼각함수 덧셈정리 $\cos(a+b)=\cos a\cos b - \sin a\sin b$를 이용해 직접 계산합니다.

$$
\begin{aligned}
(L_{R_n}x_k)(a) &= 2x_k(a) - x_k(a+1) - x_k(a-1)\\
&= 2\cos(2\pi ka/n) - \cos(2\pi ka/n)\cos(2\pi k/n) + \sin(2\pi ka/n)\sin(2\pi k/n)\\
&\quad -\cos(2\pi ka/n)\cos(2\pi k/n) - \sin(2\pi ka/n)\sin(2\pi k/n)\\
&= 2\cos(2\pi ka/n) - 2\cos(2\pi ka/n)\cos(2\pi k/n)\\
&= (2-2\cos(2\pi k/n))\,x_k(a)
\end{aligned}
$$

$y_k$도 같은 방법으로 계산합니다. $$1\le k<n/2$$인 정수 $k$에서는 두 벡터가 선형독립이므로 다음처럼 위상을 바꿔도 고유값이 같습니다.

$$\cos(2\pi ka/n+\theta) = (\cos\theta)\,x_k(a) - (\sin\theta)\,y_k(a)$$

로 확인됩니다 — 우변이 $x_k,y_k$가 생성하는 2차원 고유공간 안에 있기 때문입니다. $\blacksquare$

### 부록 C. 경로그래프 고유값을 링그래프로부터 유도하기

원 둘레를 따라 정점 번호를 매긴 $R_{2n}$에서 $k=0,\ldots,n-1$에 대해 다음 벡터를 잡습니다.

$$
\psi_k(a)=\cos\!\left(\frac{\pi k}{n}\left(a-\frac12\right)\right).
$$

부록 B에 의해 고유값은 $2-2\cos(\pi k/n)$입니다. $a$를 $2n+1-a$로 바꾸면 각도가 $2\pi k-\frac{\pi k}{n}(a-\frac12)$이므로 값은 그대로입니다.

이제 $v_k$를 앞의 $n$개 성분으로 제한합니다. 내부 정점에서는 두 이웃이 같아 라플라시안 계산도 같습니다. 첫 정점에서는 $\psi_k(2n)=\psi_k(1)$이므로

$$
2\psi_k(1)-\psi_k(2)-\psi_k(2n)=v_k(1)-v_k(2).
$$

반대쪽 끝에서도 $\psi_k(n+1)=\psi_k(n)$이므로 $v_k(n)-v_k(n-1)$이 남습니다. 양 끝에서 경로의 차수가 1로 바뀌는 효과가 정확히 반영됩니다. $$v_k(1)=\cos(\pi k/(2n))>0$$이고 고유값은 $k$에 따라 엄격히 증가하므로, 이로써 $n$개의 고유값을 모두 찾았습니다. $\blacksquare$
