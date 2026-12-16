---
layout: post
title: "R프로그래밍 및 실험 강의노트"
date: 2026-12-16 18:04:00 +0900
categories: [2026년 2학기, R프로그래밍 및 실험]
tags: [R, 모의실험, 가설검정]
math: true
toc: true
description: "과제 1–13과 8주차 1강부터 12주차 2강까지. 분포 그래프, 모의실험, 자료 정리, 일표본·이표본 검정을 실습 순서대로 정리했다."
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
  <div class="tldr-title">실습에서 쓴 함수와 변수</div>
  <ul>
    <li>d는 확률질량 또는 밀도, p는 누적확률, q는 분위수, r은 난수다.</li>
    <li>9주차의 n은 표본크기, m은 반복 횟수다. 이항분포 실습에는 한 번의 시행 횟수 n1도 나온다.</li>
    <li>12주차는 두 벡터를 따로 입력하는 A-type, 집단 열을 두는 B-type, 짝을 맞춰 차이를 구하는 대응표본 순서다.</li>
  </ul>
</div>

## 과제 1–2. 마이데이터와 R 시작하기

**과제 1**에서는 마이데이터를 정리했다. 여러 기관에 나뉘어 있는 자신의 정보를 어디로 전송해서 어떤 서비스에 쓸지 본인이 정한다. 금융기관별 계좌 내역을 한곳에서 조회하는 경우를 예로 들었다.

**과제 2**에서는 R에서 함수 이름을 잘못 입력했을 때의 오류부터 확인했다. plot과 plt는 다른 이름이다. 내장 자료 volcano를 불러와 같은 행렬을 등고선, 색을 채운 등고선, 입체 그림으로 그렸다.

~~~r
data(volcano)
str(volcano)
contour(volcano)
filled.contour(volcano)
persp(volcano, theta = 30, phi = 25)
~~~

행과 열은 위치, 그 안의 값은 높이다. persp에서 시점을 바꿔도 원래 행렬은 변하지 않는다.

## 과제 3–5. 계산, 반복문, 조건문

**과제 3**  exp, factorial, choose의 값이 언제 Inf가 되는지 확인했다. 출력 자릿수를 늘리는 것과 저장할 수 있는 수의 크기를 늘리는 것은 다르다. 큰 조합의 로그가 필요하면 처음부터 lchoose를 쓴다.

~~~r
c(exp(709), exp(710))
c(factorial(170), factorial(171))
c(log(choose(2000, 1000)), lchoose(2000, 1000))
~~~

**과제 4**  100부터 200까지 차례대로 더했다. for는 반복할 값을 처음에 정한다. while은 조건을 먼저 확인하고 repeat는 본문 안에서 break를 만날 때까지 반복한다.

~~~r
s <- 0
for (i in 100:200) s <- s + i
stopifnot(s == sum(100:200), s == 15150)
~~~

**과제 5**  $$x\ge0$$이면 제곱근, 음수이면 절댓값을 돌려주는 함수를 만들었다. if에 넣는 조건은 길이 1이어야 하므로 벡터 전체에는 원소별로 적용한다.

~~~r
f <- function(x) if (x >= 0) sqrt(x) else abs(x)
sapply(c(4, -3, 0), f)
~~~

CSV를 읽은 다음에는 str로 변수의 자료형을 먼저 본다. 숫자로 입력된 집단 코드와 평균을 구할 수 있는 측정값을 구분해야 한다.

## 과제 6–8. 그래프 그리기

- **6**  $$x=(0,\ldots,100)\pi/50$$에서 sin과 cos을 그린다. plot으로 좌표계를 만들고 lines로 추가하는 방법, cbind로 묶어 matplot에 넣는 방법을 비교했다.
- **7**  cars의 speed와 dist를 산점도로 그렸다. 히스토그램에 density 곡선을 겹칠 때는 세로축을 밀도로 맞춘다.
- **8**  3.3절에서 이산형 일양분포와 이항·포아송·기하분포의 질량을 직접 계산해 그렸다. 이산형은 가능한 점에 세로선을 긋고 연속형 밀도는 곡선으로 연결한다.

~~~r
x <- (0:100)*pi/50
matplot(x, cbind(sin(x), cos(x)), type = "l", lty = 1:2, col = 1:2)
legend("bottomleft", c("sin", "cos"), lty = 1:2, col = 1:2)
plot(cars$speed, cars$dist)
hist(cars$dist, probability = TRUE)
lines(density(cars$dist), col = 2)
~~~

## 과제 9–10. 확률분포 함수

