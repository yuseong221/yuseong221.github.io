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

아래 코드는 기본 R에서 위부터 차례로 실행할 수 있다. 같은 글 안에서도 과제가 바뀌면 x에 다른 값을 넣는다. 중간 결과가 예상과 다르면 먼저 str(x)로 지금 x에 숫자 벡터가 들어 있는지, 표가 들어 있는지 확인한다. stopifnot은 괄호 안의 조건이 참이면 아무것도 출력하지 않고 넘어간다.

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

행렬 안에서 실제 값을 꺼내 보자. R은 첫 번째 원소의 위치를 1부터 센다.

~~~r
dim(volcano)
volcano[1:2, 1:3]
which(volcano == max(volcano), arr.ind = TRUE)
~~~

첫 출력은 87과 61이다. 대괄호 안에서 쉼표 앞은 행, 뒤는 열이다. 두 번째 줄은 왼쪽 위의 2행 3열만 잘라 낸다. 마지막 줄은 가장 높은 곳의 행과 열 번호를 보여 준다. 최대 높이를 묻는 문제에는 max가 답이고, 그 높이가 어디에서 나오는지 묻는 문제에는 which가 필요하다.

## 과제 3–5. 계산, 반복문, 조건문

**과제 3**  exp, factorial, choose의 값이 언제 Inf가 되는지 확인했다. 출력 자릿수를 늘리는 것과 저장할 수 있는 수의 크기를 늘리는 것은 다르다. 큰 조합의 로그가 필요하면 처음부터 lchoose를 쓴다.

~~~r
c(exp(709), exp(710))
c(factorial(170), factorial(171))
c(log(choose(2000, 1000)), lchoose(2000, 1000))
~~~

exp(709)는 약 $$8.22\times10^{307}$$인데 exp(710)은 Inf다. 710의 지수함수가 수학적으로 무한대가 된 것은 아니다. 보통의 배정밀도 실수로 저장할 수 있는 범위를 넘어섰다. 세 번째 줄에서 log를 나중에 씌우면 이미 Inf가 된 값을 받는다. lchoose는 조합의 로그를 계산하므로 약 1382.27을 얻는다. 나중에 아주 작은 확률들을 곱할 때도 먼저 로그를 취해 더하는 방법이 유용하다.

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

### 반복문에서 누락된 관측을 다루기

다음은 측정 한 건이 빠진 작은 예제다. 측정값을 더하는 변수와 실제로 더한 개수를 세는 변수를 따로 둔다.

~~~r
x <- c(12, NA, 15, 18)
total <- 0
count <- 0
for (value in x) {
  if (is.na(value)) next
  total <- total + value
  count <- count + 1
}
ans <- if (count > 0) total/count else NA_real_
c(total, count, ans, mean(x, na.rm = TRUE))
~~~

두 번째 반복에서는 next를 만나 덧셈과 개수 증가를 모두 건너뛴다. 최종 합은 45, 관측 수는 3이므로 평균은 15다. 분모를 length(x)로 쓰면 11.25가 된다. 모든 값이 빠진 경우에는 나눗셈을 하지 않도록 했다. 결측을 걸러 냈다는 사실과 결측이 연구 결과에 영향을 주지 않는다는 가정은 구분해야 한다.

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

### 히스토그램에서 높이와 넓이 확인

막대 폭이 일정하지 않은 경우를 직접 만들어 보자. 저장한 히스토그램 객체의 counts는 구간별 관측 수이고 density는 막대 높이다.

~~~r
h <- hist(cars$dist, breaks = c(0, 20, 40, 80, 120),
          plot = FALSE)
width <- diff(h$breaks)
cbind(count = h$counts, width = width, height = h$density,
      area = width*h$density)
stopifnot(abs(sum(width*h$density)-1) < 1e-12)
~~~

두 번째 막대는 18개를 담고 폭이 20이라 높이가 `18/(50*20) = 0.018`이다. 세 번째 막대는 17개를 담고 폭이 40이라 높이가 `17/(50*40) = 0.0085`다. 높이는 절반에도 못 미치지만 넓이는 0.36과 0.34로 비슷하다. 각 구간에 들어간 자료의 비율은 이 넓이로 비교한다.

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

