**파일 위치:** `coworkers/src/components/common/Dropdown/Dropdown.tsx`  
**실제 사용처:** `TaskCard`, `BoardDetailArticle`, `CommentItem`, `BoardListSectionHeader`, `TaskCreateModal`, `GroupHeader`, `MemberItem`

---

## 잠재적 버그

### 1. TaskCard: `<button>` 안에 Dropdown 감싸기
- **위치:** `TaskCard.tsx` 40-49라인
- **코드:** `<button type="button"><Dropdown .../></button>`
- **문제:** button 안에 또 다른 클릭 영역(Dropdown)을 넣으면 HTML 규격 위반, 접근성·동작 문제 가능
- **해결:** button 제거 후 Dropdown만 사용

### 2. 드롭다운 루트에 `position: relative` 없음
- **위치:** `Dropdown.tsx` 231라인 `<div ref={rootRef}>`
- **문제:** 리스트가 `absolute`인데 루트에 `relative`가 없어, 포지셔닝 기준이 상위에 의존함
- **결과:** 스크롤·overflow 구간, 모달 등에서 리스트가 의도치 않은 위치에 보일 수 있음
- **해결:** 루트 div에 `relative` 추가

### 3. 리스트 위치 고정 (`left`/`right` 미지정)
- **문제:** 리스트에 `mt-[10px]`만 있어, 화면 하단에서 열면 뷰포트 밖으로 나갈 수 있음
- **결과:** 스크롤 없이 보이지 않는 메뉴가 생길 수 있음
- **해결:** 필요한 경우 위로 열리거나, `left: 0`, `right: 0` 등으로 위치 고정 후 `transform` 또는 `bottom` 사용

### 4. `setOpen` 콜백 인자 이름 오류
- **위치:** 235, 242, 251라인 `setOpen((item) => !item)`
- **문제:** boolean state에 `item`이라는 이름 사용
- **결과:** 코드 이해와 유지보수 저하
- **해결:** `setOpen((prev) => !prev)` 또는 `setOpen((isOpen) => !isOpen)` 등으로 변경

### 5. react-router-dom 의존성
- **문제:** `useNavigate()`를 사용하므로 `Router` 밖에서는 에러
- **결과:** Storybook, 단위 테스트 등에서 사용 시 `Router` 래핑 필요
- **해결:** `link` 사용 시에만 `useNavigate` 호출하거나, `navigate`를 prop으로 받을 수 있게 변경

### 6. `finalOptions`가 빈 배열일 때
- **문제:** `options={[]}`를 넘기면 리스트가 비어 있음
- **결과:** 동작상 문제는 없으나, 빈 드롭다운이 열리는 UX는 검토 필요

---

## 고도화 제안

### 1. `value` / 제어 모드 지원
- **현재:** 내부 state로만 선택 값 관리
- **제안:** `value?: string`, `onChange?: (value: string) => void` 등으로 제어형 지원
- **효과:** 상위 상태와 동기화, 초기값 설정이 쉬움

### 2. 키보드 접근성
- **현재:** 마우스 클릭만 지원
- **제안:** Enter/Space로 열기, Arrow로 이동, Enter로 선택, Esc로 닫기
- **효과:** 키보드/스크린 리더 사용성 향상

### 3. ARIA 속성 보강
- **제안:** `aria-expanded`, `aria-haspopup`, `aria-controls`, `role="listbox"`, `role="option"` 등 추가
- **효과:** 스크린 리더가 “메뉴/리스트”로 인식 가능

### 4. 리스트 위치 옵션
- **제안:** `placement?: "bottom" | "top" | "left" | "right"` 또는 Popper/Floating UI 도입
- **효과:** 공간에 따라 위/아래로 열기 등 유연한 배치

### 5. `options` 비어 있을 때 처리
- **제안:** 빈 배열이면 트리거 비활성화 또는 “옵션 없음” 메시지
- **효과:** 빈 드롭다운 클릭으로 인한 혼란 방지

### 6. `index.ts` 추가
- **제안:** Badge/Chip처럼 `index.ts`로 export 통일
- **효과:** import 경로 일관성

### 7. `navigate` inject 가능하게
- **제안:** `navigate?: (path: string) => void` prop 추가
- **효과:** Router 밖에서도 테스트/스토리북에서 사용 가능

---

## 요약 표

| 구분 | 항목 | 심각도 |
|------|------|--------|
| 버그 | TaskCard의 button > Dropdown 래핑 | 높음 |
| 버그 | 루트에 `position: relative` 없음 | 중 |
| 버그 | 리스트 viewport 하단 overflow | 중 |
| 버그 | `setOpen` 콜백 인자 이름 혼동 | 낮음 |
| 고도화 | 제어형(value/onChange) 지원 | 권장 |
| 고도화 | 키보드 접근성 | 권장 |
| 고도화 | ARIA 속성 추가 | 권장 |
| 고도화 | placement 옵션 | 선택 |