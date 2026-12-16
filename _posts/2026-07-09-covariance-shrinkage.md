---
title: "공분산 행렬 Shrinkage 추정 정리"
date: 2026-07-16 20:00:00 +0900
categories: [Statistics, Finance]
tags: [shrinkage, covariance-matrix, random-matrix-theory, portfolio-optimization, ledoit-wolf]
description: "표본공분산행렬의 고차원 추정오차 문제를 해결하는 Ledoit & Wolf의 Linear Shrinkage(2004)와 Nonlinear Shrinkage(2012) 원리를 직관 그래프와 함께 정리합니다."
math: true
---

포트폴리오 최적화, PCA, 판별분석 등 다변량 통계의 거의 모든 곳에서 공분산 행렬 추정이 필요합니다. 그런데 변수의 개수(차원)가 표본 크기에 비해 크지 않더라도, 표본공분산행렬은 생각보다 훨씬 부정확한 추정량입니다. 그래서 이 문제를 해결하는 **shrinkage(축소) 추정** 기법을 정리해 보겠습니다.

- Ledoit & Wolf, *"Honey, I Shrunk the Sample Covariance Matrix"* (2003년 초고, 2004년 게재) — **Linear shrinkage**의 원리와 실전 포트폴리오 적용
- Ledoit & Wolf, *"Nonlinear Shrinkage Estimation of Large-Dimensional Covariance Matrices"*, Annals of Statistics (2012) — **Nonlinear shrinkage**로의 확장

수학적으로 유도가 필요한 두 가지 핵심 결과(최적 축소 강도 공식, 오라클 공식)는 본문에서는 결과와 의미만 설명하고, 전체 유도 과정은 **부록**에 따로 정리했습니다.

<div class="tldr-card">
  <div class="tldr-title">📌 이 글, 30초 핵심 요약</div>
  <ul>
    <li><strong>문제</strong>: 종목 수 $p$가 커지면 표본공분산 $S$의 고유값이 양옆으로 과하게 퍼지고, 포트폴리오 최적화는 우연히 작게 추정된 위험에 올인하는 <em>error-maximization</em>에 빠집니다.</li>
    <li><strong>Linear Shrinkage (2004)</strong>: 시끄러운 $S$와 단순한 등상관 행렬 $F$를 $\delta F + (1-\delta)S$로 섞어 편향-분산 균형을 맞춥니다.</li>
    <li><strong>Nonlinear Shrinkage (2012)</strong>: 랜덤행렬이론(Marchenko-Pastur)을 역추적해 고유값마다 다른 강도로 정교하게 보정합니다.</li>
  </ul>
</div>

## 1. 서론: 왜 공분산 행렬 추정이 어려운가

$p$개의 변수(예: 주식 종목)에 대해 $n$번의 관측치가 있다고 합시다. 가장 자연스러운 공분산 행렬 추정량은 표본공분산행렬

$$
S = \frac{1}{n-1}\sum_{t=1}^{n}(y_t-\bar{y})(y_t-\bar{y})'
$$

입니다. 여기서는 독립이고 동일한 분포를 따르는 관측값에서 평균을 표본으로 추정합니다. 이때 $n-1$로 나누면 $$E[S]=\Sigma$$입니다. 원 논문에서처럼 $n$으로 나누면 기댓값은 $(n-1)\Sigma/n$입니다. 두 식은 큰 표본에서 가까워지지만 부록 A의 기댓값 전개에는 불편추정량을 쓰겠습니다.

## 2. 포트폴리오 최적화 문제의 기본 설정

Shrinkage가 왜 필요한지 제대로 이해하려면, 공분산 행렬 $\Sigma$가 포트폴리오 최적화 문제에서 정확히 어떤 역할을 하는지부터 짚고 넘어가야 합니다. Ledoit & Wolf(2003)가 가정하는 상황은 액티브 매니저가 벤치마크 지수를 이기려고 하는, 가장 표준적인 세팅입니다.

**기본 표기.** 종목 수를 $p$개라 하고, 다음과 같은 벡터/행렬을 정의합니다.

