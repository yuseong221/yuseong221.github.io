---
title: "[Asset Pricing 정리] Cochrane(2005) Ch.5~9 — 평균-분산 프론티어에서 팩터모델까지"
date: 2026-07-23
categories: [Finance, Asset Pricing]
tags: [asset-pricing, mean-variance, SDF, CAPM, ICAPM, APT, Hansen-Jagannathan]
description: "Cochrane Asset Pricing 5~9장의 핵심인 할인인자(SDF)·평균-분산 프론티어·베타표현의 동치성, Hansen-Jagannathan Bound, 조건부 정보, CAPM·ICAPM·APT를 직관 도식과 함께 정리합니다."
math: true
---

> John H. Cochrane, *Asset Pricing* (Revised Ed., Princeton University Press, 2005)의 5~9장을 공부하며 정리한 노트입니다. 본문에는 각 결과가 "왜 성립하는지"에 대한 핵심 아이디어와 전개 과정을 담았고, 형식적인 증명이 필요한 부분은 뒤쪽 **부록**으로 분리했습니다.

<div class="tldr-card">
  <div class="tldr-title">📌 Cochrane Ch.5~9, 30초 로드맵</div>
  <ul>
    <li><strong>Ch.5~6 (동치성)</strong>: 할인인자($p=E(mx)$), 평균-분산 프론티어($R^{mv}=R^\ast+wR^{e\ast}$), 베타표현($E(R^i)=\gamma+\beta_i'\lambda$)은 <em>완전히 같은 말의 세 가지 번역</em>입니다.</li>
    <li><strong>Ch.7~8 (실증 &amp; 조건부 정보)</strong>: 표본 안에서 팩터를 찾는 일은 수학적으로 언제나 가능하므로 경제적 제약이 핵심이며, 도구변수 $z_t$를 곱한 <em>관리된 포트폴리오</em>로 조건부 정보를 무조건부 모멘트에 담습니다.</li>
    <li><strong>Ch.9 (구체 모형)</strong>: CAPM, ICAPM, APT는 모두 $m = a + b'f$ 틀에 서로 다른 경제·통계 가정을 얹은 특수 사례입니다.</li>
  </ul>
</div>

## 들어가며

1~4장에서는 "가격 = 기대할인 payoff", 즉

$$p_t = E_t(m_{t+1} x_{t+1})$$

라는 단 하나의 방정식으로부터 출발해서, 할인인자(discount factor) $m$의 존재와 양수성이 각각 일물일가의 법칙(Law of One Price), 차익거래 부재(No Arbitrage)와 동치라는 것을 확인했습니다. 5~9장은 이 할인인자 언어를, 우리에게 훨씬 익숙한 두 언어 — **평균-분산 프론티어(mean-variance frontier)**와 **기대수익률-베타 표현(expected return-beta representation)** — 와 정확히 연결하는 부분입니다.

세 언어(할인인자, 베타, 평균-분산)는 겉보기엔 다른 도구처럼 보이지만, 사실은 **완전히 동치인 세 가지 표현**이라는 것이 이 다섯 개 장의 핵심 메시지입니다. 하나를 알면 나머지 둘을 기계적으로 구성할 수 있습니다. 이 동치성이 왜 중요한가 하면, CAPM이나 APT 같은 "구체적인" 모형들이 사실은 이 일반적 틀에 특정 가정(효용함수 형태, 정규분포, 통계적 팩터구조 등)을 얹은 특수 사례에 불과하다는 것을 보여주기 때문입니다.

장별 흐름은 다음과 같습니다.

- **5장**: 자산수익률만 가지고 평균-분산 프론티어를 구성하고, 이를 할인인자 언어의 $x^\ast$와 대응시키는 $R^\ast, R^{e\ast}$라는 두 특수 수익률을 도입합니다.
- **6장**: 할인인자 ↔ 베타표현 ↔ 평균-분산 프론티어, 이 세 표현 사이를 양방향으로 오가는 정리들을 완성합니다.
- **7장**: 이 동치성이 실증분석에 던지는 함의 — 왜 "모형이 하나도 없어도" 베타표현이나 할인인자를 항상 찾을 수 있는지, 그래서 진짜 내용은 어디에 있는지를 다룹니다.
- **8장**: 지금까지의 모든 논의는 조건부(conditional) 기대값을 다뤘어야 하는데, 이를 무조건부(unconditional) 모멘트만으로 다루는 방법 — scaled payoff, managed portfolio — 을 다룹니다.
- **9장**: 할인인자를 실제 데이터와 연결하는 구체적 모형들 — CAPM, ICAPM, APT — 을 지금까지 쌓아온 일반적 틀 안에서 유도합니다.

{::nomarkdown}
<figure class="sketch-figure">
{% include sketches/cochrane-trinity.svg %}
<figcaption>그림 1. Cochrane Ch.5~9 전체 개념도: 할인인자(SDF)·평균-분산 프론티어·베타표현의 완전한 동치 삼각형</figcaption>
</figure>
{:/nomarkdown}

## 표기법

| 기호 | 의미 |
|---|---|
| $p(x)$, $p_t$ | payoff $x$의 가격 |
| $m$, $m_{t+1}$ | 확률적 할인인자(SDF) |
| $R$, $R^i$ | (총)수익률. $R = x/p(x)$ |
| $R^e$ | 초과수익률(excess return), 가격이 0인 payoff |
| $X$ | 전체 payoff 공간 |
| $E(\cdot)$, $E_t(\cdot)$ | 무조건부/조건부 기댓값 |
| $\mathrm{cov}(\cdot,\cdot)$, $\mathrm{var}(\cdot)$, $\sigma(\cdot)$ | 공분산, 분산, 표준편차 |
| $\Sigma$ | 수익률의 분산-공분산 행렬, $$\Sigma = E[(R-E)(R-E)']$$ |
| $$(\cdot)'$$ | 전치(transpose) |
| $\beta$ | 회귀계수(공분산 기반), $\lambda$는 팩터 위험프리미엄, $\gamma$는 절편(제로베타율) |
| $x^\ast$ | payoff 공간 $X$ 위로 $m$을 사영(projection)한 것, $x^\ast = \mathrm{proj}(m \mid X)$ |
| $R^\ast$, $R^{e\ast}$ | $x^\ast$에 대응하는 수익률, 그리고 평균을 대표하는 초과수익률 (5장에서 정의) |
| $\mathrm{proj}(y \mid Z)$ | $y$를 공간 $Z$ 위로 최소제곱 사영 |

---

## 1. Ch.5 — 평균-분산 프론티어와 베타 표현

### 1.1 기대수익률-베타 표현

실증 자산가격결정 연구 대부분은 다음과 같은 **선형 팩터 모형**의 형태로 서술됩니다.

$$
E(R^i) = \gamma + \beta_{i,a}\lambda_a + \beta_{i,b}\lambda_b + \cdots, \qquad i=1,\dots,N \tag{5.1}
$$

여기서 $\beta$들은 **자유 파라미터가 아니라 회귀계수**입니다 — 이 점이 이 표현의 핵심입니다. $\beta_{i,a}$는 시계열 회귀

$$
R_t^i = a_i + \beta_{i,a} f_t^a + \beta_{i,b} f_t^b + \cdots + \varepsilon_t^i \tag{5.2}
$$

에서 나온 계수입니다. (5.1)은 자산 전체에 같은 절편 $\gamma$와 위험프리미엄 $\lambda$를 적용하는 **횡단면 제약**입니다. 다른 노출이 같다면 베타가 한 단위 높아질 때 기대수익률의 차이는 해당 팩터의 $\lambda$입니다. 따라서 방향은 위험프리미엄의 부호에 달려 있습니다.

한편 (5.2)의 **시계열 회귀**에서 기댓값을 취해 (5.1)과 비교하면 $$a_i=\gamma+\beta_i'[\lambda-E(f)]$$입니다. 일반적으로 $a_i$는 자산마다 다릅니다. 거래되는 초과수익률을 팩터로 써서 $\lambda=E(f)$인 경우에는 $a_i=\gamma$가 됩니다.

몇 가지 특수한 경우:

- 무위험자산이 있으면 그 베타는 0이므로, 절편은 무위험이자율이 됩니다: $\gamma = R^f$.
- 무위험자산이 없으면 $\gamma$는 (제로베타 포트폴리오의 기대수익률로서) 횡단면 회귀에서 함께 추정해야 하는 자유 파라미터입니다.
- 두 수익률의 차 $R^{ei}=R^i-R^j$에서는 절편이 사라집니다. 팩터 노출도 차이를 취하므로 $$E(R^{ei})=(\beta_i-\beta_j)'\lambda$$입니다.
- 팩터들이 모형의 가격결정 대상인 선형독립의 초과수익률이면, 팩터의 베타는 자기 자신에 대해 1이고 다른 팩터에 대해 0이므로 $\lambda_a = E(f^a)$가 되어 횡단면 회귀 없이 $\lambda$를 바로 읽어낼 수 있습니다.

### 1.2 평균-분산 프론티어: 라그랑지안 접근

여기서는 공매도를 허용하고 공분산행렬 $\Sigma$가 양의 정부호이며 자산별 기대수익률이 모두 같지는 않다고 가정합니다. 그러면 아래의 $AC-B^2$가 양수라 역행렬 공식을 쓸 수 있습니다.

공분산행렬이 특이하다고 해서 곧바로 차익거래가 생기지는 않습니다. 같은 자산을 두 번 넣어도 행렬은 특이해집니다. 이때는 중복 자산을 빼거나 제약식을 직접 풀면 됩니다.

프론티어를 실제로 구성하는 가장 표준적인 방법은 브루트포스 최적화입니다. 수익률 벡터 $R$, 평균벡터 $E \equiv E(R)$, 공분산행렬 $$\Sigma = E[(R-E)(R-E)']$$이 주어졌을 때, 포트폴리오 가중치 $w$ ($$w'1=1$$)에 대해

$$
\min_{\{w\}} \; w'\Sigma w \quad \text{s.t.} \quad w'E = \mu,\; w'1=1 \tag{5.6}
$$

를 풉니다. 세 상수를 다음과 같이 정의하면

$$
A \equiv E'\Sigma^{-1}E, \qquad B \equiv E'\Sigma^{-1}1, \qquad C \equiv 1'\Sigma^{-1}1
$$

(라그랑주 승수법으로 1계조건을 풀면 — 자세한 전개는 **부록 A.1** — ) 목표 평균수익 $\mu$에 대해 최소분산과 그 가중치는 다음과 같이 닫힌 형태로 나옵니다.

$$
\mathrm{var}(R^p) = \frac{C\mu^2 - 2B\mu + A}{AC-B^2} \tag{5.7}
$$

$$
w = \Sigma^{-1}\,\frac{E(C\mu-B) + 1(A-B\mu)}{AC-B^2} \tag{5.8}
$$

(5.7)은 분산이 평균에 대한 **이차함수**임을 보여줍니다 — 포물선의 제곱근이 쌍곡선이므로, 평균-표준편차 평면에서 프론티어가 쌍곡선(hyperbola) 모양을 갖는 이유가 여기에 있습니다.

최소분산 포트폴리오는 (5.7)을 $\mu$에 대해 최소화하면 $\mu_{\min} = B/C$에서 나오고, 그 가중치는 $w = \Sigma^{-1}1/C$입니다. 또한 (5.8)에서 $w$가 $\mu$의 **아핀함수**(상수항이 있는 일차식)라는 사실로부터, 프론티어 위의 임의의 두 수익률의 포트폴리오(가중치 합이 1인 결합)는 다시 프론티어 위에 있다는 유명한 "두 펀드 분리(two-fund separation)" 성질이 바로 따라 나옵니다.

### 1.3 직교분해: $R^\ast$와 $R^{e\ast}$

라그랑지안 방법은 결과는 주지만 왜 그런지에 대한 통찰은 잘 안 줍니다. Hansen and Richard (1987)의 접근은 완전히 다른 방식으로, **대수 계산 없이** 순수하게 사영(projection)의 기하학만으로 프론티어를 얻어냅니다. 이 접근의 장점은 유한 개의 기저자산으로 payoff 공간을 만들 수 없는 경우(가령 8장의 조건부 정보 상황)에도 그대로 적용된다는 것입니다.

두 개의 특수한 수익률을 정의합니다.

$$
R^\ast \equiv \frac{x^\ast}{p(x^\ast)} = \frac{x^\ast}{E(x^{\ast2})} \tag{5.9}
$$

$$
R^{e\ast} \equiv \mathrm{proj}(1 \mid R^e), \qquad R^e \equiv \{x \in X : p(x) = 0\} \tag{5.10}
$$

$R^\ast$는 이미 익숙한 $x^\ast$(=$\mathrm{proj}(m\mid X)$)를 수익률로 정규화한 것이고, $R^{e\ast}$는 "1"(상수)을 초과수익률 공간 위로 사영한 것입니다. $x^\ast$가 내적을 통해 **가격**을 대표하는 것과 정확히 같은 방식으로, $R^{e\ast}$는 내적을 통해 초과수익률의 **평균**을 대표합니다: $E(R^e) = E(R^{e\ast}R^e)\;\forall R^e \in R^e$.

**핵심 정리 (직교분해).** 임의의 수익률 $R^i$는 다음과 같이 분해된다.

$$
R^i = R^\ast + w^i R^{e\ast} + n^i \tag{5.11}
$$

여기서 $w^i$는 스칼라, $n^i$는 $E(n^i)=0$인 초과수익률이며, 세 성분은 서로 직교합니다: $E(R^\ast R^{e\ast}) = E(R^\ast n^i) = E(R^{e\ast}n^i) = 0$. (증명은 **부록 A.2**.)

이 분해로부터 평균-분산 프론티어의 완전한 특성화가 바로 따라옵니다.

**정리.** $R^{mv}$가 평균-분산 프론티어 위에 있다 $\iff$ 어떤 실수 $w$에 대해

$$
R^{mv} = R^\ast + wR^{e\ast} \tag{5.12}
$$

직관은 이렇습니다: (5.11)에서 $E(n^i)=0$이고 세 성분이 직교하므로

$$
E(R^i) = E(R^\ast) + w^i E(R^{e\ast}), \qquad \sigma^2(R^i) = \sigma^2(R^\ast+w^iR^{e\ast}) + \sigma^2(n^i)
$$

즉 평균은 $R^\ast, R^{e\ast}$ 성분만으로 결정되고, $n^i$는 평균을 전혀 바꾸지 않으면서 분산만 순수하게 늘립니다. 따라서 주어진 평균을 갖는 수익률 중 분산을 최소화하려면 당연히 $n^i=0$으로 놓아야 하고, 그것이 바로 프론티어입니다.

기하학적으로 $R^\ast$는 원점에 가장 가까운(=2차 모멘트가 가장 작은) 수익률이고, 그래서 흥미롭게도 프론티어의 "비효율적인" 하단부에 위치합니다 — "시장포트폴리오"나 "부(wealth) 포트폴리오"가 아닙니다. $w$를 바꾸면서 $R^{e\ast}$ 방향으로 움직이면 프론티어를 쓸고 지나가게 됩니다.

{::nomarkdown}
<figure class="sketch-figure">
{% include sketches/cochrane-ortho-projection.svg %}
<figcaption>그림 2. 직교분해 Rⁱ = R* + wⁱR^(e*) + nⁱ의 기하학: 잡음 nⁱ는 평균을 못 바꾸고 분산만 오른쪽으로 밀어낸다.</figcaption>
</figure>
{:/nomarkdown}

<div class="hand-note">
  <div class="hand-note-title">✏️ 손글씨 직관 노트 — $R^\ast$가 왜 하단(비효율 구간)에 있을까?</div>
  <p>$R^\ast$는 분산이 아니라 <strong>2차 모멘트 $E(R^2) = \sigma^2 + E(R)^2$를 최소화</strong>하는 점입니다. 평균 $E(R)$을 낮출수록 $E(R)^2$이 줄어들기 때문에, 원점 $(0,0)$에 가장 가까운 점 $R^\ast$는 최소분산점보다도 아래쪽(비효율 구간)에 매달려 있게 됩니다!</p>
</div>

무위험자산이 있을 때는 다음과 같은 특히 유용한 관계식이 성립합니다 (도출은 **부록 A.2** 참고).

$$
R^f = R^\ast + R^f R^{e\ast} \tag{5.13}
$$

### 1.4 $R^\ast, R^{e\ast}, x^\ast$의 주요 성질

앞으로 6장과 9장에서 반복적으로 쓰이는 성질들을 표로 정리합니다. (도출 과정은 정의 (5.9)-(5.10)을 직접 대입하면 대부분 한두 줄에 나옵니다.)

| # | 성질 |
|---|---|
| 1 | $E(R^{\ast2}) = 1/E(x^{\ast2})$ |
| 2 | $x^\ast = R^\ast/E(R^{\ast2})$ (정의의 역변환) |
| 3 | $E(R^{\ast2}) = E(R^\ast R)\;\forall R\in R$ — $x^\ast$처럼 $R^\ast$도 가격을 대표할 수 있음을 보여주는 대안적 정의 |
| 4 | $E(R^e) = E(R^{e\ast}R^e)\;\forall R^e \in R^e$ |
| 5 | 무위험자산이 있으면 $R^f = 1/E(x^\ast) = E(R^{\ast2})/E(R^\ast)$ |
| 6 | $E(R^\ast R^{e\ast}) = 0$ (직교) |
| 7 | 프론티어는 $R^{mv}=R^\ast+wR^{e\ast}$ |
| 8 | $R^\ast$는 최소 2차 모멘트 수익률 |
| 9 | $E(R^{e\ast}) = E(R^{e\ast2})$, 따라서 $$\mathrm{var}(R^{e\ast}) = E(R^{e\ast})[1-E(R^{e\ast})]$$ |
| 10 | 무위험자산이 있으면 $R^{e\ast} = 1 - \dfrac{E(R^\ast)}{E(R^{\ast2})}R^\ast = 1-\dfrac{1}{R^f}R^\ast$ |

### 1.5 할인인자의 평균-분산 프론티어: Hansen–Jagannathan Bound

지금까지는 수익률의 평균-분산 프론티어를 다뤘는데, 완전히 대칭적인 논리로 **할인인자 $m$의 평균-분산 프론티어**도 만들 수 있습니다. 출발점은 1장에서 이미 봤던 Sharpe ratio와 SDF 변동성 사이의 부등식입니다.

$$
\frac{\sigma(m)}{E(m)} \;\ge\; \frac{\lvert E(R^e)\rvert}{\sigma(R^e)} \tag{5.14}
$$

$$E(m)>0$$이고 $$\sigma(R^e)>0$$인 경우를 생각합니다. $R^e$가 초과수익률이므로

$$
0 = E(mR^e) = E(m)E(R^e) + \rho\,\sigma(m)\sigma(R^e)
$$

이고, $\rho$는 $m$과 $R^e$의 상관계수입니다. $\lvert \rho\rvert\le 1$이므로 정리하면 (5.14)가 바로 나옵니다.

Hansen and Jagannathan (1991)의 통찰은 이 부등식을 **주어진 자산들을 가격결정할 수 있는 모든 $m$의 집합에 대한 제약**으로 읽는 것입니다. 임의의 가상 무위험이자율에 대해 최대 Sharpe ratio(=접점 포트폴리오)를 찾으면, 그 기울기가 바로 $\sigma(m)/E(m)$의 하한이 됩니다. 이로부터 아름다운 쌍대성(duality)이 나옵니다.

$$
\min_{\{m: p=E(mx)\}} \frac{\sigma(m)}{E(m)} \;=\; \max_{\{R^e \in X,\ p(R^e)=0,\ \sigma(R^e)>0\}} \frac{E(R^e)}{\sigma(R^e)} \tag{5.15}
$$

명시적인 공식은 payoff에 대한 $m$의 회귀로부터 나옵니다.

$$
m = E(m) + [p-E(m)E(x)]'\Sigma_x^{-1}[x-E(x)] + \varepsilon, \qquad \Sigma_x \equiv \mathrm{cov}(x,x') \tag{5.16}
$$

$\sigma^2(\varepsilon)\ge 0$이므로 바로 명시적 부등식이 나옵니다.

$$
\sigma^2(m) \ge [p-E(m)E(x)]'\Sigma_x^{-1}[p-E(m)E(x)] \tag{5.17}
$$

수익률의 경우와 완전히 평행하게, 이 경계선 위의 $m$들도 3분해로 나타낼 수 있습니다 (도출은 **부록 A.3**):

$$
m = x^\ast + we^\ast, \qquad e^\ast \equiv 1-\mathrm{proj}(1\mid X) = 1-E(x)'E(xx')^{-1}x \tag{5.18}
$$

