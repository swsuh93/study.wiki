## SpringBoot(공식 문서 정리)
#### 24. Externalized Configuration
스프링부트는 설정을 외부에 두는 것을 허용한다. 그래서 같은 어플리케이션 코드를 다른 환경에서 수행할 수 있다. 설정을 외부에 두기 위해 속성(properties)파일, YAML 파일 환경변수와 명령줄인자를 사용할 수 있다. 속성값은 ```@Value``` 어노테이션을 사용하거나 스프링의 ```Environment``` 추상화를 통해 접근하거나 ```@ConfigurationProperties```를 통해 구조화된 객체에 바인딩하여 빈에 직접 주입할 수 있다.  

스프링부트는 값의 합리적인 재정의를 허락하도록 설계된 매우 특별한 ```PropertySource``` 순서를 사용한다. 속성은 다음 순서를 고려한다.  
1. 홈 디렉토리(DevTools가 활성화 되어있을때 ```~/.spring-boot-devtools.properties```)에서 DevTools 전역 설정 속성  
2. 테스트할때 ```@TestPropertySource``` 어노테이션  
3. 테스트할때 ```@SpringBootTest#properties``` 어노테이션 속성  
4. 명령줄 인자  
5. ```SPRING_APPLICATION_JSON``` (환경변수 또는 시스템 속성에 내장된 인라인 JSON)의 속성  
6. ```ServletConfig``` 초기 인자  
7. ```ServletContext``` 초기 인자
8. ```java:comp/env```의 JNDI 속성
9. 자바 시스템 속성값(```System.getProperties()```)  
10. OS 환경 변수  
11. ```random.*```안에 속성을 가지고 있는 ```RandomValuePropertySource```  
12. 패키지된 jar 밖의 프로파일 지정된 어플리케이션 속성값 (```application-{profile}```.properties 와 YAML 변종)  
13. jar 안에 패키지된 프로파일 지정된 어플리케이션 속성값 (```application-{profile}```.properties 와 YAML 변종)  
14. 패키지된 jar 밖의 어플리케이션 속성값 (```application.properties``` 와 YAML 변종)  
15. jar 안의 패키지된 어플리케이션 속성값 (```application.properties``` 와 YAML 변종)  
16. ```@Configuration``` 클래스 안의 @PropertySource``` 어노테이션  
17. 기본 설정값 (```SpringApplication.setDefaultProperties```를 사용해 설전된)  

구체적인 에제를 제공하기 위해 ```name```속성값을 사용하는 ```@Component```를 개발하는 것을 가정하였다.

```java
import org.springframework.stereotype.*
import org.springframework.beans.factory.annotation.*

@Component
public class MyBean {

  @Value("${name}")
  private String name;
  //...
}
```
어플리케이션 클래스패스(예를들면 jar 내부)에 ```name```에 대해 합리적인 기본 설정값을 제공하는 ```application.properties```를 가질 수 있다. 새 환경에서 구동될 때, ```application.properties```는 ```name```을 재정의한 jar의 외부에 제공된다. 그리고 일회성 테스트에서 특정 명령줄 스위치로 구동할 수 있다. (예. ```java -jar app.jar --name="Spring")  

```SPRING_APPLICATION_JSON``` 속성값은 환경변수와 함께 명령줄로 제공될 수 있다.  
유닉스(리눅스) 쉘 예제  
```$ SPRING_APPLICATION_JSON='{"foo":{"bar":"spam"}}' java -jar myapp.jar```  
이 예제에서는 스프링 환경(Environment)에서 ```foo.bar=spam```으로 끝난다. 또한 시스템 변수에서 ```spring.application.json```으로 JSON을 제공할 수 있다.  
```$ java -Dspring.application.json=`{"foo":"bar"]' -jar myapp.jar```  
또는 명령줄 인자로  
```$ java -jar myapp.jar --spring.application.json='{"foo":"bar"}'```  
또는 JNDI변수 ```java:comp/env/spring.application.json```로써 제공할 수 있다.  

#### 24.1 Configuring random values
```RandomValuePropertySource```는 임의의 값을 주입하는데 유용하다. (예, 비밀 또는 테스트 케이스에 넣기). 예를 들면 Integer, long, uuid 또는 문자열을 생성할 수 있다.  
```
my.secret=${random.value}
my.number=${random.int}
my.bignumber=${random.long}
my.uuid=${random.uuid}
my.number.less.than.ten=${random.int(10)}
my.number.in.range=${random.int[1024, 65536]}
```
```random.int*``` 문법은 ```OPEN value (,max) CLOSE```이다. 여기서 ```OPEN, CLOSE```는 문자이고 ```value, max```는 정수이다. ```max```가 주어지면 ```value```는 최소값이고 ```max```는 최대값이다(서로 다른 값이어야 한다).  
명령줄 속성이 ```Environment```에 추가되는 것을 원하지 않는다면 ```SpringApplication.setAddCommandLineProperties(false)```를 사용하여 비활성화 할 수 있다.

#### 24.2 Accessing command line properties
기본으로 ```SpringApplication```은 모든 명령줄 옵션 인자('-'로 시작하는 예, ```--server.port=9000```)를 ```property```로 변환하고 스프링 환경에 추가한다. 위에 말했듯이 명령줄 속성값은 항상 다른 속성값 소스보다 우선이다.  
명령줄 속성값이 환경에 추가되길 원하지 않는다면 ```SpringApplication.setAddCommandLineProperties(false)```를 사용하여 비활성화 할 수 있다.  

#### 24.3 Application property files
```SpringApplication```은 아래 기술된 위치와 스프링 ```Environment```에 추가된 위치에서 ```application.properties```파일로부터 속성값을 읽어들인다.
1. 현재 디렉토리의 ```/config``` 하위 디렉토리  
2. 현재 디렉토리  
3. 클래스패스 ```/config``` 패키지  
4. 클래스패스 기본위치(root)  
이 목록은 우선순위로 정렬되었다(리스트에서 높은 순위의 속성이 아래 순위의 속성을 재정의한다).  
' .properties ' 대신에 YAML(.yml) 파일을 사용할 수 있다.  
설정파일 이름으로 ```application.properties``` 대신 다른 이름을 사용하고 싶으면 ```spring.config.name``` 환경 속성 값을 설정하여 변경할 수 있다. 또한 ```spring.config.location``` 환경 속성값을 사용하여 명시적 위치를 사용할 수도 있다(콤마로 구분된 디렉토리 위치 똔느 파일 경로의 목록).  
```$ java -jar myproject.jar --spring.config.name=myproject```  
또는  
```

```