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

* `time`은 [Unix time](https://en.wikipedia.org/wiki/Unix_time)을 따른다.