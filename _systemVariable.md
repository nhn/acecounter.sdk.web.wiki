시스템 환경변수 초기화 및 선언

#변수
* dmn (deviceModelNo)
  * ''
  * 디바이스 모델명 초기화
  * ex) SamsungSHV-E250K
* dtc (deviceTelecomCode)
  * ''
  * 디바이스 통신사코드 초기화
  * ex) 45008
* dav (deviceAppVersion)
  * ''
  * 디바이스 어플버전 초기화
  * ex) 45008
* dsc (deviceStoreCode)
  * ''
  * 디바이스 스토어코드 초기화
  * ex) 20
* sv (sdkVersion)
  * ''
  * app sdk 버전정보 초기화
* pcm (deviceType)
  * int
  * 방문자 단말기 정보
  * 0-pc / 1-모바일
* dim (displayResolution)
  * string
  * 방문자 화면해상도 정보
  * ex) 1920*1080
* ul (userLanguage)
  * string
  * 방문자 언어 정보
  * ex) ko
* os (userOS)
  * string
  * 방문자 운영체제 정보
  * ex) Windows 7
* bz (userBrowser)
  * string
  * 방문자 브라우저 정보
  * ex) Chrome 59

#메소드

## jserr
자바스크립트 오류 전송
#### 매개변수
#### return  

## toStr
파라미터 합쳐서 String으로 반환
#### 매개변수
x
#### return
* string
