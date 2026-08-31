[HTML TAG] <br>
html : HTML 문서의 루트(최상위 요소)를 나타내므로 root 요소라고도 합니다. 다른 모든 요소는 이 요소의 자손이여야 합니다.<br>
head : 제목, 문서에 대한 기계판독기능(메타데이터) 포함<br>
link : 현재 문서와 리소스 간의 관계 지정 CSS에 연결<br>
meta : <bass>, <link>, <script>, <style>, <title> 메타데이터를 나타냄<br>
style : 스타일 정보 포함 CSS를 포함<br>
title : browser의 제목 표시줄 텍스트만 포함 요소 내의 태그 무시<br>
header : 소개 및 탐색에 도움주는 콘텐츠를 나타냄. 제목, 로고, 검색 폼, 작성자 이름 등 요소도 포함<br>
nav : 페이지 구획 나타냄 메뉴, 목차, 색인 예제 자주 쓰임<br>
hn : 구획 제목 h1~h6 순으로 h1이 가장 큼 h6은 가장 작음<br>
footer : 섹션의 작성자, 저작권 정보, 관련 문서 등의 내용 담음<br>
section : HTML 문서의 독립적 구획, 더 적합한 의미를 가진 요소가 없을때 사용<br>
article : 사이트 안에서 독립적으로 구분해 배포하거나 재사용 할수 있는 구획<br>
aside : 문서의 주요 내용과 간접적으로만 연관된 부분 나타냄 주로 사이드바<br>
div : 유동 콘텐츠의 일반 컨테이너 CSS를 사용하여 어떤식으로든 스타일을 지정할 때까지 콘텐츠나 레이아웃에 영향을 미치지 않음<br>
figure : 독립적인 콘텐츠 표현, <figcaption> 요소를 사용해 설명 붙임, 콘텐츠는 하나의 단위로 참조<br>
ul : 정령되지 않은 목록, 보통 불릿으로 표현<br>
ol : 정렬된 목록을 나타냄, 보통 숫자 목록으로 표현<br>
li : 목록의 항목을 나타냄, 반드시 정령, 바정령 목록 혹은 메뉴 안에 위치해야 함<br>
p : 하나의 문단을 나타냄<br>
a : href 특성을 통해 다른 페이지나 같은 페이지의 어느 위치, 파일, 이메일 주소와 그 외 다른 URL로 연결할 수 있는 하이퍼 링크 만듦<br>
br : 텍스트 안에 줄바꿈, 구분이 중요할 때 사용<br>
img : src를 활용해 문서에 이미지를 넣음<br>
video : 비디오 플레이백 지원하는 미디어 플레이어 문서에 삽입, <audio> 요소 사용자에 적합<br>

table : 행과 열로 이루어진 표를 나타냄<br>
caption : 표의 설명 또는 제목 나타냄<br>
thead : 테이블 열의 헤드를 정의 하는 일련의 열을 정의<br>
tbody : 표의 여러 행(<tr>)을 묶어 표 본문 구성<br>
tfoot : 테이블의 열을 요약하는 행들의 집합<br>
tr : 테이블의 셀 행을 정의, 다음 <td>(데이터 셀) 및 <th>(헤더 셀) 요소 혼합하여 행의 셀을 설정<br>
th : 테이블 셀 그룹의 헤더로 셀을 정의, 그 그룹의 정확한 특성은 scope 및 headers 속성으로 정의<br>
td : 데이터를 포함하는 표의 셀을 정의, 표 모델에 참여함<br>

button : 클릭 가능한 버튼 나타냄,<br>
form : 정보를 제출하기 위한 대화형 컨트롤을 포함하는 문서 구획을 나타냄<br>
input : 웹 기반 양식에 따라서 사용자의 데이터를 받을 수 있는 대화형 컨트롤 생성<br>
label : 사용자 인터페이스 항목의 설명을 나타냄<br>
select : 옵션 메뉴를 제공하는 컨트롤을 나타냅니다<br>
optgroup : <select> 요소의 옵션을 묶을 수 있습니다<br>
option : <select>, <optgroup>, <datalist> 요소의 항목 정의, option을 사용해 목록에서 하나의 항목 나타냄<br>
output : 웹 사이트나 앱에서 계산이나 사용자 행동의 결과를 삽입할 수 있는 컨테이너 요소<br>
progress : 어느 작업의 완료 정도를 나타냄, 주로 진행 표시줄 형태를 띔<br>
textarea : 멀티라인 일반 텍스트 편집 컨트롤 나타냅니다<br>


