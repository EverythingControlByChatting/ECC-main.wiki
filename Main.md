**전체 서버 관리 & Route**

전체 서버를 관리한다.  
여러 서버에서 전달받는 데이터에 대한 로그를 남기고 다른 서버로 잘 전달해준다.

## API

### Webhooks

URL : (Main server url)/webhooks

#### Common Format

```json
{
    "object":"현재 객체 정보",
    "from-server":"보내는 서버",
    "to-server":"받아야할 서버",
    "time":1458692752478,
    "data":{
        //각 Send API의 data
    }
}
```

#### Payload

|Field Name|Description|Type|
|:--|:--|:--|
|`object`|`data`의 타입|String|
|`from-server`|보내는 서버|String|
|`to-server`|받아야 할 서버|String|
|`time`|보낸 시간|Number|
|`data`|각 send API에 따른 Data 값|Object|

### Send

