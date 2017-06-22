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

이 정보를 '<App />' 컴포넌트에 캡처하면 나중에 입력 양식을 작성할 때 이 정보를 잘 활용할 수 있다.

### Creating new records
이 메타데이터를 사용하여 UI에 몇 가지 추가 컨트롤을 추가할 수 있다. 새로운 React 구성 요소인 <CreateDialog />를 만들자
```
class CreateDialog extends React.Component {
	constructor(props) {
		super(props);
		this.handleSubmit = this.handleSubmit.bind(this);
	}
	
	handleSubmit(e) {
		e.preventDefault();
		var newEmployee = {};
		this.props.attributes.forEach(attribute => {
			newEmployee[attribute] = ReactDOM.findDOMNode(this.refs[attribute]).value.trim();
		});
		this.props.onCreate(newEmployee);
		
		// clear out the dialog's inputs
		this.props.attributes.forEach(attribute => {
			ReactDOM.findDOMNode(this.refs[attribute]).value = '';
		});
		
		// Navigate away from the dialog to hide it.
		window.location = "#";
	}
	
	render() {
		var inputs = this.props.attributes.map(attribute => 
			<p key={attribute}>
				<input type="text" placeholder={attribute} ref={attribute} className="field" />
			</p>
		);
		
		return (
				<div>
					<a href="#createEmployee">Create</a>
					
					<div id="createEmployee" className="modalDialog">
						<div>
							<a href="#" title="Close" className="close">X</a>
							<h2>Create new employee</h2>
							<form>
								{inputs}
								<button onClick={this.handleSubmit}>Create</button>
							</form>
						</div>
					</div>
				</div>
		);
	}
}
```
이 구성요소에는 handleSubmit() 함수와 예상되는 render() 함수가 있다.

### Rendering
위 코드는 attributes 속성에 있는 JSON 스키마 데이터를 매핑하고 이를 <p><input></p> 요소의 배열로 변환한다.

* key : React가 여러 자식 노드를 구별하기위한 것
* 간단한 텍스트 기반 입력 필드
* placeholder : 필드가 있는 사용자를 표시할 수 있는 위치
* name 필드는 필수가 아니다. React를 사용하면 ref는 특정 DOM 노드를 가져오는 매커니즘이다.

`<div id="createEmployee">` 안에는 입력 필드의 동적 목록이 삽입된 후 생성 단추가 입력되는 form이 있다. 이 버튼에는 `onClick={this.handleSubmit}` 이벤트 핸들러가 있다. 이것은 이벤트 핸들러를 등록하는 실제 방법이다.

React는 모든 DOM 요소에 이벤트 핸들러를 생성하지 않는다. 대신 더 효율적인 솔루션을 제공한다. 즉, 인프라를 관리할 필요가 없고 기능 코드를 작성하는데 집중할 수 있다.

### Handling user input
handleSubmit() 함수는 먼저 이벤트가 계층 구조 위로 bubbling?하는 것을 중지한다. 그리고 동일한 JSON Schema attribute 속성을 사용하여 `React.findDOMNode(this.refs[attribute])`를 사용하여 각 `<input>`을 찾는다.

그리고 모든 입력을 반복하여 newEmployee 객체를 작성한 후 새로운 employee를 onCreate()에 대한 콜백으로 호출한다. 이 함수는 App.onCreate의 위쪽에 있으며 React 컴포넌트에 다른 속성으로 제공된다.

```
	onCreate(newEmployee) {
		follow(client, root, ['employees']).then(employeeCollection => {
			return client({
				method : 'POST',
				path : employeeCollection.entity._links.self.href,
				entity : newEmployee,
				headers : {'Content-Type' : 'application/json'}
			});
		}).then(response => {
			return follow(client, root, [
				{rel : 'employees', params : {'size' : this.state.pageSize}}
			]);
		}).done(response => {
			if(typeof response.entity._links.last != 'undefined'){
				this.onNavigate(response.entity._links.last.href);
			} else {
				this.onNavigate(response.entity._links.self.href);
			}
		});
	}
```

다시 follow() 함수를 사용하여 POST 작업이 수행되는 employee resource으로 이동한다. 이 경우 매개변수를 적용할 필요가 없어서 문자열 기반의 rel 배열이 좋다. 이때 POST 호출이 리턴되고 then() 절이 POST 결과를 처리할 수 있다.

