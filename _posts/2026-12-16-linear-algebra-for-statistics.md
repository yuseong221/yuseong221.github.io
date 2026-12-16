---
layout: post
title: "통계수학2 강의노트"
date: 2026-12-16 18:03:00 +0900
categories: [2026년 2학기, 통계수학2]
tags: [선형대수, 대각화, 이차형식]
math: true
toc: true
description: "1장 벡터공간부터 10장 다변량분포와 이차형식까지. 강의안의 Part 구분과 예제 번호를 따라 계산했다."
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
  <div class="tldr-title">행렬 기호</div>
  <ul>
    <li>A′는 전치행렬, A⁻는 선택한 일반화역행렬, A⁺는 유일한 Moore–Penrose 역행렬이다.</li>
    <li>8장과 9장에서 b는 회귀계수 벡터이고 H는 적합값을 만드는 사영행렬이다.</li>
    <li>10장에서 V는 공분산행렬이다. 7장 SVD의 오른쪽 특이벡터 행렬과 구분한다.</li>
  </ul>
</div>

## 1장. 벡터공간과 선형변환

### 1.1 벡터공간과 부분공간

단순회귀식을 관측값마다 한 줄씩 적으면 $$y_i=\beta_0+\beta_1x_i+\varepsilon_i$$다. 이를 열로 쌓으면 $$\mathbf y=\beta_0\mathbf1_n+\beta_1\mathbf x+\boldsymbol\varepsilon$$. 오차를 빼고 만들 수 있는 벡터는 모두 $$\mathbf1_n,\mathbf x$$의 선형결합이다.

부분공간인지 확인할 때는 영벡터를 포함하는지, 두 벡터의 임의의 선형결합이 다시 그 안에 있는지 본다. 성분의 합이 0인 벡터들은 부분공간을 이룬다. 합이 1이면 영벡터부터 빠진다.

### 1.2 선형결합, 선형독립, 기저

$$a_1\mathbf u_1+\cdots+a_k\mathbf u_k=\mathbf0$$의 해가 $$a_1=\cdots=a_k=0$$뿐이면 선형독립이다. 공간 전체를 생성하면서 독립인 벡터들의 모임이 기저다. 앞의 회귀식에서 $$x_i$$가 전부 같으면 $$\mathbf x$$가 $$\mathbf1_n$$의 배수이므로 두 열을 놓아도 차원은 1이다.

세 관측값에서 표본평균을 빼면 성분의 합이 0이 된다. 이 벡터들을 전부 표현하려면 몇 개의 기저벡터가 필요할까? 조건을 $$x_3=-x_1-x_2$$로 풀면

$$
\begin{pmatrix}x_1\\x_2\\-x_1-x_2\end{pmatrix}
=x_1\begin{pmatrix}1\\0\\-1\end{pmatrix}
+x_2\begin{pmatrix}0\\1\\-1\end{pmatrix}.
$$

오른쪽 두 벡터의 선형결합이 영벡터라면 첫째 성분 때문에 $$x_1=0$$이고 둘째 성분 때문에 $$x_2=0$$이다. 따라서 두 벡터가 독립이고 방금 구한 평면 전체를 생성한다. 10장에서 관측 세 개로 분산을 구할 때 자유도가 2인 이유를 여기서 미리 볼 수 있다.

### 1.3 선형변환

$$T(a\mathbf x+b\mathbf y)=aT(\mathbf x)+bT(\mathbf y)$$. 특히 $$T(\mathbf0)=\mathbf0$$이어야 한다. 표준기저 $$\mathbf e_j$$에 대한 출력만 알면 $$T(\mathbf x)=\sum_j x_jT(\mathbf e_j)$$로 임의의 입력에 대한 출력을 계산할 수 있다.

## 2장. 행렬의 표기와 용어

**2.1–2.3**  $$\mathbf A=\{a_{ij}\}_{m\times n}$$에서 앞 첨자는 행, 뒤 첨자는 열이다. 벡터 $$\mathbf x$$는 열벡터이고 전치는 $$\mathbf x'$$로 적는다. 1장에서 구한 $$T(\mathbf e_j)$$를 차례대로 세우면 $$\mathbf A$$의 열이 된다.

$$
\mathbf A=[\mathbf a_1\ \cdots\ \mathbf a_n],\qquad
\mathbf A\mathbf x=x_1\mathbf a_1+\cdots+x_n\mathbf a_n.
$$

