# 가챠 게임 컨트롤러 코드 리뷰 상세 설명서

## 1. 코드 개요

이 코드는 가챠(뽑기) 게임의 집게 컨트롤러를 구현한 JavaScript 코드입니다. 사용자는 키보드 좌우 방향키로 집게를 이동시키고, 스페이스바를 눌러 집기 동작을 실행할 수 있습니다.

```javascript
document.addEventListener('DOMContentLoaded', () => {
  // 코드 내용
});
```
코드는 `DOMContentLoaded` 이벤트 리스너 내에 모든 로직이 포함되어 있어, HTML 문서가 완전히 로드된 후에만 실행됩니다.

## 2. 주요 변수 및 요소 설명

### 2.1 DOM 요소 선택

```javascript
const gachaTextY = document.querySelector('.gacha-text-y');
const clawBox = document.querySelector('.claw-box');
const clawLine = document.querySelector('.claw-line');
const claw = document.querySelector('.claw');
const clawOpen = document.querySelector('.claw-open');
const clawBall = document.querySelector('.claw-ball');
const parentElement = clawBox.parentElement;
```

- `gachaTextY`: 깜빡이는 텍스트 효과에 사용되는 요소
- `clawBox`: 집게를 담고 있는 컨테이너 요소로, 좌우로 이동함
- `clawLine`: 집게를 내리고 올리는 줄 요소
- `claw`: 닫힌 상태의 집게 이미지
- `clawOpen`: 열린 상태의 집게 이미지
- `clawBall`: 집게로 집을 대상 볼 이미지
- `parentElement`: clawBox의 부모 요소, 이동 범위 계산에 사용됨

### 2.2 상태 관리 변수

```javascript
let currentPosition = 0;                  // 집게의 현재 X축 위치 (px)
let maxMoveDistance = getMaxMoveDistance(); // 최대 이동 가능 거리
let isGrabbing = false;                   // 집기 동작 진행 중인지 여부
let grabStage = 0;                        // 집기 동작의 단계 (0~4)
let grabStartTime = 0;                    // 집기 동작 시작 시간
let isResizing = false;                   // 브라우저 크기 조정 중인지 여부
let grabTimers = [];                      // 집기 동작 관련 타이머 ID 배열
```

- `currentPosition`: 집게의 현재 X축 위치를 픽셀 단위로 저장
- `maxMoveDistance`: 집게가 좌우로 이동할 수 있는 최대 거리 (부모 요소 너비의 35%)
- `isGrabbing`: 집기 동작 중일 때 true로 설정되어 키보드 이동을 제한
- `grabStage`: 집기 동작의 현재 단계를 추적 (0: 시작 안함, 1: 내려가는 중, 2: 최대 내려감, 3: 올라오는 중, 4: 완료)
- `grabStartTime`: 집기 동작 시작 시간을 밀리초 단위로 저장 (performance.now() 값)
- `isResizing`: 브라우저 창 크기 조정 중일 때 true로 설정
- `grabTimers`: 집기 동작의 각 단계를 제어하는 setTimeout 타이머 ID를 저장

### 2.3 키보드 상태 관리

```javascript
const keyState = {
  ArrowLeft: false,
  ArrowRight: false,
};
```

이 객체는 좌우 방향키의 눌림 상태를 추적합니다. 키가 눌리면 해당 속성이 true로, 떼면 false로 설정됩니다.

## 3. 핵심 함수 설명

### 3.1 최대 이동 거리 계산 함수

```javascript
const getMaxMoveDistance = () => {
  if (parentElement) {
    return parentElement.clientWidth * 0.35;
  }
  return 300; // 기본값
};
```

이 함수는 집게의 최대 이동 가능 거리를 계산합니다:
- 부모 요소가 있으면 그 너비의 35%를 반환
- `clientWidth`는 스크롤바를 제외한 내부 너비를 반환하므로 스크롤바 문제를 방지
- 부모 요소가 없으면 기본값 300px을 반환

### 3.2 모든 타이머 및 상태 초기화 함수

```javascript
const resetAllTimersAndState = () => {
  // 모든 타이머 초기화
  grabTimers.forEach(timer => clearTimeout(timer));
  grabTimers = [];
  
  // 상태 및 요소 초기화
  isGrabbing = false;
  grabStage = 0;
  clawBox.classList.remove('grabbing');
  
  // 요소 초기 상태로 복원
  claw.style.opacity = '1';
  clawOpen.style.opacity = '0';
  if (clawBall) {
    clawBall.style.opacity = '0';
  }
  
  // 집게 줄 초기 상태로 복원
  clawLine.style.transition = 'height 0.5s ease-in-out';
  clawLine.style.height = '5%';
  
  console.log('상태가 완전히 초기화되었습니다.');
};
```

