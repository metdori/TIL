# KANT DAY 26

- index.html 파일 생성, 내용에 ! -> Tap = 기본 구조 자동 생성
- Extensions -> Live Preview (html 바로 보기), Prettier (코드 자동 줄맞춤, 줄바꿈)
- Setting -> Format On Save (저장할 때마다 코드 정리), Default Formatter -> Prettier (기본 정리도구 설정), Format On Type (한 줄을 마칠 때마다 코드 정리)
- index.html 우클릭 -> Show Preview (html 바로 보기)
- F5 -> html (코드를 웹 브라우저에서 실행)
- html 주석 = < ! --  주석  -- >
---
# HTML
- `<html lang="en">` = 파일 언어 설정
- `<head>` = 화면에 보이지 않는 페이지 설정 작성하는 태그
- `<meta charset="UTF-8" />` = 문자 인코딩 설정 (닫는 태그가 없을 경우 여는 태그 맨 뒤에 />)
- `<meta name="viewport" content="width=device-width, initial-scale=1.0" />` = name (설정할 항목 이름), viewport (화면 영역), initial-scale (초기 비율)
- `<title>` = 브라우저 탭 제목
- `<body>` = 화면에 보이는 실제 모든 내용
- `<h1>, <h2>` = 제목을 나타내는 태그 (heading), h1~h6
- `<p>` =  문단을 감싸는 태그 (paragraph), 위아래 여백
- `<br />` = 줄바꿈 태그 (break)
- `<hr />` = 수평선 태그 (horizontal rule)
- `<b>` = 글자 굵게 (시각적으로만, bold)
- `<strong>` = 글자 굵게 (시각적+의미적으로 강조)
- `<i>` = 글자 기울임 (시각적으로만, italic)
- `<em>` = 글자 기울임 (시각적+의미적으로 강조) emphasis
- `<span>` = 줄바꿈 없이 문장 감싸는 투명한 태그
- `<mark>` = 노란색 형광펜 표시
- `<u>` = 밑줄 (underline)
- `<img src="./images/luna.png" alt="내 사진" width="100">` = 이미지 삽입 (src=파일경로, alt=이미지 오류날 때 보이는 설명 글자, width=가로크기)
- '<a href="https://ko.wikipedia.org/" target="_blank">' = target 링크 클릭 시 어디서 열지, _blank = 새 창, _self = 현재 창, _parent = 내부창에 있을 때 외부창, _top = 최상위 창
- `<video src="https://test.mp4" width="600" autoplay muted loop></video>` = 동영상 삽입 (autoplay=자동재생, muted=음소거로 재생, loop=무한반복)
- `<ol type="i">` = 순서 목록 감싸는 태그 ( type="1" 숫자1~ ,type="a" 영어a~ , type="i" 로마숫자 i~ ) ordered list
- `<ul>` = 순서 목록 감싸는 태그, 글머리 기호(●)로 표시
- `<li>` = 순서 목록
- `<a>` = 하이퍼링크 태그 (anchor)
- `<form action="#" method="post">` = 사용자가 입력한 모든 데이터를 묶어서 서버로 전송하는 틀, action="#" 데이터를 서버 # 으로 보냄
method="post" 데이터를 보내는 방식 get VS post. get 주소창 뒤에 데이터 노출, post 주소창 뒤에 데이터 숨김
- `<label for="userNameId">이름*</label>` = 입력창 제목 설정하는 태그, for="~" 이름* 클릭하면 ~로 이동
- `<input type="text" id="userNameId" name="userName" placeholder="이름을 입력" required>` = 입력창 태그
text 일반 글자 입력창, password 비번 입력창(***로 표시), radio 중복불가능 선택 그룹, checkbox 중복가능 선택 그룹, date 날짜 캘린더 입력창, number 숫자만 입력창, email 이메일 형식창
id= 태그 고유 번호, name=데이터를 서버로 보낼 때 데이터명, placeholder=미입력 시 보이는 반투명 글자, required 필수 입력
- `<select>` = 클릭하면 목록이 아래로 펼쳐지는 드롭다운 선택 상자 생성
- `<option value="gmail.com" selected>gmail.com</option>` = <option> select 안에 들어가는 선택지, selected 기본 선택된 선택지
- `<textarea id="intro" name="intro" rows="5" cols="30" placeholder="자기소개 입력해주세요."></textarea>` = 긴 글 입력 상자 생성, rows=기본 세로 줄 수, cols=기본 가로 너비
- `<table border="2">` = 테이블 태그, border=테이블 테두리 굵기
- `<tr>` = 테이블 행 table row
- `<th>` = 테이블 제목 table header
- `<td>` = 테이블 데이터 table data
- 시맨틱 태그(Semantic Tag) 의미있는 태그 ex. header, nav, main, footer ...
- `<nav>` = 특정 위치로 이동하는 태그 nevigation
- `<a href="#about">` = href = <a> 태그 안에 클릭했을 때 목적기 주소 지정하는 태그 hypertext reference, # = 현재 페이지에서 해당 값 찾기
- `<main>` = <body> 안에서 헤더·푸터를 뺀 핵심 본문
- `<address>` = 연락처 정보 영역, 기본적으로 기울임꼴
- `<footer>` = 사이트 맨 아래쪽 마무리 영역 ex. 저작권 표시, 작성자 정보 ...
- `<small>` = 글자 크기 작게 만드는 태그
