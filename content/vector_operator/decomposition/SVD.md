# 특이값 분해(SVD): 입력 공간과 출력 공간의 고유기저 사이의 연결

> 핵심 관점: 특이값과 특이벡터를 먼저 정의하지 않는다. 입력 공간과 출력 공간의 두 고유값 문제에서 출발하여, 원래 연산자가 두 고유기저를 어떻게 연결하는지 분석한다. 그 과정에서 특이값 분해가 자연스럽게 도출된다.

## 1. 입력 공간과 출력 공간

일반적인 선형연산자 $\hat M$이 유한차원 내적 공간 $\mathcal X$에서 $\mathcal Y$로 작용한다고 하자.

$$
\mathcal X\xrightarrow{\;\hat M\;}\mathcal Y
$$

수반연산자 $\hat M^\dagger$는 반대 방향으로 작용한다.

$$
\mathcal Y\xrightarrow{\;\hat M^\dagger\;}\mathcal X
$$

따라서 각 공간 내부에서 작용하는 두 연산자를 구성할 수 있다.

$$
\boxed{
\begin{aligned}
\hat M^\dagger\hat M &: \mathcal X\rightarrow\mathcal X,\\[6pt]
\hat M\hat M^\dagger &: \mathcal Y\rightarrow\mathcal Y.
\end{aligned}
}
$$

이 두 연산자는 단순히 원래 연산자를 두 번 적용하는 것이 아니라, 입력 공간과 출력 공간에서 각각 전달 관계를 분석하기 위한 연산자이다.

예를 들어 임의의 입력벡터 $|x\rangle$, $|y\rangle\in\mathcal X$에 대해

$$
(\hat M|x\rangle)^\dagger(\hat M|y\rangle)
=\langle x|\hat M^\dagger\hat M|y\rangle
$$

이다. 즉, $\hat M^\dagger\hat M$은 $\hat M$에 의한 변환 이후의 내적을 입력 공간에서 표현한다. $\hat M\hat M^\dagger$는 출력 공간에서 이에 대응하는 역할을 한다.

두 연산자는 모두 에르미트이며 양의 준정부호이다. 실제로

$$
\begin{aligned}
(\hat M^\dagger\hat M)^\dagger&=\hat M^\dagger\hat M,\\
(\hat M\hat M^\dagger)^\dagger&=\hat M\hat M^\dagger,
\end{aligned}
$$

이고, $|x\rangle\in\mathcal X$, $|y\rangle\in\mathcal Y$에 대해

$$
\begin{aligned}
\langle x|\hat M^\dagger\hat M|x\rangle&=\|\hat M|x\rangle\|^2\geq 0,\\
\langle y|\hat M\hat M^\dagger|y\rangle&=\|\hat M^\dagger|y\rangle\|^2\geq 0.
\end{aligned}
$$

따라서 각 공간에서 음이 아닌 실수 고유값과 완전한 정규직교 고유기저를 얻을 수 있다.

## 2. 두 공간의 고유값 문제를 독립적으로 정의한다

입력 공간과 출력 공간의 고유값 방정식을 각각 다음과 같이 정의한다.

$$
\boxed{
\begin{aligned}
\hat M^\dagger\hat M|\lambda_{R,i}\rangle
&=\lambda_{R,i}|\lambda_{R,i}\rangle,\\[10pt]
\hat M\hat M^\dagger|\lambda_{L,j}\rangle
&=\lambda_{L,j}|\lambda_{L,j}\rangle.
\end{aligned}
}
$$

| 기호 | 의미 |
|---|---|
| $\lambda_{R,i}$ | 입력 공간 연산자의 고유값 |
| $\vert\lambda_{R,i}\rangle$ | 입력 공간의 정규직교 고유벡터(오른쪽 특이벡터) |
| $\lambda_{L,j}$ | 출력 공간 연산자의 고유값 |
| $\vert\lambda_{L,j}\rangle$ | 출력 공간의 정규직교 고유벡터(왼쪽 특이벡터) |