같은 곱을 행별로 읽으면 각 출력 성분을 계산하는 식이고, 열별로 읽으면 출력이 어느 공간에 있는지를 알려 준다. $$\mathbf A\mathbf e_j$$는 $$j$$열을 고르고 $$\mathbf e_i'\mathbf A$$는 $$i$$행을 고른다.

### 한 행렬을 세 가지로 읽기

뒤에서 대각화와 사영을 계산할 때 다시 쓸 행렬을 하나 잡는다.

$$
\mathbf A=\begin{pmatrix}2&1\\1&2\end{pmatrix},\qquad
\mathbf x=\begin{pmatrix}3\\1\end{pmatrix}.
$$

행을 따라가면 $$2(3)+1=7$$과 $$3+2(1)=5$$가 나온다. 열을 따라가면 첫 열의 세 배에 둘째 열을 더해 $$[7,5]'$$를 만든다. 변환으로 읽으면 입력 $$[3,1]'$$이 출력 $$[7,5]'$$로 옮겨간 것이다. 다음 두 장에서는 이 변환이 넓이를 얼마나 바꾸는지, 결과에서 원래 입력을 복원할 수 있는지 계산한다.

## 3장. 행렬식

### 3.1–3.4 소행렬식 전개, 순열, 기본 행 연산

한 행을 고정하고 $$i$$행과 $$j$$열을 지운 소행렬 $$\mathbf M_{ij}$$를 만든다. 여인자에는 부호가 붙는다.

$$
\lvert \mathbf A\rvert=\sum_j a_{ij}(-1)^{i+j}\lvert \mathbf M_{ij}\rvert.
$$

순열 정의로 쓰면 각 행과 열에서 정확히 하나씩 뽑은 곱에 순열의 부호를 붙여 더한다. 두 행을 바꾸면 부호가 바뀐다. 똑같은 행이 두 개 있으면 자리를 바꿔도 값이 같아야 하므로 행렬식이 0이다.

| 행 연산 | 행렬식의 변화 |
|---|---|
| 두 행의 교환 | −1배 |
| 한 행을 $$c$$배 | $$c$$배 |
| 다른 행의 배수를 한 행에 더하기 | 그대로 |

삼각화한 뒤 대각원소를 곱할 때 앞에서 교환한 횟수와 곱한 상수를 되돌린다.

**같은 행렬식을 두 방법으로 계산하기.** 앞의 행렬에서 첫째 행을 따라 전개하면 $$2\cdot2-1\cdot1=3$$이다. 이번에는 둘째 행에서 첫째 행의 반을 빼 보자.

$$
\begin{pmatrix}2&1\\1&2\end{pmatrix}
\longrightarrow
\begin{pmatrix}2&1\\0&3/2\end{pmatrix}.
$$

다른 행의 배수를 더한 것이므로 행렬식은 그대로다. 대각원소를 곱해도 3이다. 만일 분수를 피하려고 둘째 행을 먼저 두 배로 만든 뒤 첫째 행을 뺐다면 대각원소의 곱은 6이다. 그때는 앞에서 두 배 한 값을 되돌려야 한다.

그림으로는 단위 정사각형이 두 열 $$[2,1]'$$과 $$[1,2]'$$가 만드는 평행사변형으로 옮겨간다. 넓이가 3배다. 두 열이 같은 방향이면 평행사변형이 한 선분으로 눌려 넓이가 0이 된다.

### 3.5–3.9 대각 전개와 Laplace 전개

$$\lvert \mathbf A+t\mathbf I\rvert$$에서 $$t$$를 한 번씩 고르면 나머지 행과 열에서는 대응하는 주 소행렬식이 남는다. 2차에서 바로 확인하면

$$
\left|\begin{matrix}a+t&b\\c&d+t\end{matrix}\right|
=t^2+(a+d)t+(ad-bc).
$$

계수가 대각합과 행렬식이다. 6장 특성화방정식에서 다시 나온다. Laplace 전개는 한 행 대신 여러 행을 잡고 선택한 열에 대응하는 소행렬식과 나머지 소행렬식을 짝짓는다. 행별로 선형이라는 사실을 행렬 전체에 적용해 $$\lvert \mathbf A+\mathbf B\rvert=\lvert \mathbf A\rvert+\lvert \mathbf B\rvert$$로 쓰면 틀린다. 두 행렬이 모두 $$\mathbf I_2$$이면 왼쪽은 4, 오른쪽은 2다.

