# 1. 개요
책을 User To User 로 대여할 수 있는 중계 플랫폼을 개발한다.

# 2. 관련 기술

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/d37597fb-10b1-495e-8fc9-d416f98d8c8a/b363fa4b-8742-4054-8d40-0e8a14178929/Untitled.png)

## 2.1 인프라
- NCP
  - Kubernetes
  - Mysql

## 2.2 언어 및 프레임워크
- JDK11/Kotlin
- Spring Boot 2.7

## 2.3 미들웨어
- Redis  
  cache, lock 을 위해 사용한다

- Helm, ArgoCD. Github Action  
  CI/CD 를 위해 사용한다

# 3. 프로젝트 설계

- **전제 조건**  
 (1). 책은 `도서(book)`로 네이밍을 통일한다.  
 (2). 도서를 올려서 돈을 버는 판매자는 `소유자(sharer)` 로 네이밍을 통일한다.  
 (3). 도서를 빌리는 사람은 `대여자(sharee)` 으로 네이밍을 통일한다.  
 (4). 책을 빌리는 행위를 `주문(order)` 으로 네이밍을 통일한다.  

## 3.1 주요 기능
- 도서 조회 (리스트/단건)
- 도서 등록
- 도서 수정
- 도서 삭제
- 도서 대여
- 도서 반납