{CSS STYLE]<br>
CSS 선택자 : CSS속성 값을 적용하기 위해 어떤 HTML 요소를 선택해야 하는지 알려주는 요소<br>
background-color : 배경색 변경<br>
background-repeat : 배경 이미지 삽입 ex) url("bgimg.jpg")<br>
background-attachment : 배경 이미지가 스크롤될지 아니면 고정될지를 지정<br>
background- position : 배경 이미지의 시작 위치 설정<br>
color:DodgerBlue; : 글자색 변경<br>
border : 요소 테두리의 스타일, 너비 및 색상을 지정<br>
border-radius : 둥근 테두리 추가<br>
margin : 요소 테두리 바깥쪽에 요소 주변에 공간을 만드는데 사용<br>
padding : 요소 테두리 안쪽, 즉 요소의 콘텐츠 주변에 여백을 만드는데 사용<br>
height : 요소의 높이를 설정하는 데 사용<br>
width : 요소의 높이와 너비 설정하는 데 사용<br>
CSS 박스 모델 : 웹 디자인 및 레이아웃을 논할 때 사용<br>
content - 텍스트와 이미지가 표시되는 상자의 내용<br>
padding - 콘텐츠 주변에 여백을 만듦, 패팅은 투명<br>
border - 패딩과 콘텐츠를 둘러싸는 테두리임<br>
margin - 테두리 바깥쪽 영역을 비움, 여백은 투명<br>
color : 텍스트의 색상 설정<br>
text-align : 텍스트의 사로 정렬을 설정<br>
text-decoration : 텍스트에 장식선이 나타나는 모양을 제어하는데 사용<br>
text-style : 텍스트의 글꼴 스타일 지정, normal-정상적 표시, italic-이태릭체로 표시, oblique-텍스트가 기울어져 있습니다<br>
font-size : 텍스트/글꼴의 크기를 지정<br>
list-style : 단축 속성, 하나의 선언으로 목록의 모든 속성 설정<br>
position속성은 요소의 위치 지정 유형을 지정합니다, stactic-기본설정, relative-원래 위치를 기준으로 배치, fixed-뷰포트를 기준으로 지정, absolute-가까운 위치 지정됨 상위 요소에 상대적으로 배치, sticky-스크롤 위치에 따라 전환<br>
CSS 위치 조정 : left top right botton<br>
z-index : 위치 지정된 요소의 스택 순서를 지정<br>
overflow : 영역에 맞지 않을 정도로 큰 콘텐츠에 어떤 처리 할지 제어, visible-기본값, 오버플로 잘리지 않음, 콘텐츠 요소 바깥쪽에 렌더링<br>
hidden-넘치는 부분 잘림, 나머지 내용 숨김<br>
scroll-스크롤바가 추가, 모든 콘텐츠 보려면 스크롤<br>
auto-필요할때만 스크롤바 추가<br>
float속성은 요소가 컨테이너 내에서 어떻게 떠 있어야 하는지를 지정<br>

*Flexbox는 CSS Flexible Box Layout 모듈의 줄임말<br>
display로 설정된 부모(컨테이너) 요소flexinline-flex<br>
display:flex 반드시 또는 로부터 설정<br>
justify-content : 플렉스 항목을 가로 따라 정렬<br>
flex-direction : 플렉스 아이템의 표시방향 설정<br>
flex-wrap : 플렉스 항목이 줄바꿈될지 여부를 지정합니다.<br>
justify-content : 플렉스 아이템이 가로에서 공간을 제대로 사용하지 않으면 해당 아이템 정렬<br>
align-items : 세로방향으로 공간 제대로 사용하지 않으면 해당 아이템 정렬<br>
align-content : 여유 공간이 있고 줄바꿈될 때 라인 정렬<br>

*Grid는 행과 열을 모두 사용하는 2차원 레이아웃에 사용<br>
그리드 컨테이너는 열과 행으로 배열된 하나 이상의 그리드 항목<br>
display:grid 그리드 컨테이너가 됨<br>
grid-template-columns : 그리드의 열 개수와 너비를 정의함<br>
grid-template-row : 그리드 행 개수와 높이 정의<br>
grid-template-areas : 명명된 그리드 항목을 사용해 열과 행을 표시<br>
gap : 그리드 컨테이너에서 행과 열 사이의 공간을 간격 (또는 여백)이라고 함<br>
justify-content : 가로에서 사용 가능한 공간을 모두 사용 하지 않을 경우 그리드 콘텐츠를 정렬<br>
align-content : 세로에서 사용 가능한 공간을 모두 사용 하지 않을 경우 그리드 콘텐츠를 정렬<br>

@media 미디어 쿼리를 사용하면 웹 페이지를 표시하는 장치 또는 환경의 특성에 따라 스타일을 적용<br>
