# 특이값 분해(SVD): 입력 공간과 출력 공간의 고유기저 사이의 연결

> 핵심 관점: 입력 공간과 출력 공간의 고유값 문제를 독립적으로 정의한다. 두 고유기저 사이의 전달 계수가 언제 0인지, 그리고 양의 고유값에 대해 왜 0이 아닌 전달 계수가 반드시 존재하는지를 완비성으로 확인한다. 그 결과 고유값의 대응과 특이값 분해가 자연스럽게 도출된다.

## 1. 입력 공간과 출력 공간

일반적인 선형연산자 $\hat M$이 $n$차원 내적 공간 $\mathcal X$에서 $m$차원 내적 공간 $\mathcal Y$로 작용한다고 하자. 두 공간의 차원이 같을 필요는 없다.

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

여기서 $i=1,\ldots,n$, $j=1,\ldots,m$은 독립적인 첨자이다. 이 단계에서는 두 연산자의 고유값이 서로 같다고 가정하지 않으며, 양쪽 고유벡터가 일대일로 대응한다고 가정하지도 않는다. 특이값 $\sigma_i$ 역시 아직 정의하지 않는다.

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

이 식의 의미는 두 가지로 읽을 수 있다.

$$
\boxed{
\lambda_{L,j}\neq\lambda_{R,i}
\quad\Longrightarrow\quad
\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle=0
}
$$

또는 그 대우를 취하면

$$
\boxed{
\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle\neq0
\quad\Longrightarrow\quad
\lambda_{L,j}=\lambda_{R,i}
}
$$

이다.

즉, 서로 다른 고유값의 방향 사이에는 전달이 없으며, 전달이 실제로 존재하는 방향끼리는 고유값이 반드시 일치한다.

**그런데 이것만으로는 두 공간의 고유값이 일치한다고 결론 내릴 수 없다.** 모든 전달 계수가 0이라면 위 식은 고유값의 일치 여부와 상관없이 성립하기 때문이다.

따라서 다음에 증명할 것은 명확하다. 양의 고유값을 갖는 입력 고유벡터에 대해 0이 아닌 전달 계수가 반드시 존재하는가?

## 4. 전달 계수가 0이 아닌 경우가 반드시 존재함을 증명한다

### 4.1 출력 고유기저의 완비성을 이용한다

입력 고유벡터 $|\lambda_{R,i}\rangle$ 하나를 고정하고, 모든 출력 고유벡터 방향에 대한 전달 계수의 절댓값 제곱을 합산하자.

$$
\begin{aligned}
\sum_j|\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle|^2
&=\langle\lambda_{R,i}|\hat M^\dagger
\underbrace{\left(\sum_j|\lambda_{L,j}\rangle\langle\lambda_{L,j}|\right)}_{\hat I_{\mathcal Y}}
\hat M|\lambda_{R,i}\rangle\\[8pt]
&=\langle\lambda_{R,i}|\hat M^\dagger\hat M|\lambda_{R,i}\rangle\\[6pt]
&=\lambda_{R,i}\underbrace{\langle\lambda_{R,i}|\lambda_{R,i}\rangle}_{1}\\[4pt]
&=\lambda_{R,i}.
\end{aligned}
$$

따라서

$$
\boxed{
\sum_j|\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle|^2
=\lambda_{R,i}
}
$$

이다. 이 합은 $\hat M|\lambda_{R,i}\rangle$의 크기의 제곱이다.

여기서 $\lambda_{R,i}>0$이라면 합이 양수이므로 모든 전달 계수가 0일 수 없다. 즉, 적어도 하나의 $j$에 대해

$$
\boxed{\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle\neq0}
$$

이다.

### 4.2 이제 고유값의 일치가 필연적으로 도출된다

3절의 결과에 방금 증명한 조건을 대입하면

$$
(\lambda_{L,j}-\lambda_{R,i})
\underbrace{\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle}_{\neq0}
=0
$$

이므로

$$
\boxed{\lambda_{L,j}=\lambda_{R,i}>0}
$$

이다.

