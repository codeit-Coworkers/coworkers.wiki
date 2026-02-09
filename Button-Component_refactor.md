**파일 위치:** `coworkers/src/components/common/Button/Button.tsx`  
**실제 사용처:** `TaskColumn.tsx`, `TestListPage.tsx`, `TestButton.tsx`

---

## 잠재적 버그

### 1. `bg-surface-primary` / `bg-surface-secondary` 미정의
- **현황:** `variantClassMap`의 `outline_blue`, `close`에서 `bg-surface-primary` 사용
- **문제:** `tailwind.config.js`에 `surface` 색상이 없음 (background만 정의됨)
- **결과:** 해당 클래스는 생성되지 않아, 배경색이 적용되지 않을 가능성이 큼
- **영향:** outline/close 버튼이 투명 배경으로 보이거나 의도와 다른 스타일이 됨

### 2. `fontClassMap`과 `buttonSizeMap.fontSize` 불일치
- **현황:** `fontClassMap`에는 `"lg-m"`, `"md-m"`만 존재
- **문제:** 새 size를 추가할 때 `fontSize`를 다른 값으로 주면 `fontClassMap[s.fontSize]`가 `undefined`가 됨
- **영향:** 런타임에서 폰트 클래스가 빠져 버튼 폰트 스타일이 깨질 수 있음

### 3. `type="button"` 미지정
- **현황:** `...props`로 HTML button 속성을 그대로 전달하고 있어, `type`이 넘어오지 않으면 기본값 `submit`이 적용됨
- **문제:** form 안에 있을 때 의도치 않은 form 제출 발생 가능
- **영향:** 폼 구조에 따라 예상치 못한 페이지 전환/리로드

### 4. `disabled` 시 시각적 피드백 부족
- **현황:** `disabled`는 HTML 속성으로 전달되지만, 별도 스타일이 없음
- **문제:** 비활성 버튼이 활성과 거의 구분되지 않을 수 있음
- **영향:** 클릭 불가 여부를 사용자가 잘 인지하지 못할 수 있음

### 5. `icon`만 있을 때 접근성
- **현황:** `icon`만 있고 `children`이 비어 있는 경우에 대한 처리가 없음
- **문제:** 텍스트가 없으면 스크린 리더가 버튼 목적을 설명하기 어려움
- **영향:** 접근성 저하

---

## 고도화 제안

### 1. `surface` 색상 정의 또는 교체
- **방법 1:** `tailwind.config.js`에 `surface: { primary: "#FFFFFF", secondary: "..." }` 추가
- **방법 2:** `bg-surface-primary` → `bg-background-primary` (또는 적절한 배경 토큰)로 변경

### 2. `fontClassMap` 타입 강화
- `fontSize`를 `buttonSizeMap`에서 추론해 `fontClassMap`과 매칭되도록 타입 정의
- 또는 `fontSize`에 대해 `fontClassMap`에 없는 값이 들어오면 fallback(`text-md-m` 등)을 사용하도록 처리

### 3. `type` 기본값 설정
- `type`을 명시적으로 지정:  
  `type={props.type ?? "button"}`
- form 안에서 사용할 때도 `submit` 의도가 없으면 `button`이 기본이 되도록 유지

### 4. `disabled` 시 스타일
- opacity, cursor 등으로 비활성 상태 시각화
- 예:  
  `disabled:opacity-50 disabled:cursor-not-allowed disabled:pointer-events-none`

### 5. 로딩 상태 지원
- 비동기 작업 버튼용 `loading` prop 추가
- 스피너 표시, 텍스트 변경, `disabled` 처리 등

### 6. `fullWidth` 옵션
- `width`가 `buttonSizeMap`에서 고정되어 있어 화면 너비에 맞추기 어려움
- `fullWidth` prop 추가 시 `width: 100%` 등으로 대응

### 7. 아이콘 위치 옵션
- 현재는 `icon`이 항상 `children` 앞에만 표시
- `iconPosition: "left" | "right"` 지원으로 아이콘 위치 유연성 확보

### 8. `index.ts` 추가
- Badge와 마찬가지로 `index.ts`를 두고 `export`를 한 곳에서 관리
- import 경로 통일 (`@/components/common/Button`)

---

## 요약 표

| 구분 | 항목 | 심각도 |
|------|------|--------|
| 버그 | `bg-surface-primary` 미정의 | 높음 |
| 버그 | `type="button"` 기본값 미지정 | 중 |
| 버그 | `fontClassMap` 확장성 | 낮음 |
| 버그 | disabled 시각 피드백 부족 | 중 |
| 고도화 | surface 색상/대체 클래스 정의 | 필수 |
| 고도화 | disabled 스타일 | 권장 |
| 고도화 | loading 상태 | 선택 |
| 고도화 | fullWidth 옵션 | 선택 |
