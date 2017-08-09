**전체 서버 관리 & Route**

전체 서버를 관리한다.  
여러 서버에서 전달받는 데이터에 대한 로그를 남기고 다른 서버로 잘 전달해준다.

## Webhook 

Main 서버는 다음과 같은 Webhook을 가지고 있다.

* **URL** : (Main server url)/webhook
* **[HTTP Request Method](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)** : POST

### Common Format

#### Object Format

[[상세 Object Format|API-JSON-Format-object]]

#### Object

|Field Name|Description|Type|
|:--|:--|:--|
|`start-server`|[[시작 서버 타입|API-JSON-Format-object#start-server]]|String|
|`publisher-id`|[[객체 생성자의 id|API-JSON-Format-object#publisher-id]]|String|
|`from-server`|보내는 서버|String|
|`to-server`|받아야 할 서버|String|
|`time`|[[보낸 시간|API-JSON-Format-object#time]]|Number|
|`state`|[[현재 객체의 상태|API-JSON-Format-object#state]]|String|
|`object`|`data`의 타입|String|
|`data`|[[각 send API에 따른 Data 값|API-JSON-Format-data]]|Object|

* `to-server`를 참고하여 JSON 객체 그대로 `보내는 서버`로 전송한다.

### Response

[HTTP status code](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)에 따른다

> 일반적으로 수신 했을 경우 200 OK HTTP
