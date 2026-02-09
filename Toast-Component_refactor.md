**파일 위치:** `coworkers/src/components/common/Toast/Toast.tsx`  
**관련 파일:** `useToastStore.ts`, `ToastContainer.tsx`  
**실제 사용처:** `ListCreateModal`, `ListEditModal`, `ListDeleteModal`, `InviteModal`, `ProfileModal`, `RemoveMemberModal`, `queryClient`(mutation 에러)

---

## 잠재적 버그

### 1. ToastContainer에서 `onSave` 잘못된 prop 사용
- **위치:** `ToastContainer.tsx` 12라인
- **코드:** `onSave={hide}`
- **문제:** Toast는 `onSave`가 아니라 `onClose`, `onAction`만 받음
- **결과:** `onSave`는 무시되고, `onClose={hide}`만 유효하게 동작
- **해결:** `onSave` 제거, `onClose`만 사용

### 2. `max-w-217`, `z-1000` Tailwind 미정의 가능
- **위치:** `Toast.tsx` 49–51라인
- **문제:** `tailwind.config.js`에 `maxWidth: 217`, `zIndex: 1000`가 없을 수 있음
- **결과:** 스타일 미적용 또는 기본값으로 동작할 수 있음
- **해결:** `max-w-[217px]`, `z-[1000]` 등 arbitrary 값 사용, 또는 theme에 정의

### 3. `useEffect` dependency로 인한 타이머 반복
- **위치:** `Toast.tsx` 38–44라인
- **문제:** `handleClose`가 dependency에 있음. `onClose`가 렌더마다 새 함수이면 `handleClose`도 바뀌어 effect가 매번 재실행되고 타이머가 계속 초기화됨
- **결과:** Toast가 duration 후에 자동으로 닫히지 않을 수 있음
- **해결:** `handleClose`를 dependency에서 제거하고, effect 내부에서 `onClose`를 직접 참조하거나, `useRef`로 `onClose` 고정

### 4. useToastStore에서 action/duration 미지원
- **위치:** `useToastStore.ts`
- **문제:** `show(message)`만 지원. `actionLabel`, `onAction`, `duration` 없음
- **결과:** 액션 버튼, duration 변경 등 고급 토스트를 전역에서 사용할 수 없음
- **해결:** `show({ message, actionLabel?, onAction?, duration? })` 형태로 확장

### 5. 액션 클릭 시 자동 닫힘 없음
- **위치:** `Toast.tsx` 64–66라인
- **문제:** `onAction` 호출 후 `handleClose()` 호출 없음
- **결과:** 액션 버튼 클릭 후에도 duration 타이머가 끝날 때까지 유지
- **해결:** `onAction` 호출 후 `handleClose()` 호출, 또는 `onAction` 내부에서 닫기 처리

### 6. JSDoc과 실제 z-index 불일치
- **위치:** JSDoc vs 실제 코드
- **문제:** JSDoc은 z-index 99, 코드는 z-1000
- **해결:** JSDoc을 실제 z-index에 맞게 수정

---

## 고도화 제안

### 1. `variant` (타입) 지원
- **현재:** 스타일 고정 (brand-primary 배경)
- **제안:** `variant?: "info" | "success" | "error" | "warning"`
- **효과:** 에러/성공/경고 등 상황별 스타일 구분

### 2. Toast 큐/다중 토스트
- **현재:** 하나의 토스트만 표시, 새 토스트가 기존을 덮어씀
- **제안:** 여러 토스트를 큐로 관리하거나 위로 쌓이도록 표시
- **효과:** 동시에 여러 알림 표현 가능

### 3. `role="status"` 및 `aria-live`
- **제안:** 토스트 컨테이너에 `role="status"` 또는 `aria-live="polite"` 추가
- **효과:** 스크린 리더 사용자에게 알림 인식 개선

### 4. `index.ts` 추가
- **제안:** Badge/Chip처럼 `index.ts`로 export
- **효과:** `@/components/common/Toast` import 통일

### 5. `duration` 0 처리
- **제안:** `duration === 0`이면 자동 닫힘 비활성화
- **효과:** 사용자가 직접 닫을 때까지 유지 가능

### 6. `pauseOnHover`
- **제안:** 마우스 오버 시 duration 타이머 일시정지
- **효과:** 긴 메시지를 읽을 수 있음

---

## 요약 표

| 구분 | 항목 | 심각도 |
|------|------|--------|
| 버그 | ToastContainer `onSave` 잘못된 prop | 중 |
| 버그 | `useEffect` dependency로 타이머 반복 | 중 |
| 버그 | `max-w-217`, `z-1000` 미정의 가능 | 중 |
| 버그 | 액션 클릭 시 자동 닫힘 없음 | 낮음 |
| 버그 | useToastStore 확장성 부족 | 낮음 |
| 고도화 | variant 지원 | 권장 |
| 고도화 | 접근성 속성 추가 | 권장 |
| 고도화 | pauseOnHover | 선택 |