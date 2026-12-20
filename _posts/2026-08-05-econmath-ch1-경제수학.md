---
layout: post
title: "[경제수학] Chapter 1. 경제수학이란"
date: 2026-08-05
categories: [Economics, 경제수학]
tags: [경제수학, 김완진, 정학, 비교정학, 동학, 이윤극대화]
description: "경제모형의 세 분석 방법(정학·비교정학·동학), 내생·외생변수 구분, 선형 수요공급 비교정학, 이윤극대화(MR=MC)를 그래프와 손글씨 노트로 정리합니다."
math: true
---

<div class="tldr-card">
  <div class="tldr-title">📌 경제수학 Ch.1, 30초 핵심 요약</div>
  <ul>
    <li><strong>3대 분석 틀</strong>: 균형 찾기(<strong>정학</strong>) → 조건 변화 전후 비교(<strong>비교정학</strong>) → 시간 경로 추적(<strong>동학</strong>).</li>
    <li><strong>변수 구분</strong>: 모형 안에서 풀리는 답은 <em>내생변수</em>($p^0, Q^0$), 밖에서 주어지는 조건은 <em>외생변수</em>($M, r$), 기울기 계수는 <em>모수</em>($a, c, d$).</li>
    <li><strong>이윤극대화</strong>: 한계수입 = 한계비용($MR = MC$, 1계 조건)과 위로 볼록($\pi''(Q^*) < 0$, 2계 조건)으로 최적 산출량을 찾는다.</li>
  </ul>
</div>

## 1. 경제학 연구에서 최적화와 균형

경제학 연구에서 핵심적인 개념은 **최적화**와 **균형**이다.

어떤 특정한 경제문제를 설명하기 위해 경제학자가 가장 먼저 하는 일은, 그 문제를 설명하는 데 적합한 **경제모형**을 설정하는 것이다.

- **균형분석(정학, statics)**: 경제모형의 균형을 찾고, 그 균형상태에서 어떤 결과가 나타나는지 분석하는 방법
- **비교정학(comparative statics)**: 정책의 시행이나 다른 조건이 변화할 때 나타나는 새로운 균형을, 최초의 균형과 비교하여 분석하는 방법
- **동학(dynamics)**: 그 변화의 과정이 시간적으로 어떻게 나타나는가를 분석하는 방법

## 2. 내생변수와 외생변수

수요량과 공급량을 각각 가격 $p$와 다른 조건들의 함수로 나타내 보자.

$$
Q_D = D(p, M), \qquad Q_S = S(p, r)
$$

로 표현할 수 있다.

![그림 1 수요공급과 균형](/assets/images/econmath/fig1_supply_demand.png)
*&lt;그림 1&gt; 수요공급과 균형*

두 곡선의 교점이 **균형점**이고, 그 점을 찾는 방정식이 **균형조건식** $D(p,M)=S(p,r)$이다. 균형가격과 균형거래량은 모형 안에서 결정되는 **내생변수**다.

소비자 소득 $M$과 생산요소 가격 $r$은 이 모형 밖에서 주어지는 **외생변수**다. 다음 예에서 함수의 기울기 등을 정하는 계수 $a,c,d$는 **모수**다.

위 그래프처럼 모형을 설정하고, 그 모형의 균형을 찾아 경제현상을 설명하는 분석방법이 바로 **정학**이다.

## 3. 비교정학 분석: 수요공급모형 예시

수요함수와 공급함수를 다음과 같이 선형으로 설정하자.

$$
Q_D = M - ap \quad (a > 0)
$$

$$
Q_S = cp - dr \quad (c, d > 0)
$$

균형조건 $Q_D = Q_S$로부터 균형가격은 다음과 같이 결정된다.

$$
p^0 = \frac{M + dr}{a + c}
$$

위 가격을 수요함수에 대입하면 $Q^0=(cM-adr)/(a+c)$이다. 이하에서는 $$cM>adr$$이라서 균형거래량이 양수인 경우를 보자. 다른 조건을 고정하고 소득과 생산요소 가격을 하나씩 바꿔 보면

$$
\frac{\partial p^0}{\partial M}=\frac{1}{a+c},\qquad \frac{\partial p^0}{\partial r}=\frac{d}{a+c}.
$$

두 경우 모두 가격은 오른다. 그런데 거래량은 어떻게 될까?

$$
\frac{\partial Q^0}{\partial M}=\frac{c}{a+c}>0,\qquad \frac{\partial Q^0}{\partial r}=-\frac{ad}{a+c}<0.
$$

