---
layout: post
title: "[R프로그래밍 및 실험] 모의실험에서 t검정까지, R로 직접 확인하기"
date: 2026-12-16 18:04:00 +0900
categories: [2026년 2학기, R프로그래밍 및 실험]
tags: [R, 모의실험, 가설검정]
math: true
toc: true
description: "확률함수와 표본평균의 분포를 확인하고, 직접 계산한 검정통계량을 R의 내장 함수와 대조한다."
---

<nav class="series-nav" aria-label="2026년 2학기 노트">
  <strong>2026-2학기</strong>
  <a href="{% post_url 2026-12-16-fall-2026 %}">모아보기</a>
  <a href="{% post_url 2026-12-16-growth-models %}">경제성장</a>
  <a href="{% post_url 2026-12-16-probability-to-inference %}">수리통계</a>
  <a href="{% post_url 2026-12-16-linear-algebra-for-statistics %}">통계수학2</a>
  <span class="current-ep">R실습</span>
  <a href="{% post_url 2026-12-16-time-series-models %}">시계열</a>
  <a href="{% post_url 2026-12-16-portfolio-risk-and-pricing %}">투자론</a>
  <a href="{% post_url 2026-12-16-gis-spatial-uncertainty %}">GIS</a>
</nav>

<div class="tldr-card">
  <div class="tldr-title">📌 R 프로그래밍 및 실험, 30초 핵심 요약</div>
  <ul>
    <li><strong>d / p / q / r 4종 세트</strong>: 밀도(<code>d</code>), 누적확률(<code>p</code>), 분위수(<code>q</code>), 난수(<code>r</code>)를 분포 이름 앞에 붙여 일관되게 호출한다.</li>
    <li><strong>모의실험과 중심극한정리</strong>: 한 번에 뽑는 표본 수 $n$이 커지면 평균의 표준오차가 $\sigma/\sqrt{n}$로 줄어들고 모양이 정규에 가까워진다(반복 횟수 $B$와 구분!).</li>
    <li><strong>대응표본 vs 독립표본</strong>: 같은 8명 데이터라도 짝을 살리면 공분산 $-2\operatorname{Cov}(A,B)$만큼 개인차 노이즈가 빠져 p값이 0.391 → <strong>0.007</strong>로 바뀐다.</li>
  </ul>
</div>

같은 여덟 명이 두 번 시험을 봤다. 두 번째 평균은 첫 번째보다 3점 높다. R에서 두 점수 벡터를 t검정에 넣으면 p값이 0.391 정도 나온다. 그런데 인수를 하나 추가하면 0.007까지 내려간다. 어느 쪽이 이 자료에 맞을까?

이번 학기 실습 순서대로 벡터를 다루는 일부터 시작해 보자. 아래 예제는 가상의 자료로 만들었다. 모두 기본 R에서 위에서부터 실행할 수 있다.

## 1. 벡터를 정리할 때 지켜야 하는 단위

~~~r
a <- c(68, 74, 81, 63, 79, 72, 85, 70)
b <- c(72, 76, 80, 67, 84, 75, 86, 76)
scores <- data.frame(id = seq_along(a), pre = a, post = b)
scores$change <- with(scores, post - pre)
scores[scores$change < 0, c("id", "change")]
summary(scores$change)
~~~

대괄호 안에서 쉼표 앞에는 행 조건을, 뒤에는 가져올 열 이름을 썼다. 결과에서 점수가 내려간 사람은 3번 한 명이다. 변화량을 작은 순으로 정렬하면 −1, 1, 2, 3, 4, 4, 5, 6이다. 평균은 3점, 중앙값은 3.5점이다.

여기서 각 열을 따로 정렬한 다음 빼면 어떻게 될까? 열평균은 같지만 **누구의 점수가 몇 점 바뀌었는지**가 사라진다. 결측값을 제외할 때도 두 열에 같은 행 조건을 적용한다.

~~~r
ok <- complete.cases(scores[c("pre", "post")])
both <- scores[ok, ]
tab <- with(both, table(start = pre >= 75, improved = change > 0))
tab
prop.table(tab, margin = 1)
~~~

처음에 75점 미만인 5명은 모두 올랐고 75점 이상인 3명 중에는 2명이 올랐다. 행별 비율에서 분모는 각각 5와 3이다. 열별 비율을 구하면 점수가 오른 사람 가운데 처음에 75점 이상이었던 사람의 비율인 2/7을 읽게 된다. 같은 표를 보고 다른 질문에 답할 수 있다.

## 2. 분포 함수 네 가지를 한 세트로 쓰기

