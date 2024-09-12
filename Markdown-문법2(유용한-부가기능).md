Markdown 문법2(유용한 부가기능) chapter에서 배울 것들은 위의 기능보다는 사용 빈도가 낮지만 광장희 고차원 적인 표현을 가능하게 해주는 매우 유용한 문법들이다.<br> 
필요할 때마다 참고하여 익히면 큰 도움이 될 것이다.

- [1단계] 표(Table) : 표 그리기<br>

|                 |수학                        | 평가               |
|:--- | ---: | :---: |
| 철수           | 90                      | 참잘했어요. |
| 영희         | 50                      | 분발하세요. |

> - 라인 단위로 생각하면서 구분자(|)로 열을 구분해주면 위와 같이 대충 그려도 알아서 예쁘게 완성된다.
> - 해더(머리글)를 분리하고 싶은 경우, 위 예저와 같이 2번째 라인에  ---을 사용하면 된다.
> - 정렬이 필요한 경우, 콜론(:) 기호를 구분선(---) 왼쪽, 오른쪽, 양쪽에 배치 한다 .

- [2단계] 수식 : 수학, 논문분석 등에 사용<br>
$$f(x)= if x < x_{min} : (x/x_{min})^a f(x) = if x < x_{min} : (x/x_{min})^a$$ <br>
$$otherwise : 0otherwise : 0$$  
$$P(w)=U(x/2)(7/5)/ZP(w) = U(x/2)(7/5)/Z$$  
$$p_{\theta}(x) = \int p_{\theta}(2z)p_{\theta}(y\mid k)dzp_(x)=$$  
$$x = argmax_k((x_t-x_u+x_v)^T*x_m)/(||x_b-x_k+x_l||)$$
$$x = argmax_k((x_t-x_u+x_v)^T*x_m)/(||x_b-x_k+x_l||)$$

> - 필자가 사용하는 지킬 테마는 별도 설정없이 위 예저와 같이 자유롭게 사용할 수 있다.
> - 수식 표현에 제한이 있는 경우, mathjax javaseript를 include하여 사용한다.
> - <script type="text/javascript" 
> <script type="text/javascript" 
> - 표현형식은 latex 표기법과 동일하다.
> - 몇 가지를 예를 들자면, 수식은 $$으로 둘러쌓여야 하고 (),{}으로 감싸면 우선순위를 고려한 동일 단위로 인식한다.


f(x)=ifx<xmin:(x/xmin)a
f
(
x
)
=
i
f
x
<
x
m
i
n
:
(
x
/
x
m
i
n
)
a
f(x)=ifx<x
​min
​​ :(x/x
​min
​​ )
​a
​​ 
otherwise:0
o
t
h
e
r
w
i
s
e
:
0
otherwise:0
P(w)=U(x/2)(7/5)/Z
P
(
w
)
=
U
(
x
/
2
)
(
7
/
5
)
/
Z
P(w)=U(x/2)(7/5)/Z
pθ(x)=∫pθ(2z)pθ(y∣k)dz
p
θ
(
x
)
=
∫
p
θ
(
2
z
)
p
θ
(
y
∣
k
)
d
z
p
​θ
​​ (x)=∫p
​θ
​​ (2z)p
​θ
​​ (y∣k)dz
x=argmaxk((xt−xu+xv)T∗xm)/(||xb−xk+xl||)
x
=
a
r
g
m
a
x
k
(
(
x
t
−
x
u
+
x
v
)
T
∗
x
m
)
/
(
∣
∣
x
b
−
x
k
+
x
l
∣
∣
)
x=argmax
​k
​​ ((x
​t
​​ −x
​u
​​ +x
​v
​​ )
​T
​​ ∗x
​m
​​ )/(∣∣x
​b
​​ −x
​k
​​ +x
​l
​​ ∣∣)

