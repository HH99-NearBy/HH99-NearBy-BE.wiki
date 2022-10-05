# Code Convention - FE

- 📕
    - 변수/함수 선언 : **camelCase**로 선언하기!
        - 함수명은 최대한 동사로 선언하기
            - ex). get~~() , update~~~()
    - 컴포넌트 : 컴포넌트명은 **PascalCase**로 선언하기! / 파일형식은 **.jsx**로 통일!
        - 함수선언자(function exFunc() {})로 선언하기.
    - 파일명 : react 컴포넌트를 제외한 파일들은 **camelCase**로 선언.
    - 디렉토리명 :  **camelCase**로 선언하기
    - 상수명 : 전부 대문자로 선언하기(ex. `const DAYTIME = 14400`)
    - HTML className : **snake_case**로 선언하기! 안 그럼 너무 헷갈려요잉 ㅜ
    - styledComponent 사용시 만든 styled 객체의 이름 앞에 ‘St’붙이기
        - ex). `StHeader`와 같이 작성하기
        
    - Thunk middlewear 모듈의 이름은 snake_case로 선언하기!(컴포넌트 내의 함수와 구분점 필요)  ex). get_user_name()