[R과 함께 볼 수리통계학 예제]({% post_url 2026-12-16-probability-to-inference %})에서는 평균 5분인 지수분포를 썼다. 이 분포의 율모수는 0.2다.

| 접두사 | 계산 | 예시 |
|---|---|---|
| d | 확률질량 또는 밀도 | dexp(5, rate = .2) |
| p | 누적확률 | pexp(5, rate = .2) |
| q | 누적확률에 해당하는 분위수 | qexp(.9, rate = .2) |
| r | 지정한 개수의 난수 | rexp(100, rate = .2) |

~~~r
pexp(5, rate = .2, lower.tail = FALSE)
qexp(.9, rate = .2)
pbinom(6, size = 10, prob = .5, lower.tail = FALSE)
sum(dbinom(7:10, size = 10, prob = .5))
~~~

첫 출력은 5분을 넘길 확률 0.3679다. 두 번째는 첫 손님이 그 시간 안에 도착할 확률이 90%가 되는 시점인 약 11.51분이다. 연속분포에서 밀도 자체는 한 점의 확률과 다르다.

마지막 두 줄은 공정한 동전을 독립적으로 열 번 던져 앞면이 **7번 이상** 나올 확률 0.171875를 구한다. 이산분포의 오른쪽 꼬리에서 자주 생기는 실수가 있다. 7을 초과하면 8부터 세므로 경계에 6을 넣어야 한다.

## 3. 한 번의 실험과 5,000번의 실험

5분이라는 평균을 알더라도 실제 대기시간은 오른쪽으로 길게 늘어진다. 여러 번 측정한 뒤 평균을 내면 그 모양이 어떻게 바뀔까?

~~~r
set.seed(2026)
means <- function(n, B = 5000) {
  replicate(B, mean(rexp(n, rate = .2)))
}
m1 <- means(1)
m5 <- means(5)
m50 <- means(50)
round(sapply(list(n1=m1, n5=m5, n50=m50),
             function(x) c(mean=mean(x), sd=sd(x))), 3)
~~~

함수 안의 한 번의 반복은 대기시간을 $$n$$개 뽑아 평균 **하나**를 돌려준다. 따라서 세 벡터의 길이는 모두 5,000이다. $$n$$은 한 번에 관측할 손님 수, $$B$$는 실험을 처음부터 되풀이하는 횟수다.

| 한 번에 뽑은 수 | 평균들의 평균 | 평균들의 표준편차 | 이론상 표준오차 |
|---:|---:|---:|---:|
| 1 | 5.111 | 5.064 | 5.000 |
| 5 | 4.987 | 2.238 | 2.236 |
| 50 | 4.995 | 0.710 | 0.707 |

![표본크기 1, 5, 50에서 5000번 계산한 대기시간 평균의 분포](/assets/img/fall-2026/sampling.png)
_가로축은 비교를 위해 0분부터 15분까지 표시했다. 점선은 모집단 평균인 5분이다. 표본이 커지면 5분 근처에 평균이 모이고 오른쪽으로 긴 꼬리가 짧아진다._

독립일 때는 합의 분산이 $$25n$$이므로 평균의 분산은 $$25/n$$이다. 이 식은 작은 표본에서도 정확하다. 중심극한정리는 표준화한 평균의 **분포 모양**이 표준정규분포에 가까워진다는 이야기다. 반복 횟수만 늘리면 지금 보고 있는 분포를 더 정밀하게 그릴 수 있지만 한 번의 표본평균이 더 정확해지지는 않는다.

~~~r
plot(ecdf(m50), main = "Empirical CDF", xlab = "Minutes")
curve(pnorm(x, 5, 5/sqrt(50)), add = TRUE, col = "tomato", lwd = 2)
qqnorm(m50)
qqline(m50, col = "tomato")
~~~

경험적 누적분포함수는 한 점까지 쌓인 관측 비율을 보여 준다. Q–Q 그림은 같은 순위의 분위수를 짝짓는다. 가운데는 잘 맞아도 양쪽 끝의 점이 휜다면 극단값의 확률에 정규근사를 쓰기 전에 한 번 더 살펴볼 만하다.

## 4. 대응표본 t검정 직접 계산하기

맨 처음의 두 점수로 돌아가자. 사람 사이의 차이를 지우기 위해 각 사람의 변화량 $$D_i$$를 만들고 $$H_0:E[D_i]=0$$을 양측 검정한다. 사람 간 변화량들은 독립이고 정규분포를 따른다고 가정한다. 표본이 여덟 쌍뿐이라 이 가정이 특히 중요하다.