이 구성은 8장에서 조건부/무조건부 프론티어를 다룰 때, 그리고 21장의 equity premium puzzle 논의에서 다시 등장하는 핵심 도구입니다.

{::nomarkdown}
<figure class="sketch-figure">
{% include sketches/cochrane-hj-bound.svg %}
<figcaption>그림 3. Hansen–Jagannathan Bound의 쌍대성: 수익률 평면의 최대 샤프비율(접선 기울기)이 할인인자 평면의 최소 변동성 경계(HJ 컵)를 결정한다.</figcaption>
</figure>
{:/nomarkdown}


---

## 2. Ch.6 — 할인인자·베타·평균-분산 프론티어의 관계

5장은 "할인인자가 있으면 $\Rightarrow$ 평균-분산 프론티어가 나온다"는 한쪽 방향만 보여줬습니다. 6장은 **양방향** 전체를 완성합니다. 아래 다섯 가지 명제가 이 장의 뼈대입니다.

1. $p=E(mx) \Rightarrow$ 베타표현 (참조변수로 $m, x^\ast, R^\ast$ 등 사용 가능)
2. $p=E(mx) \Rightarrow$ 평균-분산 프론티어 ($R^\ast$ 구성)
3. 평균-분산 프론티어 $\Rightarrow p=E(mx)$ ($m=a+bR^{mv}$)
4. 베타표현 $\Rightarrow p=E(mx)$ ($$m=b'f$$)
5. 프론티어 위의 수익률 $\Rightarrow$ 그 수익률을 참조변수로 하는 베타표현

### 2.1 할인인자 → 베타표현

$1=E(mR^i)$에서 출발해 봅시다.

$$
1 = E(mR^i) = E(m)E(R^i) + \mathrm{cov}(m,R^i)
$$

$\gamma \equiv 1/E(m)$로 두고 정리하면

$$
E(R^i) = \gamma + \underbrace{\left[\frac{-\mathrm{cov}(m,R^i)}{\mathrm{var}(m)}\right]}_{\beta_{i,m}}\underbrace{\left[\frac{-\mathrm{var}(m)}{E(m)}\right]}_{\lambda_m} \tag{6.1}
$$

즉 $m$ 자체를 팩터로 쓰는 단일-베타 표현이 곧바로 나옵니다. 예를 들어 소비기반모형 $m=\beta(c_{t+1}/c_t)^{-\gamma_{cr}}$을 쓰면, "기대수익률은 소비성장률에 대한 베타에 선형이다"라는 명제와 동치가 됩니다. 이때 $$\lambda_m<0$$이어야 하는데(소비가 늘 때 수익도 높은 자산은 한계효용 $m$과는 음의 상관), 이는 자유 파라미터가 아니라 $m$의 분산/평균의 비율로 **고정**됩니다.

**팩터가 payoff/수익률로도 표현될 수 있다는 점이 중요합니다.** $m$을 payoff 공간 $X$ 위로 사영한 $x^\ast=\mathrm{proj}(m\mid X)$, 그리고 그 수익률 $R^\ast$ 역시 팩터로 쓸 수 있습니다 (도출은 **부록 A.4**):

$$
E(R^i) = \gamma + \beta_{i,x^\ast}\lambda_{x^\ast}, \qquad E(R^i) = \gamma + \beta_{i,R^\ast}\big[E(R^\ast)-\gamma\big] \tag{6.2}
$$

$R^\ast$ 자신에게 (6.2)를 적용하면 $E(R^\ast) = \gamma - \mathrm{var}(R^\ast)/E(R^\ast)$가 나오는데, 이는 $R^\ast$가 프론티어의 **하단(비효율적)** 구간에 있다는 사실과 정확히 일치합니다 — $R^\ast$의 팩터 위험프리미엄이 **음수**라는 것이죠.

*주의할 특수 케이스*: $E(m), E(x^\ast), E(R^\ast)$가 0이면 나눗셈이 불가능합니다(무한 무위험이자율이라는 병리적 경우). $\mathrm{var}(m)$이 0인 경우(완전 위험중립)에도 공분산→베타 변환이 무너집니다.

### 2.2 평균-분산 프론티어 → 할인인자와 베타표현

**정리.** $R^{mv}=R^\ast+wR^{e\ast}$가 평균-분산 프론티어 위에 있고 무위험이자율이 아니라면(무위험자산이 없을 땐 constant-mimicking-portfolio 수익률이 아니라면), $m=a+bR^{mv}$ 형태의 할인인자가 존재한다.

기하학적으로: $x^\ast(\propto R^\ast)$는 payoff 평면에 수직입니다. 프론티어 위의 임의의 $R^{mv}$를 늘렸다(b배) 줄였다(1벡터를 a만큼 빼서) 하면 $R^{e\ast}$ 성분을 상쇄시켜서 다시 $x^\ast$ 방향으로 돌아올 수 있습니다. $R^{mv}$가 프론티어 밖에 있었다면(즉 $n\neq0$ 성분이 있었다면) 아무리 늘리고 줄여도 $n$ 방향의 성분은 없앨 수 없으므로 $x^\ast$로 돌아올 수 없습니다. (대수적 증명: **부록 A.4**.)

같은 논리를 **베타표현**에도 직접 적용할 수 있습니다.

**정리.** $R^{mv}$가 평균-분산 효율적이고 최소분산 수익률이 아니라면,

$$
E(R^i) = \gamma_{R^{mv}} + \beta_{i,R^{mv}}\big[E(R^{mv})-\gamma_{R^{mv}}\big] \tag{6.3}
$$

이는 Roll (1977)과 Hansen and Richard (1987)의 유명한 정리입니다. ($\gamma_{R^{mv}}$ 표기는 참조수익률마다 제로베타율이 다를 수 있음을 강조하기 위함입니다.)

### 2.3 팩터모형과 할인인자의 동치

이 장에서 가장 중요한 결과일 것입니다: **베타 가격결정 모형 $\iff$ 할인인자에 대한 선형모형**.

$$
E(R^i) = \gamma + \lambda'\beta_i \quad\Longleftrightarrow\quad m = a+b'f \tag{6.4}
$$

$$m=a+b'f$$에서 출발해 절편을 포함한 회귀의 기울기 $\beta_i=\Sigma_f^{-1}\operatorname{Cov}(f,R^i)$를 씁니다. 여기서 $\Sigma_f=\operatorname{Var}(f)$는 가역이고 $E(m)\ne0$이라고 가정합니다. 그러면 다음 대응을 얻습니다.

$$
\gamma=\frac{1}{E(m)}=\frac{1}{a+b'E(f)},\qquad \lambda=-\gamma\Sigma_f b. \tag{6.5}
$$

팩터의 평균을 0으로 맞추면 $a=E(m)$으로 둘 수 있습니다. 거래되는 팩터가 총수익률이라면 그 위험프리미엄은 $E(f_j)-\gamma$이고, 초과수익률이라면 $E(f_j)$입니다. 일반적인 대응 관계와 역변환은 부록 A.5에서 유도합니다.

**팩터-모방 포트폴리오(factor-mimicking portfolio).** 팩터 $f$가 직접 거래 가능한 자산이 아닐 때는, $f^\ast = \mathrm{proj}(f\mid X)$ (payoff), 또는 이를 정규화한 수익률 버전을 대신 쓸 수 있습니다. $x^\ast=\mathrm{proj}(m\mid X)$가 $m$의 모든 가격결정 정보를 담고 있는 것과 완전히 같은 논리로, $f^\ast$는 원래 팩터 $f$와 동일한 가격결정 함의를 가지면서 데이터로 직접 관측 가능하다는 장점이 있습니다.

### 2.4 무위험이자율의 세 가지 대응물

무위험자산이 없는 경제에서는, "무위험이자율"이 하던 역할을 대신할 세 가지 서로 다른 수익률이 필요합니다. 모두 $R^\ast+wR^{e\ast}$ 형태로 표현되지만 $w$가 다릅니다.

| 이름 | 정의 | $R^\ast+wR^{e\ast}$에서 $w$ | 무위험자산 있을 때 |
|---|---|---|---|
| 제로베타수익률 $R^\gamma$ | $R^\ast$와 무상관인 MV효율적 수익률 | $\dfrac{\mathrm{var}(R^\ast)}{E(R^\ast)E(R^{e\ast})}$ | $R^f$로 수렴 |
| 최소분산수익률 $R^{\min\,var}$ | 분산을 최소화하는 수익률 | $\dfrac{E(R^\ast)}{1-E(R^{e\ast})}$ | $R^f$로 수렴 |
| 상수모방포트폴리오 $\hat R$ | $\mathrm{proj}(1\mid X)$의 수익률 | $\dfrac{E(R^{\ast2})}{E(R^\ast)}$ | $R^f$로 수렴 |

무위험자산이 존재하면 셋 모두 $R^f = R^\ast + R^fR^{e\ast}$로 일치합니다(**부록 A.6**에서 이 수렴을 보입니다). 무위험자산이 없으면 셋은 서로 다른 값이며, 특히 **상수모방포트폴리오 수익률**로는 할인인자를 만들 수 없고(2.2의 정리에서 제외되는 케이스), **최소분산수익률**로는 단일-베타 표현을 만들 수 없습니다(2.2의 두 번째 정리에서 제외되는 케이스). 이 두 예외는 각각 $E(m)=0$과 무한 제로베타율이라는 병리적 상황에 대응됩니다.


---

## 3. Ch.7 — 존재정리·동등성정리의 함의

이 장은 수식보다 **해석**이 중심입니다. 5~6장의 정리들이 실제로 무엇을 뜻하는지, 실증분석을 어떻게 바꿔놓는지를 다룹니다.

**할인인자의 존재와 모형 검정.** 유한차원의 지급공간에서 일물일가 법칙을 만족하는 선형 가격함수는 $p(x)=E(mx)$로 표현할 수 있습니다. 여기서 얻은 $m$에 양수라는 보장은 없습니다. 무차익 조건이나 특정한 소비·시장 수익률로 $m$을 표현할 수 있다는 가정은 더 강한 제약입니다. Roll(1977)의 지적처럼 CAPM 검정의 핵심은 시장포트폴리오가 효율적인지에 있습니다.

**사전과 사후의 차이.** 같은 표본으로 포트폴리오를 고르고 가격오차까지 평가하면 표본 안에서만 잘 맞는 조합을 찾기 쉽습니다. 시점별로 당시 이용할 수 있던 자료만 써서 비중을 정하고, 다음 기간에 성과를 평가하는 이유입니다.

**팩터 낚시(factor fishing)에 대한 규율.** 그렇다면 무엇이 사후적으로 낚아 올린(fished) 모형과 진짜 모형을 가르는가? 저자가 제시하는 두 축은 (1) 이론에 기반한 팩터 선택, (2) 표본 밖(out-of-sample) 안정성 검증입니다. 다만 저자 스스로도 인정하듯 둘 다 실천이 쉽지 않습니다 — 이론은 보통 어떤 변수를 우변에 넣어야 하는지에 대해 침묵하거나 너무 관대하고("APT/ICAPM은 낚시 면허증이다" — Fama, 1991), 표본 밖 검증은 모형이 불안정하다는 걸 밝혀낼 때쯤엔 이미 표본 밖이 남아있지 않습니다.

**합동가설 문제(joint hypothesis problem).** "차익거래 기회가 없다"는 것과 "시장이 효율적/합리적이다"는 것은 다른 이야기입니다. 어떤 이상현상(anomaly)도 진짜 차익거래를 문서화하지 못하는 한, 그것을 설명하는 "합리적인" 할인인자가 항상 존재할 수 있습니다. 시장이 "비합리적"이려면, 가격을 만드는 할인인자가 실물경제의 한계대체율과 **단절**되어 있어야 하는데 — 이는 결국 다시 할인인자의 경제 모형을 specify하고 검정하는 문제로 돌아옵니다. Fama (1970)의 표현으로는, 모든 효율성 검정은 "효율성 + 균형모형"에 대한 **합동** 검정입니다.

**팩터의 개수는 의미 없는 질문이다.** $$m=b'f$$가 유일한 표현이 아니므로("몇 개의 팩터가 필요한가?"), 다중-팩터 모형을 하나의 팩터($$m=b'f$$ 자체, 혹은 그 모방 포트폴리오 $x^\ast$나 $R^\ast$)로 항상 축약할 수 있고, 반대로 팩터를 인위적으로 쪼개서 개수를 늘릴 수도 있습니다. 팩터의 "개수"보다 중요한 건 팩터가 경제적으로 잘 해석되는지 여부입니다.

**할인인자 언어가 승리한 이유.** 역사적으로 초기 자산가격결정이론(Markowitz 1952)은 축을 "IBM 주식", "GM 주식"이 아니라 포트폴리오의 **평균과 분산**으로 잡았습니다 — 효용을 소비가 아니라 평균/분산에 대해 정의한 것이죠. 저자는 이것이 역사적 우연이며, 상태-조건부 소비를 축으로 잡는 것(할인인자 접근)이 훨씬 자연스러운 미시경제학적 사상(mapping)이라고 봅니다. 할인인자 언어의 실질적 이점은 (1) 채권·옵션·주식을 포함해 **모든 자산**에 하나의 방정식 $p=E(mx)$로 접근 가능하다는 점, (2) 무차익조건($$m>0$$)을 손쉽게 부가할 수 있다는 점, (3) 다기간모형으로 자연스럽게 확장된다는 점($p_t = E_t\sum_j m_{t,t+j}x_{t+j}$)입니다.

<div class="hand-note warn">
  <div class="hand-note-title">⚠️ Ch.7 핵심 경고 — "표본 안에서 100% 맞는 팩터"의 함정</div>
  <p>일물일가만 성립해도 사후적으로 프론티어 포트폴리오 하나만 골라 팩터로 쓰면 가격오차는 수학적으로 0이 됩니다! 따라서 실증 연구에서 진짜 중요한 건 "맞는 팩터를 찾았다"가 아니라 <strong>"그 팩터가 경제 이론에 뿌리를 두고 표본 밖에서도 버티는가?"</strong>입니다.</p>
</div>

---


## 4. Ch.8 — 조건부 정보(Conditioning Information)

지금까지 슬쩍 넘어간 문제가 있습니다: 진짜 가격결정식은 조건부입니다.

$$
p_t = E_t(m_{t+1}x_{t+1})
$$

여기서 $E_t$는 투자자의 시점 $t$ 정보집합에 대한 조건부기댓값입니다. 지급액이 시점별로 독립이어도 할인인자와 지급액의 곱이 현재 정보와 무관하다는 보장은 없습니다.

문제는 우리가 투자자들이 실제로 보는 정보집합을 관측할 수 없다는 것입니다(Hayek 1945의 통찰과 같은 맥락). 그렇다고 조건부 분포를 명시적으로 모델링하면 파라미터 수가 폭발합니다. 이 장의 해법은 **조건부 분포를 모델링하지 않고도, 무조건부 모멘트만으로 조건부 정보의 함의를 담아내는 것**입니다.

### 4.1 Scaled Payoff와 관리된 포트폴리오(Managed Portfolio)

가장 단순한 방법은 **conditioning down**입니다. $p_t=E_t(m_{t+1}x_{t+1})$의 양변에 무조건부 기댓값을 취하면

$$
E(p_t) = E(m_{t+1}x_{t+1}) \tag{8.1}
$$

여기에 반복기댓값의 법칙(law of iterated expectations, $E(E_t(x))=E(x)$)을 쓰면 됩니다. 하지만 이보다 훨씬 강력한 트릭이 있습니다: 시점-$t$에 관측되는 임의의 도구변수(instrument) $z_t$를 가격과 payoff **양변에 곱한 뒤** 무조건부 기댓값을 취하는 것입니다.

$$
E(p_t z_t) = E(m_{t+1}x_{t+1}z_t) \tag{8.2}
$$

이는 단순히 conditioning down한 것과는 **다른, 추가적인** 함의를 줍니다. (8.2)를 새로운 payoff $x=x_{t+1}z_t$, 가격 $p=E(p_tz_t)$에 대한 $p=E(mx)$로 재해석하면, 지금까지 개발한 모든 자산가격결정 이론을 그대로 적용할 수 있습니다.

이 해석이 그럴듯한 이유는, $z_tx_{t+1}$가 정확히 **관리된 포트폴리오(managed portfolio)**의 payoff이기 때문입니다: $z_t$가 높을 때 더 많이 사고 낮을 때 덜 사는 동적 전략을 쓰는 투자자는, 매 시점 $z_tp_t$ 달러를 넣고 다음 시점 $z_tx_{t+1}$ 달러를 받습니다. size, beta, book/market으로 정렬한 포트폴리오들이 전부 이런 관리된 포트폴리오의 예입니다 — 매년 구성종목이 바뀌니까요.

**요약하면**: 조건부 정보를 반영하는 방법은 잘 고른 관리된 포트폴리오 payoff를 몇 개 추가하고, 그다음엔 조건부 정보 같은 건 들어본 적 없다는 듯 무조건부 모멘트만으로 진행하는 것입니다.

### 4.2 Scaled Return으로 충분한 이유

$y_{t+1}=m_{t+1}x_{t+1}-p_t$라 합시다. $y_{t+1}$이 적분 가능하다면 현재 정보로 정할 수 있는 **모든 유계 변수** $z_t$에 대해 $E(y_{t+1}z_t)=0$인 것과 $E(y_{t+1}\mid I_t)=0$인 것은 동치입니다. 실제 분석에서 몇 개의 도구변수만 확인하면 조건부 제약 중 일부만 검사한 셈입니다.

$$
E(p_t) = E(m_{t+1}x_{t+1}) \;\forall x_{t+1}\in X_{t+1} \quad\Longleftrightarrow\quad p_t=E(m_{t+1}x_{t+1}\mid I_t) \tag{8.3}
$$

실전에서는 물론 무한히 많은 도구변수를 쓸 수 없으니, 자산이나 포트폴리오를 신중하게(그러나 다소 임의적으로) 골라 쓰는 것과 완전히 같은 방식으로, 도구변수도 신중하게 몇 개만 골라 씁니다.

### 4.3 조건부 모형과 무조건부 모형

**조건부 가격결정식을 평균 내는 일과 모형의 형태를 유지하는 일은 다릅니다.** 반복기댓값의 법칙으로 $E(p_t)=E(m_{t+1}x_{t+1})$는 성립합니다. 그러나 시변 계수를 상수로 바꾼 같은 형태의 팩터모형이 따라오지는 않습니다.

- $$m_{t+1}=a_t+b_t'f_{t+1}$$, $p_t=E_t(m_{t+1}x_{t+1})$ $\nRightarrow$ 상수 $a,b$가 존재해서 $$m_{t+1}=a+b'f_{t+1}$$, $E(p_t)=E(m_{t+1}x_{t+1})$
- 조건부 기대수익률 식 $$E_t(R_{t+1})=\beta_t'\lambda_t$$ $\nRightarrow$ 무조건부 $$E(R_{t+1})=\beta'\lambda$$
- **조건부** 평균-분산 효율성 $\nRightarrow$ **무조건부** 평균-분산 효율성

아래의 프론티어 비교에서는 투자자가 관측할 수 있는 정보로 비중을 조절하는 전략도 허용합니다.

CAPM으로 예를 들어봅시다. $m=a_t-b_tR_{t+1}^W$가 $R^W$(시장수익률)와 무위험자산을 정확히 가격결정하도록 $a_t,b_t$를 풀면

$$
a_t = \frac{1}{R_t^f} + b_tE_t(R_{t+1}^W), \qquad b_t = \frac{E_t(R_{t+1}^W)-R_t^f}{R_t^f\,\sigma_t^2(R_{t+1}^W)} \tag{8.4}
$$

가 나옵니다. 조건부 평균, 분산, 무위험수익률이 달라지면 계수도 달라질 수 있습니다. 예를 들어 $E(b_tR^W_{t+1})$에는 평균끼리의 곱 이외에 공분산 항이 남습니다. 그래서 계수에 단순히 평균을 넣어서는 일반적으로 같은 가격을 얻지 못합니다.

**평균-분산 프론티어의 조건부/무조건부 관계는 특히 반직관적입니다.** 반복기댓값의 법칙 때문에 "조건부 $\Rightarrow$ 무조건부"일 것 같지만, 실제로는 **정반대**입니다.

> 무조건부 프론티어 위에 있으면 $\Rightarrow$ 조건부 프론티어 위에 있다. (역은 성립하지 않는다.)

이는 5장의 직교분해 $R^{mv}=R^\ast+wR^{e\ast}$로 아주 깔끔하게 보입니다. 반복기댓값의 법칙 덕분에 **동일한** $x^\ast, R^\ast, R^{e\ast}$가 조건부·무조건부 가격/평균을 모두 대표합니다. 조건부 프론티어는 $w$가 시점-$t$ 정보집합에 속한 **임의의 (시간에 따라 변하는) 값**이어도 되지만, 무조건부 프론티어는 $w$가 **상수**여야 합니다. 상수는 당연히 정보집합에 속하지만 그 역은 아니므로, 무조건부 효율성(관리된 포트폴리오 포함)이 조건부 효율성보다 엄격히 강한 조건임을 바로 알 수 있습니다. (**부록 A.7**에 브루트포스 논증도 정리했습니다.)

**Hansen–Richard Critique.** 조건부 선형 팩터모형은 투자자의 (관측 불가능한) 정보집합에 대해서만 정의되는데, 우리는 그보다 성긴 정보집합밖에 관측할 수 없습니다. 그래서 조건부 선형 팩터모형은 **원칙적으로 검정 불가능**합니다. Roll Critique(부 포트폴리오를 관측할 수 없다)에 대응하는, "투자자 정보집합을 관측할 수 없다"는 비판입니다.

{::nomarkdown}
<figure class="sketch-figure">
{% include sketches/cochrane-cond-uncond.svg %}
<figcaption>그림 4. 무조건부 프론티어가 조건부 프론티어의 부분집합인 이유(왼쪽)와 도구변수 z_t를 곱한 관리된 포트폴리오 원리(오른쪽)</figcaption>
</figure>
{:/nomarkdown}

### 4.4 Scaled Factor: 부분적 해법

완전한 해법은 아니지만 실무적으로 유용한 절충안은, 계수 자체를 도구변수의 선형함수로 모델링하는 것입니다: $$a_t=a'z_t$$, $$b_t = b'z_t$$. 이렇게 하면

$$
m_{t+1} = a'z_t + b'z_t f_{t+1} = a'z_t + b'(z_t f_{t+1}) \tag{8.5}
$$

즉 원래 "시변 계수를 가진 1-팩터 모형"이 "고정 계수를 가진 다(多)-팩터 모형"으로 바뀝니다 — 새 팩터는 $z_t$, $f_{t+1}$, 그리고 이 둘의 곱 $z_tf_{t+1}$입니다. 계수가 이제 고정이므로 무조건부 모멘트를 그대로 쓸 수 있습니다. 여러 팩터·여러 도구를 쓸 경우 이는 Kronecker product로 깔끔하게 표기됩니다: $$m_{t+1}=b'(f_{t+1}\otimes z_t)$$.

---


## 5. Ch.9 — 팩터 가격결정 모형(Factor Pricing Models)

지금까지는 순수하게 형식적인 틀이었습니다. 9장은 이 틀 안에 **구체적인 경제 모형**을 채워 넣습니다. 모든 팩터모형은 결국

$$
m_{t+1} = \beta\frac{u'(c_{t+1})}{u'(c_t)} \approx a+b'f_{t+1}
$$

에서 한계효용성장률 $$u'(c_{t+1})/u'(c_t)$$을 관측 가능한 다른 변수 $f$로 대체하려는 시도입니다. 유도는 항상 두 가지를 목표로 합니다: (1) 어떤 변수가 한계효용의 좋은 대리변수인지 **식별**하고, (2) 그 관계가 **선형**임을 정당화하는 것.

### 5.1 CAPM: 네 가지 유도

CAPM은 $m=a+bR^W$ ($R^W$: 부(wealth) 포트폴리오 수익률)입니다. 이를 얻는 네 가지 서로 다른 경로를 살펴봅니다 — 어떤 가정이 다른 가정으로 대체 가능한지 보는 것 자체가 교육적입니다.

**① 2기간, 이차효용(Quadratic Utility).** 노동소득이 없는 투자자가 $U=-\tfrac12(c^\ast-c_t)^2-\tfrac12\beta E(c^\ast-c_{t+1})^2$를 최대화한다고 합시다. 한계대체율은

$$
m_{t+1} = \beta\frac{u'(c_{t+1})}{u'(c_t)} = \beta\frac{c^\ast-c_{t+1}}{c^\ast-c_t}
$$

이차효용은 한계효용을 소비에 대해 **선형**으로 만들어 줍니다(선형성 목표 달성). 2기간이므로 $t+1$기에 전부 소비하니 $c_{t+1}=W_{t+1}=R_{t+1}^W(W_t-c_t)$로 대체할 수 있고(대리변수 목표 달성), 정리하면 $m_{t+1}=a_t-b_tR_{t+1}^W$ 형태가 나옵니다 (완전한 전개는 **부록 A.8**).

**② 지수효용(CARA) + 정규분포.** $u(c)=-e^{-\alpha c}$이고 소비가 정규분포를 따르면 $Eu(c)=-e^{-\alpha E(c)+(\alpha^2/2)\sigma^2(c)}$입니다. 위험자산에 대한 투자액 $y$의 1계조건을 풀면

$$
E(R)-R^f = \alpha\,\mathrm{cov}(R,R^W) \tag{9.1}
$$

이 나오고, 이를 시장수익률 자체에 적용하면 $E(R^W)-R^f=\alpha\sigma^2(R^W)$ — 시장위험프리미엄을 위험회피계수 $\alpha$에 직접 연결하는 버전의 CAPM입니다.

**③ 동적계획법: 무한기간 + 이차 가치함수.** 2기간 가정이 비현실적이므로, 무한기간 문제를 가치함수 $V(W_t)$를 통해 "2기간처럼" 다룹니다. 벨만방정식은

$$
V(W_t) = \max_{c_t,w_t}\; u(c_t) + \beta E_t V(W_{t+1})
$$

1계조건에서 $$m_{t+1}=\beta V'(W_{t+1})/u'(c_t)$$가 나옵니다(포락선 정리로 $$u'(c_t)=V'(W_t)$$). 수익률이 i.i.d.이고 효용함수가 이차형이면, **가치함수도 이차형**이 된다는 것을 함수방정식을 직접 풀어서(guess-and-verify) 보일 수 있습니다(**부록 A.9**). 가치함수가 이차형이면 $$V'$$은 선형이 되어 다시 $m_{t+1}=a_t-b_tR^W_{t+1}$을 얻습니다. 이 유도가 중요한 이유는, "부 자체가 효용함수에 들어간다"는 다소 부자연스러운 가정이, 사실은 "이자율 일정 + 수익률 i.i.d. + 노동소득 없음"이라는 훨씬 검증 가능한(그리고 명백히 비현실적인) 가정으로부터 나온다는 것을 명확히 보여주기 때문입니다.

**④ 로그효용.** $u(c)=\ln c$이면, 부(전체 소비흐름에 대한 청구권)의 가격이 소비에 정확히 비례합니다: $p_t^W = \frac{\beta}{1-\beta}c_t$. 이로부터 부 포트폴리오 수익률이 소비성장률에 정확히 비례하게 되어

$$
m_{t+1} = \frac{1}{R_{t+1}^W} \tag{9.2}
$$

라는 **비선형이지만 매우 깨끗한** 관계가 나옵니다. 로그효용은 "소득효과와 대체효과가 정확히 상쇄"되는 특수성 때문에 이런 결과가 나옵니다. 흥미롭게도 이 버전은 **조건부·무조건부 모두** 성립합니다 (계수가 없으므로 conditioning down 문제가 애초에 발생하지 않습니다).

#### 선형화 기법 세 가지

④는 변수는 맞게 골랐지만($R^W$) 함수형이 비선형입니다. 비선형 $m=g(f)$를 선형 $m\approx a+bf$로 만드는 표준 트릭 세 가지:

- **테일러 전개**: $$m_{t+1}\approx g(E_t f_{t+1}) + g'(E_tf_{t+1})(f_{t+1}-E_tf_{t+1})$$
- **연속시간 극한**: 확산과정은 국소적으로 정규분포이므로, 이토의 보조정리를 적용하면 이산시간에서는 근사인 것이 연속시간에서는 **정확한** 선형화가 됩니다.
- **Stein's Lemma**: $f, R$이 이변량정규이고 $g$가 미분가능, $$E\lvert g'(f)\rvert<\infty$$이면 $$\mathrm{cov}[g(f),R]=E[g'(f)]\,\mathrm{cov}(f,R)$$. 이 보조정리 하나로 $\mathrm{cov}(g(f),\cdot)$를 전부 $\mathrm{cov}(f,\cdot)$로 바꿔치기할 수 있습니다(적용 예시는 **부록 A.10**).

다만 로그효용 CAPM에는 Stein's Lemma를 적용할 수 없다는 흥미로운 함정이 있습니다 — $R^W$가 정규분포를 따른다면 $E(1/R_{t+1}^{W2})$가 발산하기 때문입니다(로그효용 소비자는 절대 음의 소비를 선택하지 않으므로 $R^W$가 정규분포일 수 없다는 사실과 정합적입니다).

### 5.2 ICAPM (Intertemporal CAPM)

CAPM의 결정적 가정은 "가치함수가 부(wealth)에만 의존한다"는 것이었습니다. Merton의 ICAPM은 이를 완화해서, 가치함수가 미래의 투자기회(수익률 분포)에 영향을 주는 **상태변수(state variable)** $z_t$에도 의존하도록 합니다: $V(W_t,z_t)$.

$$
m_{t+1} = \beta\frac{V_W(W_{t+1},z_{t+1})}{V_W(W_t,z_t)}
$$

연속시간으로 옮겨 선형화하면(전개는 **부록 A.11**), 기대초과수익률이 **부에 대한 공분산**과 **상태변수에 대한 공분산** 두 부분으로 나뉩니다.

$$
E_t(R_{t+1}^i) - R_t^f \approx \mathrm{rra}_t\,\mathrm{cov}_t\!\left(R_{t+1}^i,\frac{W_{t+1}}{W_t}\right) + \lambda_t^z\,\mathrm{cov}_t(R_{t+1}^i, z_{t+1}) \tag{9.3}
$$

여기서 상대위험회피계수는 $$\mathrm{rra}_t \equiv -WV_{WW}(W_t,z_t)/V_W(W_t,z_t)$$입니다. 직관적으로: 긴 투자기간을 가진(그리고 로그효용보다 위험회피적인) 투자자는 미래 투자기회가 나빠진다는 뉴스를 싫어하므로, 그런 뉴스가 왔을 때 수익이 좋은 자산을 헤지 수단으로 선호합니다 — 이 선호가 시장베타 외에 **추가적인 위험프라이싱**을 만들어냅니다.

### 5.3 CAPM/ICAPM에 대한 코멘트 (요약)

- **조건부인가 무조건부인가?**: 2기간 이차효용 유도는 조건부 CAPM을 줍니다. 로그효용 버전은 조건부·무조건부 모두 성립하지만, 선형화하는 순간 다시 시변 계수 문제가 생깁니다.
- **옵션도 가격결정하는가?**: 이차효용·로그효용 버전(비선형 원형)은 원칙적으로 모든 payoff에 적용되지만, 정규분포를 가정해 선형화하는 순간 옵션처럼 비정규분포 payoff에는 적용할 수 없습니다.
- **왜 굳이 선형화하는가?**: 과거엔 비선형모형 추정이 어려워서였지만, GMM이 등장한 지금은 그 이유가 많이 약해졌습니다.
- **부(wealth) 포트폴리오란?**: 로그효용 유도를 보면 "부"는 주식뿐 아니라 채권, 부동산, 인적자본까지 포함하는 매우 포괄적인 개념임을 알 수 있습니다 — 흔히 쓰는 "시가총액가중 주가지수"는 이에 대한 매우 거친 대리변수입니다.
- **소비기반모형의 특수사례일 뿐**: CAPM·ICAPM 모두 여전히 $$m_{t+1}=\beta u'(c_{t+1})/u'(c_t)$$이며, 다만 다른 변수로 소비를 대체할 수 있는 **추가 가정**을 얹은 것입니다. 그래서 "소비기반모형은 안 통하니 CAPM을 쓴다"는 논리는 자기모순입니다 — CAPM이 성립하려면 소비기반모형도 (그 추가가정 하에서) 성립해야 합니다.
- **상태변수의 정체성**: ICAPM은 상태변수가 정확히 무엇인지 말해주지 않기 때문에 "낚시 면허증"이라는 비판(Fama 1991)을 받습니다. 다만 최소한 상태변수는 **무언가를 예측**해야 한다는 제약은 있습니다.
- **포트폴리오 직관**: 포트폴리오에 자산 $i$를 $\varepsilon$만큼 추가하면 평균은 $\varepsilon E(R^i-R^f)$, 분산은 $2\varepsilon\,\mathrm{cov}(R^W,R^i)$만큼 늘어납니다. 최적에서는 이 비용-편익이 모든 자산에 대해 같아야 하므로 기대초과수익 $\propto$ 공분산(베타)이라는 결론이 바로 나옵니다.

### 5.4 APT (Arbitrage Pricing Theory)

APT는 완전히 다른 출발점을 취합니다 — 효용함수가 아니라 **수익률의 통계적 공행(共行) 구조**에서 시작합니다.

$$
x^i = a_i + \beta_i'f + \varepsilon^i, \qquad E(\varepsilon^i)=0,\; E(f\varepsilon^i)=0 \tag{9.4}
$$

잔차끼리 무상관이면 자산의 공분산행렬은 $$B\operatorname{Var}(f)B'+D$$입니다. $B$의 각 행은 $$\beta_i'$$이고 $D$는 잔차분산을 담은 대각행렬입니다. 첫 항의 순위는 팩터 수 이하이지만 모든 잔차분산이 양수라면 전체 행렬은 양의 정부호입니다.

**잔차가 정확히 0인 경우.** $\tilde f=f-E(f)$라 두면 $$x^i=E(x^i)1+\beta_i'\tilde f$$입니다. 상수 지급과 팩터가 거래 가능하다고 가정하고 일물일가 법칙을 적용합니다. 수익률 식의 베타는 가격을 1로 정규화한 지급액의 노출입니다.

$$
p(x^i) = E(x^i)p(1) + \beta_i'p(\tilde f) \quad\Longrightarrow\quad E(R^i) = R^f + \beta_i'\lambda \tag{9.5}
$$

가 나옵니다. 문제는 현실에서는 잔차가 정확히 0이 아니라는 것입니다.

**근사 APT.** 상수항까지 포함한 설명 부분을 $$\hat x^i=a_i+\beta_i'f$$라고 쓰겠습니다. 잔차의 분산이 작다고 해서 그 가격이 항상 작다고 말할 수 있을까요? 잔차의 가격 $E(m\varepsilon^i)$은 할인인자와 잔차의 공분산입니다. 따라서 잔차와 함께 할인인자의 변동성도 살펴야 합니다.

**가격오차의 상한.** 모든 경우에 $\sigma^2(m)\le A$라면 코시–슈바르츠 부등식으로 다음을 얻습니다. 최대 샤프비율은 $\sigma(m)/E(m)$의 하한을 주며, 여기서 필요한 상한은 별도 가정입니다.

$$
\lvert p(x^i)-p(\hat x^i)\rvert \le \sqrt{A}\,\sigma(\varepsilon^i)\longrightarrow 0 \quad\text{if }\sigma(\varepsilon^i)\to0. \tag{9.6}
$$

### 5.5 APT vs. ICAPM

둘은 자주 혼동되지만 논리적으로 독립적입니다. **공분산행렬의 통계적 팩터구조**(높은 시계열 $R^2$)는 APT를 함의할 수 있지만, ICAPM에서는 팩터가 수익률의 공분산구조를 설명할 필요가 전혀 없습니다(시계열 $R^2$가 낮아도 됩니다) — 상태변수는 미래 수익률을 **예측**하기만 하면 됩니다. 실무적으로 더 중요한 차이는 팩터를 고르는 **영감의 출처**입니다: APT는 공분산행렬의 통계분석(요인분석)에서 출발하고, ICAPM은 미래 투자기회를 예측하는 거시경제 상태변수에서 출발합니다. 저자는 Fama–French(1993) 3팩터모형을 예로 들며, "이론적으로는" ICAPM으로 소개되지만 팩터가 테스트자산과 같은 방식(size, book/market)으로 정렬된 포트폴리오이고 시계열 $R^2$가 90%를 넘는다는 점에서 실질적으로는 APT에 훨씬 가깝다고 지적합니다.

<div class="hand-note tip">
  <div class="hand-note-title">✏️ ICAPM vs APT, 한 줄로 안 헷갈리게 구분하기!</div>
  <p><strong>APT</strong> = "여러 종목이 <em>같이 흔들리는</em> 공통 요인을 뽑자 (높은 시계열 $R^2$가 무기!)"<br>
  <strong>ICAPM</strong> = "<em>미래의 경기·투자기회</em>를 미리 알려주는 상태변수를 뽑자 (예측력이 무기!)"</p>
</div>

---


## 마무리 — 5개 장이 어떻게 이어지는가

전체를 한 문장으로 요약하면: **5~6장**은 "할인인자, 베타표현, 평균-분산 프론티어가 사실은 하나다"라는 순수 형식적 동치성을 증명하고, **7장**은 이 동치성이 실증분석의 관점에서 왜 중요한지(=아무 모형이나 항상 베타표현을 갖는다는 점) 해석하며, **8장**은 이 모든 논의가 원래 조건부로 이루어져야 함에도 무조건부 모멘트만으로 다룰 수 있는 방법을 제공하고, **9장**은 마지막으로 추상적인 $$m=a+b'f$$ 틀 안에 CAPM·ICAPM·APT라는 구체적 내용을 채워 넣습니다.

기억할 만한 지도(map)를 하나 그려보면:

$$
\underbrace{p=E(mx)}_{\text{할인인자}} \;\overset{x^\ast=\mathrm{proj}(m|X)}{\Longleftrightarrow}\; \underbrace{R^{mv}=R^\ast+wR^{e\ast}}_{\text{평균-분산 프론티어}} \;\overset{R^{mv}\text{를 참조수익률로}}{\Longleftrightarrow}\; \underbrace{E(R^i)=\gamma+\beta_i\lambda}_{\text{베타표현}}
$$

그리고 CAPM·ICAPM·APT는 전부 이 삼각형의 "할인인자" 꼭짓점에, 서로 다른 경제적 가정(효용함수 형태 + 근사/선형화 기법, 또는 통계적 팩터구조)으로 특정 함수형을 대입한 특수 사례입니다.

---


## 부록 (Appendix): 증명

### A.1 — 평균-분산 프론티어의 라그랑지안 도출 (§1.2)

$$\min_w w'\Sigma w \text{ s.t. } w'E=\mu,\ w'1=1$$의 라그랑지안을

$$
\mathcal L = w'\Sigma w - 2\lambda(w'E-\mu) - 2\delta(w'1-1)
$$

로 잡으면(승수를 $2\lambda,2\delta$로 스케일링한 것은 이후 계산을 깔끔하게 하기 위함), 1계조건은

$$
2\Sigma w - 2\lambda E - 2\delta 1 = 0 \;\Longrightarrow\; w = \Sigma^{-1}(\lambda E+\delta 1)
$$

두 제약식에 대입합니다.

$$
E'w = \lambda(E'\Sigma^{-1}E)+\delta(E'\Sigma^{-1}1) = \lambda A+\delta B = \mu
$$

$$
1'w = \lambda(1'\Sigma^{-1}E)+\delta(1'\Sigma^{-1}1) = \lambda B+\delta C = 1
$$

행렬형태 $\begin{pmatrix}A&B\\\\B&C\end{pmatrix}\begin{pmatrix}\lambda\\\\\delta\end{pmatrix}=\begin{pmatrix}\mu\\\\1\end{pmatrix}$를 크래머 공식으로 풀면

$$
\lambda = \frac{C\mu-B}{AC-B^2}, \qquad \delta = \frac{A-B\mu}{AC-B^2}
$$

$w=\Sigma^{-1}(\lambda E+\delta1)$에 대입하면 (5.8)이 바로 나옵니다. 분산은 $$w'\Sigma w = w'(\lambda E+\delta 1) = \lambda(w'E)+\delta(w'1) = \lambda\mu+\delta$$이므로

$$
w'\Sigma w = \frac{(C\mu-B)\mu + (A-B\mu)}{AC-B^2} = \frac{C\mu^2-2B\mu+A}{AC-B^2}
$$

로 (5.7)이 확인됩니다. $\blacksquare$

### A.2 — 직교분해 정리의 증명 (§1.3)

**한 가지 표기 주의**: 여기서 "직교(orthogonal)"는 $E(XY)=0$을 뜻하며, 이는 통계적 "무상관" $\mathrm{cov}(X,Y)=0$과 **다릅니다** ($E(X)$나 $E(Y)$가 0이 아닌 한 서로 다른 조건입니다). 이 구분을 놓치면 아래 A.6의 계산에서 혼란이 생깁니다.

**(i) $R^\ast\perp R^{e\ast}$.** $R^\ast=x^\ast/E(x^{\ast2})$이고 $x^\ast$는 임의의 payoff $y$에 대해 $p(y)=E(x^\ast y)$를 만족하므로, $R^{e\ast}$가 가격이 0인 초과수익률임을 이용하면

$$
E(R^\ast R^{e\ast}) = \frac{E(x^\ast R^{e\ast})}{E(x^{\ast2})} = \frac{p(R^{e\ast})}{E(x^{\ast2})} = \frac{0}{E(x^{\ast2})}=0
$$

같은 논리로 $R^\ast$는 **임의의** 초과수익률과 직교합니다.

**(ii) 분해의 존재.** 임의의 $w^i$에 대해 $n^i \equiv R^i - R^\ast - w^iR^{e\ast}$로 정의하면, $R^i, R^\ast$는 가격이 1(수익률)이고 $R^{e\ast}$는 가격이 0이므로 $n^i$의 가격은 $1-1-0=0$ — 즉 $n^i$는 자동으로 초과수익률입니다. (i)에 의해 임의의 초과수익률은 $R^\ast$와 직교하므로 $E(R^\ast n^i)=0$은 **어떤 $w^i$를 고르든** 항상 성립합니다.

**(iii) $E(n^i)=0$이 되도록 $w^i$ 선택.** $n^i$가 초과수익률이므로 $R^{e\ast}$의 정의적 성질(§1.2의 성질 4를 $R^e=n^i$에 적용)에 의해 $E(n^i)=E(R^{e\ast}n^i)$입니다. 따라서 $E(n^i)=0 \iff E(R^{e\ast}n^i)=0$ — 즉 $w^i$를 $E(n^i)=0$이 되도록 고르기만 하면 세 번째 직교조건도 자동으로 만족됩니다. $n^i$의 정의에서 $E(n^i)=E(R^i)-E(R^\ast)-w^iE(R^{e\ast})$는 $w^i$에 대해 아핀(affine)이고 $E(R^{e\ast})\neq0$(위험중립이 아닌 한)이므로

$$
w^i = \frac{E(R^i)-E(R^\ast)}{E(R^{e\ast})}
$$

로 유일하게 풀립니다. 이로써 존재성과 세 직교조건이 모두 확인되었습니다. $\blacksquare$

**무위험이자율 표현 (5.13)의 도출.** 성질 3($E(R^{\ast2})=E(R^\ast R)\;\forall R$)을 상수인 $R^f$에 적용하면 $E(R^{\ast2})=R^fE(R^\ast)$, 즉

$$
R^f = \frac{E(R^{\ast2})}{E(R^\ast)}
$$

무위험자산이 있으면 $1\in X$이므로 $1=\mathrm{proj}(1\mid X)=\mathrm{proj}(1\mid R^e)+\mathrm{proj}(1\mid R^\ast)=R^{e\ast}+\mathrm{proj}(1\mid R^\ast)$. 여기서 $\mathrm{proj}(1\mid R^\ast)$는 $1$을 $R^\ast$에 회귀한 계수 $E(R^\ast\cdot1)/E(R^{\ast2})=E(R^\ast)/E(R^{\ast2})=1/R^f$를 곱한 것이므로 $1=R^{e\ast}+R^\ast/R^f$, 양변에 $R^f$를 곱하면

$$
R^f = R^\ast + R^fR^{e\ast}
$$

### A.3 — Hansen–Jagannathan Bound의 도출 (§1.5)

**스칼라 형태 (5.14).** $R^e$가 초과수익률이므로 $0=E(mR^e)=E(m)E(R^e)+\mathrm{cov}(m,R^e)$. $\mathrm{cov}(m,R^e)=\rho_{m,R^e}\sigma(m)\sigma(R^e)$이고 $\lvert \rho\rvert\le1$이므로

$$
\frac{\lvert E(R^e)\rvert}{\sigma(R^e)} = \lvert \rho_{m,R^e}\rvert\frac{\sigma(m)}{E(m)} \le \frac{\sigma(m)}{E(m)}
$$

**행렬 형태 (5.16)-(5.17).** $p=E(mx)$를 만족하는 임의의 $m$을 $$\Sigma_x\equiv\mathrm{cov}(x,x')$$에 대해 다음처럼 회귀식으로 씁니다.

$$
m = E(m) + [x-E(x)]'\gamma + \varepsilon, \qquad \gamma \equiv \Sigma_x^{-1}[p-E(m)E(x)],\ E(\varepsilon)=E(\varepsilon x)=0
$$

이 $\gamma$가 실제로 가격을 재현하는지 확인해봅시다: $j$번째 자산에 대해

$$
E(mx_j) = E(m)E(x_j) + \sum_i\gamma_i\,\mathrm{cov}(x_i,x_j) + 0 = E(m)E(x_j) + [\Sigma_x\gamma]_j
$$

$\Sigma_x\gamma = p-E(m)E(x)$로 잡았으므로 $E(mx_j)=p_j$가 정확히 성립합니다. 이제 분산을 계산하면

$$
\sigma^2(m) = \gamma'\Sigma_x\gamma + \sigma^2(\varepsilon) = [p-E(m)E(x)]'\Sigma_x^{-1}[p-E(m)E(x)] + \sigma^2(\varepsilon)
$$

$\sigma^2(\varepsilon)\ge0$이므로

$$
\sigma^2(m) \ge [p-E(m)E(x)]'\Sigma_x^{-1}[p-E(m)E(x)]
$$

등호는 $\varepsilon=0$, 즉 $$m=E(m)+[x-E(x)]'\gamma = x^\ast+we^\ast$$ 형태일 때 성립합니다 — 이것이 할인인자의 평균-분산 프론티어입니다. $\blacksquare$

### A.4 — 6장 동치성 정리들의 증명

**(a) $m\Rightarrow$ 베타표현, $x^\ast$/$R^\ast$ 사용 (§2.1).** $p(y)=E(my)=E(x^\ast y)\;\forall y\in X$이므로 $R^i$(가격 1)에 적용하면

$$
1 = E(mR^i) = E(x^\ast R^i) = E(x^\ast)E(R^i)+\mathrm{cov}(x^\ast,R^i)
$$

$$
\Longrightarrow\; E(R^i) = \frac{1}{E(x^\ast)} - \frac{\mathrm{cov}(x^\ast,R^i)}{E(x^\ast)} = \frac{1}{E(x^\ast)} - \frac{\mathrm{cov}(x^\ast,R^i)}{\mathrm{var}(x^\ast)}\cdot\frac{\mathrm{var}(x^\ast)}{E(x^\ast)} = \gamma+\beta_{i,x^\ast}\lambda_{x^\ast}
$$

$R^\ast=x^\ast/E(x^{\ast2})$로 바꿔 쓰면 같은 대수가 그대로 적용되어 $$E(R^i)=\gamma+\beta_{i,R^\ast}[E(R^\ast)-\gamma]$$를 얻습니다(§2.1의 (6.2)).

**(b) 평균-분산 프론티어 $\Rightarrow m$ (§2.2).** $R=R^\ast+wR^{e\ast}+n$에 대해 $m=a+bR$을 시도하고, $R^\ast, R^{e\ast}$를 정확히 가격결정하도록 $a,b$를 정합니다.

$$
1=E(mR^\ast)=aE(R^\ast)+bE(R^{\ast2}), \qquad 0=E(mR^{e\ast})=(a+bw)E(R^{e\ast})
$$

두 번째 식에서 (위험중립이 아니라면) $a=-bw$. 첫 번째 식에 대입: $$1=b[E(R^{\ast2})-wE(R^\ast)]$$이므로

$$
b = \frac{-1}{wE(R^\ast)-E(R^{\ast2})}, \qquad a = \frac{w}{wE(R^\ast)-E(R^{\ast2})}
$$

이제 이 $m$이 **임의의** payoff $x^i=y^iR^\ast+w^iR^{e\ast}+n^i$($y^i=p(x^i)$, 나머지는 가격 0)를 제대로 가격결정하는지 확인합니다. $$m=[w-(R^\ast+wR^{e\ast}+n)]/[wE(R^\ast)-E(R^{\ast2})]$$이므로 분자의 기댓값을 직교성($R^\ast\perp R^{e\ast}$, $R^\ast\perp n$, $R^{e\ast}\perp n$, $E(n)=0$, 그리고 성질 9 $E(R^{e\ast})=E(R^{e\ast2})$)을 이용해 전개하면

$$
E\big[(w-R^\ast-wR^{e\ast}-n)(y^iR^\ast+w^iR^{e\ast}+n^i)\big] = y^i\big[wE(R^\ast)-E(R^{\ast2})\big] - E(nn^i)
$$

(중간의 $ww^i$ 항은 $E(R^{e\ast})-E(R^{e\ast2})=0$이라 정확히 소거됩니다.) 따라서

$$
E(mx^i) = y^i - \frac{E(nn^i)}{wE(R^\ast)-E(R^{\ast2})}
$$

$p(x^i)=y^i=E(mx^i)$가 **모든** $x^i$에 대해 성립하려면 $E(nn^i)=0$이 모든 $n^i$에 대해 성립해야 하고, 이는 $n=0$일 때만 가능합니다 — 즉 $R$이 프론티어 위에 있어야 합니다. 분모가 0이 되는 경우($w=E(R^{\ast2})/E(R^\ast)=R^f$)는 제외되는데, 이것이 정확히 무위험이자율(또는 무위험자산이 없을 때 상수모방포트폴리오)에 해당합니다. $\blacksquare$

### A.5 — 팩터모형 $\Longleftrightarrow$ 할인인자 (§2.3)

초과수익률만 다루는 단순한 경우로 보입니다. $$m=1+b'[f-E(f)]$$, $0=E(mR^e)$에서 출발:

$$
0 = E(mR^e) = E(R^e) + \mathrm{cov}(R^e,f')b \;\Longrightarrow\; E(R^e) = -\mathrm{cov}(R^e,f')b
$$

$\beta$를 만들기 위해 $\mathrm{var}(f)^{-1}\mathrm{var}(f)=I$를 끼워 넣으면

$$
E(R^e) = -\mathrm{cov}(R^e,f')\,\mathrm{var}(f)^{-1}\,\mathrm{var}(f)\,b = \beta'\lambda, \qquad \lambda \equiv -\mathrm{var}(f)b
$$

총수익률은 $$m=a+b'f$$와 $1=E(mR^i)$에서 출발합니다. 팩터의 평균이 0일 필요는 없습니다.

$$
E(R^i)=\frac{1}{E(m)}-\frac{\operatorname{Cov}(f,R^i)'b}{E(m)}.
$$

절편을 포함한 회귀에서 $\operatorname{Cov}(f,R^i)=\Sigma_f\beta_i$이므로

$$
E(R^i)=\gamma+\beta_i'\lambda,\qquad \gamma=\frac{1}{a+b'E(f)},\quad \lambda=-\gamma\Sigma_f b.
$$

거꾸로 $\gamma\ne0$이고 $\Sigma_f$가 가역이면 $b=-\Sigma_f^{-1}\lambda/\gamma$와 $$a=1/\gamma-b'E(f)$$로 복원됩니다. $\blacksquare$

### A.6 — 무위험이자율 세 대응물의 도출 (§2.4)

세 returns 모두 $R^\ast+wR^{e\ast}$ 형태이므로, 각각의 정의적 성질로부터 $w$를 풉니다.

**제로베타수익률.** 정의상 $\mathrm{cov}(R^\ast,R^\gamma)=0$. 성질 3(어떤 수익률 $R$에 대해서도 $E(R^\ast R)=E(R^{\ast2})$)을 $R=R^\gamma$에 적용하면 $E(R^\ast R^\gamma)=E(R^{\ast2})$는 항상 성립합니다. 이를 공분산 정의에 대입:

$$
0 = \mathrm{cov}(R^\ast,R^\gamma) = E(R^{\ast2}) - E(R^\ast)E(R^\gamma) \;\Longrightarrow\; E(R^\gamma)=\frac{E(R^{\ast2})}{E(R^\ast)} \equiv \gamma
$$

이제 $R^\gamma=R^\ast+wR^{e\ast}$에서 $w$를 풀기 위해, $\mathrm{cov}(R^\ast,R^\ast+wR^{e\ast})$를 직접 계산합니다. **주의**: 여기서 $\mathrm{cov}(R^\ast,R^{e\ast}) = E(R^\ast R^{e\ast})-E(R^\ast)E(R^{e\ast}) = 0-E(R^\ast)E(R^{e\ast})$입니다 — $R^\ast\perp R^{e\ast}$(즉 $E(R^\ast R^{e\ast})=0$)이지만 이는 무상관($\mathrm{cov}=0$)을 의미하지 않습니다! 따라서

$$
0=\mathrm{cov}(R^\ast,R^\gamma) = \mathrm{var}(R^\ast) + w\,\mathrm{cov}(R^\ast,R^{e\ast}) = \mathrm{var}(R^\ast) - wE(R^\ast)E(R^{e\ast})
$$

$$
\Longrightarrow\; w = \frac{\mathrm{var}(R^\ast)}{E(R^\ast)E(R^{e\ast})}
$$

**최소분산수익률.** $\mathrm{var}(R^\ast+wR^{e\ast})$를 $w$에 대해 최소화합니다.

$$
\mathrm{var}(R^\ast+wR^{e\ast}) = \mathrm{var}(R^\ast) + 2w\,\mathrm{cov}(R^\ast,R^{e\ast}) + w^2\mathrm{var}(R^{e\ast}) = \mathrm{var}(R^\ast) - 2wE(R^\ast)E(R^{e\ast}) + w^2\mathrm{var}(R^{e\ast})
$$

$w$에 대해 미분해 0으로 놓으면 $w = E(R^\ast)E(R^{e\ast})/\mathrm{var}(R^{e\ast})$. 성질 9 ($$\mathrm{var}(R^{e\ast})=E(R^{e\ast})[1-E(R^{e\ast})]$$)를 대입하면

$$
w = \frac{E(R^\ast)E(R^{e\ast})}{E(R^{e\ast})[1-E(R^{e\ast})]} = \frac{E(R^\ast)}{1-E(R^{e\ast})}
$$

**상수모방포트폴리오.** 직교사영의 분해식 ($$R^{e\ast}=\mathrm{proj}(1\mid X) - [E(R^\ast)/E(R^{\ast2})]R^\ast$$, 무위험자산 없는 경우)를 재배열하면

$$
\mathrm{proj}(1\mid X) = R^{e\ast} + \frac{E(R^\ast)}{E(R^{\ast2})}R^\ast
$$

양변의 가격을 취하면 ($p(R^{e\ast})=0,\,p(R^\ast)=1$) $$p[\mathrm{proj}(1\mid X)] = E(R^\ast)/E(R^{\ast2})$$. 따라서

$$
\hat R \equiv \frac{\mathrm{proj}(1\mid X)}{p[\mathrm{proj}(1\mid X)]} = R^\ast + \frac{E(R^{\ast2})}{E(R^\ast)}R^{e\ast}, \qquad w=\frac{E(R^{\ast2})}{E(R^\ast)}
$$

(흥미롭게도 이 $w$는 제로베타**율**(rate) $\gamma=E(R^{\ast2})/E(R^\ast)$와 같은 숫자이지만, 이 가중치가 만드는 것은 제로베타 **수익률**이 아니라 상수모방포트폴리오 수익률입니다 — 서로 다른 두 개념이 같은 숫자를 경유해서 정의되는 것뿐입니다.)

**무위험자산이 있을 때 셋이 일치함을 확인.** 성질 5에서 이미 $R^f=E(R^{\ast2})/E(R^\ast)$이므로 상수모방포트폴리오 공식은 자동으로 $R^f$와 일치합니다. $R^f=R^\ast+R^fR^{e\ast}$의 양변에 기댓값을 취하면 $R^f=E(R^\ast)+R^fE(R^{e\ast})$, 즉 $$R^f=E(R^\ast)/[1-E(R^{e\ast})]$$ — 최소분산 공식과 일치합니다. 마지막으로 $R^f(1-E(R^{e\ast}))=E(R^\ast)$에 $R^f=E(R^{\ast2})/E(R^\ast)$를 대입해 정리하면 $\mathrm{var}(R^\ast)=E(R^{\ast2})E(R^{e\ast})$를 얻고, 양변을 $E(R^\ast)E(R^{e\ast})$로 나누면 $$\mathrm{var}(R^\ast)/[E(R^\ast)E(R^{e\ast})] = E(R^{\ast2})/E(R^\ast)=R^f$$ — 제로베타 공식과도 일치합니다. $\blacksquare$


### A.7 — 조건부/무조건부 평균-분산 프론티어의 방향성 (§4.3)

무조건부 프론티어는 $\min E(R^2)\text{ s.t. }E(R)=\mu$의 해입니다. 반복기댓값의 법칙으로 다시 쓰면

$$
\min\; E\big[E_t(R^2)\big] \quad\text{s.t.}\quad E\big[E_t(R)\big]=\mu
$$

만약 어떤 시점 $t$에서 $E_t(R)$은 그대로 둔 채 $E_t(R^2)$만 더 낮출 수 있다면, 제약은 안 바뀌면서 목적함수만 낮아지므로 — 그렇게 했어야 합니다. 즉 무조건부 최적해는 **각 시점마다** 조건부 최소분산 조건도 만족해야 합니다. 이것이 "무조건부 효율적 $\Rightarrow$ 조건부 효율적"의 증명입니다.

역은 성립하지 않는 이유: 조건부 프론티어 위에 있다는 것은 "그 시점의 $E_t(R)$이 무엇이든, 그 값에 대해 분산이 최소"라는 뜻일 뿐입니다. 반면 무조건부 문제는 $E(R)=\mu$라는 하나의 평균만 고정하고 $E_t(R)$이 시점마다 어떻게 배분되는지는 자유롭게 둡니다 — 어떤 시점엔 $E_t(R)$을 올리고 다른 시점엔 내려서 평균 $\mu$를 맞출 수 있는데, 이런 재배분은 조건부 프론티어 위에 있으면서도 무조건부 분산을 더 낮출 여지를 남길 수 있습니다.

**직교분해를 이용한 대안적 증명.** $x^\ast,R^\ast,R^{e\ast}$는 반복기댓값의 법칙에 의해 조건부·무조건부 가격/평균을 **동시에** 대표합니다(같은 확률변수가 둘 다에 씁니다). 따라서

$$
\text{조건부 프론티어}: R^{mv}_{t+1}=R^\ast_{t+1}+w_tR^{e\ast}_{t+1} \quad (w_t\in I_t\text{인 임의의 값})
$$

$$
\text{무조건부 프론티어}: R^{mv}_{t+1}=R^\ast_{t+1}+wR^{e\ast}_{t+1} \quad (w\text{는 상수})
$$

상수는 항상 정보집합에 속하지만 그 역은 아니므로, "$w$가 상수"라는 조건이 "$w_t\in I_t$"라는 조건보다 엄격하게 더 강합니다 — 그래서 무조건부 효율성이 조건부 효율성을 함의하되 그 역은 아닙니다. $\blacksquare$

### A.8 — CAPM 유도 ①: 2기간 이차효용 (§5.1)

$u(c)=-\tfrac12(c-c^\ast)^2$이므로 $$u'(c)=c^\ast-c$$. 따라서

$$
m_{t+1} = \beta\frac{u'(c_{t+1})}{u'(c_t)} = \beta\,\frac{c^\ast-c_{t+1}}{c^\ast-c_t}
$$

예산제약 $c_{t+1}=W_{t+1}=R^W_{t+1}(W_t-c_t)$을 대입하면

$$
m_{t+1} = \beta\,\frac{c^\ast-R^W_{t+1}(W_t-c_t)}{c^\ast-c_t} = \underbrace{\frac{\beta c^\ast}{c^\ast-c_t}}_{a_t} \;-\; \underbrace{\frac{\beta(W_t-c_t)}{c^\ast-c_t}}_{b_t}\,R^W_{t+1}
$$

즉 $m_{t+1}=a_t-b_tR^W_{t+1}$ — CAPM의 (조건부) 형태입니다. $\blacksquare$

### A.9 — CAPM 유도 ③: 동적계획법과 이차 가치함수 (§5.1)

수익률이 i.i.d.라고 가정하고, 가치함수를 $V(W_{t+1})=-\tfrac{\eta}{2}(W_{t+1}-W^\ast)^2$로 **추측**합니다. 벨만방정식은

$$
V(W_t) = \max_{c_t}\; -\tfrac12(c_t-c^\ast)^2 - \tfrac{\beta\eta}{2}E\big[(R^W_{t+1}(W_t-c_t)-W^\ast)^2\big]
$$

$c_t$에 대한 1계조건은

$$
\hat c_t - c^\ast = \beta\eta\,E\big[(R^W_{t+1}(W_t-\hat c_t)-W^\ast)R^W_{t+1}\big]
$$

우변을 전개하고 $\hat c_t$에 대해 정리하면

$$
\hat c_t = \frac{c^\ast-\beta\eta E(R^W_{t+1})W^\ast + \beta\eta E(R^{W2}_{t+1})W_t}{1+\beta\eta E(R^{W2}_{t+1})}
$$

이는 $W_t$에 대해 **선형**입니다. 최적화된 목적함수 값 $V(W_t)$는 $\hat c_t$의 이차함수(원래 목적함수 형태)이고 $\hat c_t$가 $W_t$의 일차함수이므로, $V(W_t)$ 역시 $W_t$의 **이차함수**입니다 — 처음의 추측이 자기충족적(self-consistent)임이 확인됩니다(계수 $\eta, W^\ast$ 자체를 구체적으로 푸는 것은 통찰을 더해주지 않으므로 생략합니다).

이제 포락선 정리($$u'(c_t)=V'(W_t)$$)를 이용해 할인인자를 구성합니다. $$V'(W)=-\eta(W-W^\ast)$$이므로

$$
m_{t+1} = \beta\frac{V'(W_{t+1})}{u'(c_t)} = \frac{-\beta\eta(W_{t+1}-W^\ast)}{u'(c_t)} = \underbrace{\frac{\beta\eta W^\ast}{u'(c_t)}}_{a_t} \;+\; \underbrace{\left[\frac{-\beta\eta(W_t-c_t)}{u'(c_t)}\right]}_{b_t}R^W_{t+1}
$$

다시 CAPM 형태 $m_{t+1}=a_t+b_tR^W_{t+1}$를 얻습니다. 2기간 모형과 다른 점은, "부에 대한 이차 효용"이라는 다소 부자연스러운 가정을, **수익률 i.i.d. + 노동소득 없음 + 이자율 일정**이라는 (여전히 강하지만 훨씬 검증 가능한) 가정으로부터 이끌어냈다는 것입니다. $\blacksquare$

### A.10 — Stein's Lemma를 이용한 선형화 (§5.1)

**Stein's Lemma.** $f,R$이 이변량정규이고 $g$가 미분가능, $$E\lvert g'(f)\rvert<\infty$$이면 $$\mathrm{cov}[g(f),R]=E[g'(f)]\,\mathrm{cov}(f,R)$$.

이를 이용해 일반적인 비선형 할인인자 $m=g(f)$를 선형화합니다.

$$
p = E(mx) = E[g(f)]E(x) + \mathrm{cov}[g(f),x] \overset{\text{Stein}}{=} E[g(f)]E(x) + E[g'(f)]\,\mathrm{cov}(f,x)
$$

$$
= E\Big(\big\{\underbrace{E[g(f)]-E[g'(f)]E(f)}_{a} + \underbrace{E[g'(f)]}_{b}f\big\}\,x\Big)
$$

즉 $m=a+bf$ 형태의 (근사가 아니라, 정규분포 가정 하에서는 **정확한**) 선형 할인인자를 얻습니다. 2기간 모형의 임의의 효용함수 $u$에 대해서도, $$g(R^W)=u'(R^W(W_t-c_t))/u'(c_t)$$로 두고 Stein's Lemma를 적용하면 정규분포 가정만으로(이차효용을 가정하지 않고도) 같은 선형 구조를 얻을 수 있습니다 — 단, 로그효용의 경우 $g(R^W)=1/R^W$의 $$E\lvert g'(R^W)\rvert=E(1/R^{W2})$$가 $R^W$가 정규분포일 때 발산하므로 이 트릭이 적용되지 않습니다. $\blacksquare$

### A.11 — ICAPM의 연속시간 도출 (§5.2)

가치함수가 $V(W_t,z_t)$로 상태변수 $z_t$에도 의존한다고 합시다. 포락선 정리에 의해 $$u'(c_t)=V_W(W_t,z_t)$$이므로

$$
m_{t+1} = \beta\,\frac{V_W(W_{t+1},z_{t+1})}{V_W(W_t,z_t)}
$$

연속시간에서 $\Lambda_t=e^{-\delta t}V_W(W_t,z_t)$로 두겠습니다. 이토 보조정리를 적용한 뒤 공분산에 기여하는 확산항을 분리합니다. 할인과 이토 보정 등을 포함한 드리프트를 $a_t$로 묶으면

$$
\frac{d\Lambda_t}{\Lambda_t}=a_t\,dt-\underbrace{\left(-\frac{W_tV_{WW}}{V_W}\right)}_{\mathrm{rra}_t}\frac{dW_t}{W_t}+\frac{V_{Wz}}{V_W}dz_t.
$$

여기서 $$\mathrm{rra}_t$$는 상대위험회피계수입니다. 연속시간 가격결정식 $$E_t(dp^i_t/p^i_t)+(D^i_t/p^i_t)dt - r_t^fdt = -E_t\big[(dp^i_t/p^i_t)(d\Lambda_t/\Lambda_t)\big]$$에 대입하면

$$
E_t(R^i_{t+1})-R^f_t \;\approx\; \mathrm{rra}_t\,\mathrm{cov}_t\!\left(R^i_{t+1},\frac{W_{t+1}}{W_t}\right) - \frac{V_{Wz}}{V_W}\,\mathrm{cov}_t(R^i_{t+1},z_{t+1}).
$$

할인인자와 수익률의 공분산 앞에 음의 부호가 붙으므로 부에 대한 계수는 $$\mathrm{rra}_t$$, 상태변수에 대한 계수는 $\lambda_t^z=-V_{Wz}/V_W$가 됩니다. 이 두 번째 항이 투자기회 변화에 대한 헤지 수요를 반영합니다. $\blacksquare$

### A.12 — APT 근사정리 ①: 잔차가 작아지면 가격이 수렴 (§5.4)

**정리.** 제곱적분 가능한 할인인자 $m$을 고정하고 $$\hat x^i=a_i+\beta_i'f$$라 하자. $\mathrm{var}(\varepsilon^i)\to0$이면 $p(x^i)-p(\hat x^i)\to0$이다.

$x^i=\hat x^i+\varepsilon^i$이므로

$$
p(x^i) - p(\hat x^i) = E(m\varepsilon^i)
$$

$E(\varepsilon^i)=0$이므로 $\mathrm{var}(\varepsilon^i)=E(\varepsilon^{i2})$이고, 코시-슈바르츠 부등식에 의해

$$
\lvert E(m\varepsilon^i)\rvert \le \sqrt{E(m^2)}\cdot\sqrt{E(\varepsilon^{i2})} = \sqrt{E(m^2)}\cdot\sqrt{\mathrm{var}(\varepsilon^i)}
$$

$m$이 고정되어 있으므로 $E(m^2)$은 유한한 상수이고, $\mathrm{var}(\varepsilon^i)\to0$이면 우변 전체가 $0$으로 수렴합니다. 따라서 $p(x^i)-p(\hat x^i)\to0$. $\blacksquare$

### A.13 — APT 근사정리 ②: 등가중 포트폴리오의 잔차 분산 (§5.4)

**정리.** 등가중 포트폴리오 $x^p=\frac1N\sum_{i=1}^N x^i$에 대해, 개별 잔차들이 서로 무상관이고 그 분산이 균등하게 유계(bounded)이면 $N\to\infty$일 때 $\mathrm{var}(\varepsilon^p)\to0$.

개별 자산의 팩터분해 $$x^i=a_i+\beta_i'f+\varepsilon^i$$를 평균내면

$$
x^p = \bar a + \bar\beta'f + \varepsilon^p, \qquad \varepsilon^p \equiv \frac1N\sum_{i=1}^N\varepsilon^i
$$

APT의 핵심 가정은 잔차끼리 서로 무상관하다는 것($E(\varepsilon^i\varepsilon^j)=0,\,i\ne j$)이므로

$$
\mathrm{var}(\varepsilon^p) = \frac{1}{N^2}\sum_{i=1}^N\mathrm{var}(\varepsilon^i) + \frac{1}{N^2}\sum_{i\ne j}\underbrace{\mathrm{cov}(\varepsilon^i,\varepsilon^j)}_{=0} = \frac{1}{N^2}\sum_{i=1}^N\mathrm{var}(\varepsilon^i)
$$

$\mathrm{var}(\varepsilon^i)\le K$(균등 유계)라 가정하면 $\mathrm{var}(\varepsilon^p)\le NK/N^2 = K/N \to 0$. $\blacksquare$

여기서 바로 얻는 결론은 잔차 분산의 감소입니다. $R^2=1-\mathrm{var}(\varepsilon^p)/\mathrm{var}(x^p)$까지 1로 수렴한다고 하려면 분모도 살펴야 합니다. 예컨대 포트폴리오의 전체 분산이 양의 상수 이상으로 유지되면 충분합니다. 반대로 팩터 노출이 모두 0이면 잔차 분산과 전체 분산이 함께 줄어도 $R^2$는 0입니다.

---

## 참고문헌

- Cochrane, J. H. (2005). *Asset Pricing* (Revised Edition). Princeton University Press.
- Hansen, L. P., & Richard, S. F. (1987). The Role of Conditioning Information in Deducing Testable Restrictions Implied by Dynamic Asset Pricing Models. *Econometrica*.
- Hansen, L. P., & Jagannathan, R. (1991). Implications of Security Market Data for Models of Dynamic Economies. *Journal of Political Economy*.
- Roll, R. (1977). A Critique of the Asset Pricing Theory's Tests. *Journal of Financial Economics*.
- Ross, S. A. (1976). The Arbitrage Theory of Capital Asset Pricing. *Journal of Economic Theory*.
- Merton, R. C. (1973). An Intertemporal Capital Asset Pricing Model. *Econometrica*.
- Sharpe, W. F. (1964). Capital Asset Prices: A Theory of Market Equilibrium under Conditions of Risk. *Journal of Finance*.
- Fama, E. F., & French, K. R. (1993). Common Risk Factors in the Returns on Stocks and Bonds. *Journal of Financial Economics*.