**4.1 이산형**  $$X\sim B(n,p)$$에서 $$n=10,\ p=0.3$$으로 놓았다. dbinom은 한 점의 확률, pbinom은 그 점까지의 누적확률이다.

~~~r
n <- 10
p <- 0.3
x <- 0:n
px <- choose(n, x)*p^x*(1-p)^(n-x)
stopifnot(isTRUE(all.equal(px, dbinom(x, n, p))))
plot(x, px, type = "h", lwd = 3)
c(sum(px[x <= 5]), pbinom(5, n, p))
pbinom(5, n, p, lower.tail = FALSE)
~~~

마지막 줄은 $$P(X>5)$$다. $$P(X\ge5)$$를 구하려면 경계에 4를 넣는다. 기하분포 dgeom의 첫 번째 인수는 첫 성공 전까지의 실패 횟수다.

**4.2 연속형**  dnorm의 결과는 밀도다. 구간확률은 양 끝의 pnorm 값을 뺀다. 표준정규분포와 자유도별 t분포를 겹쳐 그려 양쪽 꼬리를 비교하고, 카이제곱분포에서는 자유도를 바꾸면서 비대칭성이 어떻게 달라지는지 봤다.

~~~r
pnorm(1.96) - pnorm(-1.96)
c(qnorm(.975), qt(.975, 5), qt(.975, 30))
curve(dnorm(x), -4, 4)
curve(dt(x, df = 5), add = TRUE, col = 2)
~~~

## 과제 11–13. 난수 발생과 상대도수

**11**에서 이산형은 rbinom, rpois, rgeom으로 뽑아 table로 세고 표본크기로 나눴다. **12**에서 연속형은 rnorm, rt, rchisq로 뽑아 이론 밀도와 히스토그램을 겹쳐 봤다. 정규분포의 세 번째 인수는 표준편차다.

**13**에서는 이항분포 $$B(20,0.1)$$부터 확률 계산과 난수 발생을 한 번에 복습했다. 발생하지 않은 값은 table에서 빠지므로 이론값과 나란히 놓기 전에 범주를 고정한다.

~~~r
set.seed(13)
n <- 20
p <- .1
rx <- rbinom(1000, n, p)
freq <- table(factor(rx, levels = 0:n)) / length(rx)
cbind(observed = as.numeric(freq), theory = dbinom(0:n, n, p))
c(mean(rx), n*p, var(rx), n*p*(1-p))
~~~

이론평균은 2, 분산은 1.8이다. 표본을 더 많이 뽑는 것과 한 번의 이항실험에서 시행 횟수 $$n$$을 늘리는 것은 다른 조작이다.

## 8-1. 정규성 검정 · 과제 15

**5.3**  정규확률그림에서 이론 분위수와 정렬된 관측값을 비교한다. 정규분포, 일양분포, 이항분포, 포아송분포, 지수분포에서 뽑아 모양을 비교했다. 이산형은 같은 값이 반복되어 점이 수평으로 줄지어 나타난다.

~~~r
set.seed(15)
x <- rnorm(100, 0, 1)
qqnorm(x)
qqline(x, col = 2)
ks.test(x, "pnorm", mean = 0, sd = 1)
~~~

Kolmogorov–Smirnov 통계량은 경험분포함수와 기준 CDF 사이의 최대 수직거리다. 여기서는 기준분포를 미리 $$N(0,1)$$로 정했다. 같은 표본에서 평균과 표준편차를 추정해 대입하면 통상적인 일표본 KS 검정의 p값을 그대로 해석할 수 없다.

## 8-2. 모의실험 · 과제 16

**5.4**  runif로 0과 1 사이의 수를 만든 다음 구간을 잘라 동전과 주사위 결과를 만들었다. 실습 1에서는 경계가 0, 0.1, 0.3, 0.7, 0.9, 1이다. 각 결과가 나올 확률은 구간의 길이다.

~~~r
set.seed(16)
n <- 10000
u <- runif(n)
rn <- cut(u, breaks = c(0, .1, .3, .7, .9, 1),
          include.lowest = TRUE, labels = FALSE)
table(rn)/n
~~~

이론 비율은 순서대로 0.1, 0.2, 0.4, 0.2, 0.1이다. 이어서 이항분포의 시행 횟수를 늘렸을 때 정규근사가 얼마나 맞는지 그래프로 비교했다.

## 9-1. 이산확률분포의 중심극한정리 · 과제 17

**6.1**  여기서는 기호가 세 개다. n1은 한 번의 이항 난수에 들어가는 시행 수, n은 한 자료 세트에 들어가는 관측 수, m은 자료 세트를 반복해서 만드는 횟수다.

