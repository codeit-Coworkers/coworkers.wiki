**파일 위치:** `coworkers/src/components/common/Todo/todo.tsx`  
**실제 사용처:** `TaskCard`(taskcolumn), `TaskCard`(ListPage), `TestListPage`, `TestTodo`

---

## 잠재적 버그

### 1. `onToggle` 미전달 시 클릭 에러
- **위치:** `todo.tsx` 51라인 `onChange={onToggle}`
- **문제:** `onToggle`이 optional인데, 전달하지 않으면 `onChange`가 `undefined`를 호출
- **결과:** taskcolumn `TaskCard`처럼 `onToggle`을 넘기지 않으면 클릭 시 `onToggle is not a function` 에러 발생
- **해결:** `onChange={onToggle ? () => onToggle() : undefined}` 또는 `onChange={onToggle ?? (() => {})}` 처리

### 2. taskcolumn TaskCard에서 `onToggle` 누락
- **위치:** `TaskCard.tsx` 55–60라인
- **문제:** `Todo`에 `onToggle`을 전달하지 않음
- **결과:** 할 일 체크박스 클릭 시 위와 같은 런타임 에러 발생
- **해결:** 할 일 토글 로직 추가 후 `onToggle` 전달

### 3. 파일/컴포넌트 네이밍 불일치
- **위치:** `todo.tsx` (소문자) vs `Todo` (컴포넌트)
- **문제:** 다른 공통 컴포넌트(Badge, Button 등)는 PascalCase 파일명 사용
- **결과:** import 시 대소문자 혼동, 일관성 저하
- **해결:** `Todo.tsx`로 파일명 통일 검토

### 4. `content` 빈 문자열 처리
- **문제:** `content`가 `""`일 때도 렌더링됨
- **결과:** 빈 줄처럼 보이거나, 의미 없는 체크박스만 표시
- **해결:** `content`가 없을 때 early return 또는 placeholder 처리

---

## 고도화 제안

### 1. `disabled` 지원
- **현재:** 완료/미완료만 구분
- **제안:** `disabled?: boolean` prop 추가
- **효과:** 수정 불가 상태 표현 가능

### 2. `index.ts` 추가
- **제안:** Badge/Chip처럼 `index.ts`로 export
- **효과:** `@/components/common/Todo`로 import 통일

### 3. `onDelete` 또는 액션 옵션
- **제안:** 삭제/수정 등 추가 액션 prop 지원
- **효과:** 할 일 목록에서 바로 삭제 등 UX 개선

### 4. `aria-label` 보강
- **현재:** `sr-only` 체크박스로 기본 접근성 확보
- **제안:** `aria-label`로 "할 일 완료: {content}" 등 명시
- **효과:** 스크린 리더 사용자에게 맥락 전달

### 5. `content` truncate
- **현재:** 긴 텍스트에 대한 처리 없음
- **제안:** `truncate` 또는 `line-clamp` 적용
- **효과:** 레이아웃 안정성, 가독성 개선

### 6. `isWeb` 로직 단순화
- **현재:** `isWebForced` 등 조건이 다소 복잡
- **제안:** `variant?: "mobile" | "desktop" | "auto"` 등으로 단순화
- **효과:** 사용 패턴이 더 명확해짐

---

## 요약 표

| 구분 | 항목 | 심각도 |
|------|------|--------|
| 버그 | onToggle 미전달 시 클릭 에러 | 높음 |
| 버그 | taskcolumn TaskCard onToggle 누락 | 높음 |
| 버그 | 파일명 일관성 (todo vs Todo) | 낮음 |
| 고도화 | disabled 지원 | 권장 |
| 고도화 | index.ts 추가 | 선택 |
| 고도화 | content truncate | 선택 |