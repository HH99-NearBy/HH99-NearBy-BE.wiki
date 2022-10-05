<hr>

# 네이밍 컨벤션
- 변수/함수 선언 : **camelCase**로 선언하기 ex) userName
- 디렉토리명 :  **lowcase**로 선언하기 ex) controller
- 클래스파일 : UpperCamelCase로 선언하기 ex) MemberService
- ParamValue : **SnakeCase**로 선언하기 ex) post_Id
<br>
<hr>

# 깃플로우 전략
<img src="https://github.com/HH99-NearBy/HH99-NearBy-BE/blob/main/Images/GitFlow.png" alt="깃플로우 전략" width="650"></img><br/>

**Git-flow에는 항상 유지되는 메인 브랜치들(master, dev)과 일정 기간 동안만 유지되는 보조 브랜치들(feature,fix)이 존재합니다.<br>**
- main : 제품으로 출시될 수 있는 브랜치
- dev  : 각각의 기능 개발 후 병합하여 테스트하는 브랜치
- fix  : 발생한 버그를 수정 하는 브랜치
- feature : 기능을 개발하는 브랜치

<hr>

# 커밋메시지 컨벤션
<img src="https://github.com/HH99-NearBy/HH99-NearBy-BE/blob/main/Images/commit%20message.PNG" alt="커밋메시지 컨벤션" width="650"></img><br/>

### **_인텔리 제이의 Git Commit template Plugin을 사용하여 일관되고 깔끔한 커밋메시지 작성!_**
- feat : 새로운 기능 추가 ex) feat : 게시판 기능추가
- fix : 버그 수정 ex) fix : 게시글 미생성 버그수정
- style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우 ex) style : 코드 변경 없음
- refactor : 코드 리팩토링 ex) refactor : 게시글 생성 리펙토링
- test : 테스트 코드, 리팩토링 테스트 코드 추가 ex) test : 게시글 생성 테스트 코드 추가
    