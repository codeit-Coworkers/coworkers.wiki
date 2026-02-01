# Badge 컴포넌트
<img width="852" height="806" alt="image" src="https://github.com/user-attachments/assets/7fb8e00e-6ab2-4e9d-ad87-f745bcbc19ef" />

진행 상태를 표시하는 Badge 컴포넌트입니다. 아이콘과 숫자(current/total)를 함께 표시합니다.

## 📦 Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `state` | `'done' \| 'ongoing' \| 'start'` | ✅ | Badge 상태 (완료/진행중/시작) |
| `size` | `'small' \| 'large'` | ✅ | Badge 크기 |
| `current` | `number` | ✅ | 현재 달성한 개수 |
| `total` | `number` | ✅ | 총 개수 |

### State 설명
- **`done`**: 완료 상태 (체크 아이콘, 초록색)
- **`ongoing`**: 진행 중 (로딩 아이콘, 초록색)
- **`start`**: 시작 전 (빈 원, 회색 - 0/0일 때만)

### Size 설명
- **`small`**: 58px × 25px, 14px 텍스트
- **`large`**: 66px × 28px, 16px 텍스트

## 🎨 사용 예시
<img width="371" height="92" alt="image" src="https://github.com/user-attachments/assets/74176a22-dc32-4de4-abe6-5c11e65c5f65" />

### 기본 사용법
```
import Badge from "@/components/common/Badge";
// 또는 상대경로: import Badge from "../../../components/common/Badge";


function MyComponent() {
  return (
    <div>
      {/* 진행 중 - Small */}
      <Badge state="ongoing" size="small" current={3} total={5} />
      
      {/* 완료 - Large */}
      <Badge state="done" size="large" current={5} total={5} />
      
      {/* 시작 전 - Small */}
      <Badge state="start" size="small" current={0} total={0} />
    </div>
  );
}
```