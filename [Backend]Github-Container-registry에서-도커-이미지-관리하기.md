SSU-Commerce 서비스는 배포를 위해 서버를 Docker 이미지로 빌드하여 관리를 하며, Github Container Registry에서 관리를 한다.
## Docker 이미지를 내려받기
### Github Container Registry 에 로그인하기
```
echo Github프라이빗토큰 | docker login ghcr.io -u github계정 --password-stdin
```
### 이미지 Pull 받기
```
 docker pull ghcr.io/ssu-commerce/auth-server/account:beta-2023.10.1
```
### 이미지 실행시키기
```
 docker run -d --name account -e "JAVA_TOOL_OPTIONS=-Dspring.profiles.active=dev" ghcr.io/ssu-commerce/auth-server/account
```
-e "JAVA_TOOL_OPTIONS=-Dspring.profiles.active=dev" 이 부분은 JIB 관련한 문제가 있어서 확인중인 부분이고, 추후에 동작할 수 있도록 할 예정이다.
다행히 도커 이미지 생성시 프로젝트 디폴트가 local 으로되어있어 어떻게든 동작은 한다. 
## Docker 이미지를 업로드 하기
Docker 이미지를 업로드 하는 기능은 `com.ssu.commerce.plugin.docker-publish` 플러그인에 공통화가 되어있다.
원하는 프로젝트에 위 플러그인을 추가한 후, jib 테스크를 수행하면 스프링 어플리케이션 이미지가 업로드 된다.
### 플러그인 옵션
```
// ./gradle.properties
// 도커 이미지를 업로드 할 레포지터리를 지정하는 환경변수
docker-path=
```
