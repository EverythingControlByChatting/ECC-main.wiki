**전체 서버 관리 & Route**

전체 서버를 관리한다.  
여러 서버에서 전달받는 데이터에 대한 로그를 남기고 다른 서버로 잘 전달해준다.

## Webhook 

Main 서버는 다음과 같은 Webhook을 가지고 있다.

* **URL** : (Main server url)/webhook

### Common Format

[[Object Format|API-JSON-Format-object]]

#### Object

|Field Name|Description|Type|
|:--|:--|:--|
|`start-server`|시작 서버 타입|String|
|`publisher-id`|객체 생성자의 id|String|
|`from-server`|보내는 서버|String|
|`to-server`|받아야 할 서버|String|
|`time`|보낸 시간|Number|
|`state`|현재 객체의 상태|String|
|`object`|`data`의 타입|String|
|`data`|[[각 send API에 따른 Data 값|API-JSON-Format-data]]|Object|

* `to-server`를 참고하여 `state`수정 한 객체 그대로 보내는 서버로 전송한다.

### `to-server` == "main"






### Response

수신 했을 경우 200 OK HTTP

## Send API

Main서버는 다음과 같은 API를 보낸다