- $w_B$: 벤치마크(예: KOSPI200, S&P500)의 종목별 비중 벡터
- $x$: 매니저가 벤치마크 대비 추가/축소한 **액티브 비중** 벡터 (양수면 초과매수, 음수면 초과매도)
- $w_P = w_B + x$: 실제 포트폴리오 비중
- $$\mu = \mathbb{E}[y]$$: 종목 기대수익률 벡터, $\Sigma$: 종목 수익률의 공분산 행렬
- $$\alpha = \mu - (w_B'\mu)\mathbf{1}$$: 벤치마크 대비 **기대 초과수익률** 벡터

예를 들어 벤치마크에서 한 종목의 비중이 5%이고 내 포트폴리오에서 7%라면, 그 종목의 액티브 비중은 2%포인트입니다.

매니저의 목표는 벤치마크보다 높은 기대수익을 내면서도(=$$x'\alpha$$가 큼), 그 과정에서 생기는 위험은 최소화하는 것입니다. 여기서 위험은 벤치마크와의 수익률 차이, 즉 **추적오차(tracking error)**로 측정합니다.

$$
\sigma_E^2 = x'\Sigma x \qquad (\text{추적오차 분산})
$$

이 식이 shrinkage 논의의 출발점입니다 — $\sigma_E^2$는 $\Sigma$를 **직접, 이차형식(quadratic form)으로** 사용합니다. 즉 $\Sigma$ 추정치에 있는 오차는 그대로 $$x'\Sigma x$$의 오차로 전달되고, 최적화 알고리즘은 이 값을 최소화하려 하기 때문에, $\Sigma$의 특정 조합이 (실제로는 그렇지 않은데) 우연히 작게 추정된 곳이 있다면 알고리즘이 바로 그곳에 가장 크게 베팅하게 됩니다. 이것이 표본공분산행렬 문제의 근본 원인입니다.

**최적화 문제.** 매니저가 목표 초과수익 $g$(전형적으로 연 300bp)를 달성하면서 추적오차를 최소화하는 문제는 다음과 같이 씁니다.

$$
\min_x \; x'\Sigma x \quad \text{s.t.} \quad x'\alpha \ge g,\;\; x'\mathbf{1}=0,\;\; x \ge -w_B,\;\; x \le c\mathbf{1}-w_B
$$

제약조건들은 각각: (전체 비중 합이 1이 되도록 하는) 완전투자 조건 $$x'\mathbf{1}=0$$, 공매도를 금지하는 롱온리(long-only) 조건 $x \ge -w_B$ (즉 $w_P \ge 0$), 그리고 한 종목에 지나치게 쏠리지 않도록 하는 상한 조건 $x \le c\mathbf{1}-w_B$ (예: 한 종목 비중이 10%를 넘지 못하게)입니다.

**성과 지표: 정보비율(Information Ratio).** 매니저의 실현 성과는 초과수익의 평균을 그 변동성으로 나눈 값으로 요약합니다.

$$
\text{IR} = \frac{\mu_E}{\sigma_E} = \frac{x'\alpha}{\sqrt{x'\Sigma x}}
$$

IR이 높을수록 "위험 대비 초과수익"을 잘 낸다는 뜻입니다. 이 최적화 문제에서 매니저가 실제로 다루는 입력은 $\alpha$(기대 초과수익 예측치)와 $\Sigma$(공분산 행렬 추정치) 두 가지뿐이고, 이 글은 그중 $\Sigma$를 어떻게 더 잘 추정할지에 집중합니다. $\alpha$ 추정(즉 종목을 고르는 능력) 자체는 다루지 않습니다 — 이는 매니저의 리서치 역량에 달린 별개의 문제입니다.

위 식에서 공분산 추정치가 들어가는 곳은 목적함수입니다. 기대 초과수익과 비중에 관한 제약은 그대로 두어도, 위험을 과소평가한 조합에 비중이 쏠리면 실제 추적오차가 커질 수 있습니다.

## 3. 표본공분산행렬의 문제

관측값을 중심화하면 데이터 행렬의 행을 모두 더한 값이 0입니다. 따라서 $\operatorname{rank}(S)\le\min(p,n-1)$이고, **$p\ge n$이면 역행렬이 존재하지 않습니다.** 예를 들어 60개월로 100개 종목을 추정하면 고유값이 적어도 41개는 0입니다.

역행렬이 존재하는 경우에도 표본 고유값은 모집단 고유값보다 넓게 퍼지는 경향이 있습니다. 개별 원소의 오차가 작아도 여러 원소가 함께 만드는 방향의 오차는 클 수 있습니다.

이게 왜 문제냐면, 포트폴리오 최적화 같은 절차는 공분산 행렬의 정보를 그대로 신뢰해서 의사결정을 내립니다. 만약 특정 종목 조합의 분산이 (추정오차 때문에) 우연히 아주 작게 나왔다면, 평균-분산 최적화 알고리즘은 바로 그 조합에 가장 큰 베팅을 겁니다. 즉 **가장 신뢰할 수 없는 추정치에 가장 크게 의존하는** 역설적인 상황이 발생합니다. 이를 Michaud(1989)는 "error-maximization"이라 불렀습니다. 이 경우 표본에서 기대한 것보다 실제 정보비율이 낮아질 수 있습니다.

<div class="hand-note warn">
  <div class="hand-note-title">✏️ 왜 최적화가 "오차 극대화기"가 될까?</div>
  <p>표본에서 우연히 <strong>"이 두 종목은 완벽하게 반대로 움직이네! 위험이 0이야!"</strong>라는 가짜 틈새가 생기면, 최적화 기계는 진짜 위험이 없는 줄 알고 거기에 몰빵합니다. 그래서 표본 공분산 $S$를 날것 그대로 넣으면 오히려 실전 성적이 무너집니다.</p>
</div>

## 4. Shrinkage의 기본 아이디어

Shrinkage의 핵심 발상은 간단합니다: 극단적인 값으로 치우친 추정치를 좀 더 중심 쪽으로 당겨오자는 것입니다. 통계학적으로 표현하자면 **편향-분산 트레이드오프(bias-variance tradeoff)** 문제입니다.

예를 들어 보겠습니다. 다트를 던지는 두 사람이 있다고 생각해봅시다. 한 명은 평균적으로는 정중앙을 맞히지만(불편) 매번 크게 흩어져 던지는 사람($S$에 해당), 다른 한 명은 항상 비슷한 자리에 몰아 던지지만 정중앙에서 살짝 벗어난 곳을 겨냥하는 사람(구조화된 추정량 $F$에 해당)입니다. 이 둘의 조준을 적절히 평균 내면, 둘 중 어느 한쪽만 쓰는 것보다 더 정확한 결과를 얻을 수 있습니다. Shrinkage는 정확히 이 원리를 공분산 행렬 추정에 적용한 것입니다.

{::nomarkdown}
<figure class="sketch-figure">
{% include sketches/shrinkage-dart-tradeoff.svg %}
<figcaption>그림 1. 다트 비유로 보는 Shrinkage의 편향-분산 트레이드오프와 최적 축소 강도 δ*의 직관</figcaption>
</figure>
{:/nomarkdown}

### 4.1 Shrinkage 추정량의 세 가지 구성요소

어떤 shrinkage 추정량이든 세 가지 요소로 구성됩니다.

1. **구조가 없는 추정량**: 불편이지만 분산(추정오차)이 큰 추정량. 여기서는 표본공분산행렬 $S$.
2. **구조화된 추정량(shrinkage target)**: 자유모수가 적어 추정오차는 작지만, 모델이 틀렸을 경우 편향이 큰 추정량. $F$로 표기.
3. **축소 강도(shrinkage intensity)** $$\delta \in [0,1]$$: 두 추정량을 얼마나 섞을지 결정하는 가중치.

이 세 요소를 결합한 최종 추정량은 다음과 같은 볼록결합(convex combination)입니다.

$$
\hat{\Sigma}_{\text{Shrink}} = \delta F + (1-\delta) S
$$

### 4.2 Shrinkage Target: Constant Correlation Model

좋은 target이 되려면 (1) 자유모수가 적어야 하고 (2) 동시에 데이터의 중요한 특징은 반영해야 합니다. Ledoit & Wolf(2003)가 제안한 target은 **등상관모형(constant correlation model)**입니다: 모든 종목 쌍의 상관계수가 동일하다고 가정하는 것입니다.

구체적으로, 종목 $i,j$ 간 표본상관계수를 $r_{ij} = s_{ij}/\sqrt{s_{ii}s_{jj}}$라 할 때, 이들 모든 쌍(unique pair)에 대한 평균을 $\bar r$이라 정의합니다.

자기 자신과의 상관계수는 빼고, $(i,j)$와 $(j,i)$는 한 번만 셉니다.

$$
\bar r = \frac{2}{(p-1)p}\sum_{i=1}^{p-1}\sum_{j=i+1}^{p} r_{ij}
$$

즉 $p$개 종목에서 나올 수 있는 서로 다른 쌍의 개수 $\binom{p}{2} = p(p-1)/2$로 모든 쌍별 상관계수의 합을 나눈, 단순 평균입니다. 이 하나의 숫자 $\bar r$이 등상관모형에서 **모든** 종목 쌍의 상관계수를 대표하게 됩니다. $\bar r$을 구하면, target 행렬 $F$는

$$
f_{ii} = s_{ii}, \qquad f_{ij} = \bar r \sqrt{s_{ii}s_{jj}} \quad (i \neq j)
$$

로 정의됩니다. 즉 **분산은 표본값을 유지하고 서로 다른 종목의 상관계수만 평균값으로 통일**합니다. 이렇게 얻은 $F$는 추정해야 할 값이 적지만, 업종 안과 밖의 상관관계가 다르면 그 차이를 놓칩니다. 그래서 $F$와 $S$를 섞을 비율이 중요합니다.

### 4.3 최적 Shrinkage 강도 $$\delta^*$$

$\delta$가 클수록 target 쪽으로 더 많이 끌려가고, 작을수록 표본공분산행렬에 가까워집니다. "최적의" $\delta$는 참값 $\Sigma$와의 거리(Frobenius norm 기준 제곱오차)의 기댓값을 최소화하는 값으로 정의합니다.

$$
\delta^* = \underset{\delta}{\arg\min}\; \mathbb{E}\left[\|\delta F + (1-\delta)S - \Sigma\|^2\right]
$$

차원 $p$가 고정되어 있고 아래의 $$\gamma>0$$일 때, 제약을 걸기 전의 최적값은 다음과 같이 근사됩니다.

$$
\delta^* \approx \frac{\kappa}{n}, \qquad \kappa = \frac{\pi - \rho}{\gamma}
$$

여기서 세 양은 각각 다음을 의미합니다.

- $\pi$: $S$의 각 원소가 갖는 **표본변동성(추정오차의 크기)**의 총합. $S$가 얼마나 "시끄러운(noisy)" 추정량인지를 나타냅니다.
- $\gamma$: target $F$가 수렴하는 모집단 값 $\Phi$가 진짜 $\Sigma$와 얼마나 다른지, 즉 **target의 모형 오설정(misspecification) 정도**.
- $\rho$: $F$와 $S$가 공유하는 표본변동성. $F$ 자체도 같은 데이터로 만들어지기 때문에 $S$의 노이즈와 어느 정도 얽혀 있는데, 이를 보정해주는 항입니다.

직관적으로 해석하면: **$S$가 시끄러울수록($\pi$↑) 더 많이 축소하고, target이 잘못됐을수록($\gamma$↑) 덜 축소한다**는 것입니다. 실제 데이터에서는 $\pi,\rho,\gamma$를 각각 일관추정량(consistent estimator)으로 추정한 뒤

$$
\hat\delta^* = \max\left\{0,\ \min\left\{\frac{\hat\kappa}{n},\ 1\right\}\right\}
$$

를 사용합니다 (0과 1 사이를 벗어나지 않도록 자르는 안전장치입니다). 이 공식의 전체 유도 과정은 **부록 A**에서 단계별로 다룹니다.

## 5. 실전 검증: 포트폴리오 최적화에서의 Linear Shrinkage

Ledoit & Wolf(2003)는 이 방법을 실제 미국 주식 데이터(1983~2002년, 월간)에 적용해 검증했습니다. 매달 시가총액 상위 $p$개 종목(=30, 50, 100, 225, 500)으로 벤치마크를 구성하고, 직전 $n=60$개월 데이터로 공분산 행렬을 추정한 뒤, 이를 이용해 평균-분산 최적화로 포트폴리오를 구성합니다. 성과는 연율화된 **정보비율(Information Ratio, IR)** — 벤치마크 대비 초과수익을 그 변동성으로 나눈 값 — 로 측정합니다.

결과를 요약하면 다음과 같습니다 (연율화 300bp 목표수익 기준, 50회 반복 평균).

| 종목 수 $p$ | 표본공분산행렬 IR | Shrinkage(등상관) IR |
|---|---|---|
| 30 | 0.97 | **1.24** |
| 50 | 0.79 | **1.14** |
| 100 | 0.59 | **0.91** |
| 225 | 0.37 | **0.54** |
| 500 | 0.20 | **0.30** |

이 실험에서는 다섯 경우 모두 등상관 축소 추정량의 정보비율이 더 높았습니다. 다만 차이는 $p=30$에서 0.27, $p=500$에서 0.10입니다. 종목이 늘수록 개선 폭이 일관되게 커지는 것은 아닙니다.

{::nomarkdown}
<figure class="sketch-figure">
{% include sketches/shrinkage-ir-bars.svg %}
<figcaption>그림 2. Ledoit &amp; Wolf(2003) 실전 포트폴리오 검증 결과: 모든 종목 수(p)에서 등상관 Shrinkage가 표본공분산보다 높은 정보비율을 기록했다.</figcaption>
</figure>
{:/nomarkdown}

## 6. 왜 Nonlinear Shrinkage가 필요한가

앞 절의 등상관 목표행렬과 고유값을 평균 쪽으로 당기는 방법을 구분해야 합니다. 둘 다 $\delta F+(1-\delta)S$로 쓰지만, $F$가 다릅니다.

$F=\bar\lambda I$이고 $\bar\lambda=\operatorname{tr}(S)/p$라면 고유벡터가 유지되고 고유값은 다음처럼 바뀝니다.

$$
\hat\lambda_i=(1-\delta)\lambda_i+\delta\bar\lambda.
$$

반면 등상관 목표행렬은 일반적으로 $S$와 고유벡터가 다릅니다. 이 경우에는 행렬의 각 원소를 같은 비율로 섞더라도 고유벡터까지 바뀔 수 있습니다.

이제 고유벡터는 고정하고 고유값을 어떻게 조정할지 살펴봅시다. 작은 고유값이 한 무리에, 큰 고유값이 다른 무리에 모여 있다면 모두를 전체 평균 쪽으로 당기기보다 각 무리 안의 차이를 줄이는 편이 나을 수 있습니다. 이것이 비선형 축소를 고려하는 이유입니다.

{::nomarkdown}
<figure class="sketch-figure">
{% include sketches/shrinkage-eigenvalue-spread.svg %}
<figcaption>그림 3. 고차원에서 표본 고유값이 좌우로 퍼지는 현상(왼쪽)과 Linear vs Nonlinear Shrinkage 보정 곡선 비교(오른쪽)</figcaption>
</figure>
{:/nomarkdown}

<div class="hand-note formula">
  <div class="hand-note-title">✏️ 손글씨 직관 노트 — 오라클 $d_i^* = u_i'\Sigma u_i$ 의 의미</div>
  <p>표본에서 뽑은 방향 $u_i$는 노이즈 때문에 살짝 비뚤어져 있습니다. <strong>"비뚤어진 방향 $u_i$를 어쩔 수 없이 써야 한다면, 그 방향의 분산 크기만큼은 진짜 공분산 $\Sigma$로 잰 실제 분산($u_i'\Sigma u_i$)으로 고쳐 적어라!"</strong> — 이것이 회전등변 추정량 중 이론적 최선(Oracle)입니다.</p>
</div>

## 7. 회전등변 추정량(Rotation-Equivariant Estimator)과 오라클

특정 좌표축을 우대할 이유가 없다면, 데이터를 회전시켰을 때 추정량도 같이 회전해야 한다는 요구는 매우 자연스럽습니다. 임의의 직교행렬(회전행렬) $W$에 대해

$$
\hat\Sigma(Y_nW) = W'\hat\Sigma(Y_n)W
$$

를 만족하면 회전등변이라고 합니다. 여기서는 **표본공분산행렬만을 입력으로 받는** 회전등변 추정량을 다룹니다. 이런 추정량은 $S$와 고유기저를 공유하며, 중복된 고유값의 공간 안에서는 같은 값을 써야 합니다. 우선 표본 고유값이 서로 다르다고 가정하고 $D_n=\operatorname{diag}(d_1,\ldots,d_p)$라 쓰면

$$
\hat\Sigma = U_n D_n U_n'
$$

의 형태입니다. $U_n$의 열은 $S$의 정규직교 고유벡터입니다. 평균 고유값을 곱한 단위행렬로 축소하는 선형 추정량과 다음 절의 비선형 추정량이 이 틀에 들어갑니다.

그렇다면 질문: 만약 진짜 $\Sigma$를 알고 있다면(현실에서는 불가능하지만), 이 클래스 안에서 **가장 좋은** $D_n$은 무엇일까요? 답은 놀랍도록 단순합니다.

$$
d_i^{*} = u_i' \Sigma_n u_i \qquad (i=1,\dots,p)
$$

즉 각 고유값을 그 고유벡터 방향으로 $\Sigma$를 "투영"한 값으로 바꾸는 것이 최적입니다. 이를 **오라클(oracle) 추정량**이라 부릅니다 — 실제로는 계산할 수 없지만(모집단 $\Sigma$를 알아야 하므로), 회전등변 추정량 중 이론적으로 도달 가능한 최선의 성능을 알려주는 기준점 역할을 합니다. 이 결과의 유도는 **부록 B**에서 다룹니다.

## 8. 큰 차원 점근이론: Marchenko-Pastur 방정식

오라클 공식 $$d_i^* = u_i'\Sigma u_i$$는 $\Sigma$를 모르니 그대로 쓸 수 없습니다. Ledoit & Péché(2011)는 **큰 차원 점근이론(large-dimensional asymptotics)** — 차원 $p$와 표본 크기 $n$이 함께 무한대로 가되 비율 $c = p/n$이 일정한 상수로 수렴하는 점근 체계 — 를 이용해, $$d_i^*$$를 **관측 가능한 양만으로 근사**하는 방법을 제시했습니다.

이 체계에서는 표본 고유값들의 분포 $F_n$이 어떤 (확정적인) 극한분포 $F$로 수렴한다는 사실이 알려져 있습니다. 그리고 이 극한분포 $F$는 모집단 고유값 분포 $H$와 **Marchenko-Pastur 방정식**이라는 관계식으로 연결되어 있습니다 (Marchenko & Pastur, 1967).

이 방정식을 다루는 핵심 도구가 **Stieltjes 변환**입니다. 어떤 분포 $G$에 대해

$$
m_G(z) \equiv \int \frac{1}{\lambda - z}\, dG(\lambda), \qquad z \in \mathbb{C}^+
$$

로 정의되며, 확률분포를 복소평면 위의 해석함수로 바꿔주는 변환입니다 (푸리에 변환과 비슷한 역할을 한다고 생각하면 됩니다). Marchenko-Pastur 방정식은 $F$의 Stieltjes 변환과 $H$의 관계를 적분방정식 형태로 표현합니다.

> 이 방정식 자체의 완전한 증명은 확률론적 랜덤행렬이론(Random Matrix Theory)의 깊은 결과이며, Marchenko & Pastur(1967), Silverstein & Choi(1995) 등 여러 논문에 걸쳐 확립된 것입니다. 이 글에서는 결과를 어떻게 활용하는지에 집중하고, 이론 자체의 증명은 다루지 않습니다.

## 9. Oracle Nonlinear Shrinkage 공식

아래는 Ledoit & Wolf(2012)가 다룬 $p/n\to c\in(0,1)$인 경우의 식입니다. 양의 표본 고유값에 대해 다음 근사를 씁니다. 앞서 본 $p\ge n$의 예처럼 0인 고유값이 있다면 이 식을 그대로 적용할 수 없습니다.

$$
d_i^{or} \equiv \frac{\lambda_i}{\left|1 - c - c\lambda_i\, \breve{m}_F(\lambda_i)\right|^2}
$$

여기서 $\lambda_i$는 표본 고유값, $c = p/n$은 concentration ratio, $$\breve{m}_F(\lambda)$$는 표본 고유값의 극한분포 $F$의 Stieltjes 변환을 실수축 경계로 확장한 값입니다.

이 공식이 중요한 이유는, **더 이상 $\Sigma$(모집단 공분산 행렬) 자체를 직접 요구하지 않는다**는 데 있습니다. 대신 표본 고유값들이 (극한적으로) 어떤 분포를 이루는지에만 의존합니다. 이는 원리적으로 데이터로부터 추정 가능한 양입니다 — 다음 절의 주제입니다.

같은 논리를 정밀도행렬(precision matrix, 공분산행렬의 역행렬) $\Sigma_n^{-1}$에도 적용할 수 있으며, 그 오라클 공식은

$$
a_i^{or} \equiv \lambda_i^{-1}\left(1 - c - 2c\lambda_i\, \text{Re}[\breve{m}_F(\lambda_i)]\right)
$$

입니다. 일반적으로 공분산 추정량을 뒤집는 것과 정밀도행렬을 직접 추정하는 것은 다릅니다. 부록 B에서 두 최적화가 어떻게 다른지 확인할 수 있습니다.

## 10. Bona Fide 추정량: 실제로 계산 가능하게 만들기

오라클 공식은 여전히 $$\breve{m}_F(\lambda_i)$$ — 극한분포 $F$의 정보 — 를 요구합니다. $F$는 모집단 고유값 분포 $H$에 의해 결정되는데, $H$ 역시 우리가 모르는 대상입니다. Ledoit & Wolf(2012) 논문의 핵심 기여는 바로 이 **$H$를 데이터로부터 일관되게(consistently) 추정하는 방법**을 제시한 것입니다.

방법의 개요는 다음과 같습니다.

1. 후보 분포 $\tilde H$들을 (그리드 위의 유한개 기저함수들의 가중합으로) 표현합니다.
2. 각 후보 $\tilde H$를 Marchenko-Pastur 방정식에 대입하면, 이론적으로 예측되는 표본 고유값 분포 $F_{\tilde H}$를 계산할 수 있습니다.
3. 이 이론적 분포 $F_{\tilde H}$가 **실제 관측된** 표본 고유값들의 분포 $F_n$과 가장 가까워지도록 $\tilde H$(정확히는 기저함수 가중치들)를 최적화합니다.

이 최적화 문제는 비볼록(non-convex)이지만, Sequential Linear Programming(SLP)이라는 수치기법으로 빠르고 안정적으로 풀 수 있음이 실험적으로 확인되었습니다. 최적화가 끝나면 추정된 $$\breve{m}_F^{*}(\lambda_i)$$를 얻고, 이를 오라클 공식에 대입해 최종 **bona fide(실제 사용 가능한)** 추정량을 얻습니다.

$$
\hat{d}_i = \frac{\lambda_i}{\left|1 - \frac{p}{n} - \frac{p}{n}\lambda_i\, \breve{m}_F^{*}(\lambda_i)\right|^2}
$$

이렇게 얻은 $$\hat S_n = U_n \hat D_n U_n'$$은, 이론적으로 표본 크기가 커질수록 오라클 추정량 $S_n^{or}$에 수렴한다는 것이 증명되어 있습니다(Corollary 5.2). 즉 "모르는 것을 아는 것처럼" 흉내 낼 수 있게 된 것입니다.

<div class="hand-note tip">
  <div class="hand-note-title">✏️ Marchenko-Pastur 역추적 한 줄 비유</div>
  <p>안개 낀 유리창 너머로 보이는 그림자($F_n$, 표본 고유값)만 보고도, 안개가 빛을 어떻게 번지게 하는지(Marchenko-Pastur 방정식)를 알고 있으면 <strong>유리창 뒤의 원래 물체($H$, 모집단 고유값 분포)를 거꾸로 복원</strong>해 낼 수 있다는 발상입니다!</p>
</div>

## 11. 몬테카를로 시뮬레이션으로 본 성능

Ledoit & Wolf(2012)는 성능을 비교하기 위해 **PRIAL(Percentage Relative Improvement in Average Loss)** 지표를 사용합니다.

$$
\text{PRIAL}(\hat\Sigma_n) = 100 \times \left\{1 - \frac{\mathbb{E}[\|\hat\Sigma_n - S_n^{*}\|^2]}{\mathbb{E}[\|S_n - S_n^{*}\|^2]}\right\}\%
$$

즉 표본공분산행렬 $S_n$ 대비 얼마나 유한표본 오라클 $$S_n^*$$에 가까워졌는지를 %로 나타낸 것입니다 ($S_n$은 0%, $$S_n^*$$는 100%). 주요 결과를 요약하면 다음과 같습니다 (모집단 고유값이 20%는 1, 40%는 3, 40%는 10인 대표적 시나리오 기준).

- **차원에 따른 수렴**: $c=p/n=1/3$ 고정 시, $p=30$인 작은 행렬에서도 nonlinear shrinkage는 이미 잠재적 개선분의 **88%**를 달성하며, $p$가 커질수록 오라클에 빠르게 수렴합니다. Linear shrinkage는 65~70% 선에서 정체됩니다.
- **Concentration ratio($c=p/n$) 효과**: nonlinear shrinkage는 $c$가 0.1~0.9 전 구간에서 항상 **90% 이상**을 유지합니다. Linear shrinkage는 $c$가 작을 때(데이터가 상대적으로 풍부할 때) 오히려 30%대까지 떨어지고, $c$가 클 때는 93%까지 회복됩니다. 이 수치는 해당 모의실험의 설정에 따른 결과입니다.
- **고유값 분산(dispersion) 효과**: 모집단 고유값들이 거의 동일한 극단적인 경우(항등행렬, $d=0$)에는 오히려 linear shrinkage(99.9%)가 nonlinear(99.4%)를 근소하게 앞섭니다 — 이 경우 선형 근사가 이미 정확하기 때문입니다. 하지만 고유값이 퍼질수록 linear shrinkage의 성능은 급격히 나빠져 55%까지 떨어지는 반면, nonlinear shrinkage는 96% 이상을 유지합니다.
- **정밀도행렬(precision matrix) 추정**: 공분산 행렬과 유사하게 큰 개선을 보이며, 정밀도행렬을 직접 nonlinear shrinkage로 추정하는 것이 공분산 행렬을 추정한 뒤 역행렬을 취하는 것보다 뚜렷하게 우수합니다.
- **비정규분포(fat tail)에 대한 강건성**: 정규분포 대신 자유도 3인 t-분포로 데이터를 생성해도 성능에 유의미한 차이가 없었습니다.
- **다양한 스펙트럼 형태**: 균등·U자형·종형·좌우 비대칭 등 다양한 모집단 고유값 분포 형태(베타분포로 생성)에서도 nonlinear shrinkage는 항상 88% 이상, 대부분 95% 이상을 기록했습니다.
- **고전적 점근이론(고정 차원, $n\to\infty$)**: $p=100$을 고정하고 $n$을 10,000까지 늘려도, linear shrinkage의 이득은 이론상 0으로 수렴하는 반면(최적 $$\delta^*$$ 자체가 0으로 수렴하므로), nonlinear shrinkage와 오라클은 여전히 **약 60%의 개선**을 유지합니다. 이는 $n$이 커질수록 표본 고유값들이 각 모집단 고유값 주변으로 뭉쳐 군집(cluster)을 이루는 "spectral separation" 현상 때문인데, 군집 내부에서는 여전히 정교한 비선형 보정이 필요하기 때문입니다.
- **다른 추정량과의 비교**: Stein(1975), Haff(1980), Won et al.(2009, 조건수 제약 MLE) 등 기존 문헌의 추정량들과 비교했을 때도 nonlinear shrinkage가 가장 우수했으며, 이 방법의 교차검증(cross-validation) 버전이 근소한 차이로 2위를 차지했습니다.

## 12. Linear vs Nonlinear 요약 비교

| 구분 | 선형 축소 | Nonlinear Shrinkage (2012) |
|---|---|---|
| 축소 방식 | 목표행렬과 표본행렬을 한 비율로 혼합 | 표본 고유값별로 변환 |
| 고유벡터 | 목표행렬에 따라 달라질 수 있음 | 표본의 고유벡터 유지 |
| 추정 대상 | 축소 강도와 목표행렬 | 고유값 분포와 변환 함수 |
| 앞에서 본 평가 기준 | 벤치마크 대비 정보비율 | 오라클 대비 행렬 추정 손실 |

## 13. 마무리

5절은 실제 포트폴리오의 정보비율을, 11절은 시뮬레이션에서 행렬 추정 오차를 비교했습니다. 두 표가 답하는 질문은 다릅니다. 포트폴리오가 목적이라면 추정 시점과 투자 제약을 맞춘 뒤, 같은 표본 밖 기간에서 추적오차와 거래비용까지 비교해야 합니다.

---

## 부록 A. 최적 선형 축소 강도($$\delta^*$$) 유도

목표는 손실함수

$$
L(\delta) = \|\delta F + (1-\delta)S - \Sigma\|^2 = \sum_{i,j}\left(\delta f_{ij} + (1-\delta)s_{ij} - \sigma_{ij}\right)^2
$$

의 기댓값(위험, risk) $$R(\delta) = \mathbb{E}[L(\delta)]$$을 최소화하는 $\delta$를 찾는 것입니다.

**1단계. 항 재정리.** 각 원소 $(i,j)$에 대해

$$
\delta f_{ij} + (1-\delta)s_{ij} - \sigma_{ij} = (s_{ij}-\sigma_{ij}) + \delta(f_{ij}-s_{ij})
$$

로 쓸 수 있습니다. $a_{ij} := s_{ij}-\sigma_{ij}$ (평균 0인 $S$의 추정오차), $b_{ij} := f_{ij}-s_{ij}$로 놓으면, $(i,j)$ 원소의 손실은 $(a_{ij}+\delta b_{ij})^2$이고, 기댓값을 취하면

$$
\mathbb{E}\left[(a_{ij}+\delta b_{ij})^2\right] = \text{Var}(s_{ij}) + 2\delta\, \text{Cov}(s_{ij}-\sigma_{ij},\, f_{ij}-s_{ij}) + \delta^2\, \mathbb{E}\left[(f_{ij}-s_{ij})^2\right]
$$

**2단계. 점근적 크기 분석 ($n\to\infty$, $p$ 고정).** $S$는 $\sqrt n$-일관추정량이므로 $\text{Var}(s_{ij}) = O(1/n)$입니다. $F$ 역시 모집단 등상관행렬 $\Phi$의 $\sqrt n$-일관추정량이므로, $f_{ij}-s_{ij}$를 다음과 같이 분해할 수 있습니다.

$$
f_{ij}-s_{ij} = \underbrace{(f_{ij}-\phi_{ij})}_{O_p(1/\sqrt n)} - \underbrace{(s_{ij}-\sigma_{ij})}_{O_p(1/\sqrt n)} + \underbrace{(\phi_{ij}-\sigma_{ij})}_{O(1),\ \text{고정된 상수}}
$$

앞의 두 항은 $n\to\infty$일 때 0으로 수렴하지만, 마지막 항 $(\phi_{ij}-\sigma_{ij})$는 **target의 모형 오설정**을 나타내는 고정된 값으로, $n$과 무관합니다. 따라서

$$
\mathbb{E}\left[(f_{ij}-s_{ij})^2\right] \;\approx\; (\phi_{ij}-\sigma_{ij})^2 + O(1/n) \;=:\; \gamma_{ij} + O(1/n)
$$

한편 $S$는 불편($$\mathbb{E}[s_{ij}]=\sigma_{ij}$$)이므로

$$
\text{Cov}(s_{ij}-\sigma_{ij},\,f_{ij}-s_{ij}) = \text{Cov}(s_{ij},f_{ij}) - \text{Var}(s_{ij})
$$

이고, 두 항 모두 $O(1/n)$ 크기입니다. 다음과 같이 정의합니다.

$$
\pi_{ij} := \lim_{n\to\infty} n\cdot\text{Var}(s_{ij}), \qquad \rho_{ij} := \lim_{n\to\infty} n\cdot\text{Cov}(f_{ij},s_{ij})
$$

**3단계. $\delta$에 대한 이차식으로 정리.** 위 결과들을 종합하면, $(i,j)$ 원소의 위험은

$$
R_{ij}(\delta) \approx \gamma_{ij}\,\delta^2 + \frac{2\delta(\rho_{ij}-\pi_{ij}) + \pi_{ij}}{n}
$$

모든 $(i,j)$에 대해 합산하고 $\gamma=\sum\gamma_{ij}$, $\rho=\sum\rho_{ij}$, $\pi=\sum\pi_{ij}$로 정의하면,

$$
R(\delta) \approx \gamma\delta^2 + \frac{2(\rho-\pi)}{n}\delta + \frac{\pi}{n}
$$

$$\gamma>0$$이면 이 근사식은 아래로 볼록합니다. $\Phi=\Sigma$라면 $\gamma=0$이라서 아래 공식으로 나눌 수 없고, 앞서 생략한 $\delta^2$ 항의 다음 차수까지 고려해야 합니다.

**4단계. 최소화.** $\dfrac{dR}{d\delta} = 2\gamma\delta + \dfrac{2(\rho-\pi)}{n} = 0$을 풀면

$$
\delta^* \approx \frac{\pi-\rho}{n\gamma} = \frac{\kappa}{n}, \qquad \kappa := \frac{\pi-\rho}{\gamma}
$$

가 유도됩니다. 이것이 본문에서 소개한 공식입니다.

**실전 추정.** 원 논문의 분모 $n$ 표기와 구별하기 위해 $\tilde s_{ij}=(n-1)s_{ij}/n$로 둡니다. 두 표기는 여기서 같은 점근분산을 줍니다.

$$
\hat\pi = \sum_{i,j}\hat\pi_{ij}, \qquad \hat\pi_{ij} = \frac{1}{n}\sum_{t=1}^{n}\left\{(y_{it}-\bar y_i)(y_{jt}-\bar y_j) - \tilde s_{ij}\right\}^2
$$

$$
\hat\gamma = \sum_{i,j}(f_{ij}-s_{ij})^2
$$

$\hat\rho$는 대각/비대각 항을 나누어 델타 방법(delta method)으로 유도되는 다소 복잡한 형태를 가지며, 대각 성분은 $\hat\pi_{ii}$와 같고 비대각 성분은 $\bar r$과 $s_{ii}, s_{jj}, s_{ij}$의 표본 변동 간 공분산 추정치들의 조합으로 계산됩니다. 이 세 추정량을 결합하면 $\hat\kappa=(\hat\pi-\hat\rho)/\hat\gamma$를 얻고, 최종적으로

$$
\hat\delta^* = \max\left\{0,\ \min\left\{\frac{\hat\kappa}{n},\ 1\right\}\right\}
$$

를 사용합니다 (이론상 $\hat\kappa/n$이 $$[0,1]$$을 벗어나는 것은 매우 드물지만, 유한표본에서 발생할 경우를 대비한 안전장치입니다).

## 부록 B. 회전등변 오라클 공식 유도

목표는, 고정된 직교행렬 $U$ (예: $S$의 고유벡터 행렬, $$U'U=UU'=I_p$$)에 대해, 대각행렬 $D=\text{diag}(d_1,\dots,d_p)$를 움직여

$$
f(D) = \|UDU' - \Sigma\|^2_F = \text{trace}\left[(UDU'-\Sigma)^2\right]
$$

