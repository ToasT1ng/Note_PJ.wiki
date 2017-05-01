# Home 
* draft.js 를 사용한 에디터 구현
* 텍스트 꾸미기 가능(Bold,Italic,Underline,Monospace)
* 목차 기능
* 검색 기능 및 사이드 메뉴 추가 예정
* mongoDB와 연동시켜 저장만 가능 - 저장할 때 작성 메모를 함수 이용해 객체 파일로 내보내고, 그 파일을 json형태로 변환해 db에 저장한다
* 상단바를 통해 다른 메뉴로 이동
* 단축기 통해 텍스트 편집 가능

# Account
* 파일 백업기능 추가 예정

# View
* 지금까지 작성한 모든 노트 파일을 볼 수 있으며 누르면 draft.js로 작성한 그대로 볼 수 있는 기능
* 수정 버튼 누르면 home 화면으로 이동해 수정 가능
* 시간 혹은 이름 순으로 정렬하는 기능 추가 예정

# Setting
* 전체적인 노트 색깔 변경 가능하게 하는 기능 추가 예정

# Server
* Node.js - express.js 사용
* 리액트 라우터 사용
* Header 파일 다시 불러오지 않고 다른 부분만 렌더링
* mongoose를 사용해 db사용
* schema로 메모가 무엇을 저장할지 정해 줌

# Local 
* 폴더로 component와 container 구분