새 레코드는 맨 마지막에 추가된다. 새로운 employee 기록이 현재 페이지에 있지 않을 것으로 예상하는 것이 좋고 이를 처리하려면 동일 페이지 크기가 적용된 새로운 데이터를 가져와야한다. 이것은 done()에서 처리한다.

사용자가 새로 추가된 employee를 확인하게 하려면 hypermedia controls을 사용하여 마지막 항목을 탐색할 수 있다.

Promises([Link](https://promisesaplus.com/))기반 API를 처음사용하는가?
Promises는 비동기작업(asynchronous operations)을 시작한 다음 작업이 완료될 때 응답하는 기능을 등록하는 방법이다. Promises는 'Callback hell'을 피하기 위해 함께 연결되도록 설계했다.
```
when.promis(async_func_call())
	.then(function (results){
		/* async_func_call의 결과를 처리 */
	})
	.then(function (more_results){
		/* 이전 then() return 값 처리 */
	})
	.done(function (yet_more){
		/* 이전 then()을 처리하고 마무리 */
	});
```
[Promises의 더 자세한 설명](http://know.cujojs.com/tutorials/promises/consuming-promises)

Promises로 기억해야할 점은 then()함수가 다른 Promise든 상관없이 무언가를 반환해야한다. done() 함수는 아무것도 반환하지 않으며 그 뒤에 아무것도 연결하지 않는다. rest.js의 나머지 인스턴스인 client와 follow함수는 promises를 반환한다.

### Paging through data

**Creating new records** 섹션에서는 페이지 컨트롤을 사용하여 마지막 페이지로 이동했다. UI에 동적으로 적용하고 사용자가 원하는대로 탐색할 수 있게 사용 가능한 탐색 링크를 기반으로 컨트롤을 동적으로 조정하는 것이 좋다.

```
	onNavigate(navUri) {
		client({method:'GET', path:navUri}).done(employeeCollection => {
			this.setState({
				employees : employeeCollection.entity._embedded.employees,
				attributes : this.state.attributes,
				pageSize : this.state.pageSize,
				links : employeeCollection.entity._links
			});
		});
	}
```
onNavigate()는 App클래스 내에 정의된다. 그래서 상단 구성 요소에서 UI의 상태를 관리할 수 있다. onNavigate()를 `<EmployeeList />` React 구성 요소로 전달환 후 다음 핸들러는 일부 버튼을 클릭하여 처리하도록 코딩된다.

```
	handleNavFirst(e) {
		e.preventDefault();
		this.props.onNavigate(this.props.links.first.href);
	}
	
	handleNavPrev(e) {
		e.preventDefault();
		this.props.onNavigate(this.props.links.prev.href);
	}
	
	handleNavNext(e) {
		e.preventDefault();
		this.props.onNavigate(this.props.links.next.href);
	}
	
	handleNavLast(e) {
		e.preventDefault();
		this.props.onNavigate(this.props.links.last.href);
	}
```
위 코드는 EmployeeList 클래스 내부에 들어감.

각 함수들은 기본 이벤트를 가로채고 bubbling up?을 막는다. 다음 적절한 하이퍼 미디어링크가 있는 onNavigate() 함수를 호출한다.

```
	render() {
		var employees = this.props.employees.map(employee =>
			<Employee key={employee._links.self.href} employee={employee} onDelete={this.props.onDelete}/>
		);
		
		var navLinks = [];
		if("first" in this.props.links){
			navLinks.push(<button key="first" onClick={this.handleNavFirst}>&lt;&lt;</button>);
		}
		if("prev" in this.props.links){
			navLinks.push(<button key="prev" onClick={this.handleNavPrev}>&lt;&lt;</button>);
		}
		if("next" in this.props.links){
			navLinks.push(<button key="next" onClick={this.handleNavNext}>&lt;&lt;</button>);
		}
		if("last" in this.props.links){
			navLinks.push(<button key="last" onClick={this.handleNavLast}>&lt;&lt;</button>);
		}
		return (
				<div>
					<table>
						<input ref="pageSize" defaultValue={this.props.pageSize} onInput={this.handleInput} />
						<tbody>
							<tr>
								<th>First Name</th>
								<th>Last Name</th>
								<th>Description</th>
							</tr>
							{employees}
						</tbody>
					</table>
					<div>
						{navLinks}
					</div>
				</div>
		)
	}
```
EmployeeList 클래스의 render()함수는 다음과 같이 바뀐다.

앞서와 마찬가지로 `this.props.employees`를 `<Elements />` 구성 요소의 배열로 변형한다. 다음 HTML 버튼 배열인 `navLink` 배열을 구성한다.

React는 XML을 기반으로해서 <button> 요소 안에 "<"를 넣을 수 없다. 대신 인코딩된 버전을 이용해야 한다.

그리고 `{navLink}`가 HTML의 맨 아래 삽입된 것을 볼 수 있다.

### Deleting existing records

지우는 것은 더 쉽다. HAL-based record를 보유하고 자체 링크에 DELETE를 적용한다.

```
class Employee extends React.Component {
	
	constructor(props) {
		super(props);
		this.handleDelete = this.handleDelete.bind(this);
	}
	
	handleDelete() {
		this.props.onDelete(this.props.employee);
	}
	
	render() {
		return (
				<tr>
					<td>{this.props.employee.firstName}</td>
					<td>{this.props.employee.lastName}</td>
					<td>{this.props.employee.description}</td>
					<td>
						<button onClick={this.handleDelete}>Delete</button>
					</td>
				</tr>
		)
	}
	
}
```
테이블 tr의 마지막에 Delete 버튼을 추가한다. 클릭시, `this.handleDelete`를 호출하게 되고, `handleDelete()` 함수는 `this.props.employee` 레코드를 제공하면서 전달된 콜백을 호출할 수 있다.

최상위 컴포넌트의 상태를 한 곳에서 관리하는 것이 가장 쉽다는 것을 알 수 있다. 컴포넌트 세부정보 (`this.props.onDelete(this.propsEmployee)`)를 사용하여 콜백을 호출하면 컴포넌트 간의 행동을 매우 쉽게 조정할 수 있다.

`onDelete()` 함수를 `App.onDelete`의 맨 위로 추적하면 작동방법을 알 수 있다.

```
	onDelete(employee) {
		client({method:'DELETE', path:employee._link.self.href}).done(response => {
			this.loadFromServer(this.state.pageSize);
		});
	}
```

레코드를 삭제한 후에 적용되는 동작은 까다롭다. 동일한 페이지 크기를 적용하여 서버의 전체 데이터를 다시 로드하고 첫 페이지를 보여준다.

만약 마지막 페이지에서 마지막 레코드를 지운다면 첫번째 페이지로 이동될 것이다.

### Adjusting the page size
Hypermedia가 실제로 빛나는 방식을 보는 한 가지 방법은 페이지 크기를 업데이트 하는 것이다. Spring Data REST는 페이지 크기에 따라 탐색 링크를 유동적으로 업데이트한다.

`ElementsList.render`의 최상위에 다음 구성요소가 있다.<input ref="pageSize" defaultValue={this.props.pageSize} onInput={this.handleInput} />`

* `ref="pageSize"` : this.ref.pageSize를 통해 해당 요소를 쉽게 가져올 수 있다.
* `defaultValue` : state의 pageSize로 초기화한다.
* `onInput` : 아래와 같이 핸들러를 등록한다.

```
	handleInput(e) {
		e.preventDefault();
		var pageSize = ReactDOM.findDOMNode(this.refs.pageSize).value;
		if(/^[0-9]+$/.test(pageSize)) {
			this.props.updatePageSize(pageSize);
		} else {
			ReactDOM.findDOMNode(this.refs.pageSize).value = pageSize.substring(0, pageSize.length - 1);
		}
	}
```

이것은 이벤트가 bubbling up하는 것을 중지한다. 다음 `<input>`의 `ref` 속성을 사용하여 `React`의 `findDOMNode()` 도우미 함수를 통해 DOM 노드를 찾고 해당 값을 추출한다. 입력이 숫자인지 확인하고, 숫자이면 콜백함수를 호출하여 App React 컴포넌트에 새로운 페이지 크기를 보낸다. 숫자가 아닌경우 입력한 문자가 입력에서 제거된다.

### APP은 `updatePageSize()`를 얻을 때 무엇을 하는가?

```
	updatePageSize(pageSize) {
		if(pageSize !== this.state.pageSize) {
			this.loadFromServer(pageSize);
		}
	}
```

새로운 페이지 크기로 인해 모든 탐색 링크가 변경되므로 데이터를 다시 시작하고 처음부터 시작하는 것이 가장 좋다.