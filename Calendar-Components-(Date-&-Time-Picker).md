# Calendar Components (Date & Time Picker)

날짜와 시간을 선택할 수 있는 예약 시스템용 컴포넌트 그룹입니다. 단독으로 사용하거나 통합 캘린더 형태로 사용할 수 있습니다.

## 📦 Props

1. CalendarDate (날짜 선택)
날짜를 선택하는 달력 컴포넌트입니다. 연도/월 선택 모드를 지원합니다.

<img width="1059" height="794" alt="image" src="https://github.com/user-attachments/assets/e63b9cf4-ba04-43db-8578-a4face5330dc" />



| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `selectedDate` | `'Date / null'` | ✅ | 현재 선택된 날짜 객체 |
| `onSelectDate` | `'(date: Date) => void'` | ✅ | 날짜 선택 시 호출되는 핸들러 |

###

2. CalendarTime (시간 선택)
오전/오후 세그먼트와 시간 리스트로 구성된 시간 선택 컴포넌트입니다.

<img width="1030" height="592" alt="image" src="https://github.com/user-attachments/assets/7b11baec-c8c8-4fde-a5b7-bbb11a84d92c" />


| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `selectedTime` | `'string / null'` | ✅ | 선택된 시간 문자열 (예: "14:30") |
| `onSelectTime` | `'(time: string) => void'` | ✅ | 시간 선택 시 호출되는 핸들러 |

3. Calendar (통합형)
CalendarDate와 CalendarTime이 결합된 통합 예약 컴포넌트입니다. 날짜 변경 시 선택된 시간이 초기화되는 로직이 포함되어 있습니다.

## 🎨 사용 예시

### 기본 사용법
```
import CalendarDate from "@/components/common/Calendar/CalendarDate";
import CalendarTime from "@/components/common/Calendar/CalendarTime";
import Calendar from "@/components/common/Calendar/Calendar";

// 또는 상대 경로: 
import CalendarDate from "../components/common/Calendar/CalendarDate";
import CalendarTime from "../components/common/Calendar/CalendarTime";
import Calendar from "../components/common/Calendar/Calendar";
```
### 통합 사용 (Combined Usage)
```
Calendar 컴포넌트를 사용하여 날짜와 시간이 통합된 카드 형태로 간편하게 사용할 수 있습니다.

TypeScript
import Calendar from "@/components/common/Calendar";

function ReservationPage() {
  return (
    <div className="flex flex-col items-center">
      <h2>방문 일정 선택</h2>
      {/* 날짜와 시간이 통합된 카드 형태의 컴포넌트 */}
      <Calendar />
    </div>
  );
}
```

### 단독 사용법
```
import CalendarDate from "@/components/common/CalendarDate";
import CalendarTime from "@/components/common/CalendarTime";

function CustomPicker() {
  const [date, setDate] = useState<Date | null>(null);
  const [time, setTime] = useState<string | null>(null);

  return (
    <div className="flex gap-10">
      <CalendarDate selectedDate={date} onSelectDate={setDate} />
      <CalendarTime selectedTime={time} onSelectTime={setTime} />
    </div>
  );
}
```