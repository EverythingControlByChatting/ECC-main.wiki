ECC는 MSA(Microservice Architecture) 방식으로 개발하여 각 플랫폼당 하나의 서버를 두고 있습니다.



## Main

**전체 서버 & User 관리**

* 전체 서버를 관리하고 인증한다(모든 서버는 처음에 Main 서버에서 인증을 받아야 한다)
* 서버관리 대시보드 지원
* 유저 정보를 관리한다.  
* 전체 서버 정보를 가지고 있고 필요시 배포한다.  


[[Main Server 문서 참고|1.1-Main]]



## Chatting

**채팅으로 여러 플랫폼을 제어 가능한 UX 제공**


* 외부 플랫폼 컨트롤 기능
  - 캘린더
    + 일정(Event) 등록, 알람, 수정, 삭제 기능
    + 캘린더에 등록된 하루, 주말 일정(Evnet) 브리핑 기능
  - IoT
    + 에어컨 컨트롤 기능
* 업무 지시, 보고, 결제 기능
 업무 지시, 보고, 결제 기능


### 지원 가능 플랫폼

* Slack


[[Chatting Server 문서 참고|1.2-Chatting]]



## Calendar

**일정 관리**

* 일정(Evnet) 조회, 등록, 수정, 삭제 기능
* 일정(Evnet) 알람 기능


### 지원 가능 플랫폼

* Google Calendar


[[Calendar Server 문서 참고|1.3-Calendar]]



## IoT

**하드웨어적 장비 컨트롤**

* Air Conditioner


[[IoT Server 문서 참고|1.4-IoT]]



## Office

**사무 관련 기능 지원**

결제 및 확인을 컨트롤 한다.
업무 지시 기능을 지원한다.


[[Office Server 문서 참고|1.5-Office]]



## WebPage

**웹 페이지를 통한 컨트롤 및 각종 정보 제공**

각종 정보를 적절히 표시한다.
Web Page에서도 컨트롤 가능한 UI/UX 지원한다.