이 단계에서는 두 연산자의 고유값이 서로 같다고 가정하지 않는다. 또한 특이값 $\sigma_i$도 아직 정의하지 않는다.

각 고유기저는 다음의 직교성 및 완비성 관계를 만족한다.

$$
\begin{aligned}
\langle\lambda_{R,i}|\lambda_{R,k}\rangle&=\delta_{ik},\\
\langle\lambda_{L,j}|\lambda_{L,\ell}\rangle&=\delta_{j\ell},
\end{aligned}
$$

$$
\begin{aligned}
\sum_i|\lambda_{R,i}\rangle\langle\lambda_{R,i}|&=\hat I_{\mathcal X},\\
\sum_j|\lambda_{L,j}\rangle\langle\lambda_{L,j}|&=\hat I_{\mathcal Y}.
\end{aligned}
$$

## 3. 원래 연산자는 두 고유기저를 어떻게 연결하는가?

두 공간의 고유기저를 이용하여 $\hat M$을 표현해 보자.

$$
\begin{aligned}
\hat M
&=\hat I_{\mathcal Y}\hat M\hat I_{\mathcal X}\\[4pt]
&=\sum_{j,i}|\lambda_{L,j}\rangle
\underbrace{\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle}_{\text{입력 방향 }i\text{에서 출력 방향 }j\text{로의 전달 계수}}
\langle\lambda_{R,i}|.
\end{aligned}
$$

여기까지는 단순히 서로 다른 두 기저를 사용하여 연산자를 표현한 것이다. 아직 전달 계수가 대각 구조를 가지는지는 알 수 없다.

그런데 다음의 연산자 관계에 주목하자.

$$
\boxed{(\hat M\hat M^\dagger)\hat M=\hat M(\hat M^\dagger\hat M)}
$$

이는 단순한 결합법칙이지만, 두 고유값 문제를 연결하는 핵심 관계이다.

왼쪽에 출력 공간의 브라, 오른쪽에 입력 공간의 켓을 곱하면

$$
\langle\lambda_{L,j}|(\hat M\hat M^\dagger)\hat M|\lambda_{R,i}\rangle
=\langle\lambda_{L,j}|\hat M(\hat M^\dagger\hat M)|\lambda_{R,i}\rangle
$$

이다. 두 연산자가 에르미트이므로 왼쪽 브라에도 고유값 방정식을 적용할 수 있다.

$$
\lambda_{L,j}\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle
=\lambda_{R,i}\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle.
$$

따라서

$$
\boxed{
(\lambda_{L,j}-\lambda_{R,i})
\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle=0
}
$$

을 얻는다.

이 식이 SVD의 구조를 결정한다.

$$
\boxed{
\lambda_{L,j}\neq\lambda_{R,i}
\quad\Longrightarrow\quad
\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle=0
}
$$

즉, **연산자 $\hat M$은 서로 다른 고유값에 대응하는 입력 방향과 출력 방향을 연결하지 않는다.** 동일한 고유값에 대응하는 고유부분공간 사이에서만 전달이 가능하다.

## 4. 두 공간의 고유값은 어떤 관계인가?

입력 공간에서 $\lambda_{R,i}>0$인 단위 고유벡터를 생각하자.

$$
\begin{aligned}
\|\hat M|\lambda_{R,i}\rangle\|^2
&=\langle\lambda_{R,i}|\hat M^\dagger\hat M|\lambda_{R,i}\rangle\\[4pt]
&=\lambda_{R,i}
\underbrace{\langle\lambda_{R,i}|\lambda_{R,i}\rangle}_{1}\\[4pt]
&=\lambda_{R,i}>0.
\end{aligned}
$$

따라서 $\hat M|\lambda_{R,i}\rangle$는 반드시 0이 아닌 출력벡터이다.

앞에서 유도한 전달 관계에 의하면 이 출력벡터는 $\lambda_{R,i}$와 동일한 고유값을 가진 출력 고유부분공간에 속해야 한다. 즉, 입력 공간의 양의 고유값은 반드시 출력 공간에도 존재한다.

