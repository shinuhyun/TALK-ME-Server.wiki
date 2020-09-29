
### 스탠드업 미팅 

<details>
<summary> Week1 Stand up Meeting 2020.08.11</summary>

- date : 2020.08.12
- participants : 박재영, 신우현, 조수현, 정인호 
- sprint : sprint1
- total consumed time : 10 m
- yesterday todos : 팀장 선정, 서비스 기획, 포지션 분배, 기능 리스트업, 페이지 나누기, 팀 룰 
- today todos : 와이어프레임(client), 기능 플로우, 스키마 작성/api(server) , 테스크 카드 설정
- issue : 1. node 버전 환경 맞추기 

</details>

<details>
<summary> Week1 Stand up Meeting 2020.08.12</summary>

- date : 2020.08.12
- participants : 박재영, 신우현, 조수현, 정인호 
- sprint : sprint2
- total consumed time : 30 m
- yesterday todos : 와이어프레임(client), 기능 플로우, 스키마 작성/api(server) , 테스크 카드 설정
- today todos :  퀵미팅 진행, 
                 1. backend :  개발환경 셋팅(express,sequelize,crypto), AWS 배포, schema 설정 
                 2. frontend : 개발환경 셋팅(react설치..), 메인페이지(홈페이지 전체)를 정적웹으로 구현  

</details>

<details>
<summary> Week1 Stand up Meeting 2020.08.13</summary>

- date : 2020.08.13
- participants : 박재영, 신우현, 조수현, 정인호 
- sprint : sprint2
- total consumed time : 16 min
- yesterday todos : 
         0. 퀵오프 미팅 완료 
         1. server : 개발환경셋팅, AWS 서버(EC2), DB(RDS) 배포, Model schema 생성 
         2. client : 개발환경셋팅, main 페이지 기능 구현, 도입 화면 구현
- today todos : 
         1. server : RDS에 Model 반영, Model association (같이) , Room post API, Question get API
         2. client : 질문목록작성 기능 구현, 채팅화면 기능 구현
- issue : 채팅방, 질문목록작성을 최우선적으로 진행  

</details>

<details>
<summary> Week1 Stand up Meeting 2020.08.14</summary>

- date : 2020.08.14
- participants : 박재영, 신우현, 조수현, 정인호 
- sprint : sprint2
- total consumed time : 34 m 
- yesterday todos : 
         1. server : sequelize 모델에 association 반영이 안되는 오류 문제 해결, Post Room API, Get Questions API 작성 완료, AWS 테스트 완료  
         2. client : 질문목록작성화면 완료, 채팅화면 완료, 채팅리스트화면 완료, 패스워드 찾기 화면 완료  
- today todos : 
         0. 서버와 클라이언트 연결해서 테스트 진행 (Post Room API, Get Questions API)
         1. server : Edit Room , Delete Room , Get Rooms API 구현 
         2. client : login화면, 회원가입화면, 질문목록수정 화면, 머지 충돌 해결
- issue : 
         1. Get rooms API 수정 : response의 body에 question count 값 추가 
         2. Question API 수정 : response의 body에 roomId, room title 추가 
         3. 채팅화면에서 API 호출하여 질문목록을 받도록 구현  
</details>

### 코드 리뷰 

<details>
<summary> Week1 Stand up Meeting 2020.08.13</summary>

- date : 2020.08.13
- participants : 박재영, 신우현, 조수현, 정인호 
- sprint : sprint2
- total consumed time : 1 h
- client : 
    - answer과 question을 pair로 묶는 전략 좋았음
    - Object.create를 쓸 필요성에 대한 논의
    - question 삭제에서 삼선으로 변경 방법 ? mouseleave event 사용!
- server : 
    - room생성과 question은 findOrCreate 대신 create를 쓰자 
    - room과 question을 join해서 할 수 있는 방법 ? 

</details>

