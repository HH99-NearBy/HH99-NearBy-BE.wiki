# <details> <summary>QueryDSL 적용</summary> <div markdown="1">  
<Br>

### `문제상황`

***

#### 메인페이지 챌린지 리스트를 페이징 처리시 동적으로 데이터를 받아와야 하는데 기존 Spring Data JPA로 는 구현이 어려움
<br> 

### `의견조율`

***

#### JPQL로 진행 시 문법적인 오류가 발생하거나 정적 Query라면 컴파일시점에 발견이 가능하나 
그 외에는 런타임 시점에 에러가 발생
QueryDSL은 코드로 Query를 작성하기 때문에 컴파일 시점에 문법오류를 확인이 가능

<br>

### `의견결정`

***

#### 잘못된 쿼리를 컴파일 시점에 잡아주고, 자바 코드로 동적 쿼리문의 작성이 용의하기 때문에 QueryDSL 사용하기로 결정

<br>

### `적용`

***

![QueryDSL 트러블슈팅2](https://user-images.githubusercontent.com/109066785/194148335-bbac413e-dca0-4309-909e-032c7cb406d1.PNG)

</div> </details>
