
### 스탠드업 미팅 

<details>
<summary> Week2 Stand up Meeting 2020.08.17</summary>

- date : 2020.08.17
- participants : 박재영, 신우현, 정인호 
- sprint : sprint3
- total consumed time : 10 m 
- yesterday todos : 
    - server : signup, login, logout API 구현완료, session id 검증 과정을 모든 API 적용, session 만료 기한 정함, 모든 API에 대한 테스트 케이스 완료  
    - client : 페이지 간 상호작용 테스트, 페이지별 로그인/게스트 여부에 따라 라우터 적용 
- today todos : 
    - sprint2 회고 
    - server : login 여부에 대한 API추가 , OAuth API, PWD 찾기 API
    - client : main 페이지 css 적용, 도입화면 css 적용 
- issue : 
     현재 테스트를 위해서 만료기한 1시간으로 정해져있다. 
     session 만료 기한 12시간으로 정함 = 로그인 유지상태가 12시간, 중간에 session id 가로챌 위험이 있기 때문에 session id를 갱신해주는 과정 (advanced)

</details>

<details>
<summary> Week2 Stand up Meeting 2020.08.18</summary>

- date : 2020.08.18
- participants : 박재영, 신우현, 조수현, 정인호 
- sprint : sprint3
- total consumed time : 11 m
- yesterday todos : 
    - server : 패스워드 변경 API, social login API 구현 완료 , 패스워드 DB에 저장할 때 생기는 오류 해결(변경된 salt를 DB에 반영X)
    - client : 홈페이지 메인화면 정적 css 구현(별 제외), 폰 메인화면 정적 css 구현
- today todos : 
    - server : 클라이언트와 서버 연동 테스트, ssl(https로 통신)
    - client : 채팅리스트 정적 css 구현, 질문목록작성 정적 css 구현 
- issue : isLogin 반영이 늦어서 모든 라우트가 intro로 리다이렉트 되는 문제 (ex, 새로고침 시 roomList에 머물지 X) 

</details>

<details>
<summary> Week2 Stand up Meeting 2020.08.19</summary>

- date : 2020.08.19
- participants : 박재영, 신우현, 조수현, 정인호 
- sprint : sprint3
- total consumed time : 10 m
- yesterday todos : 
    - server : 소셜로그인 code 받는 과정으로 서버에서 구현을 하고 응답으로 채팅방목록화면으로 리다이랙트하도록 변경 
    - client : 채팅방목록화면, 채팅방화면, 인트로 정적 css 구현  
- today todos : 
    - server : green-lock 모듈을 사용하여 https 통신 구현 
    - client : 질문목록작성화면 css 구현, 전체화면 애니메이션 구현 
- issue : rooms map 사용X => 만약에 rooms가 null이거나 undefined 방어코드 작성? 렌더링 X 
          if(!this.states.rooms){
                 return null;
          } 

</details>

<details>
<summary> Week2 Stand up Meeting 2020.08.20</summary>

- date : 2020.08.20
- participants : 박재영, 신우현, 정인호 
- sprint : sprint3
- total consumed time : 27 m
- yesterday todos : 
    - server : ssl, 소셜 로그인 시도 => 드롭 결정 
    - client : 채팅방에서 말풍선 애니메이션, 슈팅스타 애니메이션, 홈페이지 전체화면 애니메이션 , 패스워드창 1,2,3 css 구현 
- today todos : 
    - client : 폰 화면 조정 ,채팅방 말풍선 생성 시 자동 스크롤, 채팅방리스트 생성 시 자동 스크롤, 로딩화면 애니메이션으로 대체, 버그 수정, 로그인/인트로/회원가입/패스워드 창에 애니메이션 적용
- issue :  

</details>

<details>
<summary> Week2 Stand up Meeting 2020.08.21</summary>

- date : 2020.08.21
- participants : 박재영, 신우현, 조수현, 정인호 
- sprint : sprint3
- total consumed time : 11 m 
- yesterday todos : 
    - client : 폰 화면 조정 ,채팅방 말풍선 생성 시 자동 스크롤, 채팅방리스트 생성 시 자동 스크롤, 로딩화면 애니메이션으로 대체, 버그 수정, 로그인/인트로/회원가입/패스워드
    - 프로젝트 발표 준비 : gif 만들기 , ppt 전체 구조 및 디자인 
- today todos : 
    - 프로젝트 발표 준비 : gif 만들기 , ppt 최종 수정 
- issue : s3 배포 대신 local로 진행 결정 

</details>