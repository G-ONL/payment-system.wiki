# 고객 정보 관리 (/users/)

## 리소스 목록
| 일련 번호  | 리소스 이름         | 메서드 (Method) | API 리소스 설명                                                              |
|------------|---------------------|-----------------|------------------------------------------------------------------------------|
| 1          | /users/consumer/signup       | **POST**            | 구매자 회원 가입 (email, phone 으로 회원 가입 & _이메일 인증을 통해 회원 가입_(부가기능-M1에서는 구현 X)) |
| 2          | /users/consumer/signin       | **POST**           | 구매자 로그인 (email, phone 을 입력 & _이메일 인증을 통해 로그인_(부가기능-M1에서는 구현 X))            |
| 3          | /users/seller/signup       | **POST**           | 판매자 회원 가입 (email, password로 로그인 & _이메일 인증을 통해 회원 가입_(부가기능-M1에서는 구현 X))            |
| 4          | /users/seller/signin       | **POST**           | 판매자 로그인 (email, password 입력 & _이메일 인증을 통해 회원 가입_(부가기능-M1에서는 구현 X))            |
| 5          | /users/:consumer_id | **GET**             | 구매자 회원 정보 조회((부가기능-M1에서는 구현 X))                                                        |
| 6          | /users/:consumer_id | **PUT**             | 구매자 회원 정보 수정 (주소 수정)                                            |

## 리소스 개요

####  1. 구매자 회원 가입 (/users/consumer/signup)
| 메소드 | 경로      |           
| ------ |:---------:
| POST   |/users/consumer/signup |

#### Request Header
<pre><code>{
    Content-Type: application/json
}
</code></pre>

#### Request Body
<pre><code>{
    "consumer_email": "asdf1234@naver.com",
    "consumer_phone": "01011112222"
}
</code></pre>

### Response Body
<pre><code>
Response
HTTP/1.1 200 OK
{
    "code" : "1201",
    "msg": "Consumer Signup Success",
    "results": [
        {
            "consumer_email": "asdf1234@naver.com",
            "consumer_phone": "01011112222"
        }
    ]
}
</code></pre> 

####  2. 구매자 로그인 (/users/consumer/signin)
| 메소드 | 경로      |           
| ------ |:---------:
| POST   |/users/consumer/signin |

#### Request Header
<pre><code>{
    Content-Type: application/json
}
</code></pre>

#### Request Body
<pre><code>{
    "consumer_email": "asdf1234@naver.com",
    "consumer_phone": "01011112222"
}
</code></pre>

### Response Body
<pre><code>
Response
HTTP/1.1 200 OK
{
    "code": 1202,
    "msg": "구매자 로그인에 성공했습니다.",
    "results": {
        "Token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJjb25zdW1lcl9pZCI6MywiZGF0ZXRpbWUiOiIyMDE4LTExLTMwIDAyOjI2OjI3In0.gZ-DqlHk5LtHcPqrQ0QMW4Gm_0yDcS0XvQp4ea-du4s",
        "consumer_id": 3,
        "consumer_email": "eps1234@naver.com",
        "consumer_phone": "01012345678"
    }
}
</code></pre> 