반대로 $\hat M^\dagger$에 동일한 논리를 적용하면 출력 공간의 양의 고유값 역시 입력 공간에 존재해야 한다.

양의 고유값 $\lambda$에 대응하는 두 고유부분공간에서 $\hat M$과 $\hat M^\dagger/\lambda$는 서로의 역으로 작용한다. 실제로 그 부분공간에 한하여

$$
\frac{\hat M^\dagger}{\lambda}\hat M=\hat I,
\qquad
\hat M\frac{\hat M^\dagger}{\lambda}=\hat I
$$

이므로 두 부분공간의 차원도 같다.

따라서 두 연산자는 **0이 아닌 고유값을 중복도까지 동일하게 공유한다.** 이제 서로 대응하는 양의 고유값을 같은 첨자 $i$로 배열하여

$$
\boxed{\lambda_{R,i}=\lambda_{L,i}=\lambda_i>0}
$$

라고 쓸 수 있다. 단, 두 공간의 차원이나 영공간의 차원은 서로 다를 수 있다.

## 5. 특이값은 두 고유기저 사이의 전달 크기이다

먼저 양의 고유값 $\lambda_i$가 중복되지 않는 경우를 생각하자.

앞에서 유도한 관계에 의해 $\hat M|\lambda_{R,i}\rangle$는 같은 고유값을 가진 출력 고유벡터의 방향으로만 전달된다.

따라서 두 고유벡터의 상대적인 위상을 적절히 선택하면

$$
\hat M|\lambda_{R,i}\rangle=\sigma_i|\lambda_{L,i}\rangle,
\qquad \sigma_i\geq 0
$$

로 쓸 수 있다.

출력벡터의 크기를 계산하면 이미 앞에서 얻은 관계에 의해

$$
\sigma_i^2
=\|\hat M|\lambda_{R,i}\rangle\|^2
=\lambda_i.
$$

따라서 비로소 특이값이 등장한다.

$$
\boxed{
\sigma_i=\sqrt{\lambda_i}
}
$$

$$
\boxed{
\hat M|\lambda_{R,i}\rangle
=\sqrt{\lambda_i}|\lambda_{L,i}\rangle
=\sigma_i|\lambda_{L,i}\rangle
}
$$

특이값은 임의로 도입된 계수가 아니다. **입력 공간의 고유벡터를 출력 공간의 대응하는 고유벡터로 전달할 때 발생하는 크기 변화**이다.

### 중복 고유값이 존재하는 경우

동일한 양의 고유값에 여러 독립적인 고유벡터가 대응한다면, 처음에 독립적으로 선택한 좌·우 고유기저가 자동으로 일대일 대응하는 것은 아니다. 그러나 입력 쪽 정규직교 기저에 맞춰 출력 고유기저를 선택하면 된다.

$$
|\lambda_{L,i}\rangle
=\frac{\hat M|\lambda_{R,i}\rangle}{\sqrt{\lambda_i}},
\qquad \lambda_i>0.
$$

앞에서 유도한 전달 관계에 의해 이 벡터는 같은 고유값의 출력 고유부분공간에 속하며,

$$
\begin{aligned}
\langle\lambda_{L,i}|\lambda_{L,j}\rangle
&=\frac{\langle\lambda_{R,i}|\hat M^\dagger\hat M|\lambda_{R,j}\rangle}{\sqrt{\lambda_i\lambda_j}}\\[4pt]
&=\frac{\lambda_j}{\sqrt{\lambda_i\lambda_j}}\delta_{ij}\\[4pt]
&=\delta_{ij}
\end{aligned}
$$

이므로 정규직교성도 유지된다. 따라서 중복 고유값이 있더라도 적절히 짝지은 두 기저에 대해서는 동일한 전달 관계가 성립한다.

고유값이 0인 입력 방향은 $\hat M|\lambda_{R,i}\rangle=0$이므로 SVD의 합에서 제외해도 된다. 출력의 영공간 기저 역시 필요한 경우 독립적으로 완성할 수 있다.

## 6. SVD의 자연스러운 도출

지금까지 얻은 것은 다음의 전달 관계이다.

