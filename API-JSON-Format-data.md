각 API의 object는 기능마다 비슷하지만 다른 Object Type을 가지고 있다

## Switch

on/off등 상태 변환 명령을 위한 객체

`"object":"switch"`

```json
{
    "target":"컨트롤 하기 원하는 목표",
    "state":"변경하길 원하는 상태"
}
```

## Approval

결재, 승인을 위한 객체

`"object":"approval"`

```json
{
    "message":{
        "title":"요청 및 결과 제목",
        "message":"상세한 내용"
    },
    "action":[
            {
            "object":"",
            "data":{
                //각 Send API의 data
            }
        }
    ],
    "state":""
}
```

## Calendar

Calendar에 데이터를 CRUD 때 사용하는 객체

`"object":"calendar"`

### Create

```json
{
    "title":"",
    "start-date":"",
    "end-date":"",
    "allday":true,
    "description":"",
}
```

### Read

```json
[
    {
        "id":"캘린터 id",
        //create와 동일
    }
]
```

### Update

```json
//read와 동일
```

### Delete

```json
{
    "id":""
}
```

## Result

서버 내 처리 결과에 대한 객체

```json

```