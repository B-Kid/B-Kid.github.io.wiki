# 1. 결과 데이터 Backend 수신

- ✔ NotiUrl을 설정을 하시면,  `BackEnd` 로 추가적인 승인 및 취소 결과 데이터를  수신 할 수 있습니다.

<br>

### 	1.1 NOTIURL 설정

- ✔ NotiUrl 설정은 가맹점 관리시스템(<https://mms.minglepay.co.kr>)에 로그인 한 후<br>  **`가맹점정보`=>`결제환경 설정`=>`결제결과 통보관리`** 메뉴를 통해 설정 합니다.

![NotiUrl](https://user-images.githubusercontent.com/128667496/228452548-e2c8642a-648c-4ebd-a044-2ec8ac00c9ae.png)


- ✔ 가맹점 관리시스템(<https://mms.minglepay.co.kr>)의 수신성공 기준 설정으로 가맹점 환경에 맞게 수신성공 처리를 하실 수 있습니다.

  - **http 방식** : 설정된 noti URL의 http 코드가 200인 경우 수신 성공으로 처리합니다.
  - **json 방식** : 설정된 noti URL의 응답값이 json 형태의 {“resultCd”:”0000”} 인경우 수신 성공으로 처리합니다.

- **⚠<span style="color:red"> 가상계좌를 사용하시는 경우,   NotiUrl 설정을 하셔야 입금 데이터 수신이 가능합니다.</span>**


<br>
<br>
<br>