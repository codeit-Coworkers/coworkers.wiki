**파일 위치:** `coworkers/src/components/common/Modal/`  
- `Modal.tsx` - 공통 컨테이너  
- `ModalButton.tsx` - 테스트용 버튼  
- `Contents/` - 각종 콘텐츠 모달

**실제 사용처:** `ArticleDeleteModal`, `TaskColumnModals`, `GroupHeader`, `TeamMemberSection`, `CommentItem`, `TestModal`

---

## 잠재적 버그

### 1. ListPage에서 Modal 미사용
- **위치:** `ListPage.tsx` 237–262라인
- **문제:** `ListCreateModal`, `TaskCreateModal`을 공통 `Modal`이 아닌 커스텀 overlay(`fixed inset-0`, `onClick`)로 래핑
- **결과:** Portal 미사용, `body overflow` 미처리 등으로 Modal과 동작이 달라짐
- **해결:** `Modal`로 감싸서 사용하도록 통일

### 2. TeamDeleteModal 타입/이름 혼동
- **위치:** `TeamDeleteModal.tsx`
- **문제:** 파일명은 `TeamDeleteModal`인데 컴포넌트·타입은 `DangerModal`, `DangerModalProps`
- **결과:** 의미 파악과 수정 시 혼란
- **해결:** `TeamDeleteModal`, `TeamDeleteModalProps` 등으로 맞추기

### 3. DangerModal / TeamDeleteModal 액션 버튼 미연결
- **위치:** `DangerModal.tsx` 28라인, `TeamDeleteModal.tsx` 30라인
- **문제:** "회원 탈퇴", "팀 삭제" 버튼에 `onClick` 없음
- **결과:** 버튼 클릭 시 아무 동작 없음
- **해결:** `onConfirm` 등 콜백 prop 추가 후 연결

### 4. ESC로 닫기 미구현
- **위치:** `Modal.tsx`
- **문제:** JSDoc에 "ESC 닫기 별도 구현 필요"라고 적혀 있으나 미구현
- **결과:** 키보드 사용성이 떨어짐
- **해결:** `keydown`으로 `Escape` 시 `onClose` 호출

### 5. `modalRoot` 미존재 시 렌더링 실패
- **위치:** `Modal.tsx` 84–86라인
- **문제:** `modalRoot`가 없으면 `null` 반환
- **결과:** 개발 환경/구성이 다를 때 에러 없이 모달이 안 뜰 수 있음
- **해결:** 콘솔 경고 또는 fallback 렌더링(예: `document.body`) 고려

### 6. ModalButton 불필요한 Fragment
- **위치:** `ModalButton.tsx` 52–62라인
- **문제:** `<>...</>`로 감싼 단일 `button`만 있음
- **해결:** Fragment 제거

---

## 고도화 제안

### 1. Focus trap
- **현재:** 모달 열릴 때 포커스 관리 없음
- **제안:** 모달 열리면 내부 첫 포커스 가능 요소에 포커스, 닫힐 때 원래 요소로 복귀
- **효과:** 스크린 리더·키보드 사용성 향상

### 2. `ModalButton` hover/active 스타일
- **현재:** `Button` 컴포넌트와 달리 hover/active 스타일 없음
- **제안:** `hover:bg-interaction-hover`, `active:bg-interaction-pressed` 등 추가
- **효과:** 인터랙션 피드백 개선

### 3. Modal 크기/변형 옵션
- **현재:** `md:w-[384px]` 고정
- **제안:** `size?: "sm" | "md" | "lg"` 또는 `className` prop으로 확장
- **효과:** 다양한 모달 크기 대응

### 4. `closeOnOverlayClick` 옵션
- **현재:** 배경 클릭 시 항상 닫힘
- **제안:** `closeOnOverlayClick?: boolean` (기본값 `true`)
- **효과:** 확인 전용 모달 등에서 실수로 닫히는 것 방지

### 5. `aria-modal`, `role="dialog"`
- **현재:** 접근성 속성 없음
- **제안:** `role="dialog"`, `aria-modal="true"`, `aria-labelledby` 등 추가
- **효과:** 스크린 리더가 모달임을 인식

### 6. 콘텐츠 모달 공통 패턴
- **현재:** DangerModal/TeamDeleteModal 등 구조가 비슷함
- **제안:** 제목·설명·버튼을 받는 공통 `ConfirmModal` 컴포넌트 도입
- **효과:** 중복 제거, 일관성 향상

---

## 요약 표

| 구분 | 항목 | 심각도 |
|------|------|--------|
| 버그 | ListPage에서 Modal 미사용 | 높음 |
| 버그 | DangerModal/TeamDeleteModal 액션 버튼 미연결 | 높음 |
| 버그 | TeamDeleteModal 타입/이름 혼동 | 낮음 |
| 버그 | ESC로 닫기 미구현 | 중 |
| 고도화 | Focus trap | 권장 |
| 고도화 | ESC로 닫기 | 권장 |
| 고도화 | 접근성 속성 추가 | 권장 |
| 고도화 | closeOnOverlayClick 옵션 | 선택 |