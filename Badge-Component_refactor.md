**파일 위치:** `coworkers/src/components/common/Badge/Badge.tsx`  
**실제 사용처:** `TaskCard.tsx`, `TestListPage.tsx`

---

## 잠재적 버그

### 1. `current > total` 미처리
- **현황:** `current`, `total` 검증 없이 `{current}/{total}`로 렌더링
- **문제:** 잘못된 데이터로 `5/3` 같은 비정상 표시 가능
- **영향:** 서버/클라이언트 데이터 오류 시 시각적으로 잘못된 배지가 노출됨

### 2. 음수 값 처리 부재
- **현황:** `current`, `total`에 음수 허용
- **문제:** `-1/5`, `2/-3` 등 비정상 표시 가능
- **영향:** 잘못된 API 응답이나 연산 오류 시 문제 발생

### 3. `total === 0`에서의 의미 모호
- **현황:** `current=0, total=0`만 `isZero`로 처리
- **문제:** `current=0, total=5`는 진행률 0%인데, `current=0, total=0`과 시각적으로 같은 처리 필요 여부가 불명확
- **영향:** UX 일관성/요구사항에 따라 개선 여지 있음

### 4. import 경로 불일치
- **현황:**
  - `TestBadge.tsx`: `from "../../components/common/Badge"`
  - `TaskCard.tsx`, `TestListPage.tsx`: `from "@/components/common/Badge/Badge"`
- **문제:** 일부는 `index.ts`를 거치고, 일부는 직접 `Badge.tsx`를 import
- **영향:** 유지보수 시 혼란 가능성, index export 변경 시 수정 필요

---

## 고도화 제안

### 1. 접근성 강화
- **현황:** Badge에 의미 전달용 레이블 없음
- **제안:**  
  `aria-label` 또는 `title` 추가  
  예: `aria-label="완료 5개 중 5개"`, `aria-label="진행 중 3개 중 5개"`

### 2. 유효성 검사 유틸 추가
- `current`, `total`이 0 이상이고 `current <= total`인지 검사
- 예외 케이스에 대한 fallback 정의 (예: `0/0`, `current > total`일 때 기본 표시 규칙)

### 3. 비정상 비율 처리 옵션
- `current > total`일 때 처리 방식 옵션 추가  
  - 예: `clamp`(total까지만 표시), `warning`(경고 스타일), `as-is`(현재처럼 그대로 표시)
- 숫자 포맷 옵션 (예: 1000 이상 시 `1,000/1,000` 등) 추가 검토

### 4. prop 확장성
- **현황:** 고정 `div`로만 렌더링
- **제안:**  
  `as` prop 또는 `className` prop으로 스타일/태그 확장 가능하게  
  (특히 다른 디자인 시스템/컴포넌트와 통합 시 유용)

### 5. loading / 비활성 상태
- 로딩 중에는 스켈레톤이나 placeholder 표시 옵션
- 비활성 상태용 시각 스타일 (예: opacity, 색상) 옵션 추가

### 6. 문서화 보강
- Storybook 또는 JSDoc 예시에 다음 추가:
  - `current > total`, `total === 0` 등 엣지 케이스
  - API/디자인 스펙에 따른 권장 사용 패턴

---

## 요약 표

| 구분 | 항목 | 심각도 |
|------|------|--------|
| 버그 | `current > total` 미처리 | 중 |
| 버그 | 음수 값 미처리 | 중 |
| 버그 | import 경로 불일치 | 낮음 |
| 고도화 | 접근성(aria-label) | 권장 |
| 고도화 | 유효성 검사 | 권장 |
| 고도화 | 확장성(className 등) | 선택 |