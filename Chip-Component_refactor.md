**파일 위치:** `coworkers/src/components/common/Chip/Chip.tsx`  
**실제 사용처:** `TestChip.tsx` (테스트 페이지만 사용, 실제 기능에서는 미사용)

---

## 잠재적 버그

### 1. `React` import 누락
- **위치:** 24번째 줄 `children: React.ReactNode`
- **문제:** `React`를 import하지 않고 `React.ReactNode` 사용
- **결과:** `React is not defined` ReferenceError 가능성
- **해결:** `import type { ReactNode } from "react"` 후 `children: ReactNode` 사용

### 2. `onClick` 등 이벤트 핸들러 미지원
- **문제:** `<button>`을 렌더링하지만 `onClick` 등 클릭 이벤트를 props로 받지 않음
- **결과:** 카테고리 필터처럼 클릭 시 선택/토글이 필요한데, Chip 자체로는 동작 구현 불가
- **해결:** `React.ButtonHTMLAttributes` 확장 또는 최소한 `onClick` prop 추가

### 3. `state="hover"`와 실제 hover 불일치
- **문제:** `hover`가 prop으로만 전달되며, CSS `:hover`와 연동되지 않음
- **결과:** 부모가 hover 상태를 감지해 `state="hover"`를 넘겨야 하는 비일반적 사용
- **해결:** CSS `:hover`로 hover 스타일 처리, 또는 내부 state + `onMouseEnter`/`onMouseLeave`로 관리

### 4. `count` 음수·과다 숫자 처리 없음
- **문제:** 음수, 매우 큰 수, `NaN` 등에 대한 검증 없음
- **결과:** `-5`, `9999` 등 비정상 표시 가능, 고정 너비에서 overflow 가능
- **해결:** 범위 검증 및 `999+` 같은 포맷팅 적용 검토

### 5. `children` 텍스트 overflow
- **문제:** 너비가 고정(86px, 109px)인데 `children` 길이에 따른 truncate 미적용
- **결과:** 긴 라벨이 잘리거나 레이아웃 깨짐
- **해결:** `truncate`/`overflow-hidden` 및 `title` attr 등 고려

### 6. 접근성 미지원
- **문제:** 필터/탭 역할인데 `aria-pressed`, `aria-selected` 등 없음
- **결과:** 스크린 리더 사용자가 선택 여부를 알기 어려움
- **해결:** 선택형 Chip인 경우 `aria-pressed={state === "pressed"}` 등 추가

---

## 고도화 제안

### 1. Button HTML 속성 확장
- **제안:** `ChipProps`에서 `React.ButtonHTMLAttributes<HTMLButtonElement>` 확장
- **효과:** `onClick`, `disabled`, `aria-*` 등 표준 버튼 속성 사용 가능

### 2. `disabled` 지원
- **제안:** `disabled` prop 추가 및 스타일 분리
- **효과:** 비활성 Chip 표현 및 클릭 방지

### 3. `className` prop 추가
- **제안:** `className?: string` prop으로 스타일 확장
- **효과:** 사용처에서 추가 스타일 적용 가능

### 4. 내부 hover 처리
- **제안:** `state`를 `"default" | "pressed"` 정도로 줄이고, hover는 CSS 또는 내부 state로 처리
- **효과:** 사용성이 단순해짐

### 5. `count` 포맷팅
- **제안:** 큰 숫자일 때 `999+`, `1.2k` 등 포맷 옵션
- **효과:** 가독성 및 레이아웃 안정성 향상

### 6. `count` 선택 prop
- **제안:** `count?: number`로 변경
- **효과:** 숫자가 없는 Chip(예: 단순 라벨) 사용 가능

### 7. JSDoc과 실제 색상 불일치
- **현재:** JSDoc은 "초록색 배경"으로 설명, `bg-brand-primary`는 파란색(#5189FA)
- **제안:** JSDoc을 실제 색상에 맞게 수정

---

## 요약 표

| 구분 | 항목 | 심각도 |
|------|------|--------|
| 버그 | React import 누락 | 높음 |
| 버그 | onClick 미지원 | 높음 |
| 버그 | count overflow 가능 | 중 |
| 버그 | children overflow 가능 | 중 |
| 버그 | hover 처리 방식 비일반적 | 낮음 |
| 고도화 | Button props 확장 | 권장 |
| 고도화 | disabled 지원 | 권장 |
| 고도화 | 접근성 속성 추가 | 권장 |