이 함수는 모든 집기 동작을 중단하고 초기 상태로 돌아갑니다:
- 모든 활성 타이머를 취소하고 배열을 비움
- 상태 변수를 초기화하고 grabbing 클래스를 제거
- 집게, 열린 집게, 볼의 투명도를 초기화
- 집게 줄의 높이와 트랜지션을 초기화
- 디버깅을 위한 로그 출력

### 3.3 위치 조정 유지 함수

```javascript
const adjustPositionKeepingGrabAction = () => {
  // 기존 위치를 백분율로 계산 (현재 위치 / 최대 이동 거리)
  const positionRatio = maxMoveDistance !== 0 ? currentPosition / maxMoveDistance : 0;
  
  // 최대 이동 거리 재계산
  maxMoveDistance = getMaxMoveDistance();
  
  // 새로운 위치 계산 (비율 유지)
  currentPosition = positionRatio * maxMoveDistance;
  
  // 현재 위치 업데이트 (트랜지션 없이)
  clawBox.style.transition = 'none';
  clawBox.style.transform = `translateX(${currentPosition}px)`;
  
  // 리사이징 완료 후 트랜지션 복원 (다음 프레임에서)
  requestAnimationFrame(() => {
    clawBox.style.transition = 'transform 0.3s ease-out';
  });
};
```

이 함수는 브라우저 창 크기가 변경될 때 집게의 상대적 위치를 유지합니다:
- 현재 위치를 최대 이동 거리에 대한 비율로 계산 (0이면 중앙, -1이면 최대 왼쪽, 1이면 최대 오른쪽)
- 새 창 크기에 맞게 최대 이동 거리를 재계산
- 이 비율을 새 최대 이동 거리에 적용하여 새로운 픽셀 위치를 계산
- 트랜지션을 일시적으로 비활성화하여 즉시 이동
- 다음 애니메이션 프레임에서 트랜지션을 다시 활성화

### 3.4 집게 이동 애니메이션 함수

```javascript
function moveClawBox() {
  // 현재 최대 이동 거리 갱신
  if (!isResizing) {
    maxMoveDistance = getMaxMoveDistance();
  }

  // 집기 동작 중이 아닐 때만 이동 가능
  if (!isGrabbing) {
    if (keyState.ArrowLeft && currentPosition > -maxMoveDistance) {
      currentPosition -= 5; // 이동 속도 조절
      clawBox.style.transform = `translateX(${currentPosition}px)`;
    }

    if (keyState.ArrowRight && currentPosition < maxMoveDistance) {
      currentPosition += 5; // 이동 속도 조절
      clawBox.style.transform = `translateX(${currentPosition}px)`;
    }
  }

  // 다음 프레임에서도 계속 실행
  requestAnimationFrame(moveClawBox);
}
```

이 함수는 키보드 입력에 따라 집게를 부드럽게 이동시킵니다:
- `requestAnimationFrame`을 사용하여 브라우저의 렌더링 사이클에 맞춰 애니메이션 실행
- 리사이징 중이 아니면 매 프레임마다 최대 이동 거리 갱신
- 집기 동작 중(`isGrabbing === true`)이면 이동 기능 비활성화
- 좌우 방향키 상태에 따라 `currentPosition` 값을 업데이트하고 transform 속성 적용
- 한 번에 5px씩 이동하여 부드러운 움직임 구현
- 최대 이동 거리를 벗어나지 않도록 제한

### 3.5 집기 동작 함수

```javascript
const grabAction = () => {
  // 모든 타이머 초기화
  grabTimers.forEach(timer => clearTimeout(timer));
  grabTimers = [];
  
  // 동작 시작 시간 기록
  grabStartTime = performance.now();
  
  // 동작 중임을 표시
  isGrabbing = true;
  grabStage = 1; // 내려가는 중
  clawBox.classList.add('grabbing');

  // 1. 집게 상태 변경 (닫힌 상태 -> 열린 상태)
  claw.style.opacity = '0';
  clawOpen.style.opacity = '1';

  // 2. 집게 줄 내리기 (2초간 애니메이션)
  clawLine.style.transition = 'height 2s ease-in-out';
  clawLine.style.height = '45%';

  // 3. 줄이 다 내려간 후 처리
  const timer1 = window.setTimeout(() => {
    grabStage = 2; // 줄 최대 내려감
    clawBall.style.opacity = '1';
    
    // 4. 0.5초 후 다시 올리기
    const timer2 = window.setTimeout(() => {
      grabStage = 3; // 올라가는 중
      // 줄 올리기
      clawLine.style.transition = 'height 1.5s ease-in-out';
      clawLine.style.height = '5%';

      // 줄이 완전히 올라간 후 초기화
      const timer3 = window.setTimeout(() => {
        grabStage = 4; // 완료
        // 집게 닫기
        claw.style.opacity = '1';
        clawOpen.style.opacity = '0';

        // claw-ball 숨기기
        if (clawBall) {
          clawBall.style.opacity = '0';
        }

        // 동작 중 표시 해제
        clawBox.classList.remove('grabbing');
        isGrabbing = false;
        
        // 타이머 배열에서 제거
        grabTimers = grabTimers.filter(t => t !== timer1 && t !== timer2 && t !== timer3);
      }, 2000);
      
      grabTimers.push(timer3);
    }, 500);
    
    grabTimers.push(timer2);
  }, 2000);
  
  grabTimers.push(timer1);
};
```

