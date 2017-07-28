모든 주고받는 data는 다음의 공통된 포멧을 가진다

## Format

```json
{
    "id":"서비스 처리 id",
    "publisher-id":"객체 생성자 id",
    "from-server":"보내는 서버",
    "to-server":"받아야할 서버",
    "time":1458692752478,
    "state":"객체 상태",
    "object":"현재 객체 정보",
    "data"://각 Send API의 data
}
```

## Payload

|Field Name|Description|Type|
|:--|:--|:--|
|`id`|서비스 처리 id|String|
|`publisher-id`|객체 생성자의 id|String|
|`from-server`|보내는 서버|String|
|`to-server`|받아야 할 서버|String|
|`time`|보낸 시간|Number|
|`state`|현재 객체의 상태|String|
|`object`|`data`의 타입|String|
|`data`|[[각 send API에 따른 Data 값|API-JSON-Format-data]]|Object|