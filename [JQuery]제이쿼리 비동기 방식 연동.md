## Ajax
- Ajax(Asynchronous JavaScript and XML), 비동기 방식의 JavaScript와 XML
  - 동기 방식 : 서버에 신호를 보냈을 때 응답이 돌아와야 다음 동작을 수행
  - 비동기 방식 : 신호를 보냈을 때 응답 상태와 상관 없이 다음 동작을 수행
- Ajax를 이용하는 주목적은 화면 전환 없이 클라이언트(방문자)측과 서버(서비스제공)측 간의 XML, JSON(JavaScript Object Notation), 텍스트, HTML 등의 정보를 교환하기 위해
- Ajax를 이용하면 방문객이 보는 컴퓨터에서 서버(Server)에 자료를 요청할 때 화면 전환 없이 요청한 자료를 전송받을 수 있다. 또한 자료를 요청한 뒤에 기다릴 필요없이 다른 작업을 할 수 있다.

## Ajax 관련 메서드들
- load()
  - $(요소선택).load(url, data, 콜백함수)
  - 사용자가 지정한 URL 주소에 데이터를 전송하고 외부 콘텐츠를 가져올 때 사용
- #### $.ajax()
```JavaScript
$.ajax({
    url: "전송페이지"(액션페이지),
    type: "전송방식"(get, post 방식),
    data: "전송할 데이터",
    dataType: "요청한 데이터 타입" ("html", "xml", "json", "text", "jsonp"),
    success: function(result) {
        전송 성공하면 실행할 실행문들
    }
});
```
-
  - 지정한 URL 경로에 파일의 데이터를 전송하고 입력한 URL 경로 파일로부터 요청한 데이터를 불러옴
  - 데이터를 서버에 HTTP POST, GET 방식으로 전송이 가능하며, HTML, XML, JSON, 텍스트 유형에 데이터를 요청할 수 있는 통합적인 메서드($.post(), $.get(), $.getJSON() 메서드의 기능을 하나로 합쳐 놓은 것)
  - 옵션 종류
    - async
      - 통신을 동기 또는 비동기 방식으로 설정하는 옵션. 기본값으로는 비동기 통신 방식인 true로 설정되어 있음
    - beforeSend
      - 요청하기 전에 함수를 실행하는 이벤트 핸들러
    - cache
      - 요청한 페이지를 인터넷에 캐시(저장)할지 여부를 설정. 기본값은 true
    - complete
      - Ajax가 완료되었을 때 함수를 실행하는 이벤트 핸들러
    - contentType
      - 서버로 전송시킬 데이터의 content-type을 설정. 기본값은 application/x-www-form=urlencoded
    - data
      - 서버로 전송할 데이터를 지정
    - dataType
      - 서버에서 요청 받아올 데이터의 형식을 지정. 생략하면 요청한 자료에 맞게 자동으로 형식이 설정됨
    - error
      - 통신에 문제가 발생했을 때 함수를 실행
    - success
      - Ajax로 통신이 정상적으로 이뤄지면 함수를 발생
    - timeout
      - 통신시간을 제한. 단위는 밀리 초
    - type
      - 데이터를 전송할 때 방식(get/post)을 설정
    - url
      - 데이터를 전송할 페이지를 설정. 기본값은 현재 페이지
    - username
      - HTTP 액세스를 할 때 인증이 필요한 경우 사용자 이름을 지정
- $.post()
  - 데이터를 서버에 HTTP POST 방식으로 전송한 후 서버 측의 응답을 받을 때 사용
- $.get()
  - HTTP GET 방식으로 전송 -> 서버 측에 응답요청 받을 때 사용
- $.getJSON()
  - HTTP GET 방식으로 전송 -> 서버 측 응답을 JSON 형식으로 받음
- $.getScript()
  - Ajax를 이용하여 외부 자바스크립트를 불러옴
- .ajaxStop(function() { ... });
  - 비동기 방식으로 서버에 응답 요청이 완료되었을 때 함수에 실행문이 수행됨
- .ajaxSuccess(function() {...});
  - ajax 요청이 성공적으로 완료되면 함수에 실행문을 수행함
- serialize()
  - 방문자가 입력 요소에 값을 입력하고 전송하였을 때, 데이터 전송 방식인 쿼리 스트링 형식의 데이터로 변환하여 액션 페이지에 전송
- serialArray()
  - 방문자가 입력 요소에 값을 입력하고 전송하였을 때, 전송 방식인 'key1:value1, key2:value2...' JSON 데이터로 변환하여 액션 페이지에 전송
- ajaxComplete(function() {...})
  - Ajax 통신이 완료되면 함수에 실행문을 실행함

<br/>
<br/>

> <strong>XML(Entensible Markup Language)</strong> : 확장성 마크업 언어, 사용자가 태그명을 임의로 작성할 수 있음
```JavaScript
$.ajax({
    url:"rank.xml",
    dataType:"xml",
    success: function(result) {
        if($(result).find("rank").length>0) {
            $(result).find("rank").each(function() {
                var name = $(this).find("k").text();
                var result = "<li>"+name+"</li>"
                $("#wrap ol").append(result);
            }
        }
    }
});
```
<br/>

> <strong>JSON(JavaScript Object Notation)</strong> : 자바스크립트 객체 표기법, key와 value 값이 쌍으로 구성된 형태의 객체 표기법. XML과 마찬가지로 클라이언트(Client)와 서버(Server) 사이에 정보를 교환하기 위한 목적으로 사용됨
```JavaScript
$.ajax({
    url:"rank.json",
    dataType:"json",
    success: function(result) {
        $.each(result.rank, function(i, d) {
            $("#wrap ol").append("<li>"+d["k"]+"</li>");
        })
    }
});
```
<br/>

> <strong>RSS(Really Simple Syndication)</strong> : 초간편 배급(배포). 자주 업데이트 되는 뉴스나 신문기사 내용을 사용자에게 쉽게 배포하기 위해 만들어진 XML 기반의 배급 포맷
