[1단계] 헤더(Header) : 제목, 문단별 제목을 쓰고 싶을 때 글의 구조(개요) 및 큰 틀을 잡을 때 사용한다.<br>
# 제목 1단계
## 제목 2단계  
### 제목 3단계
#### 제목 4단계
##### 제목 5단계
###### 제목 6단계

[2단계] 수평선 : 내용을 명시적으로 구분하고 싶을 때

제목 1단계
---
제목 2단계
---
제목 3단계
---

[3단계] 엔터키(줄바꿈, 개행) : 라인을 바꾸고 싶을 때

>``띄어쓰기 2번을 입력하면, (from)  (to)<!-- from과 to 사이에 스페이스 2번 입력-->

제목 1단계

제목 2단계  

제목 3단계

띄어쓰기 2번을 입력하면.(from) (to) 줄이 바뀐다.

[4단계] 목록(list) : 요소를 나열할 때

1. 첫번째
1. 두번째
1. 세번째

- 순서없음
  + 홍길동
    * 중대장
      + 프로실망러

[5단계] 강조 : 문장 내 강조하고 싶은 단어를 눈에 띄게

__볼드(진하게)__<br>
_이탤릭체(기울여서)_<br>
~~취소선~~<br>
<u>밑줄</u><br>
__볼드로 진하게 만들다가*이탤릭으로 기울이고*다시 볼드로__(중복 활용도 가능하다.)<br>

[6단계] 인용구 : 인용할 경우 또는 분위기 전환시에도 사용(중복 형태 가능)
> 위키백과?
>> 중대장 드립 검색
>>> "오늘 중대장은 너희에게 실망했다"

[8단계] 이미지(Image) : 이미지 보여주기
 유형1(`이미지` 삽입) :
 ![이미지](https://theorydb.github.io/assets/img/think/2019-06-25-think-future-ai-1.png "인공지능")<br>
 유형2(`사이즈를 조절`하고 싶은 경우 HTML 태그로 처리) : <br>
 <img src="https://theorydb.github.io/assets/img/think/2019-06-25-think-future-ai-1.png" width="300" height="200">
 유형3(이미지 삽입 후, `링크 걸기`)
 [![이미지](https://theorydb.github.io/assets/img/think/2019-06-25-think-future-ai-1.png)](https://theorydb.github.io/think/2019/06/25/think-future-ai/)

__Markdown 문법2(유용한 부가기능)__<br>
chapter에서 배울 것들은 위의 기능보다는 사용 빈도가 낮지만 광장희 고차원 적인 표현을 가능하게 해주는 매우 유용한 문법들이다. 필요할 때마다 참고하여 익히면 큰 도움이 될 것이다.

 __[1단계] 표(Table) : 표 그리기__<br>

|                 |__수학__                        | __평가__               |
|:--- | ---: | :---: |
| 철수           | 90                      | 참잘했어요. |
| 영희         | 50                      | 분발하세요. |

> - 라인 단위로 생각하면서 구분자(|)로 열을 구분해주면 위와 같이 대충 그려도 알아서 예쁘게 완성된다.
> - 해더(머리글)를 분리하고 싶은 경우, 위 예저와 같이 2번째 라인에  ---을 사용하면 된다.
> - 정렬이 필요한 경우, 콜론(:) 기호를 구분선(---) 왼쪽, 오른쪽, 양쪽에 배치 한다 .

 __[2단계] 수식 : 수학, 논문분석 등에 사용__<br>
$$f(x)= if x < x_{min} : (x/x_{min})^a$$<br>
$$otherwise : 0therwise : 0 $$<br>
$$P(w)=U(x/2)(7/5)/ZP(w) = U(x/2)(7/5)/Z$$<br>
$$p_{\theta}(x) = \int p_{\theta}(2z)p_{\theta}(y\mid k)dzp_{\theta}(x) = \int p_{\theta}(2z)p_{\theta}(y|k)dz$$<br>
$$x = argmax_k((x_t-x_u+x_v)^T*x_m)/(||x_b-x_k+x_l||)$$

> - 필자가 사용하는 지킬 테마는 별도 설정없이 위 예제와 같이 자유롭게 사용할 수 있다.
> - 수식 표현에 제한이 있는 경우, mathjax javaseript를 include하여 사용한다.
>  ```
>    script type="text/javascript"
>    src="https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS_HTML">
>    </script>
>   ```
> - 표현형식은 latex 표기법과 동일하다.
> - 몇 가지를 예를 들자면, 수식은 $$으로 둘러쌓여야 하고 (),{}으로 감싸면 우선순위를 고려한 동일 단위로 인식한다.

- __[3단계] 코드 블록(Code Block) : 소스코드, 외부 인용자료 블록처리 등에 사용__

```python
py_vector = one_hot_encoding("파이",word2index)
py_vector.dot(torch_vector)
>>> 0.0
```

