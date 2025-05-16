# 🏙 Town & Slot 기능 코드 리뷰 상세 설명서

---

## 🕹 town.ts 코드 리뷰

### 1. 코드 개요
`town.ts`는 유저 정보 모달을 제어하는 스크립트입니다. 클릭 및 터치 이벤트로 모달을 열고 닫으며, 이미지맵 리사이저를 초기화하는 기능도 포함되어 있습니다.

### 2. 주요 변수 및 요소 설명
```typescript
const userInfo = document.querySelector('#userInfo');
const userInfoModal = document.querySelector('#userInfoModal');
const userInfoModalCloseBtn = document.querySelector('#userInfoModalCloseBtn');
```
- `userInfo`: 모달을 트리거하는 버튼
- `userInfoModal`: 실제 표시될 모달창
- `userInfoModalCloseBtn`: 모달을 닫는 버튼

### 3. 핵심 함수 설명

#### 3.1 모달 열기 함수
```typescript
function openModal(modal: Element) {
  modal.classList.remove('d-none');
}
```
- 전달된 `modal` 요소에서 `d-none` 클래스를 제거하여 모달을 보여줍니다.

#### 3.2 모달 닫기 함수
```typescript
function closeModal(modal: Element) {
  modal.classList.add('d-none');
}
```
- 전달된 `modal` 요소에 `d-none` 클래스를 추가하여 모달을 숨깁니다.

#### 3.3 모달 열기 이벤트 바인딩 함수
```typescript
function openModalEvent(target: Element, modal: Element) {
  target.addEventListener('click', e => {
    e.preventDefault();
    openModal(modal);
  });
  target.addEventListener('touchstart', e => {
    e.preventDefault();
    openModal(modal);
  });
}
```
- 클릭 및 터치 이벤트 시 `openModal` 호출

#### 3.4 모달 닫기 이벤트 바인딩 함수
```typescript
function closeModalEvent(target: Element, modal: Element) {
  target.addEventListener('click', e => {
    e.preventDefault();
    closeModal(modal);
  });
  target.addEventListener('touchstart', e => {
    e.preventDefault();
    closeModal(modal);
  });
}
```
- 클릭 및 터치 이벤트 시 `closeModal` 호출

### 4. 이벤트 연결 및 실행
```typescript
if (userInfo && userInfoModal) {
  openModalEvent(userInfo, userInfoModal);
}
if (userInfoModalCloseBtn && userInfoModal) {
  closeModalEvent(userInfoModalCloseBtn, userInfoModal);
}
```
- 요소 존재 여부를 체크하고, 적절히 이벤트 연결

### 5. 기타
```typescript
declare function imageMapResize(): void;
imageMapResize();
```
- 외부 라이브러리로 이미지맵 리사이징을 초기화합니다.

---

## 🎰 slot.ts 코드 리뷰

### 1. 코드 개요
`slot.ts`는 슬롯 머신 게임 로직을 담당하는 모듈입니다. 버튼 클릭 시 애니메이션, 사운드, 랜덤 도감번호 추출 등의 기능을 실행하며, UX 효과를 풍부하게 구현했습니다.

### 2. 주요 변수 및 음원 초기화
```typescript
import { allowMusic } from '../../common/music.ts'; // 효과음 함수
import slotMusicMp3 from '/src/assets/music/slotmusic.mp3'; //오박사 목소리 배경음악
import slotBtnMusicMp3 from '/src/assets/music/btnbgm2.mp3'; // 슬롯 버튼 배경음악
import dogamgetMusicMp3 from '/src/assets/music/dogamget.mp3'; // 도감 포켓몬 뽑은뒤 배경음악
import casinoMp3 from '/src/assets/music/casino.mp3'; // 카지노 배경음악

/* ───────────── 효과음 & 배경음악 초기화 ───────────── */
const slotMusic = new Audio(slotMusicMp3); // 슬롯이 돌아갈때 효과음
const slotBtnMusic = new Audio(slotBtnMusicMp3); // 버튼 눌렀을때 효과음
const dogamgetMusic = new Audio(dogamgetMusicMp3); // 도감번호 받았을때 나오는 효과음
dogamgetMusic.volume = 0.3; // 해당음원 Sound 볼륨 조절

const casinoMusic = new Audio(casinoMp3); // 전체배경 효과음
casinoMusic.volume = 0.3; // 해당음원 Sound 볼륨 조절
allowMusic(casinoMusic, true); // 배경음악 호출
```
- 슬롯 효과음 및 배경음악을 오디오 객체로 초기화
- 볼륨 조절 및 자동재생 설정 포함

### 3. 버튼 인터랙션 함수
```typescript
function btndown(btn: HTMLButtonElement) {
  btn.style.transform = 'translateY(3px) scale(0.98)';
}

// 버튼 눌렀을때 원래 모양으로 돌아오는 변수
function btnup(btn: HTMLButtonElement) {
  btn.style.transform = 'translateY(0px) scale(1)';
}
function btnEvent(btn: HTMLButtonElement) { ... }
```
- `btndown`, `btnup`: 버튼 클릭 애니메이션 효과
- `btnEvent`: 클릭, 터치 등 다양한 이벤트에 효과음 재생 및 슬롯 작동 연결

