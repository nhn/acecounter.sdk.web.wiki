함수 선언

## al
앱 관련 함수
## ap
하이브리드 앱에서 SDK 존재여부 확인
## wt(waitingTime)
시간 관련 연산
> 미사용으로 추정
## s
문자열 추출
> 미사용으로 추정
## rnd
난수 생성 (총16자리)
> 미사용으로 추정
## ua
현재 브라우저의 사옹자 에이전트 문자열

> Mozilla/5.0 (Windows NT 6.1; Win64; x64; rv:47.0) Gecko/20100101 Firefox/47.0  
> Mozilla/5.0 (Macintosh; Intel Mac OS X x.y; rv:42.0) Gecko/20100101 Firefox/42.0
## u
URI 디코딩
## e
URI 인코딩
## url
현재 도큐먼트 문서 위치
> 에이스카운터플러스 홈페이지에서는 다음과 같이 출력됨  
> "https://new.acecounter.com/common/front"
## ref
이전 링크 (referrer)
> 이전 링크가 없으면 'bookmark' 로 리턴
## len
문자열 길이 추출
#### 매개변수
* string
#### return
* int
## smc (findText)
원하는 텍스트 추출
#### 매개변수
* str
  * string
* regexp
  * 정규식객체
#### return
* Array[string, string, ...]
## ix (findTextIndex)
검색 텍스트 시작 위치
#### 매개변수
* str
  * string
* searchValue
  * string
#### return
* int
## rep
문자열 치환
#### 매개변수
* oldStr
  * string
* searchValue
  * string
* newValue
  * string
#### return
* newStr
  * string
## ptc
앞뒤 공백과 프로토콜 삭제
#### 매개변수
* oldStr
  * string
#### return
* newStr
  * string
> oldStr: "   http://www.newacecounter.com/d1/d2    "  
> newStr: "www.newacecounter.com/d1/d2"

> 앞뒤공백 정규식: /^\s+|\s+$/gm  
> 프로토콜 정규식: /http:\/\/|https:\/\//gi  
> [정규표현식 참고](https://medium.com/@originerd/%EC%A0%95%EA%B7%9C%ED%91%9C%ED%98%84%EC%8B%9D-%EC%A2%80-%EB%8D%94-%EA%B9%8A%EC%9D%B4-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B8%B0-5bd16027e1e0)
## vInt
숫자만 추출
#### 매개변수
* oldInt
  * int
* initialVal
  * int
#### return
* newInt
  * int
> oldInt에 숫자가 없으면 initialVal 리턴
## vStr
문자열에서 특수문자(#&^@) 삭제
#### 매개변수
* oldStr
  * string
* maxLength
  * int
> 특주문자 정규식: /[#&^@]/g
#### return
* newStr
> oldStr 길이 <= maxLength 길이 인 경우만 특수문자 삭제
## gp
queryString중에서 특정 key의 value를 찾음
#### 매개변수
* fullStr
  * string
* searchKey
  * string
#### return
* searchVal
  * string
> 일치하는 값이 없으면 '' 리턴
## gpr
기능은 gp와 같으나 대체값(세번째 파라미터)가 존재
* fullStr
  * string
* searchKey
  * string
* replaceVal
  * string
#### return
* searchVal
  * string
> 일치하는 값이 없으면 replaceVal 리턴
## hr
공백&프로토콜 제거 + jsessionid 제거
#### 매개변수
* oldStr
  * string
* type
  * string
#### return
* newStr
  * string
> jsessionid 란?  
> HTTP 프로토콜은 Stateless의 특징을 가지고 있기 때문에 사용자와 서버는 단 한번의 요청과 응답으로 연결이 끊어집니다.
> 그렇기 때문에 서버에서는 사용자를 확인할 수 있도록 key 값 처럼 사용할 수 있는 JSESSIONID 값을 클라이언트에 쿠키로 발급하고 이 값을 통해 세션을 유지할 수 있도록 합니다.  
> 브라우저에 최초접속시에 url뒤에 jsessionid가 붙어서 들어오기 때문에 걸러줘야 한다.
## hn
url에서 protocol과 hostname을 삭제
#### 매개변수
* oldStr
  * string
#### return
* newStr
  * string
> hostname 제거 정규표현식: /[^.\s\/]+\.([a-z]{3,}|[a-z]{2}.[a-z]{2})$/  
> "www.google.co.kr".match(/[^.\s\/]+\.([a-z]{3,}|[a-z]{2}.[a-z]{2})$/);  
> 결과 => ["google.co.kr", "co.kr"]  
> "new.acecounter.com".match(/[^.\s\/]+\.([a-z]{3,}|[a-z]{2}.[a-z]{2})$/);  
> 결과 => ["acecounter.com", "com"]

![url구조](./assets/url.GIF)

## sTo
일정시간(두번재 매개변수) 후 location의 href 이동
#### 매개변수
* moveUrl
  * string
* milliseconds
  * int

## pdm
oldUrl에 `결제도메인` 포함 여부 체크 후 있으면 replaceVal로 변경(세션유지를 위해)
#### 매개변수
* oldUrl
  * string
* replaceVal
  * string
  * ex) 'bookmark', ''
#### return
* newUrl
  * string

## rdm
referrer에서 유입도메인 추출
#### return
* string
  * 'Direct' or '유입도메인'

## cid
세션아이디(방문자 고유 식별아이디) 생성
#### return
* string

## uqi
재방문고객 만드는 로직
#### return
*
  *

## rel
#### 매개변수
*
  *
*
  *
#### return
*
  *

## cs
#### 매개변수
*
  *
*
  *
#### return
*
  *

## uci
?
#### 매개변수
*
  *
*
  *
#### return
*
  *

## cg
#### 매개변수
*
  *
*
  *
#### return
*
  *

## ea (eventListener)
addEventListener 수행 (IE9 버전 이하는 attachEvent를 사용)
호출 위치 : _click.Run();
#### 매개변수
* type
  * string
  * 이벤트 타입
  * ex) 'mousedown', 'load', 'error'
* listener
  * object(javascript function)
