**전체 서버 & User 관리**

전체 서버를 관리하고 인증한다.
서버관리 대시보드 지원.
전체 서버 정보를 가지고 있고 필요시 배포한다.
유저 정보를 관리한다.

## Register Server(First Authorization)

<p style="color:red;font-weight: bold;">모든 서버는 처음에 Main 서버에서 인증을 받아야 한다</p>

### 인증 절차

1. 서버 등록페이지에서 등록할 URL, Token 값 입력한다
2. **GET**으로 해당 URL에 `token`, `timestamp`, `id`, `name` 값이 있는 JSON을 전달한다
3. **GET**의 결과가 전달한 `timestamp`의 값과 같으면 해당 서버를 DB에 등록한다
4. DB에 등록되어 있는 모든 서버에 [[서버 리스트를 전송|#Push-Notification(Send)]]한다

## Webhook(Receive

Main server는 아래의 요청을 받고 처리할 수 있다.

별도로 명시하지 않는 한 아래의 URL은 `http://MainServerURL/SendServerId`에 상대적인 URL이다.

### Server Id

어떤 역할을 하는 서버인지에 대한 정보를 준다

#### HTTP request

<pre><strong>GET</strong> /server/<code>serverId</code></pre>

##### Parameters



#### Request body

#### Response

```json

```

|**GET** /user/`userId`|User에 대한 정보를 준다|


## Push Notification(Send)

Main server는 아래의 상황에 데이터를 준다.