## 3.2 Sequence Diagram
![ssu-commerce-sequence-borrow-책 대여](https://github.com/ssu-commerce/docs/assets/85390127/fb6f37a4-80b9-4c7a-b3fb-3c9d43067939)
![ssu-commerce-sequence-borrow-실패 - Book](https://github.com/ssu-commerce/docs/assets/85390127/6f7f1ec6-3d7a-40a7-a62a-1f151dafbf45)
![ssu-commerce-sequence-borrow-실패 - 결제](https://github.com/ssu-commerce/docs/assets/85390127/0bb8b755-8b75-4287-be2c-e0129f7cb16c)
![ssu-commerce-sequence-borrow-실패 - Order](https://github.com/ssu-commerce/docs/assets/85390127/8a452c58-7469-4cca-920d-e9d488e7a285)
![ssu-commerce-sequence-borrow-책 반납](https://github.com/ssu-commerce/docs/assets/85390127/e248daa8-b15a-4460-b650-d7a43b74ef82)
![ssu-commerce-sequence-borrow-책 반납 - 실패](https://github.com/ssu-commerce/docs/assets/85390127/fdd476b9-bcad-4635-bfff-6e784f93a224)



## 3.3 Wire-Frame

- 메인 페이지
<img src="https://github.com/ssu-commerce/docs/assets/19261756/c797a376-a837-4a54-8af6-134c80b4d142" width="500" height="500"/>

- 인증을 위한 로그인/회원가입/로그아웃/마이페이지 Action을 할 수 있다.
- 인증 상관없이 검색을 할 수 있다. (`도서명`, `저자` 로 filtering 할 수 있다)
  - 삭제된 도서 이외의 도서만 조회 가능하다.
  - 대여중인 도서도 리스트로 조회가 가능하다. (왜냐하면 그 도서를 빌리기 위해 예약(?) or 기다릴 수 있기 때문이다. 따라서 도서 상태, 반납 예정일 이 노출되어야한다.)
  - filter 는 다음과 같다.
    - 도서명
    - 저자
    - 도서 상태
    - 대여 가능 날짜 (calendar from - to)
- 책의 overview 를 위해 `사진`, `도서명`, `소유자`, `대여 가능 기간`, `1일 대여 가격`, `도서 상태`, `반납 예정일`(현재 대여중이라면...) 을 노출한다.
- 한 페이지에 8개 항목을 노출하며 pagenation 을 제공한다.
- 도서 상태는 다음과 같다.
    - SHARABLE = sharee가 도서를 대여 가능한 상태
    - DISSHARABLE = sharee가 도서를 대여할 수 없는 상태
    - SHARING = sharee가 도서를 대여중인 상태

|Action|Description|
|------|-----------|
|로그인|유저별로 로그인을 할 수 있다|
|회원가입|유저별로 회원가입을 할 수 있다|
|도서 검색|인증 상관없이 도서를 조회할 수 있다|
|도서 상세 조회|책 1권을 선택하여 상세조회할 수 있다|

<br/>

- 상세 페이지
<img src="https://github.com/ssu-commerce/docs/assets/19261756/d8f4395b-8f2c-422b-a4fc-e883b0d1fbcb" width="500" height="500"/>

- 장바구니 담기, 대여하기 Action을 할 수 있다.
- 도서에 대한 상세한 정보가 노출된다.
  - 도서명
  - 도서 요약
  - 저자
  - ISBN
  - 출판일
  - 카테고리
  - 소유자
  - 새 책 가격
  - 1일 대여 가격
  - 대여 가능 기간
  - 도서 상태
  - 소유자의 코멘트
- 다른 도서를 검색할 수 있다.

|Action|Description|
|------|-----------|
|장바구니 담기|책을 장바구니에 담아 한번에 결제할 수 있다|
|바로 대여|대여할 수 있는 창으로 넘어간다|

<br/>

- 대여 페이지
<img src="https://github.com/ssu-commerce/docs/assets/19261756/b93a59dd-fcff-41e4-91d4-620f3d909da5" width="500" height="500"/>

- 대여 방법을 선택한다. (직거래, 배송)
  - 직거래 : 소유자와 대여자가 만나서 거래한다. 거래장소는 소유자가 미리 등록한다.
  - 배송 : 편의점 택배를 기준으로 한다. 소유자의 근처 편의점 위치와 대여자의 주소가 필요하다.
    - 배송의 경우 배송비가 추가된다. 소유자가 같을 경우 그룹핑이 되어 배송비는 한번만 추가한다.
- 도서별로 대여할 날짜를 선택한다. 
  - calendar로 from-to 를 선택할 수 있다. 
- 대여하길 원하는 책이 표로 노출된다. 
  - 도서명, 가격, 수량 이 표로 노출된다.
  - 바로 대여 : 1권만 노출
  - 장바구니에서 대여 : 다수의 도서가 노출
- 포인트로 결제가 가능하다
  - 현재 포인트 조회를 할 수 있다.
- 최종 결제 금액이 노출하고 결제를 진행한다.

|Action|Description|
|------|-----------|
|대여 정보 조회|대여할 책의 정보, 가격을 조회한다|
|배송/픽업 위치 입력|배송 및 픽업할 위치를 입력 및 확인한다|
|결제하기|결제 완료 팝업이 뜬다. 주문 내역 페이지로 리다이렉션된다.|

<br/>

- (마이페이지)주문 내역 페이지

<img src="https://github.com/ssu-commerce/docs/assets/19261756/6f3d717e-e77c-4219-a442-03171e7ca4c4" width="500" height="500"/>

- 기간 (From ~ To) 내의 대여중/예약중/반납완료 이력을 확인한다. 

<br/>

## 3.4 시스템 구조

|Module|ENV|Description|
|------|---|-----------|
|Front App||화면 로직을 처리한다|
|Book Server|JDK11, Spring Boot|도서의 라이프사이클에 대한 비지니스 로직을 수행한다|
|Order Server|JDK11, Spring Boot|도서 대여/반납/장바구니 등 비지니스 로직을 수행한다|
|Auth Server|Kotlin, Spring Boot|인증에 대한 비지니스 로직을 수행한다|
|Core Lib|Kotlin, Spring Boot|Dependency, Exception 등 공통 로직을 처리한다|


## 3.5 ERD
![ssu-commerce-erd](https://github.com/ssu-commerce/docs/assets/85390127/7c3618c0-2c86-4096-84de-dfb7d85b816f)

# 4. 기능 명세서

## 4.1 Book Server
- **도서 등록 (POST)**  
  대여가능한 도서를 등록한다.

- **도서 리스트 조회 (GET)**  
  인증 무관하게 대여가능한 도서 리스트를 조회한다.  
  `도서명`, `저자` 로 filtering 할 수 있다.

- **도서 상세 조회 (GET)**  
  인증 무관하게 도서에 대한 상제 정보를 조회한다.

- **도서 수정 (PUT)**  
  등록한 도서의 정보 (도서명, 대여비 등)을 수정한다.  
  `PUT` 방식이므로 도서에 대한 모든 정보를 요청 파라미터에 담는다.

- **도서 삭제 (DELETE)**  
  기등록된 도서를 삭제한다.  
  삭제된 도서는 더이상 `조회 API` 에서 노출되지 않는다.

- **이미지 등록 (POST)**
  도서에 대한 이미지를 저장한다.
  현재는 사진을 서버의 로컬에 저장하고, 추후에 이미지 관련 처리를 보강한다.

- **이미지 조회 (GET)**
  등록한 이미지를 조회한다.

- **이미지 처리 내용은 추후에 이미지 서버로 분리한다.

<br/>

## 4.2 Order Server
- **도서 대여 (POST)**  
  단건/다수 도서에 대한 대여 요청을 수행한다.
  
- **도서 반납 (POST)**  
  대여된 도서 (단건/다수)에 대해 반납 요청을 수행한다.

- **장바구니 담기**  
  장바구니는 front-end, back-end 에서 구현을 한다.  
  로그인 없이 장바구니를 사용하기 위해 front-end 에서 구현한다.  
  로그인 후 장바구니를 sync 한다.

- **주문 목록 (GET)**
  해당하는 주문 목록을 조회한다.

- **주문 승인 (POST)**
  도서 대여 요청에 대한 소유자가 승인 요청을 수행한다.

- **주문 거절 (POST)**
  도서 대여 요청에 대한 소유자가 거절 요청을 수행한다.

## 4.3 Order Server
  - 결제 하기 (POST)  
  책 대여를 요청하면, 결제된 포인트가 바로 도서 주인에게 입금된다.  
  추후 리팩토링시, 결제 서버로 분리한다. (포인트 처리 및 결제, 예수금 처리, 정산 등)

## 4.4 Core Lib

