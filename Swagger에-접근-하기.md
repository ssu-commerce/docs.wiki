### 1. 환경설정
본 프로젝트의 개발 서버는 SSL 인증이 제대로 되어있지 않아, Swagger 사용을 위해 추가적인 설정이 필요하다.

![image](https://github.com/user-attachments/assets/830a0564-1447-4c75-9633-1723b9977c2d)

사이트 설정에 들어간다.

![image](https://github.com/user-attachments/assets/ebf9b944-48e8-4561-8049-1a357e98d3a9)

안전하지 않은 컨텐츠를 허용한다.

이렇게하면 Swagger page에 접근이 가능하다.


### 2. 인증 토큰 받기

Swagger를 사용할 때, 로그인 토큰이 있지 않으면 api 요청이 불가능하다.
http://ssu-commerc-ssu-commerce-72923-23317073-d93e502d2566.kr.lb.naverncp.com:8080/auth/sign-in

해당 로그인 api를 통해 토큰을 요청할 수 있다.

{
    "email" : "test@test.com",
    "password" : "test"
}

이 임시 계정 정보를 body로 보내 로그인 후,

![image](https://github.com/user-attachments/assets/3fc3016f-c488-42eb-b1af-40ac3135fc16)

Authorize 버튼을 눌러 로그인을 완료하면 api 테스트를 할 수 있다.



***


ps)
book 서버: https://ssu-commerce.github.io/docs/?urls.primaryName=Book

