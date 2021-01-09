## 개요
게시글 공감 로직 (공감한 글의 공감 버튼을 다시 누르면 공감취소)
- [공감/공감취소](#게시글-공감/공감취소)


## 게시글 공감/공감취소
* **URL**

  _/like/insert/:postNo/:userNo/:boardFlag_

* **Method**

  `POST`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|postNo|게시글 번호|INT|O|
|userNo|사용자 학번|INT|O|
|boardFlag|게시판 종류(0 : 과목게시판, 1 : 자유게시판, 2 : 학과게시판)|O|

* **Sample Call**
```
http://localhost:17394/like/insert/7/201739423
```

* **Success Response - (공감)**<br />

```
Code: 200
{
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 15,
    "serverStatus": 2,
    "warningCount": 0,
    "message": "",
    "protocol41": true,
    "changedRows": 0
}
```
* **Success Response - (공감취소)**<br />

```
Code: 200
{
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 0,
    "serverStatus": 34,
    "warningCount": 0,
    "message": "",
    "protocol41": true,
    "changedRows": 0
}
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
Content: { error : "null 값이 존재합니다." }

Code: 401 UNAUTHORIZED
Content: { error : "인증 실패" }