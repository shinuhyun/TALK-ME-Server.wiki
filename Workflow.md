## :clipboard: Contents

0. [전체WorkFlow](#Workflow)
    - [로그인 flow](#LoginFlow) 
    - [회원가입 flow](#SignupFlow)
    - [채팅 flow](#ChatFlow)
1. [전체화면](#fullscreen)
2. [도입화면](#intro)
3. [로그인화면](#login)
4. [회원가입화면](#signup)
5. [새로운 패스워드 생성화면](#newPWD)
6. [채팅방리스트화면](#chatrooms)
7. [질문목록작성화면](#questionList)
8. [채팅화면](#chat)

## 0. 전체WorkFlow <a name="Workflow"></a>
![](https://images.velog.io/images/dodose/post/d3a86536-e2fa-4b00-83e3-9f2c54fece1c/image.png)

- 로그인 flow <a name="LoginFlow"></a>
![](https://images.velog.io/images/dodose/post/525db556-e080-4b9c-a31a-25b9ec7e9e95/%EB%A1%9C%EA%B7%B8%EC%9D%B8%20flow.png)

- 회원가입 flow  <a name="SignupFlow"></a>
![](https://images.velog.io/images/dodose/post/71fca768-0afb-4f81-963a-d12ed2d9eae2/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%20flow.png)

- chat flow  <a name="ChatFlow"></a>
![](https://images.velog.io/images/dodose/post/8da99739-9b55-4775-9635-e8fa944e5671/%EC%B1%84%ED%8C%85%20flow.png)

---

## 1. 전체화면 <a name="fullscreen"></a> [Figma](https://www.figma.com/file/Wm1zpDQ5ocnKQpsTjlHR1j/TalkMe?node-id=0%3A1)
![](https://images.velog.io/images/harrycod/post/96e55583-fa63-41b3-86c7-a19ea7882cc8/%ED%99%88%ED%8E%98%EC%9D%B4%EC%A7%80%20%EC%A0%84%EC%B2%B4%20%ED%99%94%EB%A9%B4.png)

### Function
> - contact 버튼 클릭 시 gmail로 연동
> - start 버튼 클릭 시 '도입' 화면 전환

### CSS
> - 버튼 hover 애니메이션(공통) : 투명도를 **0.8**로 지정  
> - 달, 위성, 별 빛 애니메이션 : **3**초간 **1.5**배 크기로 커지다가 되돌아가기, **무한 반복** 
> - 위성 회전 애니메이션 : **10초간** 달 주위를 회전합니다, **무한 반복** 
> - 대기 애니메이션 : 5 개의 바가 **1초** 동안 세로 크기가 **2배** 커지다가 되돌아가기, **무한 반복** 

## 2. 도입화면 <a name="intro"></a>
![](https://images.velog.io/images/harrycod/post/e03c11bf-1a8e-463e-bf05-8f5213266811/%EB%8F%84%EC%9E%85%20%ED%99%94%EB%A9%B4.png)

### Function
> - GUEST 버튼 클릭 시 '질문목록작성' 화면 전환
> - LOGIN 버튼 클릭 시 '로그인' 화면 전환
> - signup 버튼 클릭 시 '회원가입' 화면 전환 

### CSS 

> - 버튼 hover 애니메이션(공통) : 투명도를 **0.8**로 지정
> - 화면전환 애니메이션 : 화면전체를 ``#2E3142`` 컬러로 wife_left [참고](https://codepen.io/jcoulterdesign/pen/EPNrzg)
> - 별 빛 애니메이션 : **3**초간 **1.5**배 크기로 커지다가 되돌아가기, **무한 반복** 
> - 별똥별 move 애니메이션 : **1초** 동안 별똥별1의 머리부분이 왼쪽 대각선으로 이동하면서 꼬리 길이를 늘리기 
>   <br/> 별똥별1의 애니메이션이 끝나면 별똥별2도 마찬가지로 **1초** 동안 머리부분이 왼쪽대각선으로 이동하면서 꼬리 길이를 늘리기 
>   <br/> 움직임이 끝나면 **0.5초**간 화면에서 서서히 사라지게 하고 위 과정을 **무한 반복**  

## 3. 로그인화면 <a name="login"></a>
![](https://images.velog.io/images/harrycod/post/f486812c-a271-4915-bbd1-09dad745d066/%EB%A1%9C%EA%B7%B8%EC%9D%B8%20%ED%99%94%EB%A9%B4.png)

### Function 

> - back 버튼 : 도입화면으로 전환 
> - forgot password 버튼 : 새로운 패스워드 생성 화면 전환 
> - login 버튼 : email, password 입력 여부 체크 및 서버에 payload로 전달 
> - social login 버튼 : 구글 OAuth 연동 

### CSS

> - 화면전환 애니메이션 : 화면전체를 ``#2E3142`` 컬러로 wife_left [참고](https://codepen.io/jcoulterdesign/pen/EPNrzg)
> - 버튼 hover 애니메이션(공통) : 투명도를 **0.8**로 지정
> - 입력 실패 Wobble Horizontal 애니메이션 : 화면 전체를 **0.5초** 동안 **3번** 좌우로 폭**50px**만큼 흔들기 

## 4. 회원가입화면 <a name="signup"></a>
![](https://images.velog.io/images/harrycod/post/abfd94a0-06ce-45ab-97cd-5f2364009916/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%20%ED%99%94%EB%A9%B4.png)

### Function

> - 이메일 형식 및 입력여부 체크
> - 패스워드 입력여부 체크
> - signup 버튼 : 서버에 이메일과 패스워드를 payload로 전달
> - social signup 버튼 : 구글 OAuth와 연동 
> - back 버튼 : 로그인화면으로 전환 

### Css

> - 화면전환 애니메이션 : 화면전체를 ``#2E3142`` 컬러로 wife_left [참고](https://codepen.io/jcoulterdesign/pen/EPNrzg)
> - 버튼 hover 애니메이션(공통) : 투명도를 **0.8**로 지정
> - 입력 실패 Wobble Horizontal 애니메이션 : 화면 전체를 **0.5초** 동안 **3번** 좌우로 폭**50px**만큼 흔들기  

## 5. 새로운 패스워드 생성 화면 <a name="newPWD"></a>
<div>
<img width= "250" src="https://images.velog.io/images/harrycod/post/f46118d8-f555-4a72-840d-1abc676a3118/%EC%83%88%EB%A1%9C%EC%9A%B4%20%ED%8C%A8%EC%8A%A4%EC%9B%8C%EB%93%9C%20%EC%83%9D%EC%84%B1%20%ED%99%94%EB%A9%B4%201.png">
<img width= "250" src="https://images.velog.io/images/harrycod/post/e6a04e5d-1f37-4700-91d2-d6dfdee7389d/%EC%83%88%EB%A1%9C%EC%9A%B4%20%ED%8C%A8%EC%8A%A4%EC%9B%8C%EB%93%9C%20%EC%83%9D%EC%84%B1%20%ED%99%94%EB%A9%B4%202.png">
<img width= "250" src="https://images.velog.io/images/harrycod/post/13c20593-d62b-4b36-aa71-24093d70e13a/%EC%83%88%EB%A1%9C%EC%9A%B4%20%ED%8C%A8%EC%8A%A4%EC%9B%8C%EB%93%9C%20%EC%83%9D%EC%84%B1%20%ED%99%94%EB%A9%B4%203.png">
</div>

### Function

> - 이메일 형식 및 입력여부 체크
> - send 버튼 : 서버에 이메일을 payload로 전달
> - 비밀키 입력여부 체크 
> - submit 버튼 : 서버에 비밀키를 payload로 전달
> - 패스워드 입력여부 및 두 패스워드(new,confirm) 일치 여부 체크
> - 서버에 새 패스워드를 payload로 전달
> - back 버튼 : 로그인화면으로 전환 

### Css

> - 화면전환 애니메이션 : 화면전체를 ``#2E3142`` 컬러로 wife_left [참고](https://codepen.io/jcoulterdesign/pen/EPNrzg)
> - 버튼 hover 애니메이션(공통) : 투명도를 **0.8**로 지정
> - 입력 실패 Wobble Horizontal 애니메이션(공통) : 화면 전체를 **0.5초** 동안 **3번** 좌우로 폭**50px**만큼 흔들기 [참고](https://codepen.io/IanLunn/pen/hysxc)

## 6. 채팅방리스트화면 <a name="chatrooms"></a>
![](https://images.velog.io/images/harrycod/post/df821829-3614-430c-90da-91da95dd8a6d/%EB%A9%94%EC%9D%B8%ED%99%94%EB%A9%B4-%EC%B1%84%ED%8C%85%EB%A6%AC%EC%8A%A4%ED%8A%B8.png)

### Function

> - 추가버튼 : 질문목록작성화면으로 전환
> - 채팅방 전체 클릭 : 채팅화면으로 전환
> - 채팅방 edit 버튼 : 질문목록작성 화면으로 전환, 서버에 채팅방 고유번호를 payload로 전달 
> - 채팅방 삭제 버튼 : 서버에 채팅방 고유번호를 payload로 전달
> - back 버튼: 로그인 화면 전환 

### Css

> - 채팅방 hover 애니메이션(공통) : 채팅방 scale을 **0.8**만큼 줄이기

## 7. 질문목록작성화면 <a name="questionList"></a>
![](https://images.velog.io/images/harrycod/post/321f172a-1c0a-403c-8d5f-c41207cd49eb/%EB%A9%94%EC%9D%B8%ED%99%94%EB%A9%B4-%EC%A7%88%EB%AC%B8%EB%AA%A9%EB%A1%9D%EC%9E%91%EC%84%B1.png)
![](https://images.velog.io/images/dodose/post/72a6c464-3fae-4cf8-b2d7-b0bdd28406d7/%EB%A9%94%EC%9D%B8%ED%99%94%EB%A9%B4-%EC%A7%88%EB%AC%B8%EB%AA%A9%EB%A1%9D%EC%88%98%EC%A0%95.png)

### Function

> - title : **45** 글자수 제한
> - description : **255** 글자 수 제한
> - question 클릭 : 편집모드 
> - question move 버튼 : 자리 이동 
> - question long 클릭 : move 버튼 대신 삭제 버튼 출력
> - question 삭제 버튼 : question 제거 
> - add question : 입력 모드, 키보드 enter 누르면 question 리스트의 마지막에 추가
> - start 버튼 : 필수 입력 체크(title, question 1개 이상), 서버에 title, description, question 리스트를 payload로 전달 및 채팅화면으로 전환 
> - edit 버튼 : 필수 입력 체크(title, question 1개 이상), 서버에 roomId, title, description, question 리스트를 payload로 전달 및 채팅리스트화면으로 전환 
> - back 버튼_유저로그인 : 채팅방리스트 화면 전환 
> - back 버튼_게스트로그인 : 도입화면 전환
  
## 8. 채팅화면 <a name="chat"></a>
![](https://images.velog.io/images/harrycod/post/8e0087c2-c208-4e15-8391-2ff1a2b82151/%EC%B1%84%ED%8C%85%ED%99%94%EB%A9%B4.png)

### Function

> - 말풍선 : question 길이만큼 크기 조정
> - 질문 말풍선 : 유저 말풍선 생성 전까지 대기  유저 말풍선이 생성되면 다음 질문 말풍선 생성
> - 메세지 입력창 클릭 : 입력 모드, 키보드 enter 누르면 입력값 길이 1 이상 여부 체크 후 말풍선 생성 및 말풍선 리스트의 마지막에 추가 
> - send 버튼 : 입력값 길이 1 이상 여부 체크 후 말풍선 생성 및 말풍선 리스트의 마지막에 추가 
> - back 버튼_유저로그인 : 채팅방리스트 화면 전환 
> - back 버튼_게스트로그인 : 질문목록리스트 화면 전환
> - 채팅화면 상단에 description 내용 표시 : fixed 고정 (optional) 

### Css

> - 채팅 애니메이션 : 말풍선이 새 말풍선 크기만큼 위로 이동 [참고](https://codepen.io/wheatup/pen/yrKOQZ)
