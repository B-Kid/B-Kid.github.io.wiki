

- ✔ NotiUrl을 설정을 하시면, `BackEnd` 로 추가적인 승인 및 취소 결과 데이터를  수신 할 수 있습니다.

<br>

## 	1. NOTIURL 설정

- ✔ NotiUrl 설정은 가맹점 관리시스템(<https://mms.minglepay.co.kr>)에 로그인 한 후<br>  **`가맹점정보`=>`결제환경 설정`=>`결제결과 통보관리`** 메뉴를 통해 설정 합니다.

![NotiUrl](https://user-images.githubusercontent.com/128667496/228452548-e2c8642a-648c-4ebd-a044-2ec8ac00c9ae.png)


- ✔ 가맹점 관리시스템(<https://mms.minglepay.co.kr>)의 수신성공 기준 설정으로 가맹점 환경에 맞게 수신성공 처리를 하실 수 있습니다.

  - **http 방식** : 설정된 noti URL의 http 코드가 200인 경우 수신 성공으로 처리합니다.
  - **json 방식** : 설정된 noti URL의 응답값이 json 형태의 {“resultCd”:”0000”} 인경우 수신 성공으로 처리합니다.

- **⚠<span style="color:red"> 가상계좌를 사용하시는 경우,   NotiUrl 설정을 하셔야 입금 데이터 수신이 가능합니다.</span>**


<br>
<br>
<br>

## 2. Noti 데이터 필드 

> **Content-Type** : application/x-www-form-urlencoded; charset=utf-8 <br>
> **Data Type** : String

<table class="tg">
<thead>
  <tr>
    <th class="tg-wa1i" rowspan="2"><center>결제수단</center></th>
    <th class="tg-wa1i" colspan="2">결제 Noti</th>
    <th class="tg-wa1i" colspan="2">취소 Noti</th>
  </tr>
  <tr>
    <th class="tg-wa1i">필드명</th>
    <th class="tg-wa1i">설명</th>
    <th class="tg-wa1i">필드명</th>
    <th class="tg-wa1i">설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-nrix" rowspan="20" align="center">공통</td>
    <td class="tg-cly1">amt</td>
    <td class="tg-cly1">결제금액</td>
    <td class="tg-cly1">amt</td>
    <td class="tg-cly1">결제금액</td>
  </tr>
  <tr>
    <td class="tg-cly1">appDtm</td>
    <td class="tg-cly1">결제일시</td>
    <td class="tg-cly1">appDtm</td>
    <td class="tg-cly1">결제일시</td>
  </tr>
  <tr>
    <td class="tg-cly1">cancelYN</td>
    <td class="tg-cly1">결제 취소 여부 (승인:N, 취소:Y)</td>
    <td class="tg-cly1">cancelYN</td>
    <td class="tg-cly1">결제 취소 여부 (승인:N, 취소:Y)</td>
  </tr>
  <tr>
    <td class="tg-cly1">currencyType</td>
    <td class="tg-cly1">결제 통화</td>
    <td class="tg-cly1">currencyType</td>
    <td class="tg-cly1">결제 통화</td>
  </tr>
  <tr>
    <td class="tg-cly1">ediDate</td>
    <td class="tg-cly1">TimeStamp</td>
    <td class="tg-cly1">ediDate</td>
    <td class="tg-cly1">TimeStamp</td>
  </tr>
  <tr>
    <td class="tg-cly1">encData</td>
    <td class="tg-cly1">해시데이터</td>
    <td class="tg-cly1">encData</td>
    <td class="tg-cly1">해시데이터</td>
  </tr>
  <tr>
    <td class="tg-cly1">goodsAmt</td>
    <td class="tg-cly1">결제금액</td>
    <td class="tg-cly1">goodsAmt</td>
    <td class="tg-cly1">결제금액</td>
  </tr>
  <tr>
    <td class="tg-cly1">goodsNm</td>
    <td class="tg-zr06">결제상품명</td>
    <td class="tg-cly1">goodsNm</td>
    <td class="tg-zr06">결제상품명</td>
  </tr>
  <tr>
    <td class="tg-cly1">hashStr</td>
    <td class="tg-cly1">해시데이터</td>
    <td class="tg-cly1">hashStr</td>
    <td class="tg-cly1">해시데이터</td>
  </tr>
  <tr>
    <td class="tg-cly1">mbsReserved</td>
    <td class="tg-cly1">상점예약필드</td>
    <td class="tg-cly1">mbsReserved</td>
    <td class="tg-cly1">상점예약필드</td>
  </tr>
  <tr>
    <td class="tg-cly1">mbsUsrId</td>
    <td class="tg-cly1">가맹점고객ID</td>
    <td class="tg-cly1">mbsUsrId</td>
    <td class="tg-cly1">가맹점고객ID</td>
  </tr>
  <tr>
    <td class="tg-cly1">mid</td>
    <td class="tg-cly1">상점 ID</td>
    <td class="tg-cly1">mid</td>
    <td class="tg-cly1">상점 ID</td>
  </tr>
  <tr>
    <td class="tg-cly1">ordNm</td>
    <td class="tg-cly1">구매자 이름</td>
    <td class="tg-cly1">ordNm</td>
    <td class="tg-cly1">구매자 이름</td>
  </tr>
  <tr>
    <td class="tg-cly1">ordNo</td>
    <td class="tg-cly1">주문번호</td>
    <td class="tg-cly1">ordNo</td>
    <td class="tg-cly1">주문번호</td>
  </tr>
  <tr>
    <td class="tg-cly1">oTid</td>
    <td class="tg-zr06">원거래번호</td>
    <td class="tg-cly1">oTid</td>
    <td class="tg-zr06">원거래번호</td>
  </tr>
  <tr>
    <td class="tg-cly1">payMethod</td>
    <td class="tg-cly1">결제수단코드</td>
    <td class="tg-cly1">payMethod</td>
    <td class="tg-cly1">결제수단코드</td>
  </tr>
  <tr>
    <td class="tg-cly1">resultCd</td>
    <td class="tg-cly1">응답코드</td>
    <td class="tg-cly1">resultCd</td>
    <td class="tg-cly1">응답코드</td>
  </tr>
  <tr>
    <td class="tg-cly1">resultMsg</td>
    <td class="tg-cly1">응답 메시지</td>
    <td class="tg-cly1">resultMsg</td>
    <td class="tg-cly1">응답 메시지</td>
  </tr>
  <tr>
    <td class="tg-cly1">tid</td>
    <td class="tg-cly1">거래번호</td>
    <td class="tg-cly1">tid</td>
    <td class="tg-cly1">거래번호</td>
  </tr>
  <tr>
    <td class="tg-cly1">　</td>
    <td class="tg-cly1">　</td>
    <td class="tg-cly1">ccDtm</td>
    <td class="tg-cly1">취소일시</td>
  </tr>
  <tr>
    <td class="tg-nrix" rowspan="10" align="center">신용카드</td>
    <td class="tg-cly1">acqCardCd</td>
    <td class="tg-cly1">카드매입사코드</td>
    <td class="tg-cly1">acqCardCd</td>
    <td class="tg-cly1">카드매입사코드</td>
  </tr>
  <tr>
    <td class="tg-cly1">appCardCd</td>
    <td class="tg-cly1">카드발급사코드</td>
    <td class="tg-cly1">appCardCd</td>
    <td class="tg-cly1">카드발급사코드</td>
  </tr>
  <tr>
    <td class="tg-cly1">appNo</td>
    <td class="tg-cly1">승인번호</td>
    <td class="tg-cly1">appNo</td>
    <td class="tg-cly1">승인번호</td>
  </tr>
  <tr>
    <td class="tg-cly1">authType</td>
    <td class="tg-cly1">인증타입</td>
    <td class="tg-cly1">authType</td>
    <td class="tg-cly1">인증타입</td>
  </tr>
  <tr>
    <td class="tg-cly1">cardNo</td>
    <td class="tg-cly1">카드번호(마스킹처리)</td>
    <td class="tg-cly1">cardNo</td>
    <td class="tg-cly1">카드번호(마스킹처리)</td>
  </tr>
  <tr>
    <td class="tg-cly1">cardType</td>
    <td class="tg-cly1">카드타입 (0:신용, 1:체크)</td>
    <td class="tg-cly1">cardType</td>
    <td class="tg-cly1">카드타입 (0:신용, 1:체크)</td>
  </tr>
  <tr>
    <td class="tg-cly1">cpCd</td>
    <td class="tg-cly1">카드발급사코드</td>
    <td class="tg-cly1">cpCd</td>
    <td class="tg-cly1">카드발급사코드</td>
  </tr>
  <tr>
    <td class="tg-cly1">cpNm</td>
    <td class="tg-cly1">카드발급사이름</td>
    <td class="tg-cly1">cpNm</td>
    <td class="tg-cly1">카드발급사이름</td>
  </tr>
  <tr>
    <td class="tg-cly1">quota</td>
    <td class="tg-cly1">할부개월</td>
    <td class="tg-cly1">quota</td>
    <td class="tg-cly1">할부개월</td>
  </tr>
  <tr>
    <td class="tg-cly1">usePointAmt</td>
    <td class="tg-cly1">사용 포인트</td>
    <td class="tg-cly1">usePointAmt</td>
    <td class="tg-cly1">사용 포인트</td>
  </tr>
  <tr>
    <td class="tg-nrix" rowspan="4" align="center">계좌이체</td>
    <td class="tg-cly1">appNo</td>
    <td class="tg-cly1">승인번호</td>
    <td class="tg-cly1">appNo</td>
    <td class="tg-cly1">승인번호</td>
  </tr>
  <tr>
    <td class="tg-cly1">cashCrctFlg</td>
    <td class="tg-cly1">현금영수증&nbsp;&nbsp;&nbsp;발급여부<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(0:발급안함, 1:발급)</td>
    <td class="tg-cly1">cashCrctFlg</td>
    <td class="tg-cly1">현금영수증&nbsp;&nbsp;&nbsp;발급여부<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(0:발급안함, 1:발급)</td>
  </tr>
  <tr>
    <td class="tg-cly1">cpCd</td>
    <td class="tg-cly1">결제 은행 코드</td>
    <td class="tg-cly1">cpCd</td>
    <td class="tg-cly1">결제 은행 코드</td>
  </tr>
  <tr>
    <td class="tg-cly1">cpNm</td>
    <td class="tg-cly1">결제 은행 이름</td>
    <td class="tg-cly1">cpNm</td>
    <td class="tg-cly1">결제 은행 이름</td>
  </tr>
  <tr>
    <td class="tg-nrix" rowspan="5" align="center">가상계좌</td>
    <td class="tg-cly1">cashCrctFlg</td>
    <td class="tg-cly1">현금영수증&nbsp;&nbsp;&nbsp;발급여부<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(0:발급안함, 1:발급)</td>
    <td class="tg-cly1">cashCrctFlg</td>
    <td class="tg-cly1">현금영수증&nbsp;&nbsp;&nbsp;발급여부<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(0:발급안함, 1:발급)</td>
  </tr>
  <tr>
    <td class="tg-cly1">cpCd</td>
    <td class="tg-cly1">가상계좌 은행 코드</td>
    <td class="tg-cly1">cpCd</td>
    <td class="tg-cly1">가상계좌 은행 코드</td>
  </tr>
  <tr>
    <td class="tg-cly1">cpNm</td>
    <td class="tg-cly1">가상계좌 은행 이름</td>
    <td class="tg-cly1">cpNm</td>
    <td class="tg-cly1">가상계좌 은행 이름</td>
  </tr>
  <tr>
    <td class="tg-cly1">lmtDay</td>
    <td class="tg-cly1">입금마감일자</td>
    <td class="tg-cly1">lmtDay</td>
    <td class="tg-cly1">입금마감일자</td>
  </tr>
  <tr>
    <td class="tg-cly1">vacntNo</td>
    <td class="tg-cly1">가상계좌번호</td>
    <td class="tg-cly1">vacntNo</td>
    <td class="tg-cly1">가상계좌번호</td>
  </tr>
  <tr>
    <td class="tg-nrix" align="center">휴대폰</td>
    <td class="tg-cly1">socHpNo</td>
    <td class="tg-cly1">결제 휴대폰 번호 (마스킹 처리)</td>
    <td class="tg-cly1">socHpNo</td>
    <td class="tg-cly1">결제 휴대폰 번호 (마스킹 처리)</td>
  </tr>
  <tr>
    <td class="tg-nrix" rowspan="2" align="center">문화상품권</td>
    <td class="tg-cly1">appNo</td>
    <td class="tg-cly1">승인번호</td>
    <td class="tg-cly1">appNo</td>
    <td class="tg-cly1">승인번호</td>
  </tr>
  <tr>
    <td class="tg-cly1">cashCrctFlg</td>
    <td class="tg-cly1">현금영수증&nbsp;&nbsp;&nbsp;발급여부<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(0:발급안함, 1:발급)</td>
    <td class="tg-cly1">cashCrctFlg</td>
    <td class="tg-cly1">현금영수증&nbsp;&nbsp;&nbsp;발급여부<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(0:발급안함, 1:발급)</td>
  </tr>
</tbody>
</table>