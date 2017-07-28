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
        "description":"상세한 내용"
    },
    "action":[
            {
            "object":"현재 객체 정보",
            "data":{
                //각 Send API의 data
            }
        }
    ],
    "state":"요청 상태"
}
```

## Calendar

Calendar에 데이터를 CRUD 때 사용하는 객체

`"object":"calendar"`

### Create

```json
{
    "title":"캘린터 제목",
    "start-date":"시작 시간",
    "end-date":"끝 시간",
    "allday":true,
    "description":"캘린더 상세한 내용",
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
    "id":"삭제할 캘린더 id"
}
```
