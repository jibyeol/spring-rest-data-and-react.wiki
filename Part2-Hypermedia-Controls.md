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