## Todo Component
할 일 목록을 표시하고 완료 상태를 변경할 수 있는 공통 컴포넌트입니다. 하나의 컴포넌트로 모바일과 웹 환경에 모두 대응할 수 있도록 설계되었습니다.

<img width="903" height="841" alt="image" src="https://github.com/user-attachments/assets/9be3d54a-7ba6-488c-8f13-05e8d79ceced" />


## 📦 Props

Prop | Type | Required | Description
-- | -- | -- | --
content | string | ✅ | 할 일의 상세 내용
isCompleted | boolean | ✅ | 완료 여부 (true 시 취소선 및 투명도 적용)
onToggle | () => void | ❌ | 클릭 시 상태를 변경하는 핸들러 함수
isWeb | boolean | ❌ | 웹 버전 UI 적용 여부 (기본값: false)

## 🎨 주요 특징
- 가변형 레이아웃 (Responsive)
- isWeb Prop에 따라 아이콘 크기, 텍스트 크기, 요소 간격이 자동으로 조절됩니다.
- 모바일: 아이콘 12px, 간격 12px, text-xs-r 적용.
- 웹: 아이콘 20px, 간격 16px, text-md-r 적용.
- 디자인 시스템 반영 (Style)

## 💻 사용 예시
```
import CalendarDate from "@/components/common/Todo/todo";

// 또는 상대 경로: 
import CalendarDate from "../components/common/Todo/todo";
```
```
// 1. 모바일 버전 (기본)
<Todo 
  content="법인 설립 안내 드리기" 
  isCompleted={false} 
  onToggle={handleToggle} 
/>

// 2. 웹 버전
<Todo 
  content="프로젝트 폴더 구조 설정" 
  isCompleted={true} 
  isWeb={true} 
  onToggle={handleToggle} 
/>
```