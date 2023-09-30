# 개요
책을 User To User 로 대여할 수 있는 중계 플랫폼을 개발한다.

# 관련 기술

![image](https://github.com/ssu-commerce/docs/assets/19261756/c3fa5819-a1cc-4374-99cc-8147533a8080)

## 인프라
- NCP
  - Kubernetes
  - Mysql

## 언어 및 프레임워크
- Java 11/Kotlin
- Spring Boot 2.7


# 프로젝트 설계

## 주요 기능
- 도서 조회 (리스트/단건)
- 도서 등록
- 도서 수정
- 도서 삭제
- 도서 대여
- 도서 반납

## Sequence Diagram

## Wire-Frame

- 메인 페이지
![image](https://github.com/ssu-commerce/docs/assets/19261756/c797a376-a837-4a54-8af6-134c80b4d142)

|Action|Descrption|
|로그인|유저별로 로그인을 할 수 있다|
|회원가입|유저별로 회원가입을 할 수 있다|
|도서 검색|인증 상관없이 도서를 조회할 수 있다|
|도서 상세 조회|책 1권을 선택하여 상세조회할 수 있다|

- 상세 페이지
![image](https://github.com/ssu-commerce/docs/assets/19261756/d8f4395b-8f2c-422b-a4fc-e883b0d1fbcb)


