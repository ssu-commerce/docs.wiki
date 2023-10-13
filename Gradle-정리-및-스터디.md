# Gradle
## _Groovy 언어를 기반으로 하는 빌드 도구_

Groovy : JVM 상에서 실행되는 스크립트 언어
XML을 기반으로 하는 Maven과 비교했을 때, Java와 비슷한 코드를 용하여 빌드 처리 내용을 관리할 수 있다.

## plugin

- gradle task 의 집합
- 여러가지 태스크를 정의해 두어 다른 프로젝트에서는 하나의 플러그인만 추가하면 간단하게 설정을 마칠 수 있다.
- 예를 들어, 모든 프로젝트에서 사용할 테스트컨테이너에 대한 내용을 묶어두면, 중복 내용을 한줄로 바꿀 수 있다.
- 현재 ssu-commerce-core 에서 정의된 내용을 가져다 쓰고 있다.

## build.gradle

- Gradle의 기본 빌드 설정 파일
- 프로젝트마다 처리할 빌드 내용을 포함

![image](https://github.com/ssu-commerce/docs/assets/85390127/2c27682e-5632-4127-9802-4a26e442bedf)

위의 사진은 order 서버의 build.gradle이다.
order의 api, grpc에서 각각 공통으로 사용할 내용들을 정의해 두었다.
- plugins 는 프로젝트에서 사용할 플러그인을 가져온다.
- allprojects는 루트 프로젝트와 하위 모든 프로젝트에 적용시킨다.
- projects는 해당하는 프로젝트에 원하는 설정을 적용한다.
- 현재는 에러가 발생하여 projects를 그대로 두었지만, 나중에는 api, grpc 각각의 모듈로 합칠 예정


![image](https://github.com/ssu-commerce/docs/assets/85390127/3932ae11-fed7-4f47-b761-ecfebfb5f437)

위의 사진은 api의 build.gradle의 일부이다.
gRPC의 generated된 코드들은 직접 작성한 내용이 아니기 때문에 인텔리제이가 인식하지 못하는 이슈가 있었다.

![image](https://github.com/ssu-commerce/docs/assets/85390127/a29d86a9-ed88-4e04-9106-242d4dfdded4)

위의 사진과 같이 인텔리제이가 인식하지 못하는 것을 해결하기 위해 idea의 module에 sourceDirs를 추가해 주어 인식할 수 있도록 하였다.

![image](https://github.com/ssu-commerce/docs/assets/85390127/166293f6-ea1c-4821-beb6-4b3cc15eba9a)
위의 사진이 gradle 파일을 정리하기 전이다. 왼쪽은 api, 오른쪽은 grpc 모듈의 build.gradle의 일부이다.
비교해 보면 중복되는 내용이 존재하고, 왼쪽의 api 모듈의 설정 내용이 매우 길다.

![image](https://github.com/ssu-commerce/docs/assets/85390127/4975c2d1-b20e-41a8-bb4b-674158948b64)
위의 사진은 gradle 파일을 정리한 이후이다. 왼쪽의 api 모듈에서는 중복되는 내용이 제거되었고, 오른쪽 grpc 모듈에서는 implementation이 아닌 api로 사용하였다.
implementation과 달리 api는 현재 프로젝트 이외에 모든 하위 프로젝트에서도 사용할 수 있도록 한다.


## settings.gradle

![image](https://github.com/ssu-commerce/docs/assets/85390127/71c3128c-e94a-43be-886b-da0cc67a1cec)

- 프로젝트에 대한 설정 정보를 포함
- ssu-commerce는 core library를 포함하여야 하기 때문에 그에 대한 내용을 settings.gradle에 포함시킨다.

## gradle.properties

![image](https://github.com/ssu-commerce/docs/assets/85390127/d91077f8-793d-4de4-ac1a-245ae51b956b)

- 프로젝트에서 공통적으로 사용할 내용들을 정의
- 여러개의 build.gradle 에서 사용할 내용들을 모아두었다.