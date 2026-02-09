**파일 위치:** `coworkers/src/components/common/Input/Input.tsx`  
**실제 사용처:** `TaskCreateModal`, `TitleInput`, `ContentInput`, `BoardListHeader`, `CommentSection`, `ListEditModal`

---

## 잠재적 버그

### 1. `bg-surface-primary` / `bg-surface-secondary` 미정의
- **위치:** `inputVariantClassMap` (30-37라인)
- **문제:** Button과 동일하게 `surface` 색상이 `tailwind.config.js`에 없음
- **결과:** 배경색이 적용되지 않아 투명 또는 기본 스타일로 보일 수 있음
- **해결:** `tailwind.config.js`에 `surface` 정의 또는 `bg-background-primary` 등으로 교체

### 2. ContentInput의 `style`이 덮어쓰임
- **위치:** `Input.tsx` 117-120라인, `ContentInput.tsx` 35라인
- **문제:** ContentInput이 `style={{ height: contentHeight }}` (200/240)를 넘기지만, Input이 나중에 `style={{ height: inputSizeMap[size].base.height }}`를 넣어 덮어씀
- **결과:** 모바일 200px, 데스크톱 240px 대신 항상 200px만 적용됨
- **해결:** `style` 병합(`{ ...props.style, ...internalStyle }`) 또는 `content` size에 minHeight/height override 지원

### 3. `forwardRef` 미사용
- **문제:** ref를 받지 않아 부모에서 `inputRef.current?.focus()` 등 직접 제어가 어려움
- **결과:** 포커스 이동, 유효성 검사 후 포커스 등이 제한적
- **해결:** `forwardRef`로 ref 전달

### 4. `search` variant에 `text-color-primary` 누락
- **위치:** `inputVariantClassMap` search variant (34-36라인)
- **문제:** default에는 `text-color-primary`가 있으나, search에는 없음
- **결과:** 색상 상속에 따라 placeholder/텍스트 색이 예상과 다를 수 있음
- **해결:** search variant에도 `text-color-primary` 추가 검토

### 5. 비밀번호 토글 버튼에 `aria-label` 없음
- **위치:** 123-133라인
- **문제:** 스크린 리더가 버튼 역할을 알 수 없음
- **해결:** `aria-label="비밀번호 표시"` / `"비밀번호 숨기기"` 추가

### 6. `default` variant에 `border` 미지정
- **위치:** 28-32라인
- **문제:** `border-color-secondary`만 있고 `border` 두께가 없음
- **결과:** `border-width: 0`이면 테두리가 보이지 않을 수 있음
- **해결:** `border` 또는 `border-2` 등 명시

### 7. import 경로 일관성
- **위치:** 10-12라인
- **문제:** `../../../assets/` 사용, 다른 컴포넌트는 `@/assets/` 사용
- **해결:** `@/assets/`로 통일

---

## 고도화 제안

### 1. `error` / `errorMessage` prop
- **현재:** 에러 상태/메시지 표현 없음
- **제안:** `error?: boolean`, `errorMessage?: string` 추가
- **효과:** 폼 유효성 검사 후 에러 표시 가능

### 2. `disabled` 시각 처리
- **제안:** `disabled`일 때 opacity, 배경색 등으로 구분
- **효과:** 비활성 상태를 시각적으로 명확히 표현

### 3. `maxLength` + 글자 수 표시
- **제안:** `maxLength`가 있으면 `"{현재}/{최대}"` 표시 옵션
- **효과:** 입력 제한을 사용자가 쉽게 인지

### 4. `size="title"` 기본 사용
- **현재:** `inputSizeMap`에 `title` 존재, 기본 size는 `auth`
- **제안:** 기본값은 유지하되, `title` 사용처에서 혼동 없도록 JSDoc 보강

### 5. `index.ts` 추가
- **제안:** Badge/Chip처럼 `index.ts`로 export
- **효과:** `@/components/common/Input`로 import 통일

### 6. `Searchicon` 네이밍
- **현재:** `Searchicon` (소문자 i)
- **제안:** `SearchIcon`으로 PascalCase 통일

### 7. Textarea `rows` 지원
- **제안:** `size="content"`일 때 `rows` prop으로 높이 조절 옵션
- **효과:** 고정 height 대신 row 수 기반 유연한 높이 설정

---

## 요약 표

| 구분 | 항목 | 심각도 |
|------|------|--------|
| 버그 | `bg-surface-*` 미정의 | 높음 |
| 버그 | ContentInput style 덮어쓰임 | 중 |
| 버그 | forwardRef 미지원 | 중 |
| 버그 | 비밀번호 토글 aria-label 없음 | 낮음 |
| 버그 | search variant 텍스트 색 누락 가능 | 낮음 |
| 고도화 | error/errorMessage 지원 | 권장 |
| 고도화 | disabled 시각 스타일 | 권장 |
| 고도화 | style 병합 로직 개선 | 권장 |