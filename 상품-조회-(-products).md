# 상품 조회 (/products) 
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
| GET  | |

### 요청 바디
<pre><code>{
    "product_url" : "https://www.naver.com"
}
</code></pre> 

### 기본 응답 형식 
*  결제정보 생성 성공
<pre><code>{
    "code": "Success",
    "msg": "상품이 조회되었습니다.",
    "results": {
        "id": 1,
        "product_name": "나이키 신발",
        "product_price": 10000,
        "product_quantity": 4,
        "product_state": 0,
        "product_url": "https://www.naver.com",
        "seller_id": 1
    }
}
</code></pre>
***
 
* 상품조회 실패
<pre><code>{
    "code": "3001",
    "msg": "상품이 존재하지 않습니다.",
    "result": null
}
</code></pre>

* 결과코드(실패)

| 코드값 | 타입 | 설명 |  메세지 |        
| ------ |:---------: | :------: | -----: |
| 3001  | Int | 상품이 존재하지 않을 시 | 상품이 존재하지 않습니다. |



***
