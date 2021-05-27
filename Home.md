# FESTA!
&nbsp;&nbsp;&nbsp; 사용자가 설정한 지역주변의 행사나 이벤트를 추천해주는 어플입니다.   
&nbsp;&nbsp;&nbsp; **REST API**형 서버로 대용량 트래픽에도 견고한 애플리케이션을 만드는데
목적을 두고 개발 중입니다.

<br>

## View

### ProtoType

백엔드 로직에 집중하기 위해 화면은 프로토타입으로 디자인했습니다.

- **Kakao Oven** 을 이용한 프로토타입 : [화면 디자인 바로가기](https://ovenapp.io/view/TbzPHsN5Vo0pmflAnMaamPW0nklduTSo/ 'Kakao Oven')

- 화면설계 이미지 : [WIKI 화면설계](https://github.com/f-lab-edu/event-recommender-festa/wiki/%ED%99%94%EB%A9%B4%EC%84%A4%EA%B3%84)

<br>

## Usecase
&nbsp;&nbsp;&nbsp; [usecase 바로가기](https://github.com/f-lab-edu/event-recommender-festa/wiki/Usecase)

<br>

## DB ERD
&nbsp;&nbsp;&nbsp; [DB ERD 바로가기](https://github.com/f-lab-edu/event-recommender-festa/wiki/DB-ERD-%EA%B5%AC%EC%A1%B0)

<br>

## PR 규칙

- 신규개발 건은 `develop` 을 base로 `feature/#이슈번호` 의 브랜치명으로 생성 후 작업합니다.
- 현재 개발 진행 중이라면 `In Progress` 라벨을 달고, 코드리뷰가 필요한 경우 `Asking for Review` 라벨을 답니다. 리뷰 후 리팩토링이 필요하다면 추가로 `refactoring` 라벨을 달아 진행합니다.
- 모든 PR은 반드시 지정한 리뷰어에게 코드리뷰를 받아야만 합니다. 
- 리뷰어 중 1명 이상의 `Approve` 를 받아야 `Merge pull request` 를 할 수 있습니다.
- `commit` 을 할 때마다 Jenkins CI가 자동으로 실행되며 단위테스트, 통합테스트에 모두 통과되어야 Merge pull request가 가능합니다.

<br>

## 상세 API 스펙 바로가기

- [MemberAPI](https://github.com/f-lab-edu/event-recommender-festa/wiki/Detail:-01.MemberAPI) : 회원관리, 로그인에 관한 API     
- [EventAPI](https://github.com/f-lab-edu/event-recommender-festa/wiki/Detail:-02.EventAPI): 이벤트 관리에 관한 API

<br>

## 이슈해결 Posting

프로젝트를 진행하면서 부딪힌 이슈와 그에 따른 문제해결방식을 정리한 테크블로그 입니다. 

- [이슈해결을 정리한 테크블로그 Posts by 이지은(Jane)](https://github.com/f-lab-edu/event-recommender-festa/wiki/%EC%9D%B4%EC%8A%88%ED%95%B4%EA%B2%B0-%EB%B8%94%EB%A1%9C%EA%B7%B8-Posts-by-%EC%9D%B4%EC%A7%80%EC%9D%80(Jane))
- [이슈해결을 정리한 테크블로그 Posts by 최윤정(Yo0oN)](https://github.com/f-lab-edu/event-recommender-festa/wiki/%EC%9D%B4%EC%8A%88%ED%95%B4%EA%B2%B0-%EB%B8%94%EB%A1%9C%EA%B7%B8-Posts-by-%EC%B5%9C%EC%9C%A4%EC%A0%95(Yo0oN))

<br>

## Jenkins 주소    
Jane096's Jenkins : <http://34.64.107.105:8081/>    
Yo0oN's Jenkins : <http://34.64.123.150:8082/>



<br>