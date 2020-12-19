## 개요
학과 공지사항을 조회, 검색하는 로직
- [공지사항 조회](#공지사항-조회)
- [공지사항 검색](#공지사항-검색)

## 공지사항 조회
* **URL**

  _/notice/read/:pageNum/:major_

* **Method**

  `GET`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|pageNum|가져올 페이지 번호(0부터 시작)|Int|O|
|major|사용자의 학과명|VARCHAR(30)|O|

* **Sample Call**
```
http://localhost:17394/notice/read/0/컴퓨터공학과
```

* **Success Response**<br />

```
Code: 200
Content: 
 * num : 0 일 경우 번호가 [공지]로 등록된 게시글
 * board_no은 실제 게시글과 연결되어질 URL에 사용된다.

[
    {
        "num": 0,
        "board_no": "1958",
        "title": "X-Design 경진대회 결과",
        "file": 0,
        "date": "2020-12-19",
        "view": "29"
    },
    {
        "num": 0,
        "board_no": "1957",
        "title": "2021-1학기 교내장학금 신청기간 안내",
        "file": 1,
        "date": "2020-12-16",
        "view": "143"
    },
    {
        "num": 0,
        "board_no": "1943",
        "title": "2020학년도 동계 외국어능력 졸업인증 대체프로그램 안내",
        "file": 1,
        "date": "2020-11-26",
        "view": "322"
    },
    {
        "num": "1882",
        "board_no": "1958",
        "title": "X-Design 경진대회 결과",
        "file": 0,
        "date": "2020-12-19",
        "view": "29"
    },
    {
        "num": "1881",
        "board_no": "1957",
        "title": "2021-1학기 교내장학금 신청기간 안내",
        "file": 1,
        "date": "2020-12-16",
        "view": "143"
    },
    {
        "num": "1880",
        "board_no": "1956",
        "title": "2020-2nd Semester Announcement of Grades and Correction peri...",
        "file": 0,
        "date": "2020-12-14",
        "view": "130"
    },
    {
        "num": "1879",
        "board_no": "1955",
        "title": "2020학년도 창의NTree 미참석자 과제제출",
        "file": 0,
        "date": "2020-12-11",
        "view": "82"
    },
    {
        "num": "1878",
        "board_no": "1954",
        "title": "[LINC+] 스마트에너지시스템 융합전공 학생 모집(예비3학년)",
        "file": 1,
        "date": "2020-12-11",
        "view": "32"
    },
    {
        "num": "1877",
        "board_no": "1953",
        "title": "2021-1학기 학석사연계과정 신청 안내",
        "file": 1,
        "date": "2020-12-10",
        "view": "78"
    },
    {
        "num": "1876",
        "board_no": "1952",
        "title": "2020학년도 학생창업자 현황조사 협조요청",
        "file": 1,
        "date": "2020-12-09",
        "view": "45"
    },
    {
        "num": "1875",
        "board_no": "1951",
        "title": "2020-전기 융합(연계)전공 자격신청서 제출 안내",
        "file": 1,
        "date": "2020-12-09",
        "view": "183"
    },
    {
        "num": "1874",
        "board_no": "1950",
        "title": "코로나19 교내특별장학금 추가 신청 안내(최종)",
        "file": 1,
        "date": "2020-12-08",
        "view": "59"
    },
    {
        "num": "1873",
        "board_no": "1949",
        "title": "2020년 재학생 교육만족도 조사 시행 안내",
        "file": 0,
        "date": "2020-12-07",
        "view": "75"
    }
]
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
Content: { error : "null 값이 존재합니다." }
```

## 공지사항 검색
* **URL**

  _/notice/read/:pageNum/:major/:search_

* **Method**

  `GET`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|pageNum|가져올 페이지 번호(0부터 시작)|Int|O|
|major|사용자의 학과명|VARCHAR(30)|O|
|search|검색할 단어|String|O|

* **Sample Call**
```
http://localhost:17394/notice/read/0/컴퓨터공학과/코로나
```

* **Success Response**<br />

```
Code: 200
Content: 
 * 0번 페이지에서는 번호가 [공지]로 등록된 게시글도 함께 불러와진다.

[
    {
        "num": 0,
        "board_no": "1958",
        "title": "X-Design 경진대회 결과",
        "file": 0,
        "date": "2020-12-19",
        "view": "29"
    },
    {
        "num": 0,
        "board_no": "1957",
        "title": "2021-1학기 교내장학금 신청기간 안내",
        "file": 1,
        "date": "2020-12-16",
        "view": "143"
    },
    {
        "num": 0,
        "board_no": "1943",
        "title": "2020학년도 동계 외국어능력 졸업인증 대체프로그램 안내",
        "file": 1,
        "date": "2020-11-26",
        "view": "322"
    },
    {
        "num": "5",
        "board_no": "1950",
        "title": "코로나19 교내특별장학금 추가 신청 안내(최종)",
        "file": 1,
        "date": "2020-12-08",
        "view": "59"
    },
    {
        "num": "4",
        "board_no": "1934",
        "title": "코로나19 교내특별장학금 추가 신청 안내",
        "file": 1,
        "date": "2020-11-17",
        "view": "276"
    },
    {
        "num": "3",
        "board_no": "1922",
        "title": "코로나19 교내특별장학금 신청기간 연장 안내",
        "file": 1,
        "date": "2020-11-09",
        "view": "284"
    },
    {
        "num": "2",
        "board_no": "1904",
        "title": "코로나19 교내특별장학금 시행 안내",
        "file": 1,
        "date": "2020-10-21",
        "view": "562"
    },
    {
        "num": "1",
        "board_no": "1860",
        "title": "20-1학기 코로나19 교내특별장학금 신청 추가 접수 안내(최종)",
        "file": 1,
        "date": "2020-08-31",
        "view": "668"
    }
]
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
Content: { error : "null 값이 존재합니다." }
```