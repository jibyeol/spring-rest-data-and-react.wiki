RPC(Remote Procedure Call : 원격 프로시저 호출) : 원격 제어를 위한 코딩 없이 다른 주소 공간에서 함수나 프로시저를 실행할 수 있게 하는 프로세스 간 통신 기술

### Roy T. Fielding
Hypermedia controls (hypertext)를 알기 전에 REST의 핵심을 알아보자.

첫번째 제약 : 제한된 갯수의 verbs
* GET : 시스템을 변경하지 않고 자원의 상태 가져오기
* POST : 어디서 말하지 않고 새로운 리소스를 만듦
* PUT : 기존의 자원을 대체하고 이미 존재하는 자원을 덮어 씀
* PATCH : 기존 리소스를 부분적으로 변경

다른 제약 : media 형식을 사용하여 데이터 형식을 정의 (ex. HAL, media type application/hal+json)

## Turning on paging from the backend
```
public interface EmployeeRepository extends PagingAndSortingRepository<Employee, Long> {
}
```
페이징이 가능하게 PagingAndSortingRepository를 extends한다.
```
$ curl localhost:8080/api/employees?size=2
{
  "_links" : {
    "first" : {
      "href" : "http://localhost:8080/api/employees?page=0&size=2"
    },
    "self" : {
      "href" : "http://localhost:8080/api/employees"
    },
    "next" : {
      "href" : "http://localhost:8080/api/employees?page=1&size=2"
    },
    "last" : {
      "href" : "http://localhost:8080/api/employees?page=2&size=2"
    }
  },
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
    }, {
      "firstName" : "Bilbo",
      "lastName" : "Baggins",
      "description" : "burglar",
      "_links" : {
        "self" : {
          "href" : "http://localhost:8080/api/employees/2"
        }
      }
    } ]
  },
  "page" : {
    "size" : 2,
    "totalElements" : 6,
    "totalPages" : 3,
    "number" : 0
  }
}
```
```
$ curl "http://localhost:8080/api/employees?page=1&size=2"
{
  "_links" : {
    "first" : {
      "href" : "http://localhost:8080/api/employees?page=0&size=2"
    },
    "prev" : {
      "href" : "http://localhost:8080/api/employees?page=0&size=2"
    },
    "self" : {
      "href" : "http://localhost:8080/api/employees"
    },
    "next" : {
      "href" : "http://localhost:8080/api/employees?page=2&size=2"
    },
    "last" : {
      "href" : "http://localhost:8080/api/employees?page=2&size=2"
    }
  },
...
```
* default size = 20 (?size=2)
* 첫번째 링크(first), 다음 링크(next), 마지막 링크(last)도 포함하고 있다. 첫번째 링크가 아니면 이전 링크(prev)도 포함된다.

## Navigating by relationship

이전 섹션에서 /api/employees에 대한 경로를 하드코딩했다. 여기서는 root만 하드코딩할 것이다.
```
...
var root = '/api';
...
```
follow() 함수도 작성해야한다.
```
componentDidMount() {
	this.loadFromServer(this.state.pageSize);
}
```
이전에는 componentDidMount()에서 직접 수행되었지만, 이번에는 페이지 사이즈가 업데이트 될때 전체 employees의 목록을 리로드하는 것을 가능하게 할 것이다.
그러기 위해 loadFromServer()로 이동할 것이다.
```
loadFromServer(pageSize) {
	follow(client, root, [
		{rel: 'employees', params: {size: pageSize}}]
	).then(employeeCollection => {
		return client({
			method: 'GET',
			path: employeeCollection.entity._links.profile.href,
			headers: {'Accept': 'application/schema+json'}
		}).then(schema => {
			this.schema = schema.entity;
			return employeeCollection;
		});
	}).done(employeeCollection => {
		this.setState({
			employees: employeeCollection.entity._embedded.employees,
			attributes: Object.keys(this.schema.properties),
			pageSize: pageSize,
			links: employeeCollection.entity._links});
	});
}
```
loadFromServer()는 이전과 비슷하지만 follow()를 사용하고 있다.
* follow() 함수의 첫 번째 인수(api)는 REST 호출을 만드는 데 사용되는 클라이언트 객체이다.
* 두번째 인수(rootPath)는 시작할 root URI이다.
* 세번째 인수(relArray)는 탐색할 array of relationships이다. 각각은 무자열이나 객체가 될 수 있다.

array of relationships(세번째 인수)는 ["employees"]처럼 간단할 수 있다. 즉, 처음 호출될때 _links에서 employee라는 relationship(또는 rel)을 찾는다.
이의 href를 찾아서 탐색한다. 배열에 다른 relationship이 있는 경우, rinse(헹구다?)하고 반복하라.

때때로 이것만으로 rel이 충분하지 않을 수 있는데, 이 코드 조각에서는 ?size=<pageSize>의 쿼리 매개변수도 연결된다. 추가 옵션을 제공할 수 있다.

### Grabbing JSON Schema metadata
크기기반 쿼리를 사용하여 employees를 navigating한 후, employeeCollection을 손쉽게 사용할 수 있다. 앞에서, 우리는 호출하여 <EmployeeList /> 내에 표시했다. 오늘, /api/profile/employees/에 있는 JSON 스키마 메타 데이터를 가져오기위해 다른 호출을 수행한다.
```
$ curl http://localhost:8080/api/profile/employees -H "Accept:application/schema+json"
{
  "title" : "Employee",
  "properties" : {
    "firstName" : {
      "title" : "First name",
      "readOnly" : false,
      "type" : "string"
    },
    "lastName" : {
      "title" : "Last name",
      "readOnly" : false,
      "type" : "string"
    },
    "description" : {
      "title" : "Description",
      "readOnly" : false,
      "type" : "string"
    }
  },
  "definitions" : { },
  "type" : "object",
  "$schema" : "http://json-schema.org/draft-04/schema#"
}
```
/profile/employees에 있는 메타데이터의 기본 양식은 ALPS(Application-Level Profile Semantics - [Link](http://alps.io/))이다.