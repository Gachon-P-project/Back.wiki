## 개요
게시글의 댓글을 생성, 조회, 수정, 삭제하는 로직
- [댓글 작성](#댓글-작성)
- [대댓글 작성](#대댓글-작성)
- [전체 댓글 조회](#전체-댓글-조회)
- ~~[댓글 수정](#댓글-수정)~~
- ~~[대댓글 수정](#대댓글-수정)~~
- [댓글 삭제](#댓글-삭제)
- [대댓글 삭제](#대댓글-삭제)

## 댓글 작성
* **URL**

  _/reply/insert/:user/:post_

* **Method**

  `POST`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|user|사용자 학번|Int|O|
|post|게시글 번호|Int|O|

*  **Data Params**

|이름|설명|타입|필수|
|---|---|---|---|
|reply_contents|댓글 내용|VARCHAR(150)|O|

* **Sample Call**
```
http://localhost:17394/reply/insert/201739412/3
```

* **Data Input Exaple:**
```
{ 
    "reply_contents" : "첫 번째 댓글입니다!!"
}
```

* **Success Response**<br />

```
Code: 200
Content:
{
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 4,
    "serverStatus": 2,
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
```

## 대댓글 작성
* **URL**

  _"/insert/rereply/:userNo/:postNo/:replyNo_

* **Method**

  `POST`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|userNo|사용자 학번|Int|O|
|postNo|게시글 번호|Int|O|
|replyNo|댓글 번호|Int|O|

*  **Data Params**

|이름|설명|타입|필수|
|---|---|---|---|
|reply_contents|댓글 내용|VARCHAR(150)|O|

* **Sample Call**
```
http://localhost:17394/reply/insert/rereply/201739412/3/8
```

* **Data Input Exaple:**
```
{ 
    "reply_contents" : "대댓글입니다!!"
}
```

* **Success Response**<br />

```
Code: 200
Content:
{
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 4,
    "serverStatus": 2,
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
```

## 전체 댓글 조회
* **URL**

  _/reply/read/:post_

* **Method**

  `GET`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|post|게시글 번호|Int|O|

* **Sample Call**
```
http://localhost:17394/reply/read/3
```

* **Success Response**<br />

```
Code: 200
Content: 
[
    {
        "reply_no": 4,
        "reply_contents": "첫 번째 댓글입니다!!",
        "wrt_date": "2020-12-19T15:35:57.000Z",
        "reply_like": 0,
        "user_id": "jy11290",
        "post_no": 3
    }
]
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
Content: { error : "null 값이 존재합니다." }
```

## 댓글 수정
* **URL**

  _/reply/update/:id_

* **Method**

  `PUT`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|id|댓글 번호(전체 댓글 조회 시 reply_no로 전달되는 값)|Int|O|

*  **Data Params**

|이름|설명|타입|필수|
|---|---|---|---|
|reply_contents|댓글 내용|VARCHAR(150)|O|

* **Sample Call**
```
http://localhost:17394/reply/update/3
```

* **Data Input Exaple:**
```
{ 
    "reply_contents" : "댓글 수정 테스트!!"
}
```

* **Success Response**<br />

```
Code: 200
Content: 
{
    "fieldCount": 0,
    "affectedRows": 0,
    "insertId": 0,
    "serverStatus": 2,
    "warningCount": 0,
    "message": "(Rows matched: 0  Changed: 0  Warnings: 0",
    "protocol41": true,
    "changedRows": 0
}
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
Content: { error : "null 값이 존재합니다." }
```

## 대댓글 수정
* **URL**

  _/reply/update/rereply/:id_

* **Method**

  `PUT`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|id|댓글 번호(전체 댓글 조회 시 reply_no로 전달되는 값)|Int|O|

*  **Data Params**

|이름|설명|타입|필수|
|---|---|---|---|
|reply_contents|댓글 내용|VARCHAR(150)|O|

* **Sample Call**
```
http://localhost:17394/reply/update/rereply/3
```

* **Data Input Exaple:**
```
{ 
    "reply_contents" : "대댓글 수정 테스트!!"
}
```

* **Success Response**<br />

```
Code: 200
Content: 
{
    "fieldCount": 0,
    "affectedRows": 0,
    "insertId": 0,
    "serverStatus": 2,
    "warningCount": 0,
    "message": "(Rows matched: 0  Changed: 0  Warnings: 0",
    "protocol41": true,
    "changedRows": 0
}
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
Content: { error : "null 값이 존재합니다." }
```


## 댓글 삭제
* **URL**

  _/reply/delete/:bundleId_

* **Method**

  `DELETE`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|bundleId|그룹아이디(댓글과 대댓글을 그루핑하는 값)|Int|O|

* **Sample Call**
```
http://localhost:17394/reply/delete/26
```

* **Success Response**<br />

```
Code: 200
Content:
{
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 0,
    "serverStatus": 2,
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
```

## 대댓글 삭제
* **URL**

  _/reply/delete/rereply/:replyNo_

* **Method**

  `DELETE`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|replyNo|댓글 번호|Int|O|

* **Sample Call**
```
http://localhost:17394/reply/delete/rereply/5
```

* **Success Response**<br />

```
Code: 200
Content:
{
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 0,
    "serverStatus": 2,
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
```