### 4. 랜덤 숫자 생성 및 슬롯 UI 갱신
```typescript
/* ───────────── 랜덤 숫자 생성기 ───────────── */
async function randomNumMake() {
  const randomNum = Math.floor(Math.random() * 10);
  return randomNum;
}
/* ───────────── 딜레이 함수 ───────────── */
async function delay(time: number) {
  return new Promise(resolve => setTimeout(resolve, time));
}
```
- 랜덤 숫자 생성 및 슬롯 숫자 업데이트
- 딜레이를 활용한 애니메이션 효과 구현
```typescript
function changeNum(num: number[]) {
  const slotNum1 = document.querySelectorAll('.slot-num')[0]; // 숫자 첫번째칸
  const slotNum2 = document.querySelectorAll('.slot-num')[1]; // 숫자 두번째칸
  const slotNum3 = document.querySelectorAll('.slot-num')[2]; // 숫자 세번째칸

  slotNum1.innerHTML = num[0].toString(); // 내용갈아 치우기
  slotNum2.innerHTML = num[1].toString(); // 내용갈아 치우기
  slotNum3.innerHTML = num[2].toString(); // 내용갈아 치우기
}
/* ───────────── 슬롯 숫자 애니메이션 (랜덤 숫자 변경) ───────────── */
async function ranNumAni() {
  await delay(10); // 버튼 효과음이 끝날때 까지 딜레이
  const arr = []; // 랜덤숫자를 저장하는 배열
  const randomNum1 = await randomNumMake(); // 랜덤숫자 1
  const randomNum2 = await randomNumMake(); // 랜덤숫자 2
  const randomNum3 = await randomNumMake(); // 랜덤숫자 3

  // 배열에 랜덤 숫자 저장
  arr.push(randomNum1);
  arr.push(randomNum2);
  arr.push(randomNum3);

  changeNum(arr); // 슬롯 넘버를 변경하는 함수에 전달
}

async function ranNumRepeat(num1: number) { ... }
```
- 랜덤으로 추출한 숫자를 dom에 업데이트 하는 함수

```typescript
/* ───────────── 슬롯 숫자 롤링 반복 함수 ───────────── */
async function ranNumRepeat(num1: number) {
  if (musicPlay === 'true') {
    await delay(5000); // 오박사가 "피~ 피카츄~" 할 때 까지 딜레이
  }
  for (let i = 5; i <= num1; i += 5) {
    await ranNumAni();
  }
}
```
- `ranNumRepeat`는 지정된 횟수만큼 반복 실행

### 5. 도감 번호 추출 및 최종 반영
```typescript
/* ───────────── 도감 번호 랜덤 추출기 ───────────── */
async function dogamNumMake() {
  const dogamArr = [];
  for (let i = 1; i <= 151; i++) {
    dogamArr.push(i);
  }

  dogamArr.push(777, 888); //특별번호 추가

  const dogamNum = dogamArr[Math.floor(Math.random() * dogamArr.length)];

  return dogamNum;
}
/* ───────────── 최종 도감 번호 슬롯 반영 함수 ───────────── */
async function yourPokemon(num: number) {
  const dogamNum = await dogamNumMake();
  await ranNumRepeat(num);
  let arr: number[] = [];

  if (dogamNum < 10) {
    arr = [0, 0, dogamNum];
  } else if (dogamNum <= 99) {
    const dogamNum3 = dogamNum % 10; // 1의자리
    const dogamNum2 = (dogamNum - dogamNum3) / 10; // 10의자리
    arr = [0, dogamNum2, dogamNum3];
  } else {
    const dogamNum3 = dogamNum % 10; // 1의자리
    const dogamNum2 = ((dogamNum % 100) - dogamNum3) / 10; // 10의자리
    const dogamNum1 = (dogamNum - dogamNum2 * 10 - dogamNum3) / 100; // 100의자리
    arr = [dogamNum1, dogamNum2, dogamNum3];
  }

  changeNum(arr); // 도감번호 화면에 반영
  console.log(dogamNum); // 로컬스토리지에 저장
  // dogamgetMusic.currentTime = 0;
  // dogamgetMusic.play();
  allowMusic(casinoMusic, true); // 배경음악 호출
  return dogamNum;
}
```
- 1 ~ 151번 포켓몬 및 특별 번호(777, 888) 랜덤 추출
- 뽑은 도감 번호를 슬롯 3자리 숫자로 변환 후 화면에 반영
- 슬롯 애니메이션 종료 후 효과음 및 배경음 재개

### 6. 특징 및 설계 포인트
- 체계적인 이벤트 분리 (다운, 업, 터치, 리브 등)
- 동기적 UX 흐름을 위한 async/await 패턴
- 모듈형 구조로 각 기능을 세분화 (음원, 애니메이션, 랜덤 로직)
- 가독성 좋은 주석으로 전체 플로우 설명이 친절함

### 7. 결론
슬롯 게임의 전형적인 흐름을 효과적으로 구현한 코드입니다. 버튼 인터랙션, 사운드 피드백, 애니메이션 효과를 조화롭게 구성했으며, 사용자 경험을 풍부하게 하는 디테일이 뛰어납니다. 단일 책임 원칙을 잘 지킨 모듈 설계가 돋보입니다.

---

