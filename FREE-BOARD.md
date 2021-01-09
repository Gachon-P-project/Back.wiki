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

|post_title|게시글 제목|VARCHAR(60)|O|
  `POST`

*  **Data Params**

|이름|설명|타입|필수|
|---|---|---|---|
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