$$
X_i\sim B(n_1,p),\quad
E(\bar X)=n_1p,\qquad \operatorname{Var}(\bar X)=\frac{n_1p(1-p)}{n}.
$$

독립인 난수를 가정했다. $$n_1=10,\ p=0.1$$이면 평균은 1, 표본평균의 분산은 $$0.9/n$$이다. 성공 **비율**이 필요하면 $$\bar X/n_1$$을 계산해야 한다. 같은 반복문 안에서 난수 발생 부분을 포아송, 기하분포로 바꿔 봤다.

## 9-2. 연속확률분포의 중심극한정리 · 과제 18

**6.2**  정규분포 실습의 mu와 var는 모두 5였다. 따라서 rnorm에 넣는 표준편차는 $$\sqrt5$$다. 지수분포 실습 3에서는 $$\lambda=0.5$$이므로 평균은 2, 분산은 4다. [수리통계학 3-1]({% post_url 2026-12-16-probability-to-inference %})의 척도 $$\beta$$로 쓰면 $$\beta=1/\lambda=2$$이다.

강의에서 바꿔 본 두 수 중 m을 10,000으로 고정하고 n을 세 가지로 바꿔 다시 실행했다.

~~~r
set.seed(2026)
lambda <- 0.5
mu <- 1/lambda
var <- 1/lambda^2
sim <- function(n, m) {
  xbar <- numeric(m)
  for (i in seq_len(m)) {
    x <- rexp(n, rate = lambda)
    xbar[i] <- mean(x)
  }
  xbar
}
m <- 10000
z <- sapply(c(10, 100, 1000), function(n) sim(n, m))
rbind(mean = colMeans(z), variance = apply(z, 2, stats::var))
~~~

| n | 표본평균들의 평균 | 표본평균들의 분산 | 이론값 $$4/n$$ |
|---:|---:|---:|---:|
| 10 | 1.9963 | 0.40818 | 0.4 |
| 100 | 1.9978 | 0.04069 | 0.04 |
| 1,000 | 2.0009 | 0.00403 | 0.004 |

![지수분포에서 표본크기별로 구한 표본평균 만 개의 분포](/assets/img/fall-2026/sampling.png)

n을 늘리면 분포가 2 근처로 좁아진다. n을 고정하고 m만 늘리면 같은 분포를 그릴 때 막대의 들쭉날쭉함이 줄어든다.

## 10-1. 일변량 자료의 정리 · 과제 19

**7.1–7.2**  범주형 자료는 factor로 수준과 라벨을 정한 다음 table로 빈도를 구한다. 양적 자료는 최솟값, 사분위수, 평균, 표준편차를 확인했다. 신뢰구간을 직접 만들 때는 표준편차와 표준오차를 나눈다.

~~~r
x <- cars$dist
n <- length(x)
xbar <- mean(x)
s <- sd(x)
xbar + c(-1, 1)*qt(.975, n-1)*s/sqrt(n)
~~~

## 10-2. 이변량 자료의 정리 · 과제 20

**7.3**  부모와 자녀의 착용 여부를 행과 열로 둔 실습 표다. 행마다 합이 1이 되도록 나누면 부모의 착용 여부별로 자녀의 착용 비율을 비교할 수 있다.

~~~r
x <- rbind(c(54, 7), c(35, 15))
addmargins(x)
prop.table(x, 1)
prop.table(x, 2)
~~~

첫 열의 행별 비율은 $$54/61$$과 $$35/50$$이다. margin을 2로 바꾸면 첫 열의 분모가 89로 같아진다.

**7.4**  두 변수가 모두 양적 자료이면 산점도를 먼저 그리고 cor로 상관계수를 구한다. cor.test를 쓰면 상관계수의 추정값과 함께 무상관 가설에 대한 검정 결과를 볼 수 있다.

## 11-1. 일표본 평균 검정 · 과제 21

**8.1–8.3**  $$H_0:\mu=\mu_0$$ 아래에서 $$T=(\bar X-\mu_0)/(S/\sqrt n)$$를 계산한다. 정규표본이면 자유도는 $$n-1$$이다. 양측검정은 절댓값을 씌워 양쪽 꼬리를 더한다. 단측검정은 대립가설 방향에 따라 꼬리를 정한다.

~~~r
one_t <- function(x, mu0) {
  n <- length(x)
  T <- (mean(x) - mu0)/(sd(x)/sqrt(n))
  c(T = T, pvalue = 2*pt(-abs(T), n-1))
}
x <- c(7, 8, 8, 9, 10, 9)
one_t(x, 8)
t.test(x, mu = 8)
~~~

## 11-2. 일표본 비율 검정 · 과제 22