**입력 공간에 양의 고유값이 존재하면, 그와 동일한 고유값이 출력 공간에도 반드시 존재한다.** 이는 고유값이 같다고 가정한 결과가 아니라 전달 계수가 0이 아님을 증명하여 얻은 결과이다.

반대 방향에서도 입력 고유기저의 완비성을 사용하면

$$
\begin{aligned}
\sum_i|\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle|^2
&=\langle\lambda_{L,j}|\hat M
\underbrace{\left(\sum_i|\lambda_{R,i}\rangle\langle\lambda_{R,i}|\right)}_{\hat I_{\mathcal X}}
\hat M^\dagger|\lambda_{L,j}\rangle\\[6pt]
&=\lambda_{L,j}
\end{aligned}
$$

이다. 따라서 출력 공간의 양의 고유값 역시 입력 공간에 반드시 존재한다.

### 4.3 이 두 식이 SVD의 구조를 결정한다

$$
\boxed{
\begin{aligned}
&(\lambda_{L,j}-\lambda_{R,i})\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle=0,\\[10pt]
&\sum_j|\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle|^2=\lambda_{R,i}.
\end{aligned}
}
$$

첫 번째 식은 **전달이 가능한 방향**을 결정한다. 두 번째 식은 양의 고유값에서 **전달이 반드시 존재한다는 사실과 전체 전달 크기**를 결정한다.

따라서 두 연산자의 양의 고유값은 서로 일치한다. 여기서 일치한다는 것은 대응하는 고유값이 존재한다는 뜻이지, 독립적인 첨자 $i,j$로 선택한 임의의 고유값 두 개가 항상 같다는 뜻은 아니다.

또한 양의 고유값이 중복될 때의 기저 대응은 6절 뒤의 보충 설명에서 다룬다. 지금은 SVD가 등장하는 핵심 흐름에 집중한다.

## 5. 특이값은 두 고유기저 사이의 전달 크기이다

먼저 양의 고유값이 중복되지 않는 경우를 살펴보자.

4절에서 대응하는 양의 고유값이 반드시 존재함을 증명했으므로, 이때부터 대응하는 첨자를 $i$로 통일한다.

$$
\lambda_{R,i}=\lambda_{L,i}=\lambda_i>0
$$

동일한 고유값에 대응하는 출력 고유벡터는 하나뿐이므로, 다른 모든 출력 방향의 전달 계수는 0이다. 따라서 4절에서 얻은 합은 단 하나의 항만 남는다.

$$
\begin{aligned}
\sum_j|\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle|^2
&=|\langle\lambda_{L,i}|\hat M|\lambda_{R,i}\rangle|^2\\[4pt]
&=\lambda_i.
\end{aligned}
$$

그러므로

$$
\boxed{
|\langle\lambda_{L,i}|\hat M|\lambda_{R,i}\rangle|=\sqrt{\lambda_i}
}
$$

이다.

이제 출력 고유기저의 완비성을 $\hat M|\lambda_{R,i}\rangle$에 직접 적용하면

$$
\begin{aligned}
\hat M|\lambda_{R,i}\rangle
&=\sum_j|\lambda_{L,j}\rangle\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle\\[6pt]
&=|\lambda_{L,i}\rangle\langle\lambda_{L,i}|\hat M|\lambda_{R,i}\rangle.
\end{aligned}
$$

출력 고유벡터의 위상(실수 공간에서는 부호)을 적절히 선택하여 전달 계수가 음이 아닌 실수가 되도록 하면

$$
\boxed{
\hat M|\lambda_{R,i}\rangle=\sqrt{\lambda_i}|\lambda_{L,i}\rangle
}
$$

이다.

여기서 비로소 전달 크기를 특이값으로 정의한다.

$$
\boxed{\sigma_i\equiv\sqrt{\lambda_i}}
$$

따라서

$$
\boxed{
|\lambda_{R,i}\rangle\xrightarrow{\;\hat M\;}\sigma_i|\lambda_{L,i}\rangle
}
$$

이다.

특이값은 임의로 도입한 계수가 아니다. **두 공간에서 동일한 고유값을 가진 방향을 연결할 때의 전달 크기**이다.