## 4장. 행렬연산

### Part I · 4.1–4.11

전치와 곱을 같이 쓰면 순서가 바뀐다. $$(\mathbf A\mathbf B)'=\mathbf B'\mathbf A'$$. 분할행렬의 곱도 각 블록의 안쪽 차원이 맞아야 한다.

$$
\mathbf X=[\mathbf1_n\ \mathbf x]\quad\Longrightarrow\quad
\mathbf X'\mathbf X=
\begin{pmatrix}n&\sum x_i\\ \sum x_i&\sum x_i^2\end{pmatrix}.
$$

- $$\operatorname{tr}(\mathbf A\mathbf B)=\operatorname{tr}(\mathbf B\mathbf A)$$는 두 합을 전개하면 모두 $$\sum_{i,j}a_{ij}b_{ji}$$가 되기 때문이다. 세 행렬 이상에서는 순환이동을 쓴다.
- $$\mathbf A\oplus\mathbf B$$는 대각 블록에 두 행렬을 배치한 직합이다. $$\mathbf A\otimes\mathbf B$$는 각각의 $$a_{ij}$$를 블록 $$a_{ij}\mathbf B$$로 바꾼 직적이다.

분할행렬에 숫자를 넣어 보자. 설명변수 관측값이 1, 2, 3이면 첫 열은 상수항이고 둘째 열은 설명변수다.

$$
\mathbf X=\begin{pmatrix}1&1\\1&2\\1&3\end{pmatrix},\quad
\mathbf X'\mathbf X=\begin{pmatrix}3&6\\6&14\end{pmatrix}.
$$

왼쪽 위 3은 자료 수, 두 개의 6은 설명변수의 합, 14는 제곱합이다. 행렬식은 $$3(14)-6^2=6$$이다. 일반식으로 써 보면 $$n\sum_i x_i^2-(\sum_i x_i)^2=n\sum_i(x_i-\bar x)^2$$다. 설명변수가 전부 같을 때 정확히 0이 된다. 1장에서 말한 열의 종속을 이번에는 행렬식으로 확인했다.

### Part II · 4.12–4.18

정방행렬일 때 역행렬 존재, 행렬식이 0이 아님, full rank는 동치다. 직사각행렬도 행의 최대 독립 개수와 열의 최대 독립 개수는 같다. rank가 $$r$$이면 독립인 열을 골라 $$\mathbf B$$에 모으고 모든 열을 그 열들의 선형결합으로 표시해 $$\mathbf A=\mathbf B\mathbf C$$로 분해한다. 두 행렬의 안쪽 차원이 $$r$$이다.

