어플리케이션의 환경 구성을 개발 단계를 구분해서 관리 했을 경우 많은 이점이 있다.
spring-boot 2.1.6

# 환경 구성

## 1. Maven profile
maven의 profile 태그를 사용한 환경 구성
* 빌드 시점에서 mvn 파라미터를 통해서 지정가능하다.
* 리소스 플러그인, 프로파일링, 프로퍼티 등등 여러 플러그인 및 태그로 구축 할 수 있다.

maven resource filter 방식에 대한 설명
https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-1.3-Release-Notes#maven-resources-filtering
http://dolszewski.com/spring/spring-boot-properties-per-maven-profile/

~~maven의 resouces 태그는 overwrite 방식으로 동작하는 듯 하다. boot-parent의 설정을 덮어 쓰는듯 보임
spring boot parent 사용하면서 기존의 resources 동작 방식으로 설정할 경우 정상 동작하지 않는다.~~
parent상속에 대한 링크: https://howtodoinjava.com/maven/maven-parent-child-pom-example/

## 2. Spring profile
스프링 기능으로써 존재 (spring profile이 나오게된 배경 넣는다.)
* 로그백 설정 파일의 경우 default path가 classpath:logback.xml 이다. 이를 변경하는 방법은 시스템 프로퍼티로 지정해주는 방법 밖에없다.
  -> spring boot에서 application.yml로 로그백 설정을 할 수 있다. 단 롤링 사이즈가 10MB이고 롤링 파일 명청의 규칙 같은 것을 설정하기가 어렵다.
* 기본적인 프로파일에서 다양한 커스텀 설정이 가능 할 수 있다.
@PropertySource의 단점들
https://kingbbode.tistory.com/39
-> 일단 일반적은 suffix 방식의 액티브프로파일별 파일 분리로 설정한다 (해당 설정파일에서 디테일한 로그백 설정까지 추가해 나가는 방식으로한다.)

프로파일 파일 내에서
spring.profiles.active=@activatedProperties@
logging.config=logback-spring-@activatedProperties@.xml
이렇게 할경우 로그 설정이 먼저진행되어 해당 파일위치를 인지못한다.
아래와 같이 구현 (프로파일내의 프로퍼티 이용 - 메이븐 필터링과 혼용)
spring.profiles.active=@activatedProperties@
~~logging.config=logback-spring-${env}.xml~~ 동작 실패


https://stackoverflow.com/questions/35651241/configure-logback-using-several-profiles
스프링프로파일 구현체를 한번 보자.
additional-spring-configuration-metadata.json 여기에 보면 spring profile 구성시 사용되는 플래그 값들이 나온다.