한편 $\lambda_{R,i}=0$이면 4절의 합이 0이므로 모든 전달 계수가 0이다. 완비성에 의해

$$
\boxed{\hat M|\lambda_{R,i}\rangle=0}
$$

이다. 즉, 영고유값에 해당하는 입력 방향은 출력으로 전달되지 않는다.

## 6. SVD의 자연스러운 도출

지금까지 얻은 것은 대응하는 양의 고유값에 대한 다음 전달 관계이다.

$$
\hat M|\lambda_{R,i}\rangle=\sigma_i|\lambda_{L,i}\rangle.
$$

양의 고유값이 중복되는 경우에도 그 고유부분공간 안에서 좌·우 기저를 적절히 짝지으면 이 관계가 유지된다(아래 보충 설명).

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

### 보충: 양의 고유값이 중복되는 경우

같은 양의 고유값 $\lambda$에 여러 고유벡터가 대응한다면, 3절의 전달 조건은 같은 고유값에 속한 방향 사이의 전달을 허용한다. 따라서 독립적으로 선택한 좌·우 고유기저가 처음부터 일대일로 짝지어지는 것은 아니다.

그러나 이미 배운 직교성만으로 기저를 짝지을 수 있다. 같은 양의 고유값 $\lambda$에 속하는 입력 고유벡터들에 대해 출력 벡터를 다음과 같이 선택한다.

$$
|\lambda_{L,i}\rangle=\frac{\hat M|\lambda_{R,i}\rangle}{\sqrt{\lambda}}.
$$

3절의 결과에 의해 이 벡터들은 모두 같은 고유값 $\lambda$의 출력 고유부분공간에 속한다. 또한

$$
\begin{aligned}
\langle\lambda_{L,i}|\lambda_{L,j}\rangle
&=\frac{1}{\lambda}\langle\lambda_{R,i}|\hat M^\dagger\hat M|\lambda_{R,j}\rangle\\[4pt]
&=\frac{\lambda}{\lambda}\langle\lambda_{R,i}|\lambda_{R,j}\rangle\\[4pt]
&=\delta_{ij}.
\end{aligned}
$$

즉, 같은 고유값을 갖는 입력 고유벡터들이 출력 공간에서도 동일한 개수의 정규직교 벡터를 생성한다. 그러므로 해당 출력 고유부분공간의 차원은 입력 고유부분공간의 차원보다 작을 수 없다.

반대로 $\hat M^\dagger/\sqrt{\lambda}$를 출력 고유벡터에 작용시켜 같은 논리를 적용하면 입력 고유부분공간의 차원도 출력 고유부분공간의 차원보다 작을 수 없다.

따라서 두 부분공간의 차원은 같으며, 위에서 선택한 출력 벡터들은 완전한 정규직교 기저가 된다. 이로써 **양의 고유값은 중복도까지 동일하며**, 적절히 짝지은 기저에서

$$
\boxed{\hat M|\lambda_{R,i}\rangle=\sqrt{\lambda_i}|\lambda_{L,i}\rangle}
$$

가 중복 고유값에 대해서도 성립한다.

영고유값의 중복도는 두 공간에서 다를 수 있다. 따라서 전체 기저의 완비성과 양의 특이값에 대응하는 부분공간의 완비성을 구분한다.

---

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

두 공간의 관계를 결정하는 핵심은 다음 두 식이다.

$$
\boxed{
\begin{aligned}
&(\lambda_{L,j}-\lambda_{R,i})\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle=0,\\[10pt]
&\sum_j|\langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle|^2=\lambda_{R,i}.
\end{aligned}
}
$$

두 번째 식으로부터 $\lambda_{R,i}>0$이면 적어도 하나의 전달 계수가 0이 아님을 알 수 있다. 이를 첫 번째 식에 대입하면 대응하는 고유값이 반드시 같아야 한다.

$$
\lambda_{R,i}>0
\quad\Longrightarrow\quad
\exists j:\ \langle\lambda_{L,j}|\hat M|\lambda_{R,i}\rangle\neq0
\quad\Longrightarrow\quad
\lambda_{L,j}=\lambda_{R,i}.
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
