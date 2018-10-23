## 문서 객체 모델(DOM, Document Object Model)
- HTML 문서의 구조
- HTML 태그는 각각의 기능(Method)과 속성(Properties)을 갖고 있는 문서 객체
- 문서 객체 모델(DOM)을 배우는 주된 목적은 자바스크립트를 사용하여 문서 객체를 선택하고 속성 또는 스타일(CSS)을 적용하기 위해서

<br/>

## 선택자
- HTML 내에서 작성된 스타일은 '정적', 자바스크립트 내에서 작성한 스타일은 '동적'
- 직접 선택자
	- 원거리에 있는 요소를 선택할 때 사용
	- 하나만 선택
		- document.getElementById("아이디명");
		- document.getElementByClassName("클래스명");
	- 여러개 선택
		- document.getElementsByClassName("클래스명");
		- document.getElementsByTagName("요소(태그)명");
	- 선택자 API를 이용
		- document.querySelector("#id");
		- document.querySelectorAll("#id");
	- document.formName.inputName;
		- 폼 요소에 name 속성을 이용해 요소를 선택
- 인접 관계 선택자
	- 직접 선택자를 사용해 선택한 요소를 기준해서 근접해 있는 요소를 선택할 때 사용

<br/>
<br/>

### 선택자 적용 위치와 방법
- <body> 태그 영역에 문단 태그 작성을 마친 후 마지막 부분에 작성
- window.onload = function() {...} 를 이용하여 선택문을 작성

<br/>

### 직접 선택자를 사용한 문서 객체 CSS 적용법
- 기본형] document.직접선택자(선택메서드).style.속성 = 값;
- 스타일 속성을 작성할 때 [-]를 사용하지 않고 대문자로 대체

<br/>

### 요소의 속성값 변경, 생성 및 불러오는 방법
- 문서 객체의 속성 메서드
	- 요소선택.속성명 : 요소의 지정한 속성값을 불러옴
	- 요소선택.속성명 = "새값" : 요소의 지정한 속성값을 새 값으로 변경 또는 생성
	- 요소선택.getAttribute("속성") : 요소의 지정한 속성값을 불러옴
	- 요소선택.setAttribute("속성", "새값") : 요소의 지정한 속성 값을 새 값으로 변경 또는 생성
- 문서 객체의 하위 요소(innerHTML) 속성
	- 요소선택.innerHTML; : 선택한 요소의 모든 하위 요소를 문자 데이터로 반환
	- 요소선택.innerHTML=새요소; : 선택한 요소의 전체 하위 요소를 새 요소로 변경 또는 새롭게 생성

<br/>

### 문서 객체 이벤트 핸들러 적용하기
- 방문자가 사이트에서 행하는 모든 행위를 '이벤트'라 부르고, 이런 행위를 취했을 때 자바스크립트 코드가 실행되는 것을 '이벤트 핸들러' 라고 함
- 이벤트 종류
	- onclick : 선택한 요소를 마우스로 클릭했을 때 이벤트가 발생
	- onmouseover : 선택한 요소에 마우스를 올렸을 때 이벤트가 발생
	- onmouseout : 선택한 요소에 마우스가 벗어났을 때 이벤트가 발생
	- submit : 선택한 폼에 전송이 일어났을 때 이벤트가 발생
- 기본형
	- 요소선택.이벤트종류 = function() { ... };

<br/>

### 폼 요소 선택자
- 입력 요소 선택자
	- document.getElementById("아이디명")
	- document.폼이름.입력요소이름 : 폼 요소를 이름으로 선택할 때 사용
- select option 선택자
	- doucment.폼이름.입력요소이름.options[index] : select에 option을 선택할 때 사용
	- var i = document.폼이름.입력요소이름.selectedIndex / document.폼이름.입력요소이름.options[i];
		- select에 선택된 option을 선택할 때 사용
- <label for="아이디">텍스트</label> 은 input 태그의 id 값과 일치시켜야 한다.
- 폼 요소 속성 종류
	- value : 입력 요소의 value 속성을 변경하거나, 값을 가져옵니다.
	- disabled : 입력 요소의 disabled 속성을 변경하거나, 현재 상태의 값을 가져옵니다.
	- defaultValue : 입력 요소 초기에 입력된 value의 값을 가져옵니다.
	- (선택박스)selected
		- [select] 태그에 [option] 선택된 상태의 값을 가져옵니다. 선택한 <option> 태그가 선택되어 있을 경우에는 true를 반환하고, 이와 반대로 선택되어 있지 않을 경우에는 false를 반환합니다.
	- (체크박스, 라디오버튼)checked
		- 체크 상태 값을 반환하거나 또는 체크 여부를 제어할 수 있습니다. 체크가 되어있으면 true를 반환하고, 해지되어 있을 경우에는 false를 반환
