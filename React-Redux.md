## 모듈구분

### actions
state의 변경이 일어나는 이벤트에 대한 작업들을 정의한다.<br>
보통 서버에 대한 요청처리가 대부분이다.<br>
처리 후 reducer를 호출하여 state(data or ui)를 변경한다.<br>

### component
UI(웹페이지)를 구성하는 객체단위이다.<br>
렌더링영역이며 state가 변경되면 화면이 갱신된다.<br>
보통 재사용이 필요할 경우 정의한다.

### containers
component를 조합하여 화면을 구성하는 역할을 한다.<br>
화면 뿐만 아니라 각 컴포넌트들의 이벤트나 속성 값들을 정의하여 전달하기도한다.

### reducers
data 또는 ui state를 변경한다.<br>
컨테이너와 연결되어 있으며 state 변경 시 각 컨테이너들에 적용하여 준다.


## 작업의 흐름
예)<br> 
로그인 페이지 이동 (login _container_)-><br>
헤더의 로그인 버튼 표시 (header _component_)-><br>
로그인 클릭 이벤트 처리 (login _action_)-><br>
로그인 데이터 처리 (login _reducer_)-><br>
헤더의 로그인 버튼 비표시 (header component의 state으로 인한 render)<br>