이 함수는 스페이스바를 눌렀을 때 실행되는 집기 동작의 전체 시퀀스를 구현합니다:

1. **초기화 단계**:
   - 이전에 실행 중인 타이머를 모두 초기화
   - 동작 시작 시간 기록 및 상태 변수 설정
   - `grabbing` 클래스 추가로 CSS 스타일 적용

2. **집게 열기 단계**:
   - 닫힌 집게(`claw`)를 숨기고 열린 집게(`clawOpen`)를 표시

3. **줄 내리기 단계** (2초 소요):
   - CSS 트랜지션으로 집게 줄 높이를 45%로 애니메이션
   - `timer1`으로 2초 후 다음 단계 실행 예약

4. **볼 표시 단계**:
   - 줄이 완전히 내려간 후 볼(`clawBall`) 표시
   - `grabStage`를 2로 설정
   - `timer2`로 0.5초 후 다음 단계 실행 예약

5. **줄 올리기 단계** (1.5초 소요):
   - CSS 트랜지션으로 집게 줄 높이를 다시 5%로 애니메이션
   - `grabStage`를 3으로 설정
   - `timer3`으로 2초 후 최종 단계 실행 예약

6. **완료 단계**:
   - 열린 집게와 볼을 숨기고 닫힌 집게 표시
   - `grabbing` 클래스 제거 및 상태 변수 초기화
   - 사용된 타이머 ID를 배열에서 제거

각 타이머 ID는 `grabTimers` 배열에 저장되어 필요시 초기화할 수 있습니다.

## 4. 이벤트 리스너 설명

### 4.1 윈도우 리사이즈 이벤트

```javascript
window.addEventListener('resize', () => {
  // 리사이징 시작을 표시
  isResizing = true;
  
  // 진행 중인 작업이 있으면 유지
  if (isGrabbing) {
    // 위치만 조정하고 작업은 계속 진행
    adjustPositionKeepingGrabAction();
  } else {
    // 작업이 없는 경우 위치만 조정
    adjustPositionKeepingGrabAction();
  }
  
  // 리사이징 완료 표시
  isResizing = false;
});
```

이 리스너는 브라우저 창 크기가 변경될 때 호출됩니다:
- `isResizing` 플래그를 true로 설정하여 다른 함수에서 참조
- 집기 동작 중이든 아니든 위치만 조정하는 함수 호출
- 중요한 점: 이전 버전에서는 집기 동작을 초기화했으나, 현재 버전에서는 동작을 유지하면서 위치만 조정
- 작업 완료 후 `isResizing` 플래그를 false로 복원

### 4.2 키보드 이벤트 리스너

```javascript
// 키보드 keydown 이벤트 처리
document.addEventListener('keydown', (event) => {
  // 집기 동작 중이면 키보드 이벤트 무시
  if (isGrabbing) return;
  
  // 좌우 방향키 눌림 상태 저장
  if (event.key === 'ArrowLeft') {
    keyState.ArrowLeft = true;
  } else if (event.key === 'ArrowRight') {
    keyState.ArrowRight = true;
  } else if (event.key === ' ') {
    // 스페이스바 처리 (집기 동작)
    // 이미 동작 중이거나 집기 동작 중이면 무시
    if (!isGrabbing && !clawBox.classList.contains('grabbing')) {
      grabAction();
    }
  }
});

// 키보드 keyup 이벤트 처리
document.addEventListener('keyup', (event) => {
  // 좌우 방향키 눌림 상태 해제
  if (event.key === 'ArrowLeft') {
    keyState.ArrowLeft = false;
  } else if (event.key === 'ArrowRight') {
    keyState.ArrowRight = false;
  }
});
```

이 리스너들은 키보드 입력을 처리합니다:

