# ✅ 개발환경 및 협업환경
➡️ [배포주소 이동](https://pokemon-cc.netlify.app/)<br>
```
https://pokemon-cc.netlify.app/
```
## 프로젝트 시작하기
- 저장소 클론
```cli
git clone https://github.com/FRONTENDBOOTCAMP-13th/JS-04-404-Not-Found.git
```
- npm install
```cli
npm i
```
## 프로젝트 환경
![NPM](https://img.shields.io/badge/NPM-%23CB3837.svg?style=for-the-badge&logo=npm&logoColor=white)
![Perplexity](https://img.shields.io/badge/perplexity-000000?style=for-the-badge&logo=perplexity&logoColor=088F8F)
![Visual Studio Code](https://img.shields.io/badge/Visual%20Studio%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![Prettier](https://img.shields.io/badge/prettier-%23F7B93E.svg?style=for-the-badge&logo=prettier&logoColor=black)
![ESLint](https://img.shields.io/badge/ESLint-4B3263?style=for-the-badge&logo=eslint&logoColor=white)
### 배포빌드
```cli
npm run build
```
### 배포버전 미리보기
```cli
npm run preview
```
### 개발버전 미리보기
```cli
npm run dev
```
## 사용언어
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)

## 버전 관리 및 협업 툴
➡️ [팀노션페이지 이동](https://www.notion.so/404-Not-Found-1ed73873401a8054aae2cc5bf1d548ed)<br>
➡️ [피그마 아이디어스케치 이동](https://www.figma.com/design/ckit9TSvsSMkq6zZLx759J/%ED%8F%AC%EC%BC%93%EB%AA%AC?node-id=0-1&t=8HlPSmnAG8kmDQaw-1)<br><br>
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-%235865F2.svg?style=for-the-badge&logo=discord&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-%23000000.svg?style=for-the-badge&logo=notion&logoColor=white)
![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white)

## 폴더구조
```js
📦JS-04-404-Not-Found
 ┣ 📂public
 ┃ ┣ 📜favicon.svg
 ┃ ┣ 📂fonts //사용 폰트 파일이 모여있는 폴더입니다
 ┣ 📂src
 ┃ ┣📂pages // 각자 작업할 page가 모여있는 폴더입니다
 ┃ ┃ ┗📂gacha-game // 예시 폴더입니다. 작업할 페이지명으로 폴더를 생성합니다.
 ┃ ┃   ┣📜gacha-game.html // 하위에 해당 페이지의 html,css,ts 파일을 생성합니다.
 ┃ ┃   ┣📜gacha-game.css
 ┃ ┃   ┗📜gacha-game.ts
 ┃ ┣📂styles // 공통으로 사용되는 css 모음 폴더입니다.
 ┃ ┃   ┣📜font.css
 ┃ ┃   ┣📜main.css
 ┃ ┃   ┗📜reset.css
 ┃ ┣📂templates
 ┃ ┃ ┣📂inner-980 // 980px 사이즈의 인터페이스 가이드입니다.
 ┃ ┃ ┗📂inner-1240 // 1240px 사이즈의 인터페이스 가이드입니다.
 ┃ ┣ 📜main.ts
 ┃ ┗ 📜style.css
 ┣ 📜.gitignore
 ┣ 📜eslint.config.js
 ┣ 📜index.html
 ┣ 📜package-lock.json
 ┣ 📜package.json
 ┣ 📜prettier.config.js
 ┣ 📜tsconfig.json
 ┗ 📜vite.config.js
```

# 코딩컨벤션
## Git Commit
>
> ex) 🔧 깃모지 초기설정
>
이모지 | 설명 | 이모지 | 설명
-- | -- | -- | --
✨ | 새로운 기능 추가 | 👔 | 비즈니스 로직 수정
🚧 | 진행중인 작업 | ♻️ | 코드 리팩토링
🔥 | 파일 삭제 | 🚚 | 파일명 수정/이동
⚰️ | 코드 정리 | 💄 | UI/Style 추가/수정
🐛 | 버그 수정 | 📝 | 문서 추가/수정
➕ | 의존성 추가 | ➖ | 의존성 삭제
🔧 | 설정파일 추가/수정 |   |  
```cli
git add .
gitmojic -c
작업에 해당하는 이미지 선택
커밋 메세지 타이틀 작성
커밋 메세지 세부내용 작성
```

##  Git Branc
>
> feature/기능-이름이니셜(예: feature/login-pjh)
>
브랜치 타입 | 예시 | 설명 | 이니셜 붙인 예시
-- | -- | -- | --
feature | feature/login | 새로운 기능 개발 | feature/login-pjh
fix | fix/login-bug | 버그 수정 | fix/login-bug-pjh
hotfix | hotfix/payment-error | 긴급 오류 수정 | hotfix/payment-error-pjh
refactor | refactor/user-service | 코드 리팩토링 | refactor/user-service-pjh
style | style/header-ui | UI/스타일 수정 | style/header-ui-pjh
docs | docs/readme-update | 문서 추가, 수정 | docs/readme-update-pjh
test | test/login-unit | 테스트 코드 추가, 수정 | test/login-unit-pjh
chore | chore/dependency-update | 빌드, 설정, 기타 작업 | chore/dependency-update-pjh
## Coding Guide
- id는  카멜 케이스(Camel case) 규칙으로 작성한다.
- class는 케밥 케이스(Kebab case) 규칙으로 작성한다.
- 각 구역별 가독성을 위해 시작 / 끝 영역을 표시한다.
```html
<!-- ST: header -->
<!-- ED: header -->

<!-- ST: 메뉴 리스트 -->
<!-- ED: 메뉴 리스트 -->
```
- 모든 css의 class 명은 css 중첩 및 중복으로 덮여 씌울 가능성을 피하고자, 페이지명 class 안쪽에 중첩하여 작성한다.
```css
.page {
	.login {
	}
}
```
- HTML작성시 모든 페이지에 공통 디자인 적용 및 중첩 방지를 위해, 페이지명 , inner 클래스를 최상단 부모 node에 추가 해준다.
```html
..
..
<body>
	<div class="wrapper">
		<div class="main inner"> <!-- 메인 페이지일 경우 main 클래스 추가 -->
	
		</div>
	</div>
</body>
```
## 그 외 규칙사항
### 공통 포매팅 규칙
- Prettier를 사용하여 일관성을 유지
- Prettier셋팅의 1탭의 크기는 2공백

### Git merge/branch 가이드
- develop/main 브랜치에 작업금지
- 개인작업은 issue를 할당받고, 신규 브런치 생성후 작업
- 모든 작업은 Pull Request(PR) 를 통해 병합
- PR 작성 시 규격에 맞춰 제출 후, 팀원에게 리뷰를 요청

### CSS 작성 가이드
- css단위는 px로 고정하여 작성합니다.
- 공통 변수 및 공통 사용 class는 style.css에 작성하여 팀원과 공유하여 사용합니다.
- 브레이크 포인트는 640px로 

### HTML 작성가이드
- 모든 페이지의 공통된 UI를 위해 최상단 부모 element에 inner-980 혹은 inner-1240 클래스를 부여합니다.

### 그외
- 부득이하게 개발 도중 규칙에 어긋나는 형식,네이밍 사용시 팀원과 상호 협의하에 예외처리한다.
