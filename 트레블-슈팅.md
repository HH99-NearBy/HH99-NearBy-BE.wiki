# 🖥 Back-End

## <details> <summary>QueryDSL 적용</summary> <div markdown="1">  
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


<img src="https://user-images.githubusercontent.com/109066785/194148335-bbac413e-dca0-4309-909e-032c7cb406d1.PNG" alt="깃플로우 전략" width="650"></img>

</div> </details>

## <details> <summary>CI/CD적용</summary> <div markdown="1">  
<Br>

### `문제상황`

***

#### 3명이서 하나의 서버를 이용하는데 서버 주인이 매번 코드를 다 받아서 빌드와 배포를 하는 것이 비효율적 Filezila를 통해 수동 배포 시 서버 주인이 자리 비웠을 시 에러 수정 후 재배포가 불가능함
<br> 

### `의견조율`

***

#### Github Actions은 Github 저장소를 기반으로 Workflow를 자동화하여 저장소에서 발생하는 
다양한 이벤트를 기반으로 직접 원하는 workflow를 만들 수 있음
Jenkins는 Github Actions보다 유연하지만 서버를 따로 설치해야 하고 
설정이 복잡하며 비용이 발생함

<br>

### `의견결정`

***

#### 규모가 크지 않은 이번 프로젝트에서는 Github Action를 사용하기로 결정

<br>

### `적용`

***


<img src="https://user-images.githubusercontent.com/109066785/194140866-c9201729-1732-41af-8a5b-0d446109f567.PNG" alt="깃플로우 전략" width="650"></img>

</div> </details>

## <details> <summary>Sentry 적용</summary> <div markdown="1">  
<Br>

### `문제상황`

***

#### 기존에 system.out.println()을 사용해 로그를 찍었으나 이는 프로그램의 성능을 떨어뜨리고 서버를 재실행 하는 경우 모두 삭제되어 지속적인 관리를 할 수 없는 문제가 발생 
<br> 

### `의견조율`

***

#### 두 방안 모두 로그 관리에 특화되어 있지만 SLF4J는 개발자가 직접 에러로그를 적용해야 하고
Sentry는 SDK를 사용하여 애플리케이션의 오류 및 예외를 자동으로 추적하고 기록 할 수 있음 

<br>

### `의견결정`

***

#### 개발자가 충분히 고려하지 못한 곳에서 발생하는 에러도 자동으로 추적해 로그 관리를 할 수 있다는 점에서
Sentry적용을 결정 

<br>

### `적용`

***


<img src="https://user-images.githubusercontent.com/109066785/194148882-29a2c21e-6165-4601-9e50-ece5619adb17.png" alt="깃플로우 전략" width="650"></img>


</div> </details>

