#__참고자료__

 1.https://theorydb.github.io/envops/2019/05/22/envops-blog-how-to-use-md/
<!-- -->
---
 ## 목 차
[1단계 헤더(Header](#-헤더(Header)

<!-- -->
---
__Markdown 문법__

글을 작성할 때 마다 꼭 사용하는 문법들만 간추려 글을 쓰는 순서 및 흐름대로 기술하였다. 초보자라면 이 부분만 숙지해도 오늘을 보람찬 날로 만들 수 있을 것이다. 너무0 쉬워 더 어려운 문법을 배우고 싶으시다면 다음 Chapter인 `Markdown의 기타 문법` 넘어가시기 바란다.실습은 간단하다. 마크다운 에디터를 실행한 후, 아래의 [1단계] ~ [8단계]까지 회색박스의 코드를 직접 손으로 코딩하신 후, 미리보기 화면으로 어떻게 보이는지 확인하시면 된다.

* __1단계] `헤더(Header)` : 제목, 문단별 제목을 쓰고 싶을 때 글의 구조(개요) 및 큰 틀을 잡을 때 사용한다.__


# 제목 1단계
## 제목 2단계
### 제목 3단계
#### 제목 4단계
##### 제목 5단계
###### 제목 6단계

[처음으로](#예제-시작하기)
<!-- -->
---

* __[2단계] `수평선` : 내용을 명시적으로 구분하고 싶을 때 하는 용어이다.__

제목 1단계
---
제목 2단계
---
제목 3단계
---

[처음으로](#예제-시작하기)
<!-- -->
---

* __[3단계] `엔터키(줄바꿈, 개행)` : 라인을 바꾸고 싶을 때 하는 용어이다.__

띄어쓰기 2번을 입력하면, (from)  (to)<!-- from과 to 사이에 스페이스 2번 입력-->

제목 1단계

제목 2단계  

제목 3단계

띄어쓰기 2번을 입력하면.(from) (to) 줄이 바뀐다.

[처음으로](#예제-시작하기)
<!-- -->
---

* __[4단계] `목록(list)` : 요소를 나열할 때__

1. 첫번째
1. 두번째
1. 세번째

- 순서없음
  + 홍길동
    * 중대장
      + 프로실망러

[처음으로](#예제-시작하기)
<!-- -->
---

* __[5단계] `강조` : 문장 내 강조하고 싶은 단어를 눈에 띄게 하고 싶을 때 하는 용어이다.__

__볼드(진하게)__<br>

_이탤릭체(기울여서)_<br>

~~취소선~~<br>

<u>밑줄</u><br>

__볼드로 진하게 만들다가*이탤릭으로 기울이고*다시 볼드로__(중복 활용도 가능하다.)<br>

[처음으로](#예제-시작하기)
<!-- -->
---

* __[6단계] `인용구` : 인용할 경우 또는 분위기 전환시에도 사용(중복 형태 가능)__
> 위키백과?
>> 중대장 드립 검색
>>> "오늘 중대장은 너희에게 실망했다"

[처음으로](#예제-시작하기)
<!-- -->
---

* __[7단계] 링크(Link) : 클릭하면 다른 페이지, 다른 부분으로 이동 가능__

[처음으로](#예제-시작하기)
<!-- -->
---

* __[8단계] `이미지(Image)` : 이미지 보여주기__

 유형1(`이미지` 삽입) :

 ![이미지](https://theorydb.github.io/assets/img/think/2019-06-25-think-future-ai-1.png "인공지능")

유형2(`사이즈를 조절`하고 싶은 경우 HTML 태그로 처리) :

 <img src="https://theorydb.github.io/assets/img/think/2019-06-25-think-future-ai-1.png" width="300" height="200">

유형3(이미지 삽입 후, `링크 걸기`)

 [![이미지](https://theorydb.github.io/assets/img/think/2019-06-25-think-future-ai-1.png)](https://theorydb.github.io/think/2019/06/25/think-future-ai/))


[처음으로](#예제-시작하기)
<!-- -->
---

__Markdown 문법2(유용한 부가기능)__<br>
chapter에서 배울 것들은 위의 기능보다는 사용 빈도가 낮지만 광장희 고차원 적인 표현을 가능하게 해주는 매우 유용한 문법들이다. 필요할 때마다 참고하여 익히면 큰 도움이 될 것이다.

[처음으로](#예제-시작하기)
<!-- -->
---

*  __[1단계] `표(Table)` : 표 그리기__<br>

|                 |__수학__                        | __평가__               |
|:--- | ---: | :---: |
| 철수           | 90                      | 참잘했어요. |
| 영희         | 50                      | 분발하세요. |

> - 라인 단위로 생각하면서 구분자(`|`)로 열을 구분해주면 위와 같이 대충 그려도 알아서 예쁘게 완성된다.
> - 해더(머리글)를 분리하고 싶은 경우, 위 예저와 같이 2번째 라인에 `---`을 사용하면 된다.
> - 정렬이 필요한 경우, 콜론(`:`) 기호를 구분선(`---`) 왼쪽, 오른쪽, 양쪽에 배치 한다 .

 * __[2단계] `수식` : 수학, 논문분석 등에 사용__<br>
$$f(x)= if x < x_{min} : (x/x_{min})^a$$<br>
$$otherwise : 0therwise : 0 $$<br>
$$P(w)=U(x/2)(7/5)/ZP(w) = U(x/2)(7/5)/Z$$<br>
$$p_{\theta}(x) = \int p_{\theta}(2z)p_{\theta}(y\mid k)dzp_{\theta}(x) = \int p_{\theta}(2z)p_{\theta}(y|k)dz$$<br>
$$x = argmax_k((x_t-x_u+x_v)^T*x_m)/(||x_b-x_k+x_l||)$$

> - 필자가 사용하는 지킬 테마는 별도 설정없이 위 예제와 같이 자유롭게 사용할 수 있다.
> - 수식 표현에 제한이 있는 경우, `mathjax` javaseript를 include하여 사용한다.
>  ```
>    script type="text/javascript"
>    src=`"https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS_HTML`">
>    </script>
>   ```
> - 표현형식은 `latex` 표기법과 동일하다.
> - 몇 가지를 예를 들자면, 수식은 `$$`으로 둘러쌓여야 하고 `(),{}`으로 감싸면 우선순위를 고려한 동일 단위로 인식한다.

[처음으로](#예제-시작하기)
<!-- -->
---
*  __[3단계] `코드 블록(Code Block)` : 소스코드, 외부 인용자료 블록처리 등에 사용__

```python
py_vector = one_hot_encoding("파이",word2index)
py_vector.dot(torch_vector)
>>> 0.0
```
 >* 뒤에 python이라고 쓰면 python 언어 스타일에 맞게 구문이 강조된다.<br>
 >* 보통 강조하고 싶은 프로그래밍 언어를 그대로 쓰면 된다.<br>
 >  ex) bash, cpp, dockerfile, markdown, yml, html, http, json, r, ruby, xml, sql 등

[처음으로](#예제-시작하기)
<!-- -->
---

*  __[4단계] UML 다이어그램 : 순서도, 흐름도 등을 표현할 때 유용하다. 필요시 아래 링크를 참조하기 바란다.__

>* [Flow charts](http://flowchart.js.org/)
>* [Sequence diagrams](https://bramp.github.io/js-sequence-diagrams/)

  * 실전연습

   자! 이제 Markdown의 거의 모든 문법을 알아보았다. 백견이 불여일타이므로 반드시 직접 마크다운 문서를 작성해보자.<br>
      연습문제1 : 위의 문법 실습을 그대로 타이핑하는 문서 만들기<br>
      연습문제2 : 이 포스팅과 동일한 문서 만들기<br>
      최대한 정답 없이 위에서 배운 문법을 이용하여 본 포스팅과 동일하게 만들어보자.
      성공한다면 앞으로 그 어떤 마크다운 문서 작성도 두렵지 않을 것이다.

[처음으로](#예제-시작하기)
<!-- -->
---
 - __이미지를 쉽게 업로드 하는 방법__<br>
     이미지를 웹 어디에 저장하는 것이 편리할까? 더불어 포스트 뿐만 아니리 이미지도 마치 데이터베이스 처럼 평생 관리하고 싶다면?
     필자가 추천하고 싶은 방식은 크게 3가지이다.

 - __GitHub의 Issue를 이용하는 방법__<br>
      일종의 편법인데 GitHub에서 `Issue를 하나 생성`한다.
       
       ![image](https://github.com/user-attachments/assets/0ed4430c-e7f0-4552-a1c6-62ce141a83cb)


      Write 탭에 PC에 있는 이미지를 `Drag & Drop`한다. 최종 저장을 안해도 GitHub에 자동으로 업로드가 된다.

      (https://private-user-images.githubusercontent.com/180059812/367253881-4414439f-13d2-4172-b6e7-ed0d0f32b88b.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjYyMjMyOTQsIm5iZiI6MTcyNjIyMjk5NCwicGF0aCI6Ii8xODAwNTk4MTIvMzY3MjUzODgxLTQ0MTQ0MzlmLTEzZDItNDE3Mi1iNmU3LWVkMGQwZjMyYjg4Yi5qcGc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwOTEzJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDkxM1QxMDIzMTRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02Y2ZhNWEyNTQyNTIxYTlkZWQ5NTZkZGViYWUwNGU0ZTI4MzUyNTI3N2I2NmYxMzdlZWY0ZDIwMTgwNGQzNjdlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.9p-BOcw745XnOpgUbQhpc3z9FFUW4-aE_r24jSOy9m4)
![image](https://github.com/user-attachments/assets/bcd303e7-b718-42ef-a227-fb13029dd138)


      업로드가 다 되면 위 그림과 같은 경로가 생기므로 `해당 URL을 복사해서 사용`한다. 테스트로 복사한 URL로 접속해보았다.



      이 방식은 즉석 URL을 생성하는데는 최고의 방법이나, 대신 이미지를 체계적으로 관리하기가 어렵다. 대신 중요하지 않은 그림은 이 방식으로 운영하면 
      편리하다고 하겠다.

>__쉬어가며__<br>
>저장할지 취소할지 결정되지 않은 작성중인 글에 종속된 이미지를 저장하는 것은 분명 자원 낭비다. 보통 이런 웹프로그램을 개발할 때는 브라우저의 Cache Storage 같은 >영역에 임시로 올려두고 글의 저장 요청이 발생하는 순간 같이 전송시켜 I/O 접근을 최소화한다.
>또, 단순히 저장공간 낭비만의 문제가 아니다. 네트워크 사용량이 증가하기 때문이다. 만약 AWS같은 클라우드 인프라 위에 이런 프로그램을 개발한다면 엄청난 네트워크 사 용량을 유발하게 되고 속도, 저장 공간 문제를 떠나 네트워크 사용량에 따른 과금 폭탄을 맞게 될 것이다.
>그런데 GitHub이 그걸 몰라서 이렇게 자원을 낭비하는 프로그램을 개발했을까? 원래도 GitHub은 소스 코드부터 이미지까지 무한에 가깝게 업로드 가능한 저장소이다. 
더불>어 짧은 생각에 GitHub Pages를 운영하는 사람들이 편리하게 이미지 관리를 할 수 있도록 서비스 개념으로 열어두지 않았을까 싶기도 한다. 한 수 더 바라보면 딥러닝 등 활용하지 않을까 싶기도 하고 아무튼 이렇게 계속 퍼주기만 하는 Git 당신은 도대체 리스펙트 그 이상이다.


  __GitHub를 이용하는 방법__<br>
   필자가 자주 애용하는 방식이다.
   예를 들면 theorydb.github.io\assets\img\의 위치에 포스트 계층과 동일하게 폴더를 만들어 포스트 제목-일련번호의 형태로 파일을 저장한 후, 
   https://theorydb.github.io/assets/img/think/2019-06-25-think-future-ai-1.png와 같은 방식으로 링크를 걸어 활용한다.
   물론, 이미지 파일 관리에 있어 노가다가 첨가되고 GitHub에 이미지를 먼저 올리지 않으면 Markdown을 작성하며 실시간으로 확인할 수 없다는 불편한 점이 있다.
   하지만 필자가 처음 블로그를 개발했을 때 가장 중요했던 목적 하나는 블로그 서비스가 종료되더라도 포스트와 이미지를 개인 DB화 하여 영구 보존하는 것이었기에 
   큰 불만이 없는 방식이다. 더불어 숙달되어 큰 불편을 느끼지 않는다.

  __기타__<br>
    구글드라이브, 플리커, 드랍박스에 이미지를 체계적으로 관리하고 URL을 생성하여 연결하는 것도 한가지 방법이다.
    큰 불편함을 느끼지 않아 더 찾아보지는 않았는데 이 부분을 쉽게 처리해 줄 Plug-in이 존재할 것으로 믿는다.

   __이미지 만들기 막막할 때__<br>
     __간단한 이미지는 직접 만들자__<br>
        간단한 도식이나 관계도를 정도는 쉽게 만들수 있도록 서비스를 제공하는 사이트를 추천해보겠다.
           `오토드로우`<br>
              정말 자주 애용하는 등장한지 얼마 안된 따끈따끈한 사이트로 강추한다. 
               마우스로 대충 그리면 그와 유사한 이미지를 AI가 추천하여 선택할 수 있게 해준다.<br>           
           간단한 그림을 그릴 수 있게 도와주는 사이트<br>
            `무료 이미지` __제공 Site__<br>
               도저히 개인 실력으로 만들 수 없는 고급 퀄리티 이미지는 아래 무료로 제공하는 사이트를 이용

*https://pixabay.com/<br>
*https://morguefile.com/<br>
*http://gratisography.com/<br>
*https://unsplash.com/<br>
*http://littlevisuals.co/<br>

__소소한 Tip 그리고 고장났을 때__<br>

이 부분은 본 포스트에 댓글로 질문이 달릴 경우 하나씩 추가해 나갈 예정이다. 더불어 언제나 통용되는 한가지 해결책을 남긴다.<br>

* 기능용도로 사용하는 특수문자(*,+,- 등)를 있는 그대로 표현하고 싶은경우`\` 기호를 앞에 붙이면 된다.<br>

* 마크다운에서 지원하지 않거나 표현하기 어려운 경우 `HTML 태그로 직접 표현`하는 것도 한가지 방법이다.<br>

 ```     
예를 들어 테마의 특성 때문에 줄바꿈이 잘 되지 않으면,
줄바꿈을 원하는 문장뒤에 <BR/> 태그를 원하는 라인 수만큼 넣으면 된다.