$$\operatorname{rank}(\mathbf X'\mathbf X)=\operatorname{rank}(\mathbf X)$$를 보일 때는 영공간을 비교한다. $$\mathbf X'\mathbf X\mathbf v=\mathbf0$$이면 $$\mathbf v'\mathbf X'\mathbf X\mathbf v=\lVert\mathbf X\mathbf v\rVert^2=0$$. 따라서 $$\mathbf X\mathbf v=\mathbf0$$이고 역방향도 바로 성립한다.

2장의 예제에서는 행렬식이 3이었으므로 역행렬이 있다.

$$
\mathbf A^{-1}=\frac13\begin{pmatrix}2&-1\\-1&2\end{pmatrix},\qquad
\mathbf A^{-1}\begin{pmatrix}7\\5\end{pmatrix}
=\frac13\begin{pmatrix}14-5\\-7+10\end{pmatrix}
=\begin{pmatrix}3\\1\end{pmatrix}.
$$

영공간에 0 외의 벡터가 있으면 이런 복원이 불가능하다. $$\mathbf A\mathbf v=\mathbf0$$일 때 $$\mathbf x$$와 $$\mathbf x+\mathbf v$$가 같은 출력으로 가기 때문이다. 이때도 출력에서 알 수 있는 성분은 어떻게 구할지 8장에서 다룬다.

## 5장. 특수행렬

### Part I · 5.1–5.4 대칭, 멱등, 직교

합벡터 $$\mathbf1_n$$으로 $$\mathbf J_n=\mathbf1_n\mathbf1_n'$$을 만든다. $$\mathbf J_n^2=n\mathbf J_n$$이므로

$$
\mathbf C_n=\mathbf I_n-\frac1n\mathbf J_n,\qquad
\mathbf C_n'=\mathbf C_n,\quad \mathbf C_n^2=\mathbf C_n.
$$

$$\mathbf C_n\mathbf x$$는 각 관측값에서 표본평균을 뺀 벡터다. 평균이 이미 0이므로 두 번 적용해도 같다.

강의 그림 5.2에서 $$\mathbf P=\begin{pmatrix}1&0\\0&0\end{pmatrix}$$와 $$\mathbf K=\begin{pmatrix}1&1\\0&0\end{pmatrix}$$는 둘 다 멱등이다. $$[1,2]'$$를 넣으면 각각 $$[1,0]'$$과 $$[3,0]'$$으로 간다. 두 사영의 도착 공간은 같아도 수직으로 내리는 쪽은 대칭인 $$\mathbf P$$다. 직교행렬의 조건은 또 다르다. $$\mathbf Q'\mathbf Q=\mathbf I$$여서 길이와 내적을 보존한다.

![벡터 (1,2)를 같은 가로축 위로 내리는 직교사영과 비스듬한 사영](/assets/img/fall-2026/two-projections.png)
_두 결과를 다시 사영하면 각각 그 자리에 남는다. 원래 점에서 가로축까지 거리가 가장 짧은 쪽은 왼쪽이다._

이때 거리를 재는 출발점은 **원래 점 (1, 2)**이다. $$\mathbf x-\mathbf P\mathbf x=[0,2]'$$의 길이는 2이고 $$\mathbf x-\mathbf K\mathbf x=[-2,2]'$$의 길이는 $$\sqrt8$$이다. 최소제곱에서 잔차가 설명변수의 열공간과 직교해야 하는 이유가 이 그림에 있다.

### Part II · 5.5–5.7 이차형식과 양정치

직교행렬의 매개화에 이어 $$\mathbf x'\mathbf A\mathbf x$$의 부호를 봤다. 대칭행렬에서 모든 $$\mathbf x\ne\mathbf0$$에 대해 값이 양수이면 양정치, 0 이상이면 비음정치다. $$\mathbf X'\mathbf X$$는 언제나 비음정치다. 양정치가 되려면 $$\mathbf X$$의 열들이 독립이어야 한다.

2장에서 쓴 행렬의 대각원소는 2이고 비대각원소는 1이다. 이 행렬의 이차형식을 전개하면

$$
\mathbf x'\mathbf A\mathbf x=2x_1^2+2x_1x_2+2x_2^2
=(x_1+x_2)^2+x_1^2+x_2^2.
$$

$$\mathbf x\ne\mathbf0$$이면 마지막 두 항 중 하나는 양수다. 따라서 양정치다. 대각원소만 보고 판정하지 않도록 비대각원소를 둘 다 3으로 바꿔 보자. $$[1,-1]'$$에서 값이 $$2-6+2=-2$$이고 $$[1,1]'$$에서 10이므로 부호가 섞인다.

## 6장. 고유치와 고유벡터

**Part I · 6.1–6.3**  $$\mathbf A\mathbf u=\lambda\mathbf u$$에서 $$\mathbf u\ne\mathbf0$$이므로 $$\lvert \mathbf A-\lambda\mathbf I\rvert=0$$을 푼다. 고유치가 0인 경우도 포함한다. 중복도를 세어 고유치를 더하면 대각합, 곱하면 행렬식이다.

**Part II · 6.4–6.5**  근의 중복도 $$m_k$$와 독립인 고유벡터 수 $$g_k=n-\operatorname{rank}(\mathbf A-\lambda_k\mathbf I)$$를 비교한다.

$$
\mathbf A=\begin{pmatrix}2&1\\0&2\end{pmatrix}
\quad\Rightarrow\quad m_1=2,\quad g_1=1.
$$

$$\lambda=2$$를 대입하면 두 번째 성분이 0이어야 하므로 독립인 방향은 하나다. $$2\mathbf I_2$$는 같은 특성화방정식을 가져도 두 방향이 다 살아 있다.

**Part III · 6.6–6.8**  직교행렬의 고유치는 절댓값이 1이고 멱등행렬에서는 $$\lambda^2=\lambda$$다. 직접곱에서는 고유치가 두 고유치의 곱으로 나타난다. $$\mathbf A\mathbf B\mathbf u=\lambda\mathbf u$$이고 $$\lambda\ne0$$이면 $$\mathbf B\mathbf u\ne\mathbf0$$이므로 $$\mathbf B\mathbf A$$의 고유벡터 하나를 바로 얻는다.

### 특성방정식에서 고유벡터까지 직접 구하기

2장에서 둔 행렬의 특성식은 $$(2-\lambda)^2-1=(3-\lambda)(1-\lambda)$$다. 고유치를 하나씩 대입한다.

| 고유치 | 남는 제약 | 길이 1인 고유벡터 |
|---|---|---|
| 3 | $$-u_1+u_2=0$$ | $$\mathbf p_1=[1,1]'/\sqrt2$$ |
| 1 | $$u_1+u_2=0$$ | $$\mathbf p_2=[1,-1]'/\sqrt2$$ |

둘은 내적이 0이다. 따라서 모든 벡터를 합 방향과 차이 방향으로 겹치지 않게 나눌 수 있다. $$[3,1]'=[2,2]'+[1,-1]'$$에서 첫 부분을 세 배, 두 번째 부분을 한 배 하면 $$[6,6]'+[1,-1]'=[7,5]'$$이다. 2장과 같은 결과다. 두 방향으로 늘어난 길이의 배수 $$3\times1$$이 3장의 넓이 배수와도 일치한다.

## 7장. 행렬의 대각화

**Part I · 7.1–7.2**  항상 $$g_k\le m_k$$이고 실대칭행렬이면 등호가 성립한다. 서로 다른 고유치에 속한 고유벡터들은 직교한다. 같은 고유공간 안에서도 정직교기저를 잡아 $$\mathbf P'\mathbf A\mathbf P=\mathbf D$$로 쓸 수 있다.

$$\mathbf P=[\mathbf p_1\ \mathbf p_2]$$로 세우면 $$\mathbf P'\mathbf x$$가 두 방향에서 읽은 좌표다. 대각행렬 $$\mathbf D=\operatorname{diag}(3,1)$$을 곱해서 각 성분을 늘리고 $$\mathbf P$$로 되돌린다. 따라서 $$\mathbf A=\mathbf P\mathbf D\mathbf P'$$다. 같은 변환을 두 번 적용하면 가운데의 $$\mathbf P'\mathbf P$$가 단위행렬이 된다.

$$
\mathbf A^m=\mathbf P\mathbf D^m\mathbf P'
=\frac12\begin{pmatrix}3^m+1&3^m-1\\3^m-1&3^m+1\end{pmatrix}.
$$

$$m=2$$이면 대각원소 5, 비대각원소 4다. $$m$$을 20으로 바꿔도 계산할 것은 $$3^{20}$$뿐이다.

**Part II · 7.3**  Cayley–Hamilton 정리는 특성다항식에 원래 행렬을 대입하면 영행렬이 된다는 내용이다. 위의 2차 예에서는 $$\mathbf A^2-4\mathbf A+4\mathbf I=\mathbf0$$. 대각화가 안 돼도 높은 거듭제곱을 낮출 수 있다.

**7.4 SVD**  $$m\le n$$인 경우 강의 정리 7.8에서는 $$\mathbf A=\mathbf P[\mathbf D\ \mathbf0]\mathbf Q'$$로 썼다. 자료행렬로 넘어오면 표기가 바뀐다.

$$
\mathbf X=\mathbf U\boldsymbol\Sigma\mathbf V',\qquad
\mathbf Z=\mathbf X\mathbf V=\mathbf U\boldsymbol\Sigma.
$$

$$\mathbf V$$의 열은 새 축이고 $$\mathbf Z$$는 그 축에서 읽은 좌표다. 열별로 중심화했다면 $$\mathbf X'\mathbf X/(n-1)$$의 고유치는 특이값의 제곱을 $$n-1$$로 나눈 값이다.

### 직사각행렬에서는 왜 축을 두 벌 쓰는가

$$\mathbf X$$의 열 수가 2이고 행 수가 3이면 입력 방향은 두 성분, 출력 방향은 세 성분이어야 한다. 같은 벡터를 양쪽에 놓는 고유치식으로는 크기가 맞지 않는다. 대신 $$\mathbf X'\mathbf X$$의 단위 고유벡터 $$\mathbf v_j$$와 양의 고유치 $$d_j^2$$에서 시작한다.

$$
\mathbf u_j=\frac{\mathbf X\mathbf v_j}{d_j},\qquad
\mathbf u_j'\mathbf u_j
=\frac{\mathbf v_j'\mathbf X'\mathbf X\mathbf v_j}{d_j^2}=1.
$$

즉 입력 방향 $$\mathbf v_j$$는 출력 방향 $$\mathbf u_j$$로 가면서 길이가 $$d_j$$배가 된다. $$d_j=0$$이면 그 방향은 영벡터로 보내진다. 무어–펜로즈 역행렬을 만들 때는 양의 특이값만 뒤집어 $$\mathbf X^+=\sum_{d_j>0}d_j^{-1}\mathbf v_j\mathbf u_j'$$로 쓴다.

## 8장. 일반화역행렬

### 8.1–8.4 어떤 조건을 요구하는가

$$\mathbf M=\mathbf A^+$$는 다음 네 조건을 만족하는 유일한 Moore–Penrose 역행렬이다.

$$
\mathbf A\mathbf M\mathbf A=\mathbf A,\quad
\mathbf M\mathbf A\mathbf M=\mathbf M,\quad
(\mathbf A\mathbf M)'=\mathbf A\mathbf M,\quad
(\mathbf M\mathbf A)'=\mathbf M\mathbf A.
$$

일반화역행렬 $$\mathbf G=\mathbf A^-$$에는 $$\mathbf A\mathbf G\mathbf A=\mathbf A$$만 요구한다. $$\mathbf y=\mathbf A\mathbf z$$인 일치방정식이라면 $$\mathbf A\mathbf G\mathbf y=\mathbf A\mathbf G\mathbf A\mathbf z=\mathbf y$$여서 $$\mathbf G\mathbf y$$가 해가 된다. $$\mathbf G\mathbf A\mathbf G$$를 택하면 반사적 일반화역행렬을 만들 수 있다.

### 보충 예제 · 중복된 설명변수가 있는 최소제곱

8장 16쪽의 예에서 $$\mathbf X=\mathbf1_3\mathbf1_2'$$, $$\mathbf y=[1,2,6]'$$이다. 여기서 $$\mathbf G$$는 **$$\mathbf X'\mathbf X$$의 일반화역행렬**이다.

$$
\mathbf X'\mathbf X=3\mathbf J_2,\quad
\mathbf X'\mathbf y=[9,9]',\qquad
\hat{\mathbf b}=\mathbf G\mathbf X'\mathbf y.
$$

| 선택 | 해 |
|---|---|
| $$\mathbf G_1=\operatorname{diag}(1/3,0)$$ | $$[3,0]'$$ |
| $$\mathbf G_2=\operatorname{diag}(0,1/3)$$ | $$[0,3]'$$ |
| $$(\mathbf X'\mathbf X)^+=\mathbf J_2/12$$ | $$[1.5,1.5]'$$ |

세 경우 모두 $$b_1+b_2=3$$이다. $$b_1=1.5+t,\ b_2=1.5-t$$로 쓰면 길이의 제곱이 $$4.5+2t^2$$가 되므로 세 번째 해가 최소 norm을 갖는다.

![계수 b1과 b2의 합이 3인 직선에서 원점과 가장 가까운 해](/assets/img/fall-2026/projection.png)

$$\mathbf H=\mathbf X\mathbf G\mathbf X'=\mathbf J_3/3$$이므로 $$\hat{\mathbf y}=\mathbf H\mathbf y=[3,3,3]'$$. 잔차는 $$[-2,-1,3]'$$이고 잔차제곱합은 14다.

위 예제를 SVD로 다시 풀면 $$\mathbf X'\mathbf X=3\mathbf J_2$$의 고유치는 6과 0이다. 단위벡터 $$\mathbf v=\mathbf1_2/\sqrt2$$, $$\mathbf u=\mathbf1_3/\sqrt3$$와 특이값 $$\sqrt6$$ 하나만 남는다.

$$
\mathbf X^+=\frac1{\sqrt6}\mathbf v\mathbf u'
=\frac16\mathbf1_2\mathbf1_3',\qquad
\mathbf X^+\mathbf y=\frac{1+2+6}{6}\mathbf1_2.
$$

**아직 예측할 수 없는 것**도 있다. 새 설명변수가 $$[2,2]$$라면 예측값은 $$2(b_1+b_2)=6$$으로 같다. $$[2,1]$$이라면 해 $$[3,0]'$$에서는 6, $$[0,3]'$$에서는 3이다. 표본에서 관찰한 두 열이 같다는 제약을 벗어나면 두 변수의 효과를 어떻게 나눴는지에 따라 예측이 달라진다.

## 9장. 행렬미적분

**Part I · 9.1–9.3**  행렬함수와 Newton–Raphson 반복법을 배웠다. 스칼라에서 $$x_{r+1}=x_r-f(x_r)/f'(x_r)$$를 쓰듯이 벡터에서는 현재 점에서 선형화한 방정식을 풀어 이동량을 정한다. 스칼라함수의 미분 $$\partial\theta/\partial\mathbf x$$는 열벡터다.

예제 9.5의 최소제곱식을 미분한다. $$\partial(\mathbf x'\mathbf A\mathbf x)/\partial\mathbf x=(\mathbf A+\mathbf A')\mathbf x$$에서 대칭일 때만 바로 두 배로 쓸 수 있다.

$$
\frac{\partial}{\partial\mathbf b}
(\mathbf y-\mathbf X\mathbf b)'(\mathbf y-\mathbf X\mathbf b)
=-2\mathbf X'\mathbf y+2\mathbf X'\mathbf X\mathbf b.
$$

0으로 놓으면 8장의 정규방정식이다. 헤시안 $$2\mathbf X'\mathbf X$$가 비음정치라 해는 최솟값을 주지만 여러 개일 수 있다.

### 최소제곱식에서 교차항이 두 배인 이유

$$
\begin{aligned}
Q(\mathbf b)&=(\mathbf y-\mathbf X\mathbf b)'(\mathbf y-\mathbf X\mathbf b)\\
&=\mathbf y'\mathbf y-\mathbf y'\mathbf X\mathbf b-
\mathbf b'\mathbf X'\mathbf y+\mathbf b'\mathbf X'\mathbf X\mathbf b.
\end{aligned}
$$

가운데 두 항은 서로 전치 관계인데 각각 크기가 $$1\times1$$이라 값이 같다. 첫 항은 b와 무관하므로 미분하면 0이고, 두 교차항을 합쳐 미분하면 $$-2\mathbf X'\mathbf y$$다. 마지막 항은 $$\mathbf X'\mathbf X$$가 대칭이라 $$2\mathbf X'\mathbf X\mathbf b$$다.

정규방정식을 $$\mathbf X'(\mathbf y-\mathbf X\hat{\mathbf b})=\mathbf0$$으로 옮겨 쓰면 잔차와 각 열의 내적이 0이라는 뜻이다. 5장에서 그림으로 본 수직 조건이 여기서는 1계조건으로 나왔다.

Newton–Raphson도 한 번 계산해 보자. $$f(x)=x^2-2$$에서 $$x_0=1$$을 고르면 $$x_1=1-(-1)/2=1.5$$이고 $$x_2=1.5-0.25/3\simeq1.4167$$이다. 여러 변수에서는 이 나눗셈 자리에 미분행렬을 계수로 하는 연립방정식이 들어간다.

**Part II · 9.5, 9.7**  $$\mathbf A\mathbf A^{-1}=\mathbf I$$를 미분해서 역행렬의 미분을 구한다. 행렬의 순서를 보존해야 한다.

$$
\frac{d\mathbf A^{-1}}{dt}=-\mathbf A^{-1}\frac{d\mathbf A}{dt}\mathbf A^{-1}.
$$

대칭행렬에서 $$e_1(\mathbf A)\ge\cdots\ge e_n(\mathbf A)$$로 놓으면 $$\mathbf x'\mathbf A\mathbf x/(\mathbf x'\mathbf x)$$는 최소·최대 고유치 사이에 있다. 정직교 고유벡터로 전개하면 고유치들의 가중평균이 되기 때문이다.

## 10장. 다변량분포와 이차형식

**10.1–10.4**  관측대상이 $$N$$개이고 변수가 $$k$$개이면 $$\mathbf X$$는 $$N\times k$$다. 비보정 제곱합·교차곱 행렬은 $$\mathbf X'\mathbf X$$, 평균을 보정하면 $$\mathbf X'\mathbf C_N\mathbf X$$다. 이를 $$N-1$$로 나누면 표본공분산행렬이다. 각 공분산을 해당 표준편차의 곱으로 나누면 상관계수가 된다.

**10.5**  $$\mathbf x\sim N_n(\boldsymbol\mu,\mathbf V)$$, $$\mathbf V\succ0$$, $$\mathbf A'=\mathbf A$$라 하자. $$Q=\mathbf x'\mathbf A\mathbf x$$를 다룰 때는 $$\mathbf B=\mathbf V^{1/2}\mathbf A\mathbf V^{1/2}$$를 대각화한다. $$\mathbf B$$가 멱등이면 0이 아닌 고유치가 모두 1이므로 카이제곱분포가 나온다. 비중심모수는 $$\boldsymbol\mu'\mathbf A\boldsymbol\mu$$다.

표본평균과 표본분산의 독립성은 정리 10.4를 쓴다. 이번에는 선형형식의 행렬을 $$\mathbf B=\mathbf1_n'/n$$으로 두고 $$\mathbf V=\sigma^2\mathbf I_n$$을 대입한다.

$$
\mathbf B\mathbf V\mathbf C_n=\frac{\sigma^2}{n}\mathbf1_n'\mathbf C_n=\mathbf0.
$$

그래서 정규표본의 $$\bar X$$와 $$(n-1)S^2=\mathbf x'\mathbf C_n\mathbf x$$는 독립이다. $$\operatorname{rank}(\mathbf C_n)=n-1$$이므로 자유도도 정해진다. 8장 예제의 잔차를 만드는 $$\mathbf I_3-\mathbf H$$가 바로 $$\mathbf C_3$$다. 추정한 오차분산은 $$14/2=7$$이다.

<div class="hand-note tip">
  <div class="hand-note-title">자유도가 n − r인 이유</div>
  <p>열공간의 차원이 r이면 적합값에 r개 방향을 쓴다. 잔차를 만드는 I − H는 그 방향의 성분을 0으로 만들고 나머지 n − r개를 남긴다. 분산이 같은 독립 정규오차라면 남은 성분을 표준화해 제곱한 합이 자유도 n − r의 카이제곱분포를 따른다.</p>
</div>

**10.6**  멱등이 아니면 서로 다른 0 아닌 고유치 $$\gamma_i$$와 각각의 중복도 $$\nu_i$$를 모은다. $$Q=\sum_i\gamma_iW_i$$에서 $$W_i$$는 독립인 $$\chi^2_{\nu_i}(\theta_i)$$다. 이 가중합의 누적분포함수 $$F_Q(u)$$를 구한 뒤 $$u_p=\inf\{u:F_Q(u)\ge p\}$$를 찾는다. 고유치가 서로 다른데 자유도만 더하면 가중치 정보가 사라진다.

### 10장 계산 예제 · 공분산행렬을 직접 만들기

세 관측대상에서 두 변수를 측정한 결과가 $$(1,2),(2,2),(3,5)$$라고 하자. 열평균이 2와 3이므로 다음을 얻는다.

$$
\mathbf C_3\mathbf X=\begin{pmatrix}-1&-1\\0&-1\\1&2\end{pmatrix},
\qquad
\mathbf X'\mathbf C_3\mathbf X=\begin{pmatrix}2&3\\3&6\end{pmatrix}.
$$

왼쪽의 두 열을 내적하면 $$(-1)(-1)+0(-1)+1(2)=3$$이다. 비대각원소가 바로 이 값이다. 중심화행렬이 대칭·멱등이라 $$(\mathbf C_3\mathbf X)'(\mathbf C_3\mathbf X)=\mathbf X'\mathbf C_3\mathbf X$$가 된다. 자유도 2로 나누면 두 표본분산이 1과 3, 표본공분산이 1.5다. 표본상관계수는 $$1.5/\sqrt3\simeq0.866$$이다.

마지막으로 $$\mathbf V=\mathbf I_2,\ \boldsymbol\mu=\mathbf0$$이고 이 글에서 계속 쓴 $$\mathbf A$$를 이차형식에 넣어 보자. 직교변환한 성분 $$Z_1,Z_2$$가 독립 표준정규이므로 $$Q=3Z_1^2+Z_2^2$$다. 평균은 4이고 분산은 $$2(3^2+1^2)=20$$이다. 자유도 2인 보통 카이제곱변수의 평균 2, 분산 4와 다르다. 양의 고유치가 두 개라는 정보에 **그 값이 각각 얼마인지**까지 필요하다.

[2026년 2학기 공부 노트 모아보기]({% post_url 2026-12-16-fall-2026 %})