를 최소화하는 것입니다 ($$UDU'-\Sigma$$는 대칭행렬이므로 전치해도 자기 자신).

**1단계. 전개.**

$$
f(D) = \text{trace}[UDU'UDU'] - 2\,\text{trace}[UDU'\Sigma] + \text{trace}[\Sigma^2]
$$

$$U'U=I_p$$이므로 $$UDU'UDU' = UD^2U'$$이고, trace의 순환성(cyclic property)에 의해

$$
\text{trace}[UD^2U'] = \text{trace}[D^2U'U] = \text{trace}[D^2] = \sum_i d_i^2
$$

또한 순환성을 이용해

$$
\text{trace}[UDU'\Sigma] = \text{trace}[DU'\Sigma U]
$$

**2단계. $$\tilde\Sigma := U'\Sigma U$$ 도입.** $\tilde\Sigma$는 $p\times p$ 대칭행렬이며(일반적으로 대각행렬은 아닙니다 — $U$가 $\Sigma$의 고유벡터가 아니라 $S$의 고유벡터이기 때문입니다), 그 대각원소를 $$\tilde\sigma_i := \tilde\Sigma_{ii} = u_i'\Sigma u_i$$라 합시다. $D$가 대각행렬이므로

$$
\text{trace}[D\tilde\Sigma] = \sum_i d_i \tilde\sigma_i
$$

**3단계. 완전제곱식.** 지금까지의 결과를 모으면

$$
f(D) = \sum_i d_i^2 - 2\sum_i d_i\tilde\sigma_i + \text{trace}[\Sigma^2] = \sum_i (d_i-\tilde\sigma_i)^2 - \sum_i \tilde\sigma_i^2 + \text{trace}[\Sigma^2]
$$

**4단계. 최소화.** $d_i$에 의존하는 항은 오직 $\sum_i(d_i-\tilde\sigma_i)^2$ 뿐이며, 이는 각 $i$에 대해 독립적으로 $d_i = \tilde\sigma_i$일 때 (즉 0일 때) 최소가 됩니다. 따라서

$$
d_i^{*} = \tilde\sigma_i = u_i'\Sigma u_i \qquad (i=1,\dots,p)
$$

가 $f(D)$를 최소화하는 유일해입니다. 즉 회전등변 추정량 클래스 안에서 프로베니우스 노름 기준 최적의 대각원소는 정확히 $$u_i'\Sigma u_i$$입니다.

같은 논리를 $\Sigma$ 대신 $\Sigma^{-1}$에 적용하면(전개 과정이 완전히 동일합니다), 정밀도행렬에 대한 오라클도

$$
a_i^{*} = u_i'\Sigma^{-1}u_i
$$

로 얻어짐을 바로 알 수 있습니다.

---

## 참고문헌

- Ledoit, O. and Wolf, M. (2004). [Honey, I Shrunk the Sample Covariance Matrix](https://ledoit.net/honey_abstract.htm). *Journal of Portfolio Management*, 30(4), 110–119. [2003년 초고](https://repositori.upf.edu/bitstream/10230/560/1/691.pdf)
- Ledoit, O. and Wolf, M. (2004). A well-conditioned estimator for large-dimensional covariance matrices. *Journal of Multivariate Analysis*, 88(2), 365–411.
- Ledoit, O. and Wolf, M. (2012). Nonlinear shrinkage estimation of large-dimensional covariance matrices. *The Annals of Statistics*, 40(2), 1024–1060.
- Ledoit, O. and Péché, S. (2011). Eigenvectors of some large sample covariance matrix ensembles. *Probability Theory and Related Fields*, 151, 233–264.
- Marchenko, V. A. and Pastur, L. A. (1967). Distribution of eigenvalues for some sets of random matrices. *Sbornik: Mathematics*, 1, 457–483.
- Silverstein, J. W. and Choi, S.-I. (1995). Analysis of the limiting spectral distribution of large-dimensional random matrices. *Journal of Multivariate Analysis*, 54, 295–309.
- Stein, C. (1956). Inadmissibility of the usual estimator for the mean of a multivariate normal distribution. *Proc. 3rd Berkeley Symposium*, 197–206.
- Michaud, R. (1989). The Markowitz optimization enigma: Is optimized optimal? *Financial Analysts Journal*, 45, 31–42.
