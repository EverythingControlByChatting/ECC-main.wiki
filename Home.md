<!--TOOD:
REST를 외쳤지만 기초 설계를 잘못하여 그렇게 만들지 못했다.
일단은 지금 상태에서 최대한 나은 방향으로 설계하고 차후 google api를 참고하여 REST 스럽게 API를 변경하고(특히 main server) git diff를 이용해 리펙토링 한다  -->

**ECC**(Everything Control by Chatting)는 누구나 쉽게 접근 가능하고 사용 가능한 채팅이라는 플랫폼을 이용해서 에어컨, 도어락, 입출입관리 등의 사물이나 G Suite, Github, Trello, MS Office 등의 프로그램을 제어하고 관리하는 **사무환경 관리 서비스**를 만드는 프로젝트 입니다. 

채팅을 관리하는 서버 외에 사물, 외부 프로그램을 관리하는 서버를 각각 두어 MSA(Micro Service Architecture)방식으로 개발하는 것을 지향하며 안전하고 쉬운 설치와 사용을 위해 Dokcer Image를 만들어 배포할 예정 입니다.

## Servers

[[servers 문서 참고|servers]]