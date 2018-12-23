# 결제 (/payments) 
## 공통된 요청 헤더
<pre><code>{
    Content-Type: application/json
    Authorization: JWT
}
</code></pre>

***
## 결제 정보 생성
| 메소드 | 경로      |           
| ------ |:---------:
| POST   | |

### 요청 바디
<pre><code>{
    "product_id": "구매중인productID",
    "consumer_id": "고객ID",
    "quantity": "수량",
    "total_price": "합계",
    "payment_type" : "결제수단",
    "payment_state" : "결제준비",
    "payment_address": "배송지"
}
</code></pre> 

### 기본 응답 형식 
*  결제정보 생성 성공
<pre><code>{
    "code": "2001",
    "msg": "결제 정보가 생성이 되었습니다.",
    "results": [
        {
            "id": "결제아이디",
            "product_id": "상품아이디",
            "consumer_id": "고객아이디",
            "quantity" : "수량",
            "payment_date": "구매 시간",
            "total_price": "합계",
            "payment_type": "결제수단",
            "payment_state": "결제상태"
        },
        {
            "id": "배송지아이디",
            "consumer_id": "고객아이디",
            "payment_id": "결제아이디",
            "address": "배송지"
        }
    ]
}


</code></pre> 
* 결제정보 생성 실패( 예시) 토큰 만료 or 결제 승인 가능 시간 초과)
<pre><code>{
    "code": "2002",
    "msg": "결제 요청 시간이 초과되었습니다.",
    "result": null
}
</code></pre>

* 결과코드(실패)

| 코드값 | 타입 | 설명 |  메세지 |        
| ------ |:---------: | :------: | -----: |
| 2006  | Int | 결제 승인 가능 시간 초과 시 | 결제 요청 시간이 초과 되었습니다. |
| 2007  | Int | 유효하지 않은 상품인 경우 | 유효한 상품이 아닙니다. |
| 2004  | Int | 수량이 부족할 경우 | 수량이 부족합니다. |
| 2002 | Int | - | 결제에 실패하셨습니다.  |


***
## 결제 정보 업데이트
| 메소드 | 경로      |           
| ------ |:---------:
| PUT   | /{paymentID}|

### 요청 바디
<pre><code>{
    "payment_id": "진행중인 결제ID",
    "payment_state": "다음 State"    ( ex '결제 준비'(현재) -> '결제 연동'(완료 후)  paymentState : '결제 연동')
}
</code></pre> 

### 기본 응답 형식 
*  결제정보 업데이트 성공
<pre><code>{
    "code": "2003",
    "msg": "결제 정보가 업데이트 되었습니다.",
    "results": {
        "id": "결제아이디",
        "product_id": "상품아이디",
        "consumer_id": "고객아이디",
        "quantity": "상품수량",
        "total_price": "총합",
        "payment_type": "결제수단",
        "payment_state": "결제상태"
    }
}
</code></pre>

* 결제정보 업데이트 실패(예시) 토큰 만료 or 결제 승인 가능 시간 초과)
<pre><code>{
    "code": "2002",
    "msg": "결제에 실패하셨습니다.",
    "result" : null
}
</code></pre>

* 결과코드(실패)

| 코드값 | 타입 | 설명 |  메세지 |        
| ------ |:---------: | :------: | -----: |
| 2006  | Int | 결제 승인 가능 시간 초과 시 | 결제 요청 시간이 초과 되었습니다. |
| 2007  | Int | 유효하지 않은 상품인 경우 | 유효한 상품이 아닙니다. |
| 2004  | Int | 수량이 부족할 경우 | 수량이 부족합니다. |
| 2002 | Int | - | 결제에 실패하셨습니다.  |

