다른 사용자에 의하여 업데이트된 데이터를 바로 로드할 방법은 없다.

### PUT하거나 PUT하지 않으려면 질문이 필요하다.

리소스를 가져올 때 다른 사람이 리소스를 업데이트하면 리소스가 오래 걸릴 수 있는 위험이 있다. 이를 처리하기 위해 Spring Data REST는 리소스의 버전 관리와 ETag라는 두 가지 기술을 통합한다.

백엔드에서 리소스를 버전 관리하고 프론트엔드에서 ETags를 사용하여 조건 변경을 조건부로 수행할 수 있다. 즉, 자원이 변경되었는지 여부를 감지하고 PUT(또는 PATCH)이 다른 사람의 업데이트를 밟지 못 하게 할 수 있다.

### Versioning REST resources

버전 관리를 지원하기 위해서 유형의 보호가 필요한 도메인 개체의 버전 특성을 정의하라.
```
@Data
@NoArgsConstructor
@Entity
public class Employee {

	private @Id @GeneratedValue Long id;
	private String firstName;
	private String lastName;
	private String description;
	
	private @Version @JsonIgnore Long version;
	
	public Employee(String firstName, String lastName, String description){
		this.firstName = firstName;
		this.lastName = lastName;
		this.description = description;
	}
	
}
```

* 버전 필드는 javax.persistence.Version으로 애노테이션이 추가된다. 행이 삽입되고 갱신 될 때마다 자동으로 저장하고 갱신된다.

collection(수집) resource가 아닌 invidual(개별) resource를 가져올 때 Spring Data REST는 이 필드 값과 함께 자동으로 ETag 응답 해더를 추가한다.

### Fetching individual resources and their headers

이 전에는 컬렉션 리소스를 사용하여 데이터를 수집하고 UI의 HTML 테이블을 채웠다. Spring Data REST를 사용하면 _embedded 데이터 세트가 데이터의 미리보기로 간주된다. 데이터를 볼 때 유용하지만 ETags와 같은 헤더를 얻으려면 각 리소스를 개별적으로 가져와야한다.

이전에는 loadFromServer가 컬렉션을 가져온 다음 URI를 사용하여 개별 리소스를 검색하도록 업데이트되었다.

```
	loadFromServer(pageSize){
		follow(client, root, [
			{rel : 'employees', params : {size : pageSize}}
		]).then(employeeCollection => {
			return client({
				method : 'GET',
				path : employeeCollection.entity._links.profile.href,
				headers : {'Accept' : 'application/schema+json'}
			}).then(schema => {
				this.schema = schema.entity;
				this.links = employeeCollection.entity._links;
				this.curPage = employeeCollection.entity.page.number + 1
				return employeeCollection;
			});
		}).then(employeeCollection => {
			return employeeCollection.entity._embedded.employees.map(employee => 
				client({
					method : 'GET',
					path : employee._links.self.href
				})
			);
		}).then(employeePromises => {
			return when.all(employeePromises);
		}).done(employees => {
			this.setState({
				employees : employees,
				attributes : Object.keys(this.schema.properties),
				pageSize : pageSize,
				links : this._links,
				curPage : this.curPage
			});
		});
	}
```
1. `follow()` : employees 콜렉션 자원으로 이동
2. `then(employeeCollection => ... )` : JSON 스키마 데이터를 가져오기위한 호출을 작성 `<App />` 구성 요소에 메타 데이터 및 탐색 링크를 저장하기 위한 하위 절이 있다.
3. 이 내장된 약속은 employeeCollection을 리턴한다. 이렇게하면 콜렉션을 다음 호출로 전달할 수 있으며 그 과정에서 메타 데이터를 가져올 수 있다. 
두번째 `(employeeCollection => ... )` : 직원 컬렉션을 각 개별 리소스를 가져오는 GET 약속 배열로 변환한다. 이것이 각 employee에 대해 ETag 헤더를 가져오는 데 필요한 것이다.
4. `then(employeePromises => ... )` : GET promises의 배열을 갖고 모든 GET promises이 해결될 때 `when.all()`을 사용하여 single
 promise를 병합한다.
5. `loadFromServer()` : 이 데이터 병합을 사용하여 UI 상태가 업데이트 된 `done(employees => ... )`으로 마무리한다.

이 체인은 다른 장소에서도 구현된다. 다른 페이지로 이동하는데 사용되는 `onNavigate()`가 개별  리소스를 가져오도록 업데이트 되었다. 

### Updating existing resources

이 섹션에서는 UpdateDialogReact 구성요소를 추가하여 기존 employee를 편집한다.

```
class UpdateDialog extends React.Component {
	
	constructor(props) {
		super(props);
		this.handleSubmit = this.handleSubmit.bind(this);
	}
	
	handleSubmit(e) {
		e.preventDefault();
		var updateEmployee = {};
		this.props.attributes.forEach(attribute => {
			updatedEmployee[attribute] = ReactDOM.findDOMNode(this.refs[attribute]).value.trim();
		});
		this.props.onUpdate(this.props.employee, updatedEmployee);
		window.location = "#";
	}
	
	render() {
		var inputs = this.props.attributes.map(attribute =>
				<p key={this.employee.entity[attribute]}>
					<input type="text"placeholder={attribute}
						defaultValue={this.props.employee.entity[attribute]}
						ref={attribute} className="field" />
				</p>
		)
		
		var dialogId = "updateEmployee-" + this.props.employee.entity._links.self.href;
		
		return (
				<div key={this.props.employee.entity._links.self.href}>
					<a href={"#" + dialogId}>Update</a>
					<div id={dialogId} className="modalDialog">
						<div>
							<a href="#" title="Close" className="close">X</a>
							<h2>Update an employee</h2>
							<form>
								{inputs}
								<button onClick={this.handleSubmit}>Update</button>
							</form>
						</div>
					</div>
				</div>
		);
	}
	
}
```

새 컴포넌트는 `handleSubmit()` 함수와 `render()` 함수가 있으며 <CreateDialog /> 구성요소와 유사하다.

### Rendering

