---
layout: post
title: "VKOSPI를 위험과 프리미엄으로 나누기: 네 편의 선행연구"
date: 2026-10-11 00:00:00 +0900
categories: [Finance, Research]
tags: [VKOSPI, VRP, MS-GARCH, GJR-GARCH, 논문리뷰]
permalink: /research/vkospi-literature/
description: "VRP의 경제적 의미부터 MS-GARCH 구현과 검증까지, 한국 시장 변동성 연구를 위한 문헌 노트."
math: true
toc: true
---

<link rel="stylesheet" href="{{ '/assets/css/vkospi-note.css' | relative_url }}">

옵션에서 계산한 변동성 지수가 높다는 것은 무엇을 뜻할까? 앞으로 가격이 크게 움직일 것이라는 예상일 수도 있고, 불확실한 상황에 대비하는 데 시장이 높은 가격을 매기고 있다는 뜻일 수도 있다. 이 둘은 같은 이야기가 아니다.

이 프로젝트는 **VKOSPI에 담긴 기대 분산과 분산 위험 프리미엄을 추정하고, 매일 갱신 가능한 시계열을 만드는 것**을 목표로 한다. 이 글에서는 출발점이 되는 네 편의 논문을 정리하고, 각 논문이 프로젝트의 어느 부분을 뒷받침하는지 살펴본다.

> **이 글의 범위**
> 논문의 실증 결과와 앞으로 수행할 프로젝트의 설계를 구분한다. 아직 KOSPI200 데이터를 분석하거나 모형의 성능을 확인한 것은 아니다. 수식 전개는 [별도 부록]({{ '/research/vkospi-appendix/' | relative_url }})에서 볼 수 있다.

<div class="tldr-card">
  <div class="tldr-title">📌 네 편의 선행연구, 30초 로드맵</div>
  <ul>
    <li><strong>BTZ (2008/2009)</strong>: 내재 분산과 실현 분산의 차이(VRP)가 미래 주식 수익률 예측 정보를 담는다 → <em>왜 연구하는가?</em></li>
    <li><strong>Bekaert &amp; Hoerova (2014)</strong>: VIX²를 <strong>조건부 기대 분산</strong>과 <strong>분산 프리미엄</strong>으로 정교하게 분해 → <em>어떻게 나누는가?</em></li>
    <li><strong>Ardia et al. (2018, 2019)</strong>: 국면 전환 MS-GARCH의 대규모 검증과 R <code>MSGARCH</code> 구현 → <em>어떤 모형으로 추정하고 검증할까?</em></li>
  </ul>
</div>

## 먼저, 네 논문은 어떤 관계인가?

| 논문 | 한 문장 요약 | 프로젝트에서 맡는 역할 |
| --- | --- | --- |
| Bollerslev, Tauchen & Zhou, *Expected Stock Returns and Variance Risk Premia* | 내재 분산과 실현 분산의 차이가 미래 주식 수익률에 관한 정보를 담는지 분석한다. | VRP를 연구할 경제적 동기 |
| Bekaert & Hoerova (2014), *The VIX, the variance premium and stock market volatility* | VIX 제곱을 조건부 기대 분산과 분산 프리미엄으로 나누고 각각의 예측력을 비교한다. | 지표 분해의 직접적인 선행연구 |
| Ardia et al. (2018), *Forecasting risk with Markov-switching GARCH models: A large-scale performance study* | 국면 전환을 도입한 GARCH가 단일 국면 모형보다 하방 위험을 잘 예측하는지 대규모로 검증한다. | MS-GARCH를 비교 후보로 삼는 근거 |
| Ardia et al. (2019), *Markov-Switching GARCH Models in R: The MSGARCH Package* | MS-GARCH의 명세·추정·예측을 R에서 수행하는 방법을 설명한다. | 구현과 재현의 출발점 |

