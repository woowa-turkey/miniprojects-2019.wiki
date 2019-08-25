## Localstroage
- 특징
    - 직접 지우지 않으면 만료기간이 없음
    - 도메인마다 별도로 로컬스토리지 생성
- 장점

    분리된 js 코드에서 로그인 유저정보를 사용하기 용이하다.

- 단점

    view 에서 랜더링할 때 js에서 dom 찾아서 값을 변경해줘야한다.

    String 만 저장 가능해서 id, name ,email을 별도로 저장해줘야 한다.

    localstorage 값 변경만으로 로그인 정보 수정이 가능하다. -> 중간에 값이 바뀌면 다시 로그인할때까지 서버 세션의 로그인 정보를 모른다.

### SessionStorage (참고)
- 특징
    - 세션이 끝나면 종료
    - 브라우저 종료시 세션종료
    - 브라우저가 다르면 서로 다른 영역
    - 도메인마다 별도로 세션스토리지 생성

### LocalStorage 사용 예시
``` javascript
//login
//login 성공시 UserSession 객체를 넘겨줌
let res = $.ajax({
    url:"/login",
    type:"POST",
    async: false,
    data: form_data,
    headers: header
})

if (res.status == 200) {
    localStorage.loginUserId = res.responseJSON.id
    localStorage.loginUserName = res.responseJSON.name
		localStorage.loginUserEmail = res.responseJSON.email
		alert('로그인되었습니다.')
		window.location.href="/"
} else if (res.status == 400) {
    alert(res.responseJSON.message)
}


// view(html) 적용 예시
<div class="user-info mrg-left-5">
   <span class="name pdd-right-5 text-white text-bold" id="current-user-name">현재 로그인된 사용자 이름 위치</span>
</div>

const currentUserName = document.getElementById("current-user-name")
currentUserName.innerHTML = localStorage.loginUserName


//logout
$.ajax({
    url:"/logout",
    type:"POST",
    async:false,
    dataType:'text',
    error:function(request,status,error){
    	alert('로그인 상태가 아닙니다.')
    },
    success:function(data){
        localStorage.removeItem('loginUserId');
        localStorage.removeItem('loginUserName');
        localStorage.removeItem('loginUserEmail');
    	alert('로그아웃 되었습니다.')
    }
})
````

## Model에 Session 정보 담아서 뷰에 랜더링하기
- 장점 

   view(html)에 바로 랜더링 가능하다

- 단점 

   외부 js 파일에 model정보를 바로 랜더링하는 것은 불가능하기 때문에 js에 적용이 불편하다.

   html 하단에서 랜더링해서 변수로 선언한 후에 순서를 맞춰 사용해야 한다. 

### Model 사용 예시(직접 해보진 않음)
``` java
@GetMapping
public String index(Map<String, Object> model) {
    model.put("loginUser", UserSession)
    return index;
}
```
```javascript
...
<div class="user-info mrg-left-5">
   <span class="name pdd-right-5 text-white text-bold" th:text="${session.loginUser.name}"></span>
</div>

...
<script th:inline="javascript">
    var loginUserId = [[${session.loginUser.id}]];
    var loginUserName = [[${session.loginUser.name}]];
		var loginUserEmail = [[${session.loginUser.email}]];
</script>
<script src="/js/script.js"></script>
...
```

### 결론 : js에서 사용할 일이 많은 정보는 localstorage를 활용, 단순히 view에 rendering하는 용도로만 사용할거라면 Model에 정보를 담아 넘겨주는 식으로 활용


- 참고 : [LocalStorage](https://javascript.info/localstorage)