# Calendar Components (Date & Time Picker)

날짜와 시간을 선택할 수 있는 예약 시스템용 컴포넌트 그룹입니다. 단독으로 사용하거나 통합 캘린더 형태로 사용할 수 있습니다.

## 1. CalendarDate (날짜 선택)
날짜를 선택하는 달력 컴포넌트입니다. 연도/월 선택 모드를 지원합니다.
<img width="1059" height="794" alt="image" src="https://github.com/user-attachments/assets/bdc69f5d-0988-447c-8ca1-bb0e7053b4b5" />

### 📦 Props

Prop | Type | Required | Description
-- | -- | -- | --
selectedDate | Date | null | ✅
onSelectDate | (date: Date) => void | ✅ | 날짜 클릭 시 호출되는 핸들러 (Date 객체 반환)

## 🎨 주요 특징
- 멀티 모드 지원: 년/월/일 선택 모드를 지원하여 빠른 날짜 이동이 가능합니다.
- 오늘 표시: 오늘 날짜에는 별도의 하이라이트 스타일이 적용됩니다.
- 유연한 레이아웃: 이전/다음 달의 날짜도 표시하며, 클릭 시 해당 달로 자동 이동합니다.

## 2. CalendarTime (시간 선택)
오전/오후 세그먼트와 시간 리스트로 구성된 시간 선택 컴포넌트입니다.
<img width="1030" height="592" alt="image" src="https://github.com/user-attachments/assets/85221818-e84c-47a6-aabb-bb90b36212ba" />


### 📦 Props
Prop | Type | Required | Description
-- | -- | -- | --
selectedTime | string | null | ✅
onSelectTime | (time: string) => void | ✅ | 시간 클릭 시 호출되는 핸들러 (문자열 반환)

### 🎨 주요 특징
- AM/PM 전환: 버튼을 통해 오전과 오후 시간 리스트를 빠르게 전환할 수 있습니다.
- 커스텀 스크롤바: 스크롤바가 노출되지 않도록 처리되어 깔끔한 UI를 유지합니다.
- 30분 단위 제공: "00:00"부터 "23:30"까지 30분 간격의 선택지를 제공합니다.

## 3. Calendar (통합형)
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