$$
t=\frac{\bar D}{S_D/\sqrt n},\qquad
\bar D\pm t_{n-1,0.975}\frac{S_D}{\sqrt n}.
$$

~~~r
before <- c(68, 74, 81, 63, 79, 72, 85, 70)
after  <- c(72, 76, 80, 67, 84, 75, 86, 76)
d <- after - before
n <- length(d)
se <- sd(d) / sqrt(n)
stat <- mean(d) / se
p <- 2 * pt(-abs(stat), df = n - 1)
ci <- mean(d) + c(-1, 1) * qt(.975, n - 1) * se
fit <- t.test(after, before, paired = TRUE)
stopifnot(abs(p - fit$p.value) < 1e-10)
c(mean = mean(d), se = se, t = stat, p = p)
ci
~~~

평균 변화는 3점, 표준오차는 약 0.802점이다. 자유도 7에서 t값은 3.742, 양측 p값은 0.00725다. 모평균 변화의 95% 신뢰구간은 **1.10점에서 4.90점**이다. 검정에 앞서 변화량의 점 그림과 Q–Q 그림을 살피고, 한 관측을 뺐을 때 결과가 크게 달라지는지도 볼 수 있다.

~~~r
stripchart(d, method = "stack")
shapiro.test(d)
sapply(seq_along(d), function(i) mean(d[-i]))
t.test(after, before)$p.value
~~~

마지막 줄의 기본값은 두 독립표본에 대한 Welch 검정이다. 여기서 p값이 약 0.391로 달라지는 이유는 다음 식에서 찾을 수 있다.

$$
\operatorname{Var}(B-A)
=\operatorname{Var}(B)+\operatorname{Var}(A)
-2\operatorname{Cov}(A,B).
$$

처음에 높은 점수를 받은 사람이 두 번째에도 대체로 높은 점수를 받았다. 양의 공분산을 반영하면 변화량의 표준오차가 작아진다. 어떤 검정을 쓸지는 점수를 수집한 시점에 이미 정해져 있었다. Shapiro–Wilk 검정의 p값 하나로 소표본의 정규성이 보장되는 것도 아니다.

{::nomarkdown}
<figure class="sketch-figure">
{% include sketches/fall26-paired-vs-welch.svg %}
<figcaption>그림. 같은 8명의 시험 점수에서 독립 Welch 검정(p=0.391)과 대응표본 t검정(p=0.007)이 극명하게 갈리는 이유</figcaption>
</figure>
{:/nomarkdown}

<div class="hand-note warn">
  <div class="hand-note-title">⚠️ R 코딩 실수 TOP 2 체크!</div>
  <ol>
    <li><strong>이산분포 오른쪽 꼬리</strong>: 7번 이상 나올 확률은 <code>pbinom(7, ..., lower.tail=FALSE)</code>가 아니라 <strong>6</strong>을 넣어야 합니다(<code>lower.tail=FALSE</code>는 $P(X &gt; 6) = P(X \ge 7)$)!</li>
    <li><strong>검정 선택 시점</strong>: <code>paired = TRUE</code>는 p값이 작게 나오는 쪽을 골라 넣는 옵션이 아니라, <strong>같은 사람에게서 두 번 쟀다는 자료 수집 구조</strong>가 정해 주는 것입니다!</li>
  </ol>
</div>

## 5. 자료가 달라졌을 때

- **한 집단의 평균**을 기준과 비교하면 한 표본 t검정을 쓴다. 위에서 변화량과 0을 비교한 것도 이 경우다.
- **서로 다른 사람들로 구성한 두 집단**의 평균은 Welch 검정으로 비교할 수 있다. 공통 분산을 가정할 근거가 있으면 합동분산을 쓰는 방법도 있다. 분산비에 대한 F검정은 정규성에 민감하다.
- **상승한 사람의 비율**을 묻는다면 성공 횟수와 시행 횟수에 관심이 있다. 독립이고 성공확률이 같은 시행이라면 아래처럼 정확 이항검정을 할 수 있다.

~~~r
binom.test(sum(d > 0), length(d), p = .5)$p.value
~~~

7명이 올랐을 때 양측 p값은 0.0703125다. 1점 상승과 6점 상승을 똑같이 한 번의 성공으로 세면 크기에 관한 정보가 사라진다. 평균 변화와 상승 확률은 애초에 서로 다른 질문이다. 비교 집단이 없는 이 예제로는 무엇이 점수를 올렸는지까지 밝힐 수 없다.

*수업 범위* · 벡터와 함수, 표와 그래프, 확률분포, 모의실험, 정규성 진단과 한 표본·두 표본 추론. [R의 t.test 함수 안내](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/t.test.html)
