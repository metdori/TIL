# KANT DAY 27

## HTML
- `<div>` = Division 요소를 묶는 상자
- `<link rel="stylesheet" href="css/style.css" />` = 외부파일을 html에 연결, rel(relationship) 연결하는 파일형식 설명, href = 연결할 파일 위치
### CSS (Cascading Style Sheets)
- `display: flex` = 가로 한 줄로 정렬
- `display: block` = 새 줄에서 시작하며 각각 한 줄 전체를 차지
- `display: inline` = 글자처럼 옆으로 이어지고 width와 height 적용 불가능
- `display: inline-block` = 글자처럼 옆으로 이어지고 width와 height 적용 가능
- `display: grid` = 행과 열(2차원)로 배치
- `display: none` = 요소가 사라지고 자리 차지 X
- `gap: 8px` = 자식들 사이 간격 설정
- `justify-content: space-between` = 가로 위치, 첫 항목은 왼쪽 끝, 끝 항목은 오른쪽 끝으로 남는 공간은 가운데
- `align-items: center` = 세로 위치, 가운데 정렬
- `height: 200px` = 상자 높이 설정
- `background: #0000ff` = 상자 배경 색 설정
- `padding: 10px` = 안쪽 여백(글자와 상자 테두리 사이) 간격 설정
- `border: 4px solid #1d64b0` = 테두리 선 설정(solid = 실선, dotted = 점선, dashed = 파선, double = 두 줄, none = 테두리 X
- `margin: 30px` = 테두리 바깥 여백 설정
- `nav a {}` = 공백으로 이어 쓰면 nav 안에 있는 모든 a 를 대상으로 지정
- `nav > ul > li {}` = 공백 말고 > 사용하면 바로 아래 해당 자식만 대상으로 지정
- `nav a:hover {}` = 콜론 : 붙으면 요소의 상태 의미, nav 안에 a 를 hover(마우스 위에 올렸을 때)한 상태일 때를 대상으로 지정
- `line-height: 1.5` = 한 줄이 지하는 높이 설정
- `border-radius: 10px` = 테두리 반지름 10px만큼 둥글게 설정
- `text-decoration: none` = 글자 장식 삭제
- `text-decoration: underline` = 글자 밑줄 장식 추가
- `text-align: center` = 글자 가로 가운데 정
- `margin-right: 10px` = 요소 오른쪽 여백 설
- `border-bottom: 1px solid` = 아래쪽 테두리만 설
- `gap: 1rem` = 최상위 html 글자 크기를 기준으로 하는 단위 rem, 기본적으로 1rem = 16px
- `flex-wrap: wrap` = 공간이 부족하면 다음 줄로 넘, flex-wrap = 남은 공간이 없으면 어떻게 할지, flex = 다음 줄로 넘김
- `flex: 1 1 100px` = 1 or 0 중에 남은 공간이 있으면 늘릴지, 1 or 0 중에 공간이 모자라면 줄일지, 100px 시작 크기 설정
### grid (표로 나눠서 요소를 배치하는 CSS 레이아웃 방식)
```html
      .page {
        display: grid;
        grid-template-columns: 100px 1fr 80px; /* 컬럼 */
        grid-template-rows: auto 1fr auto; /* 로우 */
        grid-template-areas:
          "header header header"
          "nav main aside"
          "footer footer footer";
        min-height: 100dvh; /* 주소창의 높이 포함한 화면 크기 */
        gap: 10px;
      }
```
- `display: grid` = grid 컨테이너로 배치
- `grid-template-columns: 100px 1fr 80px` = 열의 개수와 너비를 정함, 총 3열, 각 너비=100px, 나머지 너비, 80px, fr(fraction)=남은 공간을 비율로 나누는 단위
- `grid-template-rows: auto 1fr auto` = 행의 개수와 높이를 정함, 총 3행, 각 높이=내용만큼, 남은 높이, 내용만큼
- `grid-template-areas` = 칸에 이름을 붙여 배치도 생성
- `min-height: 100dvh` = 최소 높이를 보이는 화면 높이로 설정, dvh=Dynamic Viewport Height, 화면 높이 전체의 100%=100dvh
- `.page > * {}` = 바로 밑 모든 자식 요소들에 적용 (바로 밑에 전체만 적용됨)
- `.page * {}` = 밑 모든 자식 요소들에 적용 (밑에 밑에 밑까지 전체 다 적용됨)
