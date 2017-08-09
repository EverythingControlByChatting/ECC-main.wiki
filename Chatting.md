**채팅으로 제어 가능한 UX 제공**

채팅 기능으로 여러 플랫폼들을 제어한다.

## 기능



## Webhook

Chatting 서버는 다음과 같은 Webhook을 가지고 있다.

* **URL** : (Chatting server url)/webhook
* **[HTTP Request Method](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)** : POST

### Message

메시지를 보여준다

#### Object Format

[[상세 Message Object Format|API-JSON-Format-data#Message]]

#### Object

|Field Name|Description|Type|
|:--|:--|:--|
|`state`|원하는 메시지 상태|String|
|`publisher`|발행자|String|
|`subsciber`|수신신을 원한는 대상|String|

* `state`의 값(타입)

  |Type|Description|
  |:--|:--|
  |`normal`|일반 메시지|

* `publisher`, `subscriber`는 특정 유저 또는 집단이 될 수 있다

### Approval




## Send API

Chatting 서버는 다음의 API를 main 서버에 send한다

* **Send URL** : (Main server url)/webhook

### Switch

### Approval

### Calendar
