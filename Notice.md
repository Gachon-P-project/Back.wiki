## 개요
학과 공지사항을 조회, 검색하는 로직
- [공지사항 조회](#공지사항-조회)
- [공지사항 검색](#공지사항-검색)
- [공지사항 게시글 선택](#공지사항 게시글 선택)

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

## 공지사항 게시글 선택
* **URL**

  _/notice/posting/:major/:board_no_

* **Method**

  `GET`

*  **URL Params**

|이름|설명|타입|필수|
|---|---|---|---|
|major|사용자의 학과명|VARCHAR(30)|O|
|board_no|공지사항 조회에서 전달받은 board_no|Int|O|

* **Sample Call**
```
http://localhost:17394/notice/posting/컴퓨터공학과/1955
```

* **Success Response**<br />

```
<table class="view"
	summary="&#xBC88;&#xD638;,&#xC81C;&#xBAA9;,&#xC791;&#xC131;&#xC790;,&#xC791;&#xC131;&#xC77C;,&#xC870;&#xD68C;&#xC218;,&#xCCA8;&#xBD80;&#xC758; &#xB300;&#xD55C; &#xB0B4;&#xC6A9;&#xC744; &#xBCF4;&#xC2E4; &#xC218; &#xC788;&#xC2B5;&#xB2C8;&#xB2E4;.">
	<!--해당게시판 내용을 붙여야함-->
	<caption>&#xC0C1;&#xC138;&#xBCF4;&#xAE30;</caption>
	<!--해당게시판 제목을 붙여야함-->
	<colgroup>
		<col width="70px">
		<col width="350px">
		<col width="70px">
		<col>
	</colgroup>
	<tbody>
		<tr>
			<th scope="row" class="th tit">&#xC81C;&#xBAA9;</th>
			<td colspan="3" class="td tit">

				2020&#xD559;&#xB144;&#xB3C4; &#xCC3D;&#xC758;NTree &#xBBF8;&#xCC38;&#xC11D;&#xC790;
				&#xACFC;&#xC81C;&#xC81C;&#xCD9C;
			</td>
		</tr>

		<tr>
			<th scope="row" class="th">&#xC791;&#xC131;&#xC790;</th>
			<td class="td">
				&#xCEF4;&#xD4E8;&#xD130;&#xACF5;&#xD559;&#xACFC;

			</td>
			<th scope="row" class="th">&#xC870;&#xD68C;&#xC218;</th>
			<td class="td"> 97</td>
		</tr>
		<tr>
			<th scope="row" class="th">&#xC791;&#xC131;&#xC77C;</th>
			<td colspan="3" class="td">

				2020-12-11 14:14:49

			</td>
		</tr>









		<tr>
			<th scope="row" class="th">&#xB313;&#xAE00; &#xC218;</th>
			<td colspan="3" class="td"> 0</td>
		</tr>





		<tr>
			<th scope="row" class="th">&#xCCA8;&#xBD80;&#xD30C;&#xC77C;</th>
			<td colspan="3" class="td">

			</td>
		</tr>


		<tr>
			<td colspan="4" class="text">

				<font face="&#xAD74;&#xB9BC;">
					<span style="font-family: &#xB098;&#xB214;&#xBA85;&#xC870;; font-size: 11pt;">&#xAC00;</span><span lang="EN-US" style="letter-spacing: 0pt; font-size: 11pt;">. </span><span lang="EN-US" style="color: rgb(0, 0, 255); letter-spacing: 0pt; font-size: 11pt; font-weight: bold;">&#x201C;</span><span style="color: rgb(0, 0, 255); font-size: 11pt; font-weight: bold;">&#xCC3D;&#xC758; </span><span lang="EN-US" style="color: rgb(0, 0, 255); letter-spacing: 0pt; font-size: 11pt; font-weight: bold;">NTree&#x201D; </span><span style="color: rgb(0, 0, 255); font-size: 11pt; font-weight: bold;">&#xBBF8;&#xB300;&#xC0C1;&#xC790;</span><span lang="EN-US" style="color: rgb(0, 0, 255); letter-spacing: 0pt; font-size: 11pt; font-weight: bold;">: 20</span><span style="color: rgb(0, 0, 255); font-size: 11pt; font-weight: bold;">&#xD559;&#xBC88; &#xC774;&#xC804; &#xD559;&#xC0DD;</span><span lang="EN-US" style="color: rgb(0, 0, 255); letter-spacing: 0pt; font-size: 11pt; font-weight: bold;">, </span><span style="color: rgb(0, 0, 255); font-size: 11pt; font-weight: bold;">&#xC678;&#xAD6D;&#xC778; &#xD559;&#xC0DD;\</span><span lang="EN-US" style="color: rgb(0, 0, 255); letter-spacing: 0pt; font-size: 11pt; font-weight: bold;"></span>
				</font>
				<p class="gmail-0"><span lang="EN-US" style="font-size: 11pt;"></span>
					<font face="&#xAD74;&#xB9BC;">
						<span style="font-size: 11pt;">&#xB098;</span><span lang="EN-US" style="letter-spacing: 0pt; font-size: 11pt;">. </span><u><span style="color: rgb(0, 0, 255); font-size: 11pt; font-weight: bold;">&#xCC98;&#xB9AC;&#xBC29;&#xC548;</span></u><u><span lang="EN-US" style="color: rgb(0, 0, 255); letter-spacing: 0pt; font-size: 11pt; font-weight: bold;">: &#xB2F4;&#xB2F9;&#xAD50;&#xC218;&#xC5D0;&#xAC8C;&#xA0;</span></u><u><span style="color: rgb(0, 0, 255); font-size: 11pt; font-weight: bold;">&#xAC1C;&#xBCC4; &#xACFC;&#xC81C; &#xC548;&#xB0B4; &#xBC0F; &#xCC44;&#xC810;&#xD558;&#xC5EC; &#xC131;&#xC801; &#xBC18;&#xC601;</span></u>
					</font>
				</p>
				<p class="gmail-0"><span lang="EN-US" style="font-size: 11pt;"></span></p>
				<table style="border-collapse: collapse; table-layout: fixed;">
					<tbody>
						<tr>
							<td valign="middle"
								style="background: rgb(193, 214, 237); padding: 1.41pt 5.1pt; border: 0.28pt solid rgb(0, 0, 0); border-image: none; width: 116.09pt; height: 20.48pt;">
								<p class="gmail-0"
									style="text-align: center; line-height: 130%; -ms-word-break: keep-all;">
									<span style="font-size: 12pt; font-weight: bold;"><font face="&#xAD74;&#xB9BC;">&#xAD6C;&#xBD84;</font></span>
								</p>
							</td>
							<td valign="middle"
								style="background: rgb(193, 214, 237); padding: 1.41pt 5.1pt; border: 0.28pt solid rgb(0, 0, 0); border-image: none; width: 223.6pt; height: 20.48pt;">
								<p class="gmail-0"
									style="text-align: center; line-height: 130%; -ms-word-break: keep-all;">
									<span style="font-size: 12pt; font-weight: bold;"><font face="&#xAD74;&#xB9BC;">&#xC138;&#xBD80; &#xB0B4;&#xC6A9;</font></span>
								</p>
							</td>
							<td valign="middle"
								style="background: rgb(193, 214, 237); padding: 1.41pt 5.1pt; border: 0.28pt solid rgb(0, 0, 0); border-image: none; width: 113.23pt; height: 20.48pt;">
								<p class="gmail-0"
									style="text-align: center; line-height: 130%; -ms-word-break: keep-all;">
									<span style="font-size: 12pt; font-weight: bold;"><font face="&#xAD74;&#xB9BC;">&#xB2F4;&#xB2F9;&#xC790;</font></span>
								</p>
							</td>
						</tr>
						<tr>
							<td valign="middle"
								style="background: rgb(193, 214, 237); padding: 1.41pt 5.1pt; border: 0.28pt solid rgb(0, 0, 0); border-image: none; width: 116.09pt; height: 18.48pt;">
								<p class="gmail-0"
									style="text-align: center; line-height: 130%; -ms-word-break: keep-all;">
									<font face="&#xAD74;&#xB9BC;">
										<span lang="EN-US" style="letter-spacing: 0pt; font-size: 12pt; font-weight: bold;">20</span><span style="font-size: 12pt; font-weight: bold;">&#xD559;&#xBC88; &#xC774;&#xC804; &#xD559;&#xC0DD;</span>
									</font>
								</p>
							</td>
							<td valign="middle"
								style="padding: 1.41pt 5.1pt; border: 0.28pt solid rgb(0, 0, 0); border-image: none; width: 223.6pt; height: 18.48pt;">
								<p class="gmail-0" style="line-height: 130%;">
									<font face="&#xAD74;&#xB9BC;">
										<span lang="EN-US" style="letter-spacing: 0pt;">- </span>&#xB3C5;&#xD6C4;&#xAC10;
										<span lang="EN-US" style="letter-spacing: 0pt;">1</span>&#xD3B8;</font>
								</p>
							</td>
							<td valign="middle"
								style="padding: 1.41pt 5.1pt; border: 0.28pt solid rgb(0, 0, 0); border-image: none; width: 113.23pt; height: 18.48pt;">
								<p class="gmail-0"
									style="text-align: center; line-height: 130%; -ms-word-break: keep-all;">
									<font face="&#xAD74;&#xB9BC;">&#xACFC;&#xBAA9; &#xB2F4;&#xB2F9; &#xAD50;&#xC218;
									</font>
								</p>
							</td>
						</tr>
						<tr>
							<td valign="middle"
								style="background: rgb(193, 214, 237); padding: 1.41pt 5.1pt; border: 0.28pt solid rgb(0, 0, 0); border-image: none; width: 116.09pt; height: 18.48pt;">
								<p class="gmail-0"
									style="text-align: center; line-height: 130%; -ms-word-break: keep-all;">
									<span style="font-size: 12pt; font-weight: bold;"><font face="&#xAD74;&#xB9BC;">&#xC815;&#xC6D0;&#xC678; &#xC678;&#xAD6D;&#xC778; &#xD559;&#xC0DD;</font></span>
								</p>
							</td>
							<td valign="middle"
								style="padding: 1.41pt 5.1pt; border: 0.28pt solid rgb(0, 0, 0); border-image: none; width: 223.6pt; height: 18.48pt;">
								<p class="gmail-0" style="line-height: 130%;">
									<font face="&#xAD74;&#xB9BC;">
										<span lang="EN-US" style="letter-spacing: 0pt;">- </span>&#xD559;&#xAD50;<span lang="EN-US" style="letter-spacing: 0pt;">, </span>&#xD559;&#xACFC;
										&#xC18C;&#xAC1C;
										&#xC790;&#xB8CC;<span lang="EN-US" style="letter-spacing: 0pt;">(PPT, 10</span>&#xC7A5;
										&#xB0B4;&#xC678;<span lang="EN-US" style="letter-spacing: 0pt;">) </span>&#xC791;&#xC131;
									</font>
								</p>
							</td>
							<td valign="middle"
								style="padding: 1.41pt 5.1pt; border: 0.28pt solid rgb(0, 0, 0); border-image: none; width: 113.23pt; height: 18.48pt;">
								<p class="gmail-0"
									style="text-align: center; line-height: 130%; -ms-word-break: keep-all;">
									<span style="font-family: &#xB098;&#xB214;&#xBA85;&#xC870;;"><font face="&#xAD74;&#xB9BC;">&#xACFC;&#xBAA9; &#xB2F4;&#xB2F9; &#xAD50;&#xC218;</font></span>
								</p>
							</td>
						</tr>
					</tbody>
				</table>
				<p>&#xA0;</p>
				<p class="gmail-0">&#xA0;</p>
				<p class="gmail-0">&#xA0;</p>
				<p class="gmail-0" style="text-align: center;">&#xA0;</p>

			</td>
		</tr>

	</tbody>
</table>

<div class="foot">
	<dl>
		<dt>&#xC774;&#xC804;&#xAE00;</dt>
		<dd>
			<a
				href="bbs.jsp?mode=view&amp;boardType_seq=159&amp;board_no=1956&amp;approve=&amp;secret=&amp;answer=&amp;branch=&amp;searchopt=&amp;searchword=&amp;pageSize=10&amp;pageNum=0">2020-2nd
				Semester Announcement of Grades and Correction period Guide</a>

		</dd>
	</dl>
	<dl>
		<dt>&#xB2E4;&#xC74C;&#xAE00;</dt>
		<dd>
			<a
				href="bbs.jsp?mode=view&amp;boardType_seq=159&amp;board_no=1954&amp;approve=&amp;secret=&amp;answer=&amp;branch=&amp;searchopt=&amp;searchword=&amp;pageSize=10&amp;pageNum=0">[LINC+]
				&#xC2A4;&#xB9C8;&#xD2B8;&#xC5D0;&#xB108;&#xC9C0;&#xC2DC;&#xC2A4;&#xD15C;
				&#xC735;&#xD569;&#xC804;&#xACF5; &#xD559;&#xC0DD;
				&#xBAA8;&#xC9D1;(&#xC608;&#xBE44;3&#xD559;&#xB144;)</a>

		</dd>
	</dl>
</div>
<!--//foot-->
```

* **Error Response**<br />

```
Code: 400 BAD REQUEST
```
