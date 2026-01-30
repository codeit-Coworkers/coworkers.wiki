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
### 날짜 단독 사용법
```
import CalendarDate from "@/components/common/CalendarDate";

<CalendarDate 
  selectedDate={date} 
  onSelectDate={(newDate) => setDate(newDate)} 
/>
```
### 시간 단독 사용법
```
import CalendarTime from "@/components/common/CalendarTime";

// 1. 기본 사용 (시간 선택)
<CalendarTime 
  selectedTime={time} 
  onSelectTime={(newTime) => setTime(newTime)} 
/>

// 2. 초기값 예시
// selectedTime="14:30" 전달 시 해당 항목 하이라이트
```
### 통합 사용법
```
import Calendar from "@/components/common/Calendar";

// 기본 통합형 사용 (날짜 + 시간 선택)
<Calendar />
```