네 번째 줄에서 만든 `px`는 순서대로 0회, 1회, …, 10회 성공할 확률이다. R의 첫 위치는 1이어서 `px[1]`이 0회에 해당한다. 그래서 5회까지 더할 때 위치를 세는 대신 성공 횟수 x에 조건을 걸었다. 왼쪽 꼬리 0.952651과 오른쪽 꼬리 0.047349를 합하면 1이다.

**4.2 연속형**  dnorm의 결과는 밀도다. 구간확률은 양 끝의 pnorm 값을 뺀다. 표준정규분포와 자유도별 t분포를 겹쳐 그려 양쪽 꼬리를 비교하고, 카이제곱분포에서는 자유도를 바꾸면서 비대칭성이 어떻게 달라지는지 봤다.

~~~r
pnorm(1.96) - pnorm(-1.96)
c(qnorm(.975), qt(.975, 5), qt(.975, 30))
curve(dnorm(x), -4, 4)
curve(dt(x, df = 5), add = TRUE, col = 2)
~~~

두 번째 출력의 1.960, 2.571, 2.042는 각각 상위 2.5% 경계다. 자유도 5인 t분포에서 오른쪽 꼬리에 2.5%만 남기려면 표준정규분포보다 훨씬 오른쪽으로 가야 한다. 자유도가 30이 되면 두 경계가 가까워진다. 아래 11-1의 표본크기가 6이라서 2.571을 사용하게 된다.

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

실행 결과에서 먼저 평균 2.005와 분산 1.943을 이론값과 비교한다. 그다음 표의 0회 행을 읽으면 모의실험 비율은 0.145이고 이론값은 약 0.122다. 표본평균이 이론값에 가깝다고 모든 사건의 상대도수까지 동일할 필요는 없다. 시드를 고정하면 같은 결과가 재현된다. 새로운 난수 1,000개를 뽑으면 이 비율도 달라질 수 있다.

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

### Q–Q 그림을 손으로 만드는 순서

정렬한 표본에서 1등, 2등에 해당하는 위치와 기준분포의 같은 순위에 해당하는 값을 한 쌍으로 만든다. 양 끝에서 확률을 정확히 0이나 1로 놓으면 정규분포 분위수가 무한대로 나가므로 ppoints를 쓴다.

~~~r
set.seed(150)
a <- rnorm(200)
b <- rexp(200, rate = 1)
q <- qnorm(ppoints(length(a)))
plot(q, sort(a), xlab = "Normal quantile", ylab = "Sample quantile")
qqline(a, col = 2)
qqnorm(b)
qqline(b, col = 2)
~~~

![정규 난수와 지수 난수 각각 200개를 정규 이론 분위수와 비교한 Q–Q 그림](/assets/img/fall-2026/qq-compare.png)
_앞 코드의 난수와 사분위수를 잇는 기준선이다. 양쪽 모두 가로축은 표준정규분포 분위수다._

정규표본에서도 끝의 점 몇 개는 흔들린다. 지수표본은 왼쪽이 0 아래로 내려가지 못하고 오른쪽 끝은 기준선 위로 크게 올라간다. 한두 점의 이탈보다 여러 점이 같은 방향으로 휘어지는지를 본다. 직선의 기울기가 1이 아니더라도 측정 단위나 표준편차가 다르면 정규분포일 수 있다.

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

이 시드로 얻은 상대도수는 0.1013, 0.1997, 0.3983, 0.2031, 0.0976이다. 결과 3이 가장 자주 나왔다. 0.3에서 0.7까지 가장 넓은 구간을 배정했기 때문이다. 경계 두 개를 옮겨서 이 결과를 바꿀 수 있다.

## 9-1. 이산확률분포의 중심극한정리 · 과제 17

**6.1**  여기서는 기호가 세 개다. n1은 한 번의 이항 난수에 들어가는 시행 수, n은 한 자료 세트에 들어가는 관측 수, m은 자료 세트를 반복해서 만드는 횟수다.

