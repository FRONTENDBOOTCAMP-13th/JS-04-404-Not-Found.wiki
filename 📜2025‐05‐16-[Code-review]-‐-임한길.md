## 🏠 home.ts 코드 리뷰

### 1. 코드 개요
홈 화면에서 배경음악 재생, 버튼 호버 효과음, 반응형 이벤트, 유저 상태에 따른 페이지 이동까지 담당하는 모듈입니다. 초기 진입 시 UX 개선을 위한 인터랙션과 오디오 핸들링을 수행합니다.

### 2. 주요 변수 및 요소 설명
```typescript
const pressStart = document.querySelector('.press-start');
const selectMusic = new Audio(selectMusicSrc);
const homeMusic = new Audio(homeMusicSrc);
```
- `pressStart`: "PRESS START" 버튼 DOM 요소
- `selectMusic`: 버튼 호버 시 재생되는 효과음
- `homeMusic`: 홈 화면 배경음악 (볼륨 50%로 설정)

### 3. 핵심 함수 설명
```typescript
// 마우스 올리고 내렸을 때 동작하는 함수
function mouseEnter() {
  pressStart?.classList.add('active'); // before 보이게
  allowMusic(selectMusic, false); // 효과음 1회
}
function mouseLeave() {
  pressStart?.classList.remove('active'); // before 보이지 않게
}

// 640기준으로 마우스 이벤트 등록/제거
function startHover() {
  const winW: number = window.innerWidth;
  if (winW > 640) {
    pressStart?.classList.remove('active');
    pressStart?.addEventListener('mouseenter', mouseEnter);
    pressStart?.addEventListener('mouseleave', mouseLeave);
  } else {
    pressStart?.removeEventListener('mouseenter', mouseEnter);
    pressStart?.removeEventListener('mouseleave', mouseLeave);
    pressStart?.classList.add('active');
  }
}
```
- `mouseEnter()`: 버튼 호버 시 active 클래스 추가 & 효과음 재생
- `mouseLeave()`: active 클래스 제거
- `startHover()`: 윈도우 너비 640px 기준으로 마우스 이벤트 등록/해제 (반응형 대응)

### 4. 이벤트 리스너 설명
- `resize`: 창 크기 변경 시 startHover 재실행
- `pressStart click`: userName 존재 여부에 따라 town.html 혹은 start.html로 이동

### 5. 기타 동작 및 효과 설명
- 배경음악 초기 재생 (allowMusic 함수 활용)
- 마우스 이벤트 최적화된 반응형 처리 (디바이스 별 UX 고려)

### 6. 코드의 주요 특징 및 패턴
- 반응형 이벤트 관리 패턴 적용
- userName 기반 페이지 라우팅
- 공통 음악 모듈 활용으로 일관된 오디오 처리

### 7. 결론
홈 화면의 핵심 인터랙션을 깔끔하고 효율적으로 처리하는 코드. 심플하면서도 필수 기능을 잘 갖춘 모듈로, 사용자 경험을 고려한 설계가 돋보임.

---

## 🏙 main.ts 코드 리뷰

### 1. 코드 개요
인트로 페이지에서 음악 안내 다이얼로그와 이미지 슬라이드(Swiper)를 제어하는 코드. 사용자에게 배경음악 재생 여부를 선택하게 하고, 선택에 따라 슬라이드 재생을 시작합니다.

### 2. 주요 변수 및 요소 설명
```typescript
const introMusic = new Audio(introMusicSrc);
const introNoti = document.querySelector('.music-noti');
const musicOk = document.querySelector('.music-ok');
const musicCancle = document.querySelector('.music-cancle');
const introSwiper = new Swiper('.intro-slide', {
  modules: [Navigation, Autoplay],
  loop: true, // 무한 루프
  autoplay: {
    delay: 3000,
    disableOnInteraction: false,
  },
  speed: 1500,
  navigation: {
    nextEl: '.swiper-button-next',
    prevEl: '.swiper-button-prev',
  },
});
```
- `introMusic`: 인트로 배경음악 (볼륨 50%)
- `introNoti`: 음악 재생 여부를 묻는 다이얼로그
- `musicOk` & `musicCancle`: 사용자의 선택 버튼
- `introSwiper`: 자동 재생 슬라이드 컴포넌트 (Swiper 활용)

### 3. 핵심 함수 설명
- musicOk 클릭 시:
  - 다이얼로그 fade-out
  - musicPlay=true 저장 & 음악 재생
  - 슬라이드 자동 재생 시작
- musicCancle 클릭 시:
  - 다이얼로그 fade-out
  - musicPlay=false 저장 & 음악 미재생
  - 슬라이드만 재생

### 4. 이벤트 리스너 설명
- musicOk & musicCancle 클릭 이벤트로 각각 음악 설정 및 슬라이드 재생

### 5. 기타 동작 및 효과 설명
- 사용자 설정을 localStorage에 저장 (persistent UX)
- 슬라이드 초기화 후 조건부 autoplay
- CSS transition으로 부드러운 fade 효과

### 6. 코드의 주요 특징 및 패턴
- 사용자 선택 기반 상태 관리
- 외부 라이브러리(Swiper)와의 결합
- UX를 위한 피드백 처리 (opacity, display)

### 7. 결론
인트로 화면의 사용자 onboarding 경험을 직관적으로 구현한 코드. 로컬스토리지 활용과 인터랙션 연계가 깔끔하며, 최소한의 코드로 효과적인 사용자 경험을 제공.

---

## 🌟 start.ts 코드 리뷰

### 1. 코드 개요
유저 네임 입력을 포함한 시작 시나리오를 담당하는 모듈. 텍스트 시퀀스를 순차적으로 보여주며, 유저 이름 입력 후 town 페이지로 이동하는 흐름을 구현.

### 2. 주요 변수 및 요소 설명
```typescript
export let userName = '';
const startMusic = new Audio(startMusicSrc);
const startWrap = document.querySelector('.start');
const textList = document.querySelectorAll('.text-list li');
let currentIndex = 0;
```
- `userName`: 전역 userName 값
- `startMusic`: 시작 배경음악 (볼륨 50%)
- `startWrap`: 전체 클릭 이벤트 영역
- `textList`: 단계별로 보여줄 텍스트 리스트

### 3. 핵심 함수 설명
- showCurrentText(): 현재 인덱스에 해당하는 텍스트만 표시
- startWrap 클릭 시:
  - 3번째 텍스트에서 userName 입력값 처리 및 저장
  - 입력값 없을 시 focus 유도
  - 마지막 텍스트 후 town 페이지 이동
- userInput 엔터키 이벤트로 동일 로직 수행

### 4. 이벤트 리스너 설명
- startWrap 클릭 이벤트
- userInput 엔터 입력 이벤트 (단계별 진행)

### 5. 기타 동작 및 효과 설명
- userName을 localStorage에 저장하여 이후 페이지에서 활용
- callUser 요소에 입력된 이름을 표시
- 페이지 이동 시 자연스러운 단계별 연출

### 6. 코드의 주요 특징 및 패턴
- 텍스트 시퀀스 제어를 통한 직관적인 UI 흐름
- 사용자 입력 기반 인터랙션 설계
- 키보드/마우스 입력을 모두 대응

### 7. 결론
유저의 첫 방문 경험을 부드럽게 안내하는 모듈. 텍스트 순차 출력, 이름 입력 및 저장, 페이지 이동까지 일관된 UX 흐름을 제공하며, 사용자 친화적인 인터랙션 설계가 강점.

---