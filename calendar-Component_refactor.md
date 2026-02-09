**파일 위치:** `coworkers/src/components/common/Calendar/`  
- `Calendar.tsx` – 날짜·시간 통합 UI  
- `CalendarDate.tsx` – 날짜 선택  
- `CalendarTime.tsx` – 시간 선택  

**실제 사용처:** `TaskCreateModal.tsx`, `CalendarPicker.tsx`(ListPage), `TestCalendar.tsx`

---

## 잠재적 버그

### 1. CalendarDate: 다음 달 날짜 계산 오류
- **위치:** `CalendarDate.tsx` 68–72라인
- **코드:** `day: result.length - lastDate`
- **문제:** 다음 달 날짜를 잘못 계산함  
  - 예: `firstDay = 6`, `lastDate = 31`일 때 `37 - 31 = 6` → 6일로 표시되지만, 실제로는 1일이어야 함
- **영향:** 달력 그리드에서 다음 달 첫날들이 1, 2, 3… 대신 6, 7, 8…처럼 잘못 표시됨

### 2. Props 인터페이스 중복 정의
- **위치:** `CalendarDate.tsx` (6–18, 39–42라인), `CalendarTime.tsx` (6–19, 40–43라인)
- **문제:** `Props` 인터페이스가 두 번 정의됨
- **영향:** 유지보수 시 혼란, 나중에 정의된 것이 덮어쓰므로 의도치 않은 타입 변경 가능성

### 3. Calendar 컴포넌트 제어 불가
- **위치:** `Calendar.tsx`
- **문제:** `selectedDate`, `selectedTime`을 내부 state로만 관리하고 있어 외부에서 초기값·변경값 제어 불가
- **영향:** `TaskCreateModal`처럼 모달이 열릴 때 기존 날짜/시간을 미리 채워 넣기 어려움

### 4. `toLocaleDateString()` 로케일 미지정
- **위치:** `Calendar.tsx` 54라인
- **코드:** `selectedDate.toLocaleDateString()`
- **문제:** 브라우저/OS 로케일에 따라 포맷이 달라짐 (예: `2025. 2. 9.` vs `2/9/2025`)
- **영향:** 서비스 전반에서 날짜 표시 형식이 일관되지 않음

### 5. CalendarPicker – `selectedDate` 타입 불일치
- **위치:** `CalendarPicker.tsx`
- **문제:** `selectedDate: Date`(필수)인데 `CalendarDate`는 `Date | null` 허용
- **영향:** 날짜 미선택 시 초기값이 `null`인 경우 `CalendarPicker` 사용 시 타입 에러 가능

### 6. 버튼 접근성
- **위치:** `CalendarDate.tsx`, `CalendarTime.tsx`
- **문제:** ◀ / ▶ 같은 유니코드 문자 사용, `aria-label` 없음
- **영향:** 스크린 리더 사용자에게 버튼 역할·의도 전달 어려움

---

## 고도화 제안

### 1. 제어 컴포넌트 / 비제어 컴포넌트 모두 지원
- `value` + `onChange` 패턴으로 제어 가능하게
- `defaultValue`만 주면 비제어로 동작
- 예:  
  `value?: { date: Date | null; time: string | null }`  
  `onChange?: (value: { date: Date | null; time: string | null }) => void`

### 2. `minDate` / `maxDate` 지원
- 선택 가능한 날짜 범위 제한
- 예: `minDate?: Date`, `maxDate?: Date`

### 3. 시간 형식 및 인터벌 설정
- **현재:** 30분 단위 고정
- **제안:** `interval?: 15 | 30 | 60` 같은 prop으로 단위 변경
- 24시간 형식 외에 12시간(오전/오후) 표시 옵션 검토

### 4. `CalendarTime` period 초기값
- **현재:** `selectedTime`과 무관하게 항상 `"am"`으로 시작
- **제안:** `selectedTime`이 있으면 그에 맞춰 초기 `period` 설정  
  예: `14:30`이면 초기값을 `"pm"`으로

### 5. `index.ts` 추가
- Badge처럼 `Calendar`, `CalendarDate`, `CalendarTime`을 한 파일에서 export
- import 경로 통일 (`@/components/common/Calendar`)

### 6. 날짜 포맷 유틸 분리
- `dateTime.ts`의 `getDateTime`과 통합
- 프로젝트 공통 날짜 포맷 함수 사용

### 7. 타임존 처리
- `new Date()` 생성 시 timezone 의도 명확히
- 서버와 맞춰 UTC/Local 처리 방식 정리

---

## 요약 표

| 구분 | 항목 | 심각도 |
|------|------|--------|
| 버그 | CalendarDate 다음 달 날짜 계산 오류 | 높음 |
| 버그 | Props 인터페이스 중복 정의 | 낮음 |
| 버그 | Calendar 제어 불가 (Controlled 모드 미지원) | 중 |
| 버그 | `toLocaleDateString()` 로케일 미지정 | 중 |
| 버그 | 버튼 aria-label 부재 | 낮음 |
| 고도화 | minDate/maxDate 지원 | 권장 |
| 고도화 | 제어/비제어 모드 지원 | 권장 |
| 고도화 | period 초기값을 selectedTime 기준으로 | 선택 |
