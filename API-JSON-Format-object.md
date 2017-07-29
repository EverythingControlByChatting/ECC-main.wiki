모든 주고받는 data는 다음의 공통된 포멧을 가진다

## Format

```json
{
    "start-server":"시작 서버 타입",
    "publisher-id":"객체 생성자 id",
    "from-server":"보내는 서버",
    "to-server":"받아야할 서버",
    "time":1458692752478,
    "state":"처리 상태",
    "object":"현재 객체 정보",
    "data"://각 Send API의 data리
}
```

## Rule

### start-server

* 값(타입)

  |Type|Server|
  |:--|:--|
  |`main`|Main|
  |`chatting`|Chatting|
  |`office`|Office|
  |`calendar`|Calendar|
  |`iot`|IoT|

### publisher-id

  - 객체 생성 id는 서버끼리 주고 받는다
  - 값의 변경이 있더라도 목표한 작업이 끝날때 까지 최초의 id값을 계속 사용한다
  - 값 설정 방법  
    `"각 출발 서버 내의 id아이디 생성 규칙에 따른 id"`

### time

* [Unix time](https://en.wikipedia.org/wiki/Unix_time)을 따른다.
  > **ex)** 1458692752478

### state

* 값(타입)은 다음과 같다

  |Type|Description|
  |:--|:--|
  |`begining`|시작|
  |`processing`|작업중| 
  |`ending`|마무리|


### object

[[현재 객체 정보|API-JSON-Format-data]]