$$
\hat M|\lambda_{R,i}\rangle=\sigma_i|\lambda_{L,i}\rangle.
$$

오른쪽 고유기저의 완비성 관계를 이용하면

$$
\begin{aligned}
\hat M
&=\hat M\underbrace{\sum_i|\lambda_{R,i}\rangle\langle\lambda_{R,i}|}_{\hat I_{\mathcal X}}\\[6pt]
&=\sum_i(\hat M|\lambda_{R,i}\rangle)\langle\lambda_{R,i}|\\[6pt]
&=\sum_{\lambda_i>0}\sqrt{\lambda_i}|\lambda_{L,i}\rangle\langle\lambda_{R,i}|.
\end{aligned}
$$

따라서

$$
\boxed{
\hat M=\sum_{\lambda_i>0}\sigma_i|\lambda_{L,i}\rangle\langle\lambda_{R,i}|,
\qquad \sigma_i=\sqrt{\lambda_i}
}
$$

이다. 이것이 바로 특이값 분해(Singular Value Decomposition, SVD)이다.

## 7. 세 연산자의 구조를 비교한다

앞에서 얻은 결과를 나란히 놓으면 전체 구조가 드러난다.

$$
\boxed{
\begin{aligned}
\hat M^\dagger\hat M
&=\sum_{\lambda_i>0}\lambda_i|\lambda_{R,i}\rangle\langle\lambda_{R,i}|,\\[12pt]
\hat M\hat M^\dagger
&=\sum_{\lambda_i>0}\lambda_i|\lambda_{L,i}\rangle\langle\lambda_{L,i}|,\\[12pt]
\hat M
&=\sum_{\lambda_i>0}\sqrt{\lambda_i}|\lambda_{L,i}\rangle\langle\lambda_{R,i}|.
\end{aligned}
}
$$

- 첫 번째 식은 **입력 공간 내부의 스펙트럼 분해**이다.
- 두 번째 식은 **출력 공간 내부의 스펙트럼 분해**이다.
- 세 번째 식은 **두 공간 사이의 전달 관계에 대한 분해**이다.

일반적인 스펙트럼 분해에서는 동일한 고유기저를 이용하여 공간 내부의 작용을 분석한다. SVD에서는 입력 공간과 출력 공간에서 서로 다른 정규직교 고유기저를 선택하여 두 공간 사이의 작용을 분석한다.

이것이 직사각형 행렬에도 SVD를 적용할 수 있고, 원래 연산자 $\hat M$ 자체가 정규직교 고유기저를 가질 필요가 없는 이유이다.

### 전달 관점에서의 해석

임의의 입력벡터 $|x\rangle$에 $\hat M$을 작용시키면

$$
\boxed{
\hat M|x\rangle
=\sum_i
\underbrace{|\lambda_{L,i}\rangle}_{\text{출력 방향}}
\underbrace{\sigma_i}_{\text{전달 크기}}
\underbrace{\langle\lambda_{R,i}|x\rangle}_{\text{입력 성분}}
}
$$

이다. 오른쪽부터 읽으면 입력 성분을 추출하고, 그 성분을 특이값만큼 스케일한 뒤, 대응하는 출력 방향으로 전달한다.

입출력 기저가 각각 정규직교하므로

$$
\|\hat M|x\rangle\|^2
=\sum_i\sigma_i^2|\langle\lambda_{R,i}|x\rangle|^2
$$

가 성립한다. 서로 다른 전달 방향 사이의 교차항이 없다. 복잡한 선형연산자가 독립적인 전달 방향들의 합으로 표현된 것이다.

---

## 8. 왜 SVD를 사용하는가? (직접적인 귀결)

### 8.1 열공간과 랭크

$\hat M$이 생성할 수 있는 출력 공간은

$$
\boxed{
\operatorname{Range}(\hat M)=\operatorname{span}\{|\lambda_{L,i}\rangle:\lambda_i>0\}
}
$$

이다. 0이 아닌 특이값의 개수가 $r$이라면 $\operatorname{rank}(\hat M)=r$이다. 일반적인 열벡터 대신 독립적이고 정규직교하는 출력 기저를 얻을 수 있다.

