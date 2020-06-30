커스텀 환경변수(우리가 사용하는)

#변수
* pvn (pageViewName)
  * ''
  * 페이지뷰이름
* pvg (pageViewGroup)
  * ''
  * 페이지그룹
* inkw (internalkeyword)
  * ''
  * 내부검색어
* mid (memberId)
  * ''
  * 회원 아이디
* age (memberAge)
  * 0
  * 회원 나이
* gd (memberGender)
  * ''
  * 회원 성별
* ud1 (userDefinedVariable1)
  * ''
  * 회원 사용자정의 변수1
* ud2 (userDefinedVariable2)
  * ''
... (생략)
* ud5 (userDefinedVariable5)
  * ''
* mt (memberType)
  * 0
  * 회원 타입 구분(1:로그인,2:회원가입,3:탈퇴,4:회원 및 비회원)

* mv (memberValue)
  * 0
  * 회원 가치
* pno (productNo)
  * ''
  * 제품노출 고유값
* pd (productName)
  * ''
  * 제품노출 이름
* pr (productPrice)
  * 0
  * 제품노출 가격
* ct (ProductCategory)
  * ''
  * 제품노출 카테고리
* piu (productImgUrl)
  * ''
  * 제품노출 이미지주소
* ep (errPage)
  * false
  * 에러페이지(?)

#메소드

## com
분석중(?), 미사용으로 보임

## oBV
분석중(?)

## userDefined
커스텀 환경변수를 저장하고 재조합
#### 매개변수
* oo (=oa)
  * object
#### return
* 다음과 같은 object 형태
{
  memberId: STRING ,
  memberType: INT,
  ...
  productNo: STRING,
  productName: STRING,
  ...
  errPage: STRING,
  toStr: '&key1=val1&key2&val2..' // 제일 중요!
}


## buy
구매 데이터를 저장하고 재조합
#### 매개변수
* oo (=oa)
  * object
#### return
* object
  *
  {
    orderNo: STRING,
    totalPrice: INT,
    pay: STRING,
    oll: '제품아이디@제품이름@판매가@제품수량@옵션아이디@옵션이름^....',
    deliveryPrice: INT,
    toStr: '&key1=val1&key2&val2..' // 제일 중요!
  }

## makeProduct
제품정보(단품)을 만듬
#### 매개변수
* b (=oa)
  * object
* cnt
  * 개수
#### return
* string
  * 상품코드@상품명@가격@수량@옵션코드@옵션명^

## makeProductList
전체 제품목록을 만듬
#### 매개변수
* b (=oa)
  * object
#### return
* object
  *
  {
    '상품코드@상품명@가격@수량@옵션코드@옵션명',
    '상품코드@상품명@가격@수량@옵션코드@옵션명',
    ...    
  }


## modifyProductList
제품리스트를 변경함.
미사용으로 보임
#### 매개변수
#### return
