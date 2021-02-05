## 개요
학과 공지사항을 조회, 검색하는 로직
- [공지사항 조회](#공지사항-조회)
- [공지사항 검색](#공지사항-검색)
- [공지사항 게시물 선택](#공지사항-게시물-선택)
- [공지사항 게시물 선택_URL](#공지사항-게시물-선택_URL)

## 공지사항 조회
* **URL**

  _/notices/list/:page_num/:major_

* **Method**

  `GET`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|page_num|가져올 페이지 번호(0부터 시작)|Int|O|
|major|사용자의 학과명|VARCHAR(30)|O|

* **Sample Call**
```
http://localhost:17394/notices/list/0/컴퓨터공학과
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

  _/notices/list/:page_num/:major/:search_

* **Method**

  `GET`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|page_num|가져올 페이지 번호(0부터 시작)|Int|O|
|major|사용자의 학과명|VARCHAR(30)|O|
|search|검색할 단어|String|O|

* **Sample Call**
```
http://localhost:17394/notices/list/0/컴퓨터공학과/코로나
```

* **Success Response**<br />

```
Code: 200
Content: 
 * [공지]로 등록된 게시글은 제외된다.

[
    {
        "num": "5",
        "board_no": "1950",
        "title": "코로나19 교내특별장학금 추가 신청 안내(최종)",
        "file": 1,
        "date": "2020-12-08",
        "view": "68"
    },
    {
        "num": "4",
        "board_no": "1934",
        "title": "코로나19 교내특별장학금 추가 신청 안내",
        "file": 1,
        "date": "2020-11-17",
        "view": "283"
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
        "view": "585"
    },
    {
        "num": "1",
        "board_no": "1860",
        "title": "20-1학기 코로나19 교내특별장학금 신청 추가 접수 안내(최종)",
        "file": 1,
        "date": "2020-08-31",
        "view": "682"
    }
]
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
Content: { error : "null 값이 존재합니다." }
```

## 공지사항 게시물 선택
* **URL**

  _/notices/posting/:major/:board_no_

* **Method**

  `GET`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|major|사용자의 학과명|VARCHAR(30)|O|
|board_no|공지사항 조회에서 전달받은 board_no|Int|O|

* **Sample Call**
```
http://localhost:17394/notices/posting/컴퓨터공학과/1955
```

* **Success Response**<br />

```
<tbody>
	<tr>
		<th scope="row" class="th">첨부파일</th>
		<td colspan="3" class="td">

		</td>
	</tr>
	<tr>
		<td colspan="4" class="text">

			<p class="0"
				style="margin-right:5.0pt;text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:17.0pt">2020-</span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:17.0pt">전기 졸업대상자</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:17.0pt">(</span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:17.0pt">합격자</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:17.0pt">, </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:17.0pt">불합격자</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:17.0pt">) </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:17.0pt">안내문</span>
			</p>
			<p class="0" style="margin-right:5pt;word-break:keep-all;font-weight:bold;font-size:6pt">   <o:p></o:p>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:14.0pt">1. </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:14.0pt">졸업 합격자</span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">   </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">가</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">. </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">학위수여식일자</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">: 2021.02.25. (</span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">학위증 등 증명서 일자 </span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">2021.02.22.)</span>
			</p>
			<p class="0"
				style="margin-left:34.8pt;margin-right:5.0pt;text-indent:-34.8pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">   </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">나</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">. </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;letter-spacing:-0.1pt;font-size:11.0pt">코로나</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:-0.1pt;mso-text-raise:0pt;font-size:11.0pt">19 </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;letter-spacing:-0.1pt;font-size:11.0pt">정부 지침에 따라 변경이 발생되고 있어서</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:-0.1pt;mso-text-raise:0pt;font-size:11.0pt">, </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;letter-spacing:-0.1pt;font-size:11.0pt">관련 사항은 학교 홈페이지 공지사항을 확인 </span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">     </span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:14.0pt">2. </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:14.0pt">졸업 불합격자</span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">   </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">가</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">. </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">학점미달자 </span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">: </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">학점당 등록금 납부</span>
			</p>
			<p class="0" style="margin-right:5pt;word-break:keep-all">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">     </span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">- </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">계절학기</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">: </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">정규학기 수강자만 수강가능하며 계절학기 수강성적까지 반영하여                                    졸업사정 </span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">(</span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">휴학중일 경우 계절학기 수강불가</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">)</span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">     </span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">- </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">학점당 등록자는 수강포기 대상이 아님</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">(</span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt;color:#ff0000">수강포기 시 등록금 환불대상이 아님을 유의바람</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">)</span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">   </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">나</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">. </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">졸업인증탈락자</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">(</span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">해당학과</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">) </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">및 외국어졸업인증</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">(</span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">전체학과</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">)</span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">      </span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">- </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">다음 학기 졸업인증 신청서를 인증결과물과 함께 학과사무실에 제출</span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt"> </span><span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">       </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-hansi-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt">※ </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%">외국어졸업미인증자는 국제어학원팀</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt">(</span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%">연락처 내선 </span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt">5466, 5640)</span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%">에 확인 후 외국어 인증 서류 제출</span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">  </span><span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt"> </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">다</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">. </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">졸업논문 탈락자</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">(</span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">해당학과</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">)</span><span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt"> </span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">      </span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">- </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">학과에 다음학기 졸업시험 일정을 확인하고 졸업논문</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">(</span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">시험</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">, </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">작품</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">, </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">프로젝트 등</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">)</span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">에 응시</span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">   </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">라</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">. </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">졸업학점은 완료</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">, </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">졸업인증 미인증 또는 졸업논문탈락으로 최종 탈락한 학생</span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">      </span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">- </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">수강신청 미대상으로 등록대상이 아님</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">, </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">수강신청 불가</span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">  </span><span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt"> </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">마</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">. </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">미등록 휴학 </span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">: 2021.2.28. </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">까지</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-size:11.0pt">, </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">학기초과자는 등록휴학 불가</span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">   </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">바</span><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">. </span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">기</span><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">타 유의사항</span>
			</p>
			<p class="0"
				style="margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-size:11.0pt">      </span><u><span lang="EN-US" style="mso-fareast-font-family:굴림;font-family:굴림;mso-ascii-font-family:굴림;mso-font-width:95%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt;color:#ff0000">* </span></u><u><span style="font-family:굴림;mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt;color:#ff0000">재학년한 만료로 제적되는 일이 없도록 매학기 잔여학기를 반드시 확인바람</span></u>
			</p>
			<p class="0"
				style="line-height:150%;margin-right:5.0pt;tab-stops:left blank 0fpt left blank 30.0pt left blank 60.0pt left blank 90.0pt left blank 120.0pt left blank 150.0pt left blank 180.0pt left blank 210.0pt left blank 240.0pt left blank 270.0pt left blank 300.0pt left blank 330.0pt left blank 360.0pt left blank 390.0pt left blank 420.0pt left blank 450.0pt left blank 480.0pt left blank 510.0pt left blank 540.0pt left blank 570.0pt left blank 600.0pt left blank 630.0pt left blank 660.0pt left blank 690.0pt left blank 720.0pt left blank 750.0pt left blank 780.0pt left blank 810.0pt left blank 840.0pt left blank 870.0pt left blank 900.0pt left blank 930.0pt left blank 960.0pt left blank 990.0pt left blank 1020.0pt left blank 1050.0pt left blank 1080.0pt left blank 1110.0pt left blank 1140.0pt left blank 1170.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt;mso-font-width:95%;font-size:11.0pt">
				<span lang="EN-US" style="mso-fareast-font-family:굴림;mso-font-width:95%;font-weight:bold;font-size:11.0pt">       </span>
			</p>
			<table
				style="border-collapse:collapse;table-layout:fixed;border-top:none;border-left:none;border-bottom:none;border-right:none;mso-table-overlap:never">
				<tbody>
					<tr>
						<td style="width:109.56pt;height:30.48pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt;background:#b3c5f3"
							valign="middle">
							<p class="0"
								style="text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-weight:bold">졸업탈락사유</span>
							</p>
						</td>
						<td style="width:52.96pt;height:30.48pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt;background:#b3c5f3"
							valign="middle">
							<p class="0"
								style="line-height:120%;text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-weight:bold">수강신청</span>
							</p>
							<p class="0"
								style="line-height:120%;text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-weight:bold">대상</span></p>
						</td>
						<td style="width:52.96pt;height:30.48pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt;background:#b3c5f3"
							valign="middle">
							<p class="0"
								style="line-height:120%;text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-weight:bold">수강포기</span>
							</p>
							<p class="0"
								style="line-height:120%;text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-weight:bold">대상</span></p>
						</td>
						<td style="width:52.96pt;height:30.48pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt;background:#b3c5f3"
							valign="middle">
							<p class="0"
								style="text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-weight:bold">등록대상</span>
							</p>
						</td>
						<td style="width:52.96pt;height:30.48pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt;background:#b3c5f3"
							valign="middle">
							<p class="0"
								style="line-height:120%;text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-weight:bold">휴학가능대상</span>
							</p>
						</td>
						<td style="width:75.60pt;height:30.48pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt;background:#b3c5f3"
							valign="middle">
							<p class="0"
								style="text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-weight:bold">휴학신청기간</span>
							</p>
						</td>
						<td style="width:103.90pt;height:30.48pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt;background:#b3c5f3"
							valign="middle">
							<p class="0"
								style="text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-weight:bold">참고사항</span>
							</p>
						</td>
					</tr>
					<tr>
						<td style="width:109.56pt;height:50.07pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt;background:#fddfc7"
							valign="middle">
							<p class="0"
								style="text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-weight:bold">졸업학점 미달자</span>
							</p>
						</td>
						<td style="width:52.96pt;height:50.07pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt"
							valign="middle">
							<p class="0"
								style="line-height:120%;text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;mso-hansi-font-family:굴림체;mso-font-width:100%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold">○</span>
							</p>
						</td>
						<td style="width:52.96pt;height:50.07pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt"
							valign="middle">
							<p class="0"
								style="line-height:120%;text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span lang="EN-US" style="mso-fareast-font-family:굴림체;font-family:굴림체;mso-ascii-font-family:굴림체;mso-font-width:100%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">×</span>
							</p>
						</td>
						<td style="width:52.96pt;height:50.07pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt"
							valign="middle">
							<p class="0"
								style="line-height:120%;text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;mso-hansi-font-family:굴림체;mso-font-width:100%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold">○</span>
							</p>
						</td>
						<td style="width:52.96pt;height:50.07pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt"
							valign="middle">
							<p class="0"
								style="line-height:120%;text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;mso-hansi-font-family:굴림체;mso-font-width:100%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold">○</span>
							</p>
						</td>
						<td style="width:75.60pt;height:50.07pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt"
							valign="middle">
							<p class="0"
								style="text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-size:9.0pt">미등록 휴학기간에 휴학</span>
							</p>
						</td>
						<td style="width:103.90pt;height:50.07pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt"
							valign="middle">
							<p class="0" style="line-height:130%;word-break:keep-all">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-size:9.0pt">수강정정기간 이후 홈페이지에서 고지서  출력</span><span lang="EN-US" style="mso-fareast-font-family:굴림체;font-family:굴림체;mso-ascii-font-family:굴림체;mso-font-width:100%;letter-spacing:0pt;mso-text-raise:0pt;font-size:9.0pt">, </span><span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-size:9.0pt">학점 당 등록금 납부</span>
							</p>
						</td>
					</tr>
					<tr>
						<td style="width:109.56pt;height:61.80pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt;background:#fddfc7"
							valign="middle">
							<p class="0"
								style="text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-weight:bold">졸업학점은 완료</span><span lang="EN-US" style="mso-fareast-font-family:굴림체;font-family:굴림체;mso-ascii-font-family:굴림체;mso-font-width:100%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold">,</span>
							</p>
							<p class="0"
								style="text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-weight:bold">졸업인증 탈락 또는 졸업논문 탈락자</span>
							</p>
						</td>
						<td style="width:52.96pt;height:61.80pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt"
							valign="middle">
							<p class="0"
								style="line-height:120%;text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span lang="EN-US" style="mso-fareast-font-family:굴림체;font-family:굴림체;mso-ascii-font-family:굴림체;mso-font-width:100%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">×</span>
							</p>
						</td>
						<td style="width:52.96pt;height:61.80pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt"
							valign="middle">
							<p class="0"
								style="line-height:120%;text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span lang="EN-US" style="mso-fareast-font-family:굴림체;font-family:굴림체;mso-ascii-font-family:굴림체;mso-font-width:100%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">×</span>
							</p>
						</td>
						<td style="width:52.96pt;height:61.80pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt"
							valign="middle">
							<p class="0"
								style="line-height:120%;text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span lang="EN-US" style="mso-fareast-font-family:굴림체;font-family:굴림체;mso-ascii-font-family:굴림체;mso-font-width:100%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold;font-size:11.0pt">×</span>
							</p>
						</td>
						<td style="width:52.96pt;height:61.80pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt"
							valign="middle">
							<p class="0"
								style="text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;mso-hansi-font-family:굴림체;mso-font-width:100%;letter-spacing:0pt;mso-text-raise:0pt;font-weight:bold">○</span>
							</p>
						</td>
						<td style="width:75.60pt;height:61.80pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt"
							valign="middle">
							<p class="0"
								style="text-align:center;word-break:keep-all;tab-stops:left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 0fpt left blank 40.0pt left blank 80.0pt left blank 120.0pt left blank 160.0pt left blank 200.0pt left blank 240.0pt left blank 280.0pt left blank 320.0pt left blank 360.0pt left blank 400.0pt left blank 440.0pt left blank 480.0pt left blank 520.0pt left blank 560.0pt left blank 600.0pt left blank 640.0pt left blank 680.0pt left blank 720.0pt left blank 760.0pt left blank 800.0pt left blank 840.0pt left blank 880.0pt left blank 920.0pt left blank 960.0pt left blank 1000.0pt left blank 1040.0pt left blank 1080.0pt left blank 1120.0pt left blank 1160.0pt left blank 1200.0pt left blank 1240.0pt;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-size:9.0pt">미등록 휴학기간에 휴학</span>
							</p>
						</td>
						<td style="width:103.90pt;height:61.80pt;padding:1.41pt 5.10pt 1.41pt 5.10pt;border-top:solid #000000 0.28pt;border-left:solid #000000 0.28pt;border-bottom:solid #000000 0.28pt;border-right:solid #000000 0.28pt"
							valign="middle">
							<p class="0" style="line-height:130%;word-break:keep-all">
								<span style="font-family:굴림체;mso-fareast-font-family:굴림체;font-size:9.0pt">졸업학점 완료자는 수강 및 등록대상 아님</span>
							</p>
						</td>
					</tr>
				</tbody>
			</table>

		</td>
	</tr>
</tbody>
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
```

## 공지사항 게시물 선택_URL
* **URL**

  _/notices/posting/url/:major/:board_no_

* **Method**

  `GET`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|major|사용자의 학과명|VARCHAR(30)|O|
|board_no|공지사항 조회에서 전달받은 board_no|Int|O|

* **Sample Call**
```
http://localhost:17394/notices/posting/url/컴퓨터공학과/1955
```

* **Success Response**<br />

```
https://www.gachon.ac.kr/major/bbs.jsp?mode=view&boardType_seq=159&board_no=1955&approve=&secret=&answer=&branch=&searchopt=&searchword=&pageSize=10&pageNum=0
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
```
