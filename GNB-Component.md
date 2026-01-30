# GNB Component

글로벌 네비게이션 바 컴포넌트입니다. 화면 크기에 따라 모바일/데스크탑 버전을 자동으로 렌더링합니다.


## 스크린 샷
<img width="1011" height="741" alt="image" src="https://github.com/user-attachments/assets/b06ba40c-fd33-4ce7-a47a-61805d05ff73" />


## TestPage 경로
- /test/gnb

## 📦 Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| - | - | - | Props 없음 (반응형 자동 처리) |

### 버전 설명
- **모바일**: 햄버거 메뉴 + 슬라이드 패널
- **데스크탑**: 고정 사이드바 (270px)
- **데스크탑 Folded**: 접힌 사이드바 (72px, 아이콘만 표시)

### 전역 상태 (useGnbStore)
- **`isFolded`**: 사이드바 접힘 상태
- **`toggleFolded`**: 접힘 토글 함수
- **`selectedItem`**: 현재 선택된 메뉴 아이템(추후 삭제 / UI를 위한 임시 사용)

## 🎨 사용 예시

### 기본 사용법
```tsx
import Gnb from "@/components/gnb/Gnb";

function Layout({ children }) {
  return (
    <div className="flex">
      <Gnb />
      <main className="flex-1">{children}</main>
    </div>
  );
}
```

### Folded 상태 제어
```tsx
import { useGnbStore } from "@/components/gnb/useGnbStore";

function MyComponent() {
  const { isFolded, toggleFolded } = useGnbStore();

  return (
    <button onClick={toggleFolded}>
      {isFolded ? "펼치기" : "접기"}
    </button>
  );
}
```