소득이 늘면 수요가 증가해 거래량이 늘고, 생산요소 가격이 오르면 공급이 감소해 거래량이 줄어든다. 가격이 올랐다는 사실만으로 어떤 변화가 있었는지 구분하기 어려운 이유다.

{::nomarkdown}
<figure class="sketch-figure">
{% include sketches/econmath-comparative-statics.svg %}
<figcaption>그림 1-B. 비교정학의 힘: 소득 증가(수요 이동)와 원가 상승(공급 이동)은 모두 가격을 올리지만 거래량을 정반대로 움직인다.</figcaption>
</figure>
{:/nomarkdown}

<div class="hand-note">
  <div class="hand-note-title">✏️ 내생변수 · 외생변수 · 모수 한 줄 구별법</div>
  <p>수요·공급 모형을 <strong>자판기</strong>에 비유해 보세요! 밖에서 눌러 주는 버튼(소득 $M$, 원가 $r$)이 <strong>외생변수</strong>, 자판기 내부의 톱니바퀴 설정($a, c, d$)이 <strong>모수</strong>, 마지막에 툭 튀어나오는 결과물(균형가격 $p^0$, 거래량 $Q^0$)이 <strong>내생변수</strong>입니다.</p>
</div>

## 4. 최적화모형: 이윤극대화

최적화모형의 대표적인 예로 **이윤극대화** 문제가 있다.

이윤 $\pi$는 총수입에서 총비용을 뺀 것으로,

$$
\pi(Q)=R(Q)-C(Q)=p(Q)Q-C(Q)
$$

로 표현할 수 있다.

![그림 2 이윤극대화](/assets/images/econmath/fig2_profit_max.png)
*이윤극대화: 총수입·총비용곡선, 총이윤곡선, 한계수입·한계비용곡선*

산출량을 조금 늘릴 때 더 들어오는 수입을 한계수입 $MR$, 추가로 드는 비용을 한계비용 $MC$라 한다. 미분 가능한 내부 최적점의 **1계 필요조건**은

$$
\pi'(Q)=p(Q)+Qp'(Q)-C'(Q)=MR-MC=0
$$

이다. 가격을 주어진 값으로 받아들이는 기업에서는 $$p'(Q)=0$$이므로 $p=MC$가 된다. 그림 2의 총수입은 $R(Q)=9Q-0.45Q^2$이므로 여기서는 $MR=9-0.9Q$다.

부록 코드의 비용함수를 넣으면 $$\pi'(Q)=5.55-0.09Q^2$$이다. 양의 해는 $$Q^*=\sqrt{5.55/0.09}\approx7.85$$이고, $$\pi''(Q^*)=-0.18Q^*<0$$이어서 **2계 충분조건**을 만족한다. 이 예에서는 그 점 전후로 한계이윤이 양수에서 음수로 바뀌므로 그림의 범위에서 이윤이 가장 크다. 일반적으로는 생산하지 않는 경우와 생산 한도 같은 경계점도 비교해야 한다.

<div class="hand-note tip">
  <div class="hand-note-title">✏️ 왜 MR = MC 에서 이윤이 최대일까?</div>
  <p>한 개 더 만들 때 벌리는 돈($MR$)이 드는 돈($MC$)보다 크면 당연히 더 만들어야 이득이고, 반대로 드는 돈이 더 크면 줄여야 이득입니다. 그래서 <strong>더 만들지도 줄이지도 않을 딱 멈춤 지점</strong>이 $MR = MC$입니다!</p>
</div>

---

## 부록: 그림 재현 Python 코드

위 두 그림은 아래 코드로 그린 것이다 (원본 교재 그림의 개형을 참고하여 재구성한 것으로, 정확한 수치가 아닌 개형 위주의 근사임).

<details class="proof-fold">
<summary>🐍 그림 1·2 재현 Python (Matplotlib) 코드 펼쳐보기</summary>

### 그림 1. 수요공급과 균형

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm

# 설치된 한글 글꼴을 선택한다.
fonts = {font.name for font in fm.fontManager.ttflist}
for name in ("Malgun Gothic", "AppleGothic", "Noto Sans CJK KR", "Noto Sans CJK JP"):
    if name in fonts:
        plt.rcParams["font.family"] = name
        break
plt.rcParams["axes.unicode_minus"] = False

fig, ax = plt.subplots(figsize=(5, 5))