$$
X_i\sim B(n_1,p),\quad
E(\bar X)=n_1p,\qquad \operatorname{Var}(\bar X)=\frac{n_1p(1-p)}{n}.
$$

독립인 난수를 가정했다. $$n_1=10,\ p=0.1$$이면 평균은 1, 표본평균의 분산은 $$0.9/n$$이다. 성공 **비율**이 필요하면 $$\bar X/n_1$$을 계산해야 한다. 같은 반복문 안에서 난수 발생 부분을 포아송, 기하분포로 바꿔 봤다.

실험을 3회만 먼저 그려 본다고 생각하자. 행에 표본을 하나씩 쌓으면 1행의 평균 한 개, 2행의 평균 한 개, 3행의 평균 한 개가 얻어진다. R에서 m개의 행평균을 한꺼번에 계산하는 함수가 rowMeans다.

~~~r
set.seed(17)
n1 <- 10
p <- .1
n <- 30
m <- 5000
samples <- matrix(rbinom(m*n, n1, p), nrow = m, ncol = n)
xb <- rowMeans(samples)
c(mean(xb), n1*p, var(xb), n1*p*(1-p)/n)
phat <- xb/n1
c(mean(phat), var(phat), p*(1-p)/(n1*n))
~~~

한 행에는 성공 횟수 30개가 들어 있고, 한 횟수마다 시행 10번이 들어 있다. 따라서 한 행 전체를 성공 비율로 바꾸면 분모는 300이다. 횟수 평균의 이론분산은 0.03이고 비율의 이론분산은 0.0003이다. 확률변수를 10으로 나누면 분산은 100으로 나뉜다.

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

표에서 분산이 작아지는 것과 정규분포에 가까워지는 효과를 따로 확인하려면 표준화한다. 아래 코드에서 z의 각 열은 서로 다른 크기의 표본평균이다.

~~~r
ns <- c(10, 100, 1000)
standard <- sweep(z - mu, 2, sqrt(var/ns), "/")
rbind(mean = colMeans(standard),
      sd = apply(standard, 2, sd),
      coverage = colMeans(abs(standard) <= 1.96))
~~~

sweep의 두 번째 인수 2는 열을 따라 계산하라는 뜻이다. 먼저 열마다 같은 2를 뺀 다음 $$2/\sqrt{10}$$, $$2/\sqrt{100}$$, $$2/\sqrt{1000}$$으로 각각 나눈다. 평균이 0 근처이고 표준편차가 1에 가깝다는 것만으로 정규분포 여부가 결정되지는 않는다. 표준화한 평균이 −1.96과 1.96 사이에 든 비율은 0.9535, 0.9517, 0.9493이다. 세 비율은 모두 0.95에 가깝다. 꼬리의 모양을 더 확인하려면 첫 번째 열에 `qqnorm(standard[, 1])`과 `qqline(standard[, 1])`을 실행하고 세 번째 열과 비교한다.

## 10-1. 일변량 자료의 정리 · 과제 19

**7.1–7.2**  범주형 자료는 factor로 수준과 라벨을 정한 다음 table로 빈도를 구한다. 양적 자료는 최솟값, 사분위수, 평균, 표준편차를 확인했다. 신뢰구간을 직접 만들 때는 표준편차와 표준오차를 나눈다.

~~~r
x <- cars$dist
n <- length(x)
xbar <- mean(x)
s <- sd(x)
xbar + c(-1, 1)*qt(.975, n-1)*s/sqrt(n)
~~~

위 코드는 cars 자료의 제동거리를 모아 평균을 구한다. 결과는 약 35.66에서 50.30까지다. 이 구간의 중심은 관측된 평균이고, 양 끝까지의 거리는 t 분위수에 평균의 표준오차를 곱한 값이다. 개별 자동차의 제동거리 95%가 그 안에 들어간다는 뜻은 아니다. 속도에 따라 제동거리가 달라지는 자료라서 속도를 고정한 해석을 하려면 다음 절처럼 두 변수를 함께 보아야 한다.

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