**판본 주의:** 이 글에서 읽은 BTZ 논문은 표지에 **“This Version: July 2008”**이라고 적힌 41쪽 초고다. 같은 제목의 최종 논문은 2009년 *The Review of Financial Studies*에 게재됐다. 아래에서 인용하는 BTZ의 표·식·수치는 **2008년 판본 기준**이며, 최종 게재본의 결과와 섞지 않는다. 최종 게재 정보는 [Duke의 서지 기록](https://scholars.duke.edu/publication/732839)에서 확인할 수 있다.

![네 논문이 경제적 동기, 분산 분해, 모형 검증, 구현으로 연결되는 연구 지도]({{ '/assets/images/vkospi-research/paper-map.png' | relative_url }})

*그림 1. 네 논문의 역할을 연결한 자체 제작 개념도. 논문의 실증 결과를 재현한 그림이 아니다.*

<nav class="reading-nav" aria-label="본문 목차">
<strong>읽기 순서</strong>
<a href="#btz">1. VRP와 기대수익률</a>
<a href="#bh">2. VIX의 분해</a>
<a href="#forecast">3. MS-GARCH의 예측 성능</a>
<a href="#implementation">4. R 구현</a>
<a href="#project">5. 한국 시장 프로젝트 설계</a>
</nav>

<h2 id="btz">1. Expected Stock Returns and Variance Risk Premia</h2>

**저자:** Tim Bollerslev, George Tauchen, Hao Zhou  
**읽은 자료:** 2008년 7월 초고. 최종 게재: *The Review of Financial Studies*, 22(11), 4463–4492 (2009).  
**원문 연결:** [최종 게재 DOI](https://doi.org/10.1093/rfs/hhp008) · [SSRN 논문 페이지](https://ssrn.com/abstract=948309)

### 어떤 질문을 다루는가?

이 논문은 옵션 가격에 반영된 내재 분산과 주식시장에서 측정한 실현 분산의 차이가 **이후 주식 초과수익률을 설명하는가**를 묻는다. 이론 부분에서는 재귀적 선호와 시간에 따라 변하는 경제적 불확실성을 포함한 대표적 투자자 모형으로 분산 프리미엄과 기대수익률의 관계를 설명한다.

직관적으로, 투자자가 불리한 상황의 위험을 떠안는 데 더 큰 보상을 요구하면 위험 프리미엄과 기대수익률이 함께 높아질 수 있다. 이것이 “공포가 높으면 내일 반드시 반등한다”는 뜻은 아니다.

### 무엇을 측정했는가?

2008년 초고의 주 분석에서는 다음과 같은 관측 가능한 차이를 사용한다.

<div class="math">
\[
D_t = IV_t - RV_t^{\mathrm{past}}.
\]
</div>

여기서 내재 분산은 **앞으로의 기간**을 반영하지만, 실현 분산은 **이미 지나간 기간**에 측정한 값이다. 논문은 이 차이를 VRP라고 부른다. 이 글에서는 미래 기대 분산을 뺀 지표와 구별하기 위해 이를 Dₜ로 표시한다.

분석 대상은 1990년 1월부터 2007년 12월까지의 S&P500이다. 내재 분산에는 VIX를 이용하고, 실현 분산에는 장중 5분 수익률과 야간 수익률을 활용한다. 주 분석은 월별 관측치를 이용한다. [BTZ, §3.1–3.2, PDF 15–20쪽]

### 무엇을 발견했는가?

2008년 초고의 Table 2에서는 이 분산 차이의 수익률 예측력이 특히 **3개월 수익률**에서 강하게 나타난다. 3개월 회귀의 조정 결정계수는 **6.82%**, 계수의 강건한 t 통계량은 **2.86**이다. 이는 해당 표본의 회귀 결과이며, 투자 전략의 수익률이나 표본 밖 예측 성과를 뜻하지 않는다. [BTZ, Table 2, PDF 34쪽]

또한 §4.2.3에서는 과거 실현 분산 대신 HAR-RV 계열 모형으로 예측한 미래 분산을 빼는 방법도 살펴본다. 이 분석은 전체 표본으로 예측 모형을 추정했으며, **저자들도 각주 29에서 미래 정보 사용에 따른 편향을 명시한다.** 실시간 지표를 만들 때는 이 부분을 그대로 복제하면 안 된다. [BTZ, PDF 26쪽]

### 프로젝트에 어떻게 가져올까?

이 논문은 “왜 분산의 차이를 볼 가치가 있는가?”에 대한 출발점이다. 다만 우리가 만들 지표는 **현재 시점까지의 정보로 예측한 미래 분산**을 뺀 값으로 정의한다. 두 방식의 차이가 작다고 미리 가정하지 않고, 과거 분산을 이용한 단순 지표도 비교군으로 남긴다.

→ [부록 A: 세 가지 분산 차이와 측정 오차]({{ '/research/vkospi-appendix/' | relative_url }}#variance-premium)

<h2 id="bh">2. The VIX, the variance premium and stock market volatility</h2>

**저자:** Geert Bekaert, Marie Hoerova  
**게재:** *Journal of Econometrics*, 183 (2014), 181–192  

**원문:** [DOI](https://doi.org/10.1016/j.jeconom.2014.05.008)

### 어떤 질문을 다루는가?

이 논문은 네 편 중 프로젝트의 목표에 가장 직접적으로 연결된다. VIX가 높아진 이유를 **조건부 기대 분산의 증가**와 **분산 프리미엄의 증가**로 나누어 보고, 각 부분이 미래 수익률·경제활동·금융 불안정에 대해 서로 다른 정보를 주는지 분석한다.

같은 기간과 단위로 맞춘 뒤, 분산 프리미엄을 다음처럼 정의한다.

<div class="math">
\[
VP_t = IV_t - E_t^P\!\left[RV_{t,t+H}\right].
\]
</div>

원문의 식 (1)은 이를 VIX 제곱과 미래 22거래일 실현 분산의 기대값으로 표현한다. 수치 계산에서는 연율화된 VIX 제곱을 월간 단위로 환산한다. 이 글의 IVₜ는 이미 예측 대상과 단위를 맞춘 내재 분산을 뜻한다. [BH, §2, PDF 2–3쪽]

### 어떻게 기대 분산을 추정했는가?

1990년 1월 2일부터 2010년 10월 1일까지의 **5,208개 일별 중첩 관측치**를 사용한다. 5분 수익률 기반 실현 분산, 일·주·월 단위의 과거 정보, 연속 변동과 점프, 음의 수익률, VIX 등을 조합한 **31개 모형**을 비교한다.

따라서 이 논문은 MS-GARCH를 사용해 분해한 연구가 아니다. 실현 분산을 활용하는 HAR 계열 등을 비교하고, 예측 오차뿐 아니라 모수 안정성도 살핀다. 주요 선정 모형은 **HAR에 VIX 제곱을 추가한 Model 8**과 **연속·점프 성분을 사용하는 Model 11**이다. [BH, §2–3, Table 1·3, 식 (7)·(8)]

### 무엇을 발견했는가?

분산 프리미엄은 주식 수익률을 예측하는 정보를 담는 반면, 조건부 분산은 경제활동과 금융 불안정을 설명하는 데 더 유용하다는 결과를 제시한다. 두 성분을 구분하면 VIX 하나만 볼 때 가려지는 차이가 드러난다는 뜻이다. 또한 기대 분산을 더 신중하게 측정하면 기존 연구에서 보고한 프리미엄의 수익률 예측력이 줄어들 수 있음을 보여준다. [BH, §4–5]

### 프로젝트에 어떻게 가져올까?

**지표를 잘 분해하려면, 먼저 기대 분산을 잘 예측해야 한다.** MS-GARCH를 쓰는 것 자체가 성공 기준이 되어서는 안 된다. 장중 데이터를 확보할 수 있다면 HAR-RV 계열도 비교군에 포함하는 것이 이 선행연구와의 연결을 더 분명하게 한다.

‘공포 프리미엄’은 대중적인 설명용 이름으로 사용할 수 있다. 다만 통계적으로는 **분산 위험 프리미엄 추정치**다. 위험 회피 성향과 관련될 수 있지만, 모형 오차가 없는 순수한 심리 측정값은 아니다. 음수 값이 나온다고 반드시 계산 오류인 것도 아니다.

![같은 내재 분산을 가진 두 상황에서 기대 분산과 프리미엄의 비중이 달라지는 예시]({{ '/assets/images/vkospi-research/variance-decomposition.png' | relative_url }})

*그림 2. 이해를 돕기 위한 가상 수치. 내재 분산이 같더라도 분해 결과는 다를 수 있다. 실제 시장 관측치나 논문의 추정 결과가 아니다.*

→ [부록 A: 분해의 정의]({{ '/research/vkospi-appendix/' | relative_url }}#variance-premium) · [부록 B: 기간·단위 맞추기]({{ '/research/vkospi-appendix/' | relative_url }}#units)

<h2 id="forecast">3. Forecasting risk with Markov-switching GARCH models</h2>

**전체 제목:** *Forecasting risk with Markov-switching GARCH models: A large-scale performance study*  
**저자:** David Ardia, Keven Bluteau, Kris Boudt, Leopoldo Catania  
**게재:** *International Journal of Forecasting*, 34 (2018), 733–747  
**원문:** [DOI](https://doi.org/10.1016/j.ijforecast.2018.05.004)

### 왜 국면 전환을 넣는가?

GARCH는 큰 충격 뒤에 높은 변동성이 이어지는 현상을 모형화한다. 그러나 평온기와 고변동기에 충격의 크기·지속성이 다르면, 하나의 모수 집합으로 모든 기간을 설명하기 어려울 수 있다. MS-GARCH는 관측되지 않는 시장 국면에 따라 분산의 동학이 달라지도록 한다.

여기서 국면은 모형이 확률적으로 추정하는 상태다. **국면 1은 평온, 국면 2는 위기라고 사전에 확정된 정답이 있는 것은 아니다.** 추정된 특성을 보고 저변동·고변동으로 해석하고, 실제 사건과의 대응은 별도로 확인한다.

### 어떻게 검증했는가?

논문은 **426개 주식, 11개 주가지수, 8개 환율**을 대상으로 단일 국면과 MS-GARCH 계열을 비교한다. 16개 명세와 두 추정 방식인 최대우도·베이지안을 조합해 32개 후보를 평가한다.

§3의 구체적인 실험 설정은 학습 창 1,500개 수익률, 표본 밖 관측치 2,000개이며, 표본 밖 기간은 **2008년 10월 10일–2016년 11월 17일**이다. 모수는 10개 관측치마다 재추정하지만 예측은 매일 갱신한다. 예측 대상은 **1일·5일·10일 누적 수익률의 하방 위험**이며, VaR·ES와 왼쪽 꼬리 분포를 평가한다. [Ardia et al. 2018, §2.3·3, PDF 5쪽 및 각주 9]

11개 지수에는 **KOSPI**도 들어 있지만, 이것은 **KOSPI200·VKOSPI의 VRP 분해를 검증했다는 뜻은 아니다.** 또한 2016년 말 구성 종목에서 주식 표본을 선정했으므로, 당시 시장 전체를 매 시점 재현하는 생존편향 없는 투자 백테스트로 해석하지 않는다.

### 무엇을 발견했는가?

논문은 특히 주식 수익률에서 MS-GARCH가 단일 국면 모형보다 더 정확한 VaR·ES·왼쪽 꼬리 예측을 제공한다는 결과를 보고한다. 또한 모수 불확실성을 반영하는 것이 꼬리 예측에 도움이 된다고 설명한다. 모든 자산·명세에서 MS-GARCH가 항상 이긴다는 주장은 아니다. [Ardia et al. 2018, 초록·§3–4]

### 프로젝트에 어떻게 가져올까?

이 결과는 MS-GARCH를 **유망한 비교 후보**로 삼는 근거다. 하지만 꼬리 위험을 잘 맞추는 것과 **앞으로 한 달의 기대 분산을 잘 맞추는 것**은 다른 평가 문제다. 우리 프로젝트에서는 후자를 직접 검증해야 한다.

→ [부록 C: MS-GJR-GARCH와 국면 확률]({{ '/research/vkospi-appendix/' | relative_url }}#ms-gjr) · [부록 E: VaR·ES와 분산 평가의 차이]({{ '/research/vkospi-appendix/' | relative_url }}#evaluation)

<h2 id="implementation">4. Markov-Switching GARCH Models in R: The MSGARCH Package</h2>

**저자:** David Ardia, Keven Bluteau, Kris Boudt, Leopoldo Catania, Denis-Alexandre Trottier  
**게재:** *Journal of Statistical Software*, 91(4), 1–38 (2019)  

**원문:** [논문과 재현 자료](https://www.jstatsoft.org/article/view/v091i04)

### 어떤 논문인가?

MS-GARCH의 통계적 구조를 설명하고, 이를 R 패키지 `MSGARCH`로 구현하는 과정을 보여주는 소프트웨어 논문이다. 최대우도와 MCMC 추정, 국면 확률 계산, 조건부 변동성 및 수익률 분포 예측, VaR·ES 계산을 다룬다.

구현은 Haas et al. (2004)의 명세를 따른다. **각 국면에 대응하는 GARCH 분산 과정을 나란히 갱신**하여, 과거의 모든 국면 경로를 열거해야 하는 계산 문제를 피한다. MS-GARCH라는 이름 아래 여러 명세가 있으므로, 이 프로젝트도 어떤 명세를 사용하는지 명확히 적어야 한다. [Ardia et al. 2019, §1–2]

### 프로젝트에 필요한 기능은?

| 기능 | 용도 | 특히 주의할 점 |
| --- | --- | --- |
| `CreateSpec()` | GJR-GARCH, 오차분포, 국면 수 설정 | 단일 국면 비교군의 분포도 맞출 것 |
| `FitML()` / `FitMCMC()` | 모수 추정 | 수렴·초기값·모수 불확실성 확인 |
| `State()` | 필터·예측·평활 국면 확률 | 실시간 분석에서 평활 확률을 사용하지 않을 것 |
| `predict()` | 미래 변동성·분포 예측 | `vol`은 분산이 아닌 표준편차 |
| `Risk()` | VaR·ES 계산 | 기대 분산 예측 평가와 구분 |

논문은 SMI 수익률을 이용한 2국면 GJR-GARCH 예제와 롤링 VaR 평가를 제시한다. 이는 구현을 익히는 예시이며 한국 시장의 성능 검증은 아니다. `predict()`의 다기간 예측은 시뮬레이션을 사용하므로 난수 시드와 시뮬레이션 횟수도 재현 정보에 포함한다. [Ardia et al. 2019, §3.3·4]

### 필터 확률과 평활 확률을 구분하자

**필터 확률**은 해당 시점까지의 정보로 국면을 판단하고, **평활 확률**은 그 이후의 데이터까지 이용해 과거 국면을 다시 판단한다. 위기 구간을 사후적으로 설명할 때는 평활 확률이 유용하지만, 당시 알 수 있었던 지표로 제시하면 미래 정보가 들어간다.

필터 확률을 선택하는 것만으로 충분하지도 않다. 모수나 수익률의 평균을 전체 표본에서 추정했다면 여전히 미래 정보를 사용한 것이다. **전처리·모수 추정·국면 확률·예측 모두 그 날짜의 정보 범위를 지켜야 한다.**

{::nomarkdown}
<figure class="sketch-figure">
{% include sketches/vkospi-ms-garch-regimes.svg %}
<figcaption>그림 2-B. 2-국면 MS-GJR-GARCH의 국면 전환 구조(왼쪽)와 실시간 지표에서 필터 확률만 써야 하는 이유(오른쪽)</figcaption>
</figure>
{:/nomarkdown}

<div class="hand-note warn">
  <div class="hand-note-title">✏️ 손글씨 주의 메모 — 변동성 20% − 15% ≠ 5%p!</div>
  <p>VRP는 <strong>변동성(표준편차)의 차이가 아니라 분산(제곱)의 차이</strong>입니다! 예를 들어 내재변동성 20%, 기대변동성 15%라면 $0.20^2 - 0.15^2 = 0.0175$이며, 기대 분산이 더 크게 추정되면 VRP는 음수가 될 수도 있습니다.</p>
</div>

→ [부록 C: 필터링 식의 유도]({{ '/research/vkospi-appendix/' | relative_url }}#filtering) · [부록 D: 다기간 분산 예측]({{ '/research/vkospi-appendix/' | relative_url }}#forecasting)

<h2 id="project">5. 네 논문을 한국 시장 프로젝트로 연결하기</h2>

아래는 논문에 실린 결과가 아니라 **앞으로 검증할 프로젝트 설계안**이다.

### 연구 질문

> KOSPI200의 기대 분산을 추정할 때, MS-GJR-GARCH가 단순 과거 분산과 단일 GJR-GARCH보다 표본 밖 예측을 개선하는가? 그 차이가 VKOSPI 기반 분산 프리미엄의 해석에도 실질적인 영향을 주는가?

시작 모형은 과거 20거래일 분산, 단일 GJR-GARCH, 2국면 MS-GJR-GARCH로 둔다. GJR 모형끼리는 동일한 오차분포를 사용해 국면 전환의 효과를 비교한다. 고빈도 데이터가 확보되면 HAR-RV를 추가한다. 일별 종가 수익률의 제곱합은 장중 고빈도 실현 분산과 동일하지 않으므로, 데이터 수준에 따른 차이를 결과에 명시한다.

### 같은 변동성 지수를 보고도 추정치가 달라지는 이유

가상의 연율 변동성 지수가 20이라면 소수 단위 연율 분산은 (20/100)² = 0.04다. 같은 기간의 기대 분산을 연율 0.03으로 추정하면 프리미엄은 0.01이다. 다른 모형이 기대 분산을 0.045로 추정하면 프리미엄은 −0.005로 바뀐다. 지수는 그대로인데 추정 모형만으로 부호가 뒤집힌다. 여기서 0.01은 **분산의 차이**이므로 변동성 1%포인트로 읽으면 안 된다.

그래서 관측 시점마다 내재 분산, 모형별 기대 분산, 두 값의 차이를 함께 저장한다. 과거 20거래일은 첫 비교 모형의 **추정 창**이다. 앞으로 예측할 기간은 지수의 산출 기준에 따로 맞춘다.

### 계산과 평가를 시간상 분리한다

![오늘까지의 데이터로 지표를 고정하고 미래 기간이 끝난 뒤에만 실현 분산과 비교하는 흐름]({{ '/assets/images/vkospi-research/no-lookahead.png' | relative_url }})

*그림 3. 미래 정보 사용을 차단하는 자체 제작 운영 개념도. 과거 지표를 재계산한 값과 당일 실제로 산출했던 값을 구별해 보관한다.*

1. **오늘까지의 데이터만 사용한다.** KOSPI200과 VKOSPI의 기준 시점·거래일·결측 여부를 맞춘다.
2. **동일한 미래 기간을 예측한다.** 내재 분산과 예측 분산의 기간 및 연율화 단위를 맞춘다. 고정 거래일 근사를 쓴다면 그 오차를 명시한다.
3. **당일 값을 고정해 저장한다.** 지표와 함께 데이터 기준 시점, 모형 버전, 추정 창, 난수 시드, 수렴 상태를 기록한다.
4. **미래 기간이 끝난 후 평가한다.** 같은 날짜의 같은 실현 분산을 기준으로 모형별 평균제곱오차와 QLIKE 손실을 비교한다. 평가 기간이 끝나지 않은 관측치는 제외한다. 예측 창이 겹치므로 인접한 날짜의 손실 차이를 독립 표본처럼 처리하지 않는다.
5. **수익률 예측은 별도로 검증한다.** VRP가 크다는 사실과 이후 수익률이 높다는 가설을 구별한다. 겹치는 예측 기간에 따른 통계적 의존성도 고려한다.

일일 갱신을 위해 모수를 반드시 매일 재추정할 필요는 없다. 초기에는 일정 거래일 간격으로 모수를 재추정하고, 매일 새 관측치를 반영해 상태와 예측을 갱신할 수 있다. 이 규칙은 백테스트와 실제 운영에 동일하게 적용한다.

### 처음부터 주장하지 않을 것

- 높은 VRP가 곧바로 매수 신호라는 주장.
- 높은 변동성 국면이 모든 의미의 ‘위기’를 포착한다는 주장.
- VaR 성능이 좋으므로 한 달 기대 분산도 반드시 잘 맞춘다는 주장.
- 모형 잔차로 얻은 프리미엄을 순수한 투자자 감정으로 해석하는 주장.

이 연구의 첫 번째 산출물은 **분해가 명확하고 재현 가능한 VRP 추정 시계열**이다. 두 번째 산출물은 복잡한 모형이 단순한 모형보다 실제로 도움이 되는지를 보여주는 비교 결과다. MS-GARCH가 이기지 못하더라도, 어느 조건에서 복잡성이 정당화되지 않는지 확인했다면 유효한 연구 결과다.

<h2 id="references">참고문헌과 읽기 위치</h2>

아래의 ‘PDF 쪽’은 파일 뷰어에 표시되는 1부터 시작하는 페이지 번호다. 논문 본문에 인쇄된 쪽 번호와 다를 수 있다.

1. **BTZ:** Bollerslev, T., Tauchen, G., & Zhou, H. *Expected Stock Returns and Variance Risk Premia*. 읽은 판본: July 2008 초고. 정의·자료: PDF 15–20쪽; 기대 프리미엄 및 미래 정보 편향: PDF 26쪽, 각주 29; Table 2: PDF 34쪽. 최종 게재본: (2009), *The Review of Financial Studies*, 22(11), 4463–4492. [DOI](https://doi.org/10.1093/rfs/hhp008).
2. **BH:** Bekaert, G., & Hoerova, M. (2014). *The VIX, the variance premium and stock market volatility*. *Journal of Econometrics*, 183, 181–192. 정의·단위·모형: PDF 2–3쪽; 모형 선택: §3; 예측력: §4. [DOI](https://doi.org/10.1016/j.jeconom.2014.05.008).
3. **Ardia et al. 2018:** Ardia, D., Bluteau, K., Boudt, K., & Catania, L. (2018). *Forecasting risk with Markov-switching GARCH models: A large-scale performance study*. *International Journal of Forecasting*, 34, 733–747. 실험 설정: PDF 5쪽, §3 및 각주 9; 성능 비교: §3–4. [DOI](https://doi.org/10.1016/j.ijforecast.2018.05.004).
4. **Ardia et al. 2019:** Ardia, D., Bluteau, K., Boudt, K., Catania, L., & Trottier, D.-A. (2019). *Markov-Switching GARCH Models in R: The MSGARCH Package*. *Journal of Statistical Software*, 91(4), 1–38. 명세: PDF 3–7쪽; 예측: PDF 16–17쪽; 국면 확률: PDF 23–24쪽; 롤링 평가: PDF 30–31쪽. [DOI](https://doi.org/10.18637/jss.v091.i04).

[수식·유도·평가 방법을 정리한 부록으로 이동 →]({{ '/research/vkospi-appendix/' | relative_url }})