### 8.2 전달과 복원

원래 연산자, 수반연산자, Moore–Penrose 의사역연산자를 나란히 놓아 보자.

$$
\boxed{
\begin{aligned}
\hat M&=\sum_{\sigma_i>0}\sigma_i|\lambda_{L,i}\rangle\langle\lambda_{R,i}|,\\[10pt]
\hat M^\dagger&=\sum_{\sigma_i>0}\sigma_i|\lambda_{R,i}\rangle\langle\lambda_{L,i}|,\\[10pt]
\hat M^+&=\sum_{\sigma_i>0}\frac{1}{\sigma_i}|\lambda_{R,i}\rangle\langle\lambda_{L,i}|.
\end{aligned}
}
$$

수반연산자는 두 방향을 바꾸되 전달 크기를 유지한다. 의사역연산자는 두 방향을 바꾸고 전달 크기도 역수로 바꾼다.

따라서 작은 특이값은 정방향에서는 약한 전달을, 역방향에서는 큰 오차 증폭의 가능성을 의미한다. 0인 특이값에 해당하는 입력 정보는 원래 연산자로 전달되지 않으므로 복원할 수 없다.

### 8.3 사영과 축소

실제 출력 부분공간으로의 직교 사영 연산자는

$$
\hat P_{\mathcal Y}=\sum_{\sigma_i>0}|\lambda_{L,i}\rangle\langle\lambda_{L,i}|
$$

이며, 직교성에 의해

$$
\hat P_{\mathcal Y}\hat M=\hat M
$$

이다. 실제 전달에 관여하는 출력 방향만으로 원래 연산자를 정확하게 표현할 수 있다.

특이값을 크기순으로 배열하고 처음 $k$개만 남기면

$$
\hat M_k=\sum_{i=1}^k\sigma_i|\lambda_{L,i}\rangle\langle\lambda_{R,i}|
$$

이다. 이는 연산자 2-노름과 Frobenius 노름에서 최적의 랭크 $k$ 근사 중 하나이다(Eckart–Young–Mirsky 정리). 특히 $k<r$이면

$$
\|\hat M-\hat M_k\|_2=\sigma_{k+1}.
$$

단, 특정 물리적 입력·출력이나 응용 문제의 허용오차까지 최적이라는 뜻은 아니다. 실제 제거 여부는 해당 물리 문제에서 별도로 판단해야 한다.

---

## 핵심 정리

특이값 분해를 이해하는 출발점은 서로 독립적으로 정의된 다음 두 고유값 문제이다.

$$
\begin{aligned}
\hat M^\dagger\hat M|\lambda_{R,i}\rangle&=\lambda_{R,i}|\lambda_{R,i}\rangle,\\
\hat M\hat M^\dagger|\lambda_{L,j}\rangle&=\lambda_{L,j}|\lambda_{L,j}\rangle.
\end{aligned}
$$

두 공간의 관계는 다음 한 식으로 드러난다.

$$
\boxed{(\lambda_{L,j}-\lambda_{R,i})\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle=0}
$$

그리고 동일한 양의 고유값을 갖는 두 고유부분공간에서 서로 대응하는 기저를 선택하면

$$
\boxed{\hat M|\lambda_{R,i}\rangle=\sqrt{\lambda_i}|\lambda_{L,i}\rangle}
$$

가 성립하며, 완비성을 이용하면 곧바로

$$
\boxed{\hat M=\sum_{\lambda_i>0}\sqrt{\lambda_i}|\lambda_{L,i}\rangle\langle\lambda_{R,i}|}
$$

를 얻는다.

**SVD는 두 공간의 고유기저 사이에 존재하는 독립적인 전달 관계를 드러내는 연산자 분해이다.**

특이값과 특이벡터를 먼저 도입하고 그 성질을 증명하는 것이 아니라, 두 공간의 고유값 관계를 분석하는 과정에서 특이값과 특이벡터가 등장하도록 이해하는 것이 이 강의의 핵심이다.