상관계수 식에서 표본공분산과 두 표본표준편차에 공통으로 들어가는 자유도가 약분된다. 남은 편차 곱과 제곱합을 직접 계산해 `cor`와 비교한다.

~~~r
a <- cars$speed
b <- cars$dist
da <- a - mean(a)
db <- b - mean(b)
r <- sum(da*db) / sqrt(sum(da^2)*sum(db^2))
c(manual = r, builtin = cor(a, b))
stopifnot(abs(r-cor(a, b)) < 1e-12)
~~~

상관은 약 0.807이다. 평균보다 빠른 차에서 평균보다 긴 제동거리를 관측하면 두 편차가 모두 양수다. 평균보다 느리고 제동거리도 짧으면 둘 다 음수여서 역시 양의 곱이다. 이 합을 각 변수의 퍼짐으로 나눠 단위를 없앴다.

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

[수리통계학 4-2]({% post_url 2026-12-16-probability-to-inference %})와 같은 수치다. 출력의 t는 1.1677, df는 5, 양측 p값은 0.2956이다. 이 문제에서 단측검정을 하려면 표본을 보기 전에 방향을 정해 둔다.

~~~r
Tobs <- unname(one_t(x, 8)["T"])
c(less = pt(Tobs, 5), greater = pt(Tobs, 5, lower.tail = FALSE))
t.test(x, mu = 8, alternative = "greater")$p.value
~~~

관측값이 양수이므로 오른쪽 꼬리는 약 0.148이고 왼쪽은 약 0.852다. 양측 p값의 절반이 어느 방향의 단측 p값인지는 관측한 통계량의 부호에 달려 있다.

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

### Welch 검정 함수를 직접 만들어 대조하기

각 집단 표본평균의 분산 추정값은 각각 $$s_1/n_1$$과 $$s_2/n_2$$다. 서로 독립이므로 차이의 분산도 두 항의 합이다. 이 두 항을 a와 b로 따로 저장하면 자유도 식도 짧아진다.

~~~r
T_test_2A <- function(x, y) {
  n1 <- length(x)
  n2 <- length(y)
  a <- var(x)/n1
  b <- var(y)/n2
  T <- (mean(x) - mean(y))/sqrt(a+b)
  df <- (a+b)^2 / (a^2/(n1-1) + b^2/(n2-1))
  c(T = T, df = df, pvalue = 2*pt(-abs(T), df))
}
x1 <- c(8, 7, 9, 11, 6)
x2 <- c(6, 8, 5, 7)
manual <- T_test_2A(x1, x2)
ref <- t.test(x1, x2)
manual
stopifnot(max(abs(manual - c(ref$statistic, ref$parameter,
                              ref$p.value))) < 1e-10)
~~~

이 두 집단에서 평균은 8.2와 6.5다. 평균 차이 1.7을 표준오차로 나누면 t값 1.581을 얻는다. 자유도가 6.869인 것은 계산 실수가 아니다. Welch의 근사 자유도는 두 집단의 분산과 표본크기를 반영해서 소수가 될 수 있다.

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

차이 벡터를 직접 출력하면 첫 번째 젖소는 −0.1, 두 번째는 1.1, 세 번째는 1.4다. 첫 두 관측을 예로 들면, 원래 생산량 8.6과 7.5가 서로 다르더라도 각 개체의 처음 값을 기준으로 변화를 재게 된다.

~~~r
round(d, 1)
c(n = n, sum = sum(d), mean = dbar, se = sd(d)/sqrt(n))
stopifnot(abs(t.test(d, mu = 0)$p.value - fit$p.value) < 1e-10)
~~~

합이 5.1이므로 한 마리당 평균 차이는 0.51이다. 짝비교가 결국 **차이 열 하나에 대한 일표본 검정**인 것도 확인했다. 한쪽 값이 빠져 있다면 두 열에서 따로 누락값을 지우기 전에 같은 행의 두 값이 모두 있는지를 확인한다.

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
