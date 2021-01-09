## 개요
사용자가 게시판을 사용하는 삽입, 조회, 수정, 삭제 로직
- [게시글 작성](#게시글-작성)
- [전체 게시글 조회](#전체-게시글-조회)
- [특정 게시글 조회](#특정-게시글-조회)
- [게시글 수정](#게시글-수정)
- [게시글 삭제](#게시글-삭제)

## 게시글 작성
* **URL**

  _/board/insert_

* **Method**

  `POST`

*  **Data Params**

|이름|설명|타입|필수|
|---|---|---|---|
|post_title|게시글 제목|VARCHAR(60)|O|
|post_contents|게시글 내용|VARCHAR(1000)|O|
|reply_yn|댓글 사용 유무(0 : 사용안함, 1: 사용)|VARCHAR(1)|O|
|major_name|사용자 학과|VARCHAR(30)|O|
|subject_name|과목명(0 : 학과게시판, 1 : 자유게시판)|VARCHAR(30)|O|
|professor_name|교수명(0 : 학과게시판, 1 : 자유게시판)|VARCHAR(30)|O|
|user_no|사용자 학번|INT(11)|O|
|board_flag|게시판 종류(0 : 과목게시판, 1 : 자유게시판, 2 : 학과게시판)|O|

* **Sample Call**
```
http://localhost:17394/board/insert
```

* **Data Input Exaple:**
```
{ 
    post_title : "게시글 작성 테스트 제목",
    post_contents : "게시글 작성 테스트 내용",
    reply_yn : "1",
    major_name : "컴퓨터공학과",
    subject_name : "컴퓨터공학개론",
    professor_name : "김진영",
    user_no : 201739423
}
```

* **Success Response**<br />

```
Code: 200
Content: { id : 12 }
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
Content: { error : "null 값이 존재합니다." }

Code: 401 UNAUTHORIZED
Content: { error : "인증 실패" }
```

## 전체 게시글 조회
* **URL**

  _/board/select/:subject/:professor/:userNo_

* **Method**

  `GET`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|subject|과목명|VARCHAR(30)|O|
|professor|교수명|VARCHAR(30)|O|
|userNo|사용자학번|INT(11)|O|


* **Sample Call**
```
http://localhost:17394/board/select/컴퓨터공학개론/김진영/201739412
```

* **Success Response**<br />

```
Code: 200
Content:
[
    {
        "post_no": 516,
        "post_title": "게시글 작성 테스트 제목",
        "post_contents": "게시글 작성 테스트 내용",
        "wrt_date": "2021. 1. 7. 오후 12:57:03",
        "reply_yn": "1",
        "major_name": "컴퓨터공학과",
        "subject_name": "컴퓨터공학개론",
        "professor_name": "김진영",
        "user_no": 201739423,
        "board_flag": "0",
        "nickname": "dddddun",
        "reply_cnt": 0,
        "like_cnt": 0,
        "like_user": 0
    }
]
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
Content: { error : "null 값이 존재합니다." }

Code: 401 UNAUTHORIZED
Content: { error : "인증 실패" }
```

## 특정 게시글 조회
* **URL**

  _/board/select/:subject/:professor/:userNo/search/:word_

* **Method**

  `GET`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|subject|과목명|VARCHAR(30)|O|
|professor|교수명|VARCHAR(30)|O|
|userNo|사용자학번|INT(11)|O|
|word|검색할 단어|String|O|


* **Sample Call**
```
http://localhost:17394/board/select/컴퓨터공학개론/김진영/search/게시판
```

* **Success Response**<br />

```
Code: 200
Content:
[
    {
        "post_no": 2,
        "post_title": "게시판 연결 테스트",
        "post_contents": "게시판 연결 테스트다.",
        "post_like": 0,
        "wrt_date": "2020-12-19T11:42:39.000Z",
        "reply_yn": "1",
        "major_name": "컴퓨터공학과",
        "subject_name": "컴퓨터공학개론",
        "professor_name": "김진영",
        "user_id": "jy11290",
        "reply_cnt": 0,
        "like_cnt": 6,
        "like_user": 1 (0 : 좋아요x, 1 : 좋아요o)
    }
]
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
Content: { error : "null 값이 존재합니다." }

Code: 401 UNAUTHORIZED
Content: { error : "인증 실패" }
```

## 게시글 수정
* **URL**

  _/board/update/:id_

* **Method**

  `PUT`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|id|선택한 게시글의 글 번호(전체 글 조회에서 post_no으로 받은 번호)|Int|O|

*  **Data Params**

|이름|설명|타입|필수|
|---|---|---|---|
|post_title|게시글 제목|VARCHAR(60)|O|
|post_contents|게시글 내용|VARCHAR(1000)|O|

* **Data Input Exaple:**
```
{ 
    "post_title" : "게시글 작성 테스트 제목",
    "post_contents" : "게시글 작성 테스트 내용",
    "reply_yn" : "1",
    "major_name" : "컴퓨터공학과",
    "subject_name" : "컴퓨터공학개론",
    "professor_name" : "김진영",
    "user_id" : "jy-kkkim"
}
```

* **Sample Call**
```
http://localhost:17394/board/update/2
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
    "message": "Rows matched: 1  Changed: 0  Warnings: 0",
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
```

## 게시글 삭제
* **URL**

  _/board/delete/:id_

* **Method**

  `DELETE`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|id|선택한 게시글의 글 번호(전체 글 조회에서 post_no으로 받은 번호)|Int|O|

* **Sample Call**
```
http://localhost:17394/board/delete/2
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

Code: 401 UNAUTHORIZED
Content: { error : "인증 실패" }
```