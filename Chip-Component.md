# Chip 컴포넌트
<img width="683" height="800" alt="image" src="https://github.com/user-attachments/assets/a8d74c91-a420-46fd-98ec-2f65d092c5ec" />

카테고리나 상태를 표시하는 Chip 컴포넌트입니다. 라벨과 숫자를 함께 표시하며, 클릭 가능한 인터랙션을 지원합니다.

## 📦 Props

## 📦 Props

| Prop | Type | Default | Required | Description |
|------|------|---------|----------|-------------|
| `state` | `'default' \| 'hover' \| 'pressed'` | - | ✅ | Chip 상태 |
| `size` | `'small' \| 'large'` | - | ✅ | Chip 크기 |
| `count` | `number` | - | ✅ | 표시할 숫자 |
| `children` | `ReactNode` | - | ✅ | 라벨 텍스트 |

### State 설명
- **`default`**: 기본 상태 (흰색 배경, 테두리 있음)
- **`hover`**: 호버 상태 (흰색 배경, 테두리 없음)
- **`pressed`**: 선택/눌림 상태 (초록색 배경)

### Size 설명
- **`small`**: 86px × 33px, 13px 텍스트
- **`large`**: 109px × 43px, 16px 텍스트

## 🎨 사용 예시

<img width="439" height="78" alt="image" src="https://github.com/user-attachments/assets/650ca0cf-959a-4bf2-81a7-7a293e24e118" />


### 기본 사용법

```
import Chip from "@/components/common/Chip";
// 또는 상대경로: import Chip from "../../../components/common/Chip";

function MyComponent() {
  return (
    <div>
      {/* 기본 - Large */}
      <Chip state="default" size="large" count={3}>
        법인 등기
      </Chip>
      
      {/* 선택됨 - Small */}
      <Chip state="pressed" size="small" count={5}>
        개인 등기
      </Chip>
      
      {/* 호버 - Large */}
      <Chip state="hover" size="large" count={8}>
        부동산 등기
      </Chip>
    </div>
  );
}
```