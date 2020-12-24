## 개요
사용자 등록, 외부 API와 연동하여 등록된 사용자인지 확인, 사용자 정보 조회, 시간표 조회를 수행하는 로직
- [사용자 등록](#사용자-등록)
- [사용자 확인 및 조회](#사용자-확인-및-조회)
- [시간표 조회](#시간표-조회)
- [닉네임 중복확인](#닉네임-중복확인)

## 사용자 등록
* **URL**

  _/user/add_

* **Method**

  `POST`

*  **Data Params**

|이름|설명|타입|필수|
|---|---|---|---|
|user_no|사용자 학번|Int|O|
|user_id|사용자 ID|VARCHAR(20)|O|
|user_name|사용자 이름|VARCHAR(20)|O|
|nickname|사용자 닉네임|VARCHAR(10)|O|
|user_major|사용자 학과|VARCHAR(30)|O|

* **Sample Call**
```
http://localhost:17394/user/add
```

* **Data Input Exaple:**
```
{ 
    "user_no" : 201739400,
    "user_id" : "user_test",
    "user_name": "테스트",
    "nickname" : "테스트계정이다",
    "user_major": "컴퓨터공학과"
}
```

* **Success Response**<br />

```
Code: 200
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
```

## 사용자 확인 및 조회
* **URL**

  _/user/info_

* **Method**

  `POST`

*  **Data Params**

|이름|설명|타입|필수|
|---|---|---|---|
|id|사용자 ID|String|O|
|pwd|사용자 Password|String|O|

* **Sample Call**
```
http://localhost:17394/user/info
```

* **Data Input Exaple:**
```
{ 
    "id" : "GACHON_ID",
    "pwd" : "GACHON_PWD"
}
```

* **Success Response**<br />

```
* 등록된 사용자일 경우
{
    "code": 200,
    "data": {
        "user_no": "201739412",
        "user_id": "jy11290",
        "user_name": "김진영",
        "user_major": "컴퓨터공학과",
        "nickname": "jy-kkkim"
    }
}

* 등록되지 않은 사용자일 경우
{
    "code": 204,
    "data": {
        "user_no": "201739412",
        "user_id": "jy11290",
        "user_name": "김진영",
        "user_major": "컴퓨터공학과"
    }
}
```

* **Error Response**<br />

```
* 로그인 실패
{ "ID/PW를 확인하세요." }

* 서버 연결 실패
{ "DB 연결 오류" }
```

## 시간표 조회
* **URL**

  _/user/timetable/:user_no/:year/:sem_

* **Method**

  `GET`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|user_no|사용자 학번|String|O|
|year|조회할 년도|String|O|
|sem|조회할 학기(10: 1학기, 11: 여름학기, 20: 2학기, 21: 겨울학기)|String|O|

* **Sample Call**
```
http://localhost:17394/user/timetable/201739412/2020/20
```

* **Success Response**<br />

```
[
    {
        "day": "월요일 MONDAY",
        "data": [
            {
                "subject": "창업과 기업가정신 / 비전타워-B201 /  최창명",
                "time": "1100 ~ 1150"
            },
            {
                "subject": "창업과 기업가정신 / 비전타워-B201 /  최창명",
                "time": "1200 ~ 1250"
            },
            {
                "subject": "컴퓨터구조 / IT대학-602 /  이상순",
                "time": "1430 ~ 1545"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "1825 ~ 1915"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "1920 ~ 2010"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "2015 ~ 2105"
            },
            {
                "subject": "컴퓨터구조 / IT대학-602 /  이상순",
                "time": "1600 ~ 1715"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "1825 ~ 1915"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "1920 ~ 2010"
            },
            {
                "subject": "대기업·중견기업 취업 준비전략 / 가천관-B101 /  조진수",
                "time": "1300 ~ 1350"
            },
            {
                "subject": "대기업·중견기업 취업 준비전략 / 가천관-B101 /  조진수",
                "time": "1400 ~ 1450"
            }
        ]
    },
    {
        "day": "화요일 TUESDAY",
        "data": [
            {
                "subject": "창업과 기업가정신 / 비전타워-B201 /  최창명",
                "time": "1100 ~ 1150"
            },
            {
                "subject": "창업과 기업가정신 / 비전타워-B201 /  최창명",
                "time": "1200 ~ 1250"
            },
            {
                "subject": "컴퓨터구조 / IT대학-602 /  이상순",
                "time": "1430 ~ 1545"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "1825 ~ 1915"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "1920 ~ 2010"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "2015 ~ 2105"
            },
            {
                "subject": "컴퓨터구조 / IT대학-602 /  이상순",
                "time": "1600 ~ 1715"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "1825 ~ 1915"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "1920 ~ 2010"
            },
            {
                "subject": "대기업·중견기업 취업 준비전략 / 가천관-B101 /  조진수",
                "time": "1300 ~ 1350"
            },
            {
                "subject": "대기업·중견기업 취업 준비전략 / 가천관-B101 /  조진수",
                "time": "1400 ~ 1450"
            }
        ]
    },
    {
        "day": "수요일 WEDNESDAY",
        "data": [
            {
                "subject": "창업과 기업가정신 / 비전타워-B201 /  최창명",
                "time": "1100 ~ 1150"
            },
            {
                "subject": "창업과 기업가정신 / 비전타워-B201 /  최창명",
                "time": "1200 ~ 1250"
            },
            {
                "subject": "컴퓨터구조 / IT대학-602 /  이상순",
                "time": "1430 ~ 1545"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "1825 ~ 1915"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "1920 ~ 2010"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "2015 ~ 2105"
            },
            {
                "subject": "컴퓨터구조 / IT대학-602 /  이상순",
                "time": "1600 ~ 1715"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "1825 ~ 1915"
            },
            {
                "subject": "종합프로젝트 / IT대학-502 /  임준식",
                "time": "1920 ~ 2010"
            },
            {
                "subject": "대기업·중견기업 취업 준비전략 / 가천관-B101 /  조진수",
                "time": "1300 ~ 1350"
            },
            {
                "subject": "대기업·중견기업 취업 준비전략 / 가천관-B101 /  조진수",
                "time": "1400 ~ 1450"
            }
        ]
    }
]
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
```

## 닉네임 중복확인
* **URL**

  _/user/nickname_chk/:nickname_

* **Method**

  `GET`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|nickname|사용할 닉네임|String|O|

* **Sample Call**
```
http://localhost:17394/user/nickname_chk/테스트계정이다2
```

* **Success Response**<br />

```
* 사용 가능
"사용가능한 닉네임 입니다."

* 사용 불가능
"이미 등록된 닉네임 입니다."
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
```