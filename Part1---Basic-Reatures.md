# Step 0 - Setting up your environment
* Rest Repositories
* Thymeleaf
* JPA
* H2
* Lombok

***

* Java8
* Maven
* Spring Boot
* React.js - ES6

Spring Data REST 기반 애플리케이션의 핵심은 Domain 객체이다.

### CommandLineRunner
1. SpringApplication이 시작될 때 필요한 특정한 코드들을 동작시킬 수 있다.
2. 해당 인터페이스를 구현한 run() 메소드가 호출될 것이다.
3. @Component 애노테이션을 붙여서 @SpringBootApplication에서 자동으로 동작시킬 수 있게한다.
4. 모든 Bean이 생성되고 등록된 뒤에 실행된다.

cURL로 호출해보면 HAL-formatted JSON(http://stateless.co/hal_specification.html) 형태로 결과를 얻을 수 있다.

* _links : 사용가능한 link 모음
* employees : EmployeeRepository 인터페이스에 의해 정의된 오브젝트의 집합 루트를 가리킨다.
* profile : IANA 표준 관계이며 전체 서비스에 대한 검색가능한 메타데이터이다. - 나중에 설명