**keydown 리스너**:
- 집기 동작 중(`isGrabbing === true`)이면 모든 키보드 입력 무시
- 좌우 방향키가 눌리면 해당 `keyState` 속성을 true로 설정
- 스페이스바가 눌리면 집기 동작이 진행 중이 아닐 때만 `grabAction()` 함수 호출

**keyup 리스너**:
- 좌우 방향키가 떼지면 해당 `keyState` 속성을 false로 설정
- 이는 키를 누르고 있을 때 지속적인 이동을 가능하게 함

### 4.3 포커스 및 가시성 이벤트 리스너

```javascript
// 문서에 포커스 이벤트 추가 - 브라우저 창이 다시 활성화될 때 상태 확인
window.addEventListener('focus', () => {
  // 윈도우 포커스가 돌아오면 진행 중인 동작이 있는지 확인하고 없으면 초기화
  if (!isGrabbing) {
    resetAllTimersAndState();
  }
});

// 문서가 보이지 않게 될 때 상태 확인
document.addEventListener('visibilitychange', () => {
  if (document.hidden) {
    // 작업이 진행 중이 아닐 때만 초기화
    if (!isGrabbing) {
      resetAllTimersAndState();
    }
  }
});
```

이 리스너들은 브라우저 창의 포커스 변경과 가시성 변경에 대응합니다:

**focus 리스너**:
- 브라우저 창이 다시 활성화될 때 호출
- 집기 동작이 진행 중이 아닐 때만 모든 상태를 초기화
- 이는 탭 전환 후 돌아왔을 때 일관된 상태를 유지하기 위함

**visibilitychange 리스너**:
- 페이지가 백그라운드로 전환될 때(`document.hidden === true`) 호출
- 집기 동작이 진행 중이 아닐 때만 상태 초기화
- 이는 사용자가 다른 작업으로 전환했을 때 게임 상태를 정리하기 위함

## 5. 텍스트 깜빡임 효과 구현

```javascript
const gachaTextY = document.querySelector('.gacha-text-y');
if (gachaTextY) {
  // 1초마다 실행되는 인터벌 설정
  setInterval(() => {
    // 불투명도를 1로 설정
    gachaTextY.style.opacity = '1';

    // 일정 시간 후 다시 불투명도를 0으로 되돌리기
    setTimeout(() => {
      gachaTextY.style.opacity = '0';
    }, 200); // 0.2초 후에 다시 불투명하게 변경
  }, 500); // 0.5초마다 반복
}
```

이 코드는 게임의 시각적 피드백을 위한 텍스트 깜빡임 효과를 구현합니다:
- `gachaTextY` 요소가 존재하는지 확인
- `setInterval`을 사용하여 0.5초마다 반복되는 타이머 설정
- 각 간격마다 텍스트를 표시하고(opacity = 1) 0.2초 후 다시 숨김(opacity = 0)
- 이는 사용자에게 게임이 활성화되어 있음을 시각적으로 알려주는 효과

## 6. 코드의 주요 특징 및 패턴

### 6.1 상태 기반 프로그래밍

코드는 여러 상태 변수(`isGrabbing`, `grabStage` 등)를 사용하여 동작을 제어합니다. 이러한 상태 기반 접근 방식은 복잡한 애니메이션 시퀀스와 사용자 입력을 관리하는 데 효과적입니다.

### 6.2 타이머 관리 패턴

여러 타이머(setTimeout)를 사용하는 애니메이션 시퀀스에서 모든 타이머 ID를 배열에 저장하고 필요시 일괄 초기화하는 패턴을 사용합니다. 이는 비동기 작업의 안정적인 관리를 가능하게 합니다.

### 6.3 애니메이션 최적화

`requestAnimationFrame`과 CSS 트랜지션을 함께 사용하여 부드러운 애니메이션을 구현합니다. 특히 `requestAnimationFrame`은 브라우저의 렌더링 사이클에 맞춰 실행되어 효율적인 애니메이션을 가능하게 합니다.

### 6.4 반응형 디자인 패턴

화면 크기 변경에 대응하기 위해 비율 기반 계산을 사용합니다. 현재 위치를 최대 이동 거리에 대한 비율로 변환한 후, 새 화면 크기에서 다시 픽셀 값으로 변환하는 패턴입니다.

## 7. 결론

이 코드는 단순한 게임 기능 구현을 넘어, 브라우저 환경의 다양한 상황(크기 변경, 포커스 변경, 가시성 변경 등)에서도 안정적으로 작동하도록 설계되었습니다. 상태 관리, 애니메이션 최적화, 타이머 관리 등의 패턴을 적용하여 사용자 경험을 향상시키고 있으며, 특히 브라우저 창 크기가 변경되어도 진행 중인 동작을 유지하는 기능은 세심한 사용자 경험 고려를 보여줍니다.
