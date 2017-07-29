각 API의 Object는 비슷하지만 다른 Object Type을 가지고 있다

## Switch

on/off등 상태 변환 명령을 위한 객체

`"object":"switch"`

```json
{
    "target":"컨트롤 하기 원하는 목표",
    "state":"변경하길 원하는 상태"
}
```

* `target`과 `state`는 목표로 하는 플랫폼 정보를 참고할 것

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
            "object":"data 객체 정보",
            "data"://각 Send API의 data
        }
    ],
    "level":"요청 레벨",
    "state":"요청 상태"
}
```

* `action`은 Array로 되어있고 결제 승인 후의 [[행동|API-JSON-Format-data]]의 순서를 의미한다.
* `level`은 결재 승인권자의 레벨을 의미한다(자세한 내용 [[Office|Office]])
* `state`는 현재 요청의 상태를 의미한다 (자세한 내용 [[Office|Office]])

## Calendar

Calendar에 데이터를 CRUD 때 사용하는 객체

`"object":"calendar"`

### Create

```json
{
    "calendar":"목표 캘린더 id",
    "title":"캘린더 이벤트 제목",
    "start-date":"시작 시간",
    "end-date":"끝 시간",
    "allday":true,
    "description":"캘린더 이벤트 상세한 내용",
}
```

### Read

```json
[
    {
        "id":"캘린터 이벤트 id",
        //Create와 동일
    }
]
```

### Update

```json
//Read의 Array안 Object와 동일
```

### Delete

```json
{
    "id":"삭제할 캘린더 이벤트 id"
}
```

* `start-date`, `end-date`의 시간은 [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) 표준에 따른다.
  > **ex)** 2017-07-28T14:07:48+09:00

* `allday`는 종일 여부 정보 이다  
  **boolean** 값이고 **true**로 설정할 경우 `start-date`와 `end-date`값은 무시한다

## Message

직접 상태 및 message를 보내기 위한 객체

`"object":"message"`

```json
{
    "state":"",
    "publisher":"",
    "subscriber":"",
}
```