q = np.linspace(0, 10, 100)
Pd = 8 - 0.6 * q   # 수요곡선 (우하향)
Ps = 1 + 0.6 * q   # 공급곡선 (우상향)

Q0 = (8 - 1) / (0.6 + 0.6)
P0 = 8 - 0.6 * Q0
P1, P2 = P0 + 1.5, P0 - 1.5
Qa, Qc = (8 - P1) / 0.6, (P1 - 1) / 0.6

ax.plot(q, Pd, color="black")
ax.plot(q, Ps, color="black")

for p in [P0, P1, P2]:
    ax.hlines(p, 0, 10, linestyles="dotted", color="gray", linewidth=0.8)
for qx in [Qa, Q0, Qc]:
    ax.vlines(qx, 0, 8.5, linestyles="dotted", color="gray", linewidth=0.8)

ax.text(-0.6, P1, "$P_1$", va="center")
ax.text(-0.6, P0, "$P_0$", va="center")
ax.text(-0.6, P2, "$P_2$", va="center")
ax.text(Qa, -0.5, "a", ha="center")
ax.text(Q0, -0.5, "b", ha="center")
ax.text(Qc, -0.5, "c", ha="center")
ax.text(1.2, 7.5, "수요", fontsize=11)
ax.text(8.3, 7.5, "공급", fontsize=11)

ax.set_xlim(0, 10)
ax.set_ylim(0, 9)
ax.set_xlabel("수량", loc="right")
ax.set_ylabel("가격", loc="top", rotation=0)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)
ax.set_xticks([])
ax.set_yticks([])

plt.title("<그림 1> 수요공급과 균형", pad=15)
plt.tight_layout()
plt.savefig("fig1_supply_demand.png", dpi=150)
```

### 그림 2. 이윤극대화 (총수입·총비용 / 총이윤 / 한계수입·한계비용)

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm

fonts = {font.name for font in fm.fontManager.ttflist}
for name in ("Malgun Gothic", "AppleGothic", "Noto Sans CJK KR", "Noto Sans CJK JP"):
    if name in fonts:
        plt.rcParams["font.family"] = name
        break
plt.rcParams["axes.unicode_minus"] = False

Q = np.linspace(0.1, 10, 400)

TC = 1.2 * Q + 0.15 * (Q - 5) ** 3 / 5 + 6      # 총비용곡선 (S자형)
TR = 9 * Q - 0.45 * Q**2                         # 총수입곡선 (오목)
profit = TR - TC

dQ = Q[1] - Q[0]
MC = np.gradient(TC, dQ)
MR = np.gradient(TR, dQ)

fig, axes = plt.subplots(3, 1, figsize=(6, 10), sharex=True)

axes[0].plot(Q, TC, color="black")
axes[0].plot(Q, TR, color="steelblue")
axes[0].set_ylabel("TR, TC\n(총수입, 총비용)")
axes[0].set_title("(i) 총수입, 총비용곡선", fontsize=10)
axes[0].text(Q[-1] + 0.1, TC[-1], "$TC(Q)$", va="center", fontsize=9)
axes[0].text(Q[-1] + 0.1, TR[-1], "$TR(Q)$", va="center", color="steelblue", fontsize=9)

axes[1].axhline(0, color="gray", linewidth=0.8)
axes[1].plot(Q, profit, color="firebrick")
axes[1].set_ylabel("π (이윤)")
axes[1].set_title("(ii) 총이윤곡선", fontsize=10)
axes[1].text(Q[-1] + 0.1, profit[-1], "$\\pi(Q)$", va="center", color="firebrick", fontsize=9)

axes[2].plot(Q, MC, color="black")
axes[2].plot(Q, MR, color="steelblue")
axes[2].set_ylabel("MR, MC\n(한계수입, 한계비용)")
axes[2].set_xlabel("Q (산출량)")
axes[2].set_title("(iii) 한계수입, 한계비용곡선", fontsize=10)
axes[2].text(Q[-1] + 0.1, MC[-1], "$MC(Q)$", va="center", fontsize=9)
axes[2].text(Q[-1] + 0.1, MR[-1], "$MR(Q)$", va="center", color="steelblue", fontsize=9)

for ax in axes:
    ax.spines["top"].set_visible(False)
    ax.spines["right"].set_visible(False)
axes[0].set_xlim(0, 10.8)

plt.tight_layout()
plt.savefig("fig2_profit_max.png", dpi=150)
```

</details>
