## 개요
사용자의 디바이스 토큰을 등록하는 로직
- [토큰 추가](#토큰-추가)

## 토큰 추가
* **URL**

  _/tokens_

* **Method**

  `POST`

*  **Data Params**

|이름|설명|타입|필수|
|---|---|---|---|
|token|게시글 제목|VARCHAR(200)|O|
|user_no|사용자 학번|INT(11)|O|
|user_major|사용자 학과|VARCHAR(30)|O|

* **Sample Call**
```
http://localhost:17394/tokens

```

* **Data Input Exaple:**
```
{ 
    "token": "token_test",
    "user_no": "201739412",
    "user_major": "컴퓨터공학과"
}
```

* **Success Response**<br />

```
Content: { }
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
Content: { error : "null 값이 존재합니다." }

Code: 401 UNAUTHORIZED
Content: { error : "인증 실패" }
```
