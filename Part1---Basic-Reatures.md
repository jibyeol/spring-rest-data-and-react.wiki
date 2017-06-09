## Step 0 - Setting up your environment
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

**commandLineRunner**
1. SpringApplication이 시작될 때 필요한 특정한 코드들을 동작시킬 수 있다.
2. 해당 인터페이스를 구현한 run() 메소드가 호출될 것이다.
3. @Component 애노테이션을 붙여서 @SpringBootApplication에서 자동으로 동작시킬 수 있게한다.
4. 모든 Bean이 생성되고 등록된 뒤에 실행된다.

cURL로 호출해보면 HAL-formatted JSON(http://stateless.co/hal_specification.html) 형태로 결과를 얻을 수 있다.

```
$ curl localhost:8080/api
{
  "_links" : {
    "employees" : {
      "href" : "http://localhost:8080/api/employees"
    },
    "profile" : {
      "href" : "http://localhost:8080/api/profile"
    }
  }
}
```

* _links : 사용가능한 link 모음
* employees : EmployeeRepository 인터페이스에 의해 정의된 오브젝트의 집합 루트를 가리킨다.
* profile : IANA 표준 관계이며 전체 서비스에 대한 검색가능한 메타데이터이다. - 나중에 설명

```
$ curl localhost:8080/api/employees
{
  "_embedded" : {
    "employees" : [ {
      "firstName" : "Frodo",
      "lastName" : "Baggins",
      "description" : "ring bearer",
      "_links" : {
        "self" : {
          "href" : "http://localhost:8080/api/employees/1"
        }
      }
    } ]
  }
}
```

전체 직원 컬렉션을 봄

```
$ curl localhost:8080/api/employees/1
{
  "firstName" : "Frodo",
  "lastName" : "Baggins",
  "description" : "ring bearer",
  "_links" : {
    "self" : {
      "href" : "http://localhost:8080/api/employees/1"
    }
  }
}
```

도메인 객체만 있기 때문에 _embedded 래퍼가 필요없다는 점만 변경되었다.


새로운 엔트리를 만드는 것은 다음과 같다.

```
$ curl -X POST localhost:8080/api/employees -d "{\"firstName\": \"Bilbo\", \"lastName\": \"Baggins\", \"description\": \"burglar\"}" -H "Content-Type:application/json"
{
  "firstName" : "Bilbo",
  "lastName" : "Baggins",
  "description" : "burglar",
  "_links" : {
    "self" : {
      "href" : "http://localhost:8080/api/employees/2"
    }
  }
}
```
1. -X POST : 새 항목을 작성하는데 사용된 POST신호를 보냄
2. -H "Context-Type:application/json" : 응용프로그램이 페이로드에 JSON객체를 포함하도록 컨텐트 유형을 설정
3. -d "{\"firstName\": \"Bilbo\", \"lastName\": \"Baggins\", \"description\": \"burglar\"}" : 전송되는 데이터

외에도 PUT, PATCH, DELETE도 사용할 수 있다.

```
<!-- src/main/resources/templates/index.html -->
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head lang="en">
    <meta charset="UTF-8"/>
    <title>ReactJS + Spring Data REST</title>
    <link rel="stylesheet" href="/main.css" />
</head>
<body>

    <div id="react"></div>

    <script src="built/bundle.js"></script>

</body>
</html>
```

1. <div id="react"></div> : React가 렌더링 된 출력을 연결하도록 지시할 곳이다.

### Loading JavaScript modules

* webpack : 모듈 번들러로서, 브라우저 위에서 import(require)을 할 수 있게 해주고 자바스크립트 파일들을 하나로 합쳐줌 - [webpack tutorial](https://firejune.com/1798/%EC%B4%88%EB%B3%B4%EC%9E%90%EC%9A%A9+Webpack+%ED%8A%9C%ED%86%A0%EB%A6%AC%EC%96%BC+%ED%8C%8C%ED%8A%B81+-+Webpack+%EC%9E%85%EB%AC%B8)
* babel : 아직 ECMAScript6을 지원하지 않는 환경에서 ECMAScript6을 사용할 수 있게 해줌
* react.js : [react.js toturial](https://velopert.com/775)
* rest.js

JavaScript 변경사항을 자동으로 보고싶으면 `npm run-script watch`를 실행하여 webpack을 watch mode로 전환하면 소스 편집할때 bundle.js가 자동으로 생성된다.

```
// src/main/js/app.js - App component
class App extends React.Component { // React component를 만듦

	constructor(props) {
		super(props);
		this.state = {employees: []};
	}

	componentDidMount() { // React가 DOM에서 구성요소를 렌더링한 후에 호출되는 API
		client({method: 'GET', path: '/api/employees'}).done(response => {
			this.setState({employees: response.entity._embedded.employees});
		});
	}

	render() { // 화면에 구성요소를 "draw" 하는 API
		return (
			<EmployeeList employees={this.state.employees}/>
		)
	}
}
```
React에서 대문자는 구성요소의 이름 지정 규칙이다.