**8.4**  성공 300회, 전체 500회이면 $$\hat p=0.6$$이다. 귀무가설 $$p_0=0.5$$ 아래의 표준오차를 써서 구한 Z값과 R에서 출력하는 카이제곱 통계량을 비교한다.

~~~r
Z <- (.6 - .5)/sqrt(.5*(1-.5)/500)
c(Z^2, prop.test(300, 500, p = .5, correct = FALSE)$statistic)
prop.test(300, 500, p = .5)
~~~

연속성 보정을 끄면 둘 다 20이다. 기본 설정에서는 보정 때문에 값이 조금 달라진다.

<div class="hand-note warn">
  <div class="hand-note-title">실습에서 잘못 넣기 쉬운 인수</div>
  <p>7 이상일 확률을 구할 때는 <code>pbinom(6, n, p, lower.tail = FALSE)</code>를 쓴다. 검정의 <code>paired = TRUE</code>는 두 벡터의 같은 순번이 하나의 짝일 때 사용한다.</p>
</div>

## 12-1. 독립 이표본 검정 · 과제 23

**9.1 A-type**  두 집단을 벡터 x, y로 나누어 입력한다. 실습에서는 먼저 var.test로 두 모분산의 비를 검정하고 등분산과 이분산 계산을 각각 했다. 강의 함수 T_test_2A의 s1, s2는 표본분산이다.

$$
T=\frac{\bar x-\bar y}{\sqrt{s_1/n_1+s_2/n_2}},\qquad
df=\frac{(s_1/n_1+s_2/n_2)^2}{(s_1/n_1)^2/(n_1-1)+(s_2/n_2)^2/(n_2-1)}.
$$

위 식은 Welch 검정이다. 공통 모분산을 가정하면 합동분산을 쓰고 자유도는 $$n_1+n_2-2$$다. F검정에서 기각하지 못했다는 사실만으로 두 모분산이 같다고 확정할 수는 없다.

## 12-2. B-type과 짝비교 · 과제 24

**9.1 B-type**  측정값을 한 열에, 집단을 다른 열에 놓는다. 앞의 두 벡터와 자료 배치만 다르다. 아래 숫자는 두 명령을 대조하기 위한 예다.

~~~r
x1 <- c(8, 7, 9, 11, 6)
x2 <- c(6, 8, 5, 7)
x <- c(x1, x2)
method <- factor(rep(1:2, c(length(x1), length(x2))))
var.test(x ~ method)
t.test(x ~ method)
t.test(x1, x2)
t.test(x ~ method, var.equal = TRUE)
~~~

**9.2 종속표본**  과제 24 실습 2에서는 같은 젖소 10마리의 기존 사료와 새 사료 급여 시 생산량을 비교했다. $$d_i$$를 새 사료에서 기존 사료를 뺀 값으로 정한다. $$H_0:\mu_d=0$$, $$H_1:\mu_d\ne0$$이다.

~~~r
x <- c(8.6, 7.5, 7.8, 10.6, 10.1, 10.7, 11.3, 9.9, 10.1, 9.4)
y <- c(8.5, 8.6, 9.2, 11.9, 10.5, 9.6, 11.2, 10.1, 11.8, 9.7)
d <- y - x
n <- length(d)
dbar <- mean(d)
T <- dbar / (sd(d) / sqrt(n))
pvalue <- 2 * pt(-abs(T), n - 1)
fit <- t.test(y, x, paired = TRUE)
stopifnot(abs(fit$p.value - pvalue) < 1e-10)
c(dbar = dbar, T = T, pvalue = pvalue)
fit$conf.int
~~~

$$\bar d=0.51$$, $$T=1.8735$$, 자유도 9, 양측 p값은 0.0938이다. 평균 차이의 95% 신뢰구간은 약 $$(-0.106,1.126)$$이다. 관측된 평균은 증가했지만 유의수준 5%에서 평균 차이가 0이라는 귀무가설을 기각하지 못한다. 두 열의 순서를 따로 바꾸면 짝이 깨지므로 젖소 번호 순서를 유지한다.

{::nomarkdown}
<details class="proof-fold">
<summary>추가 연습 · 가상 시험 점수 8쌍으로 검정 방식 비교</summary>

<figure class="sketch-figure">
{% include sketches/fall26-paired-vs-welch.svg %}
<figcaption>과제의 사료 실험과 별개의 예시다. 같은 사람의 두 점수 사이에 양의 공분산이 있어 짝을 유지하면 평균 차이의 표준오차가 작아진다.</figcaption>
</figure>
</details>
{:/nomarkdown}

[2026년 2학기 공부 노트 모아보기]({% post_url 2026-12-16-fall-2026 %})
