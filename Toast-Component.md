## Toast Component
사용자의 변경사항을 감지하여 알림을 주고, 즉각적인 저장 액션을 유도하는 공통 컴포넌트입니다. 하나의 컴포넌트로 모바일과 웹/태블릿 환경의 레이아웃 차이를 자동으로 대응하도록 설계되었습니다.

<img width="1235" height="326" alt="image" src="https://github.com/user-attachments/assets/a0249ca1-c719-4b8e-8c13-3b8e287af45e" />

## 📦 Props
Prop | Type | Required | Description
-- | -- | -- | --
message | string | ✅ | 토스트에 표시될 알림 문구
onSave | () => void | ✅ | '변경사항 저장하기' 버튼 클릭 시 실행될 핸들러 함수
onClose | () => void | ✅ | 토스트가 닫힐 때(자동 소멸 포함) 부모 상태를 제어하기 위한 콜백 함수
duration | number | ❌ | 토스트가 화면에 유지되는 시간 (ms 단위, 기본값: 5000)

## 🎨 주요 특징
반응형 레이아웃 (Responsive)
- 화면 너비에 따라 가변형(Desktop) 및 고정형(Mobile) 사이즈로 자동 대응합니다.
- 모바일: w-[calc(100vw-32px)], 아이콘 숨김 처리, text-sm-sb 적용.
- 웹/태블릿: max-w-[868px], AlertIcon 노출, text-lg-sb 적용.
인터랙션 (Interaction)
- 설정된 duration 이후 자동으로 페이드아웃되며 소멸합니다.
- useCallback을 통해 핸들러를 최적화하여 불필요한 리렌더링을 방지했습니다.
디자인 시스템 반영 (Style)
- 프로젝트 전역 컬러(brand-primary, color-inverse)를 사용합니다.

## 💻 사용 예시
```
import Toast from "@/components/common/Toast/Toast";

// 또는 상대 경로: 
import Toast from "../components/common/Toast/Toast";
```
```
// 1. 기본 사용 (자동 소멸 5초)
<Toast 
  message="저장하지 않은 변경사항이 있어요!" 
  onSave={handleSave} 
  onClose={() => setShowToast(false)} 
/>

// 2. 유지 시간 직접 설정 (3초)
<Toast 
  message="수정된 내용이 있습니다." 
  onSave={handleUpdate} 
  onClose={() => setShowToast(false)} 
  duration={3000}
/>
```