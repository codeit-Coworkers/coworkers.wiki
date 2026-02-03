## Calendar Component
CalendarDate와 CalendarTime을 조합하여 날짜와 시간을 통합적으로 선택할 수 있는 컴포넌트입니다. 날짜 선택 시 시간이 초기화되는 로직이 포함되어 있어 데이터의 정합성을 보장합니다.


## 📦 Props
Calendar 메인 컴포넌트는 내부 상태(Internal State)로 동작하며, 필요에 따라 외부에서 onChange 콜백을 추가하여 확장할 수 있습니다.

Calendar (Main)
Prop | Type | Required | Description
 -- | -- | -- | -- 
selectedDate | Date | null | ✅ | 현재 선택된 날짜 객체 
selectedTime | string | null | ✅ | 선택된 시간 ("HH:mm" 포맷)

CalendarDate (Sub)
Prop | Type | Required | Description 
-- | -- | -- | -- 
selectedDate | Date | null | ✅ | 현재 선택된 날짜 
onSelectDate | (date: Date) => void | ✅ | 날짜 선택 시 실행될 핸들러

CalendarTime (Sub)
Prop | Type | Required | Description 
-- | -- | -- | -- 
selectedTime | string | null | ✅ | 현재 선택된 시간 
onSelectTime | (time: string) => void | ✅ | 시간 선택 시 실행될 핸들러


## 🎨 주요 특징
- 다중 선택 모드 지원: CalendarDate 내부에서 연도 선택, 월 선택, 달력 보기의 3가지 모드를 지원합니다.
- 상태 연동 로직: 날짜(handleDateChange)를 새로 선택하면 기존에 선택된 시간(selectedTime)이 자동으로 null로 초기화됩니다.
- 디자인 시스템 적용:
bg-background-primary, text-brand-primary 등 프로젝트 전용 Tailwind 테마 컬러 사용.
font-pretendard 서체 및 shadow-lg를 통한 카드 타입 UI 구현.
- 커스텀 스크롤바: CalendarTime 영역에 CSS Injection을 통해 스크롤바를 숨겨 깔끔한 UI를 유지합니다.


## 💻 사용 예시
```
절대 경로 사용 시
import Calendar from "@/components/common/Calendar/Calendar";
import CalendarDate from "@/components/common/Calendar/CalendarDate";
import CalendarTime from "@/components/common/Calendar/CalendarTime";

상대 경로 사용 시
import Calendar from "../components/common/Calendar/Calendar";
import CalendarDate from "../components/common/Calendar/CalendarDate";
import CalendarTime from "../components/common/Calendar/CalendarTime";
```

통합 사용예시
```
export default function Page() {
  return (
    <div className="p-10">
      <Calendar />
    </div>
  );
}
```

단독 사용 예시(날짜)
```
import { useState } from "react";

const DatePickerOnly = () => {
  const [date, setDate] = useState<Date | null>(null);

  return (
    <CalendarDate 
      selectedDate={date} 
      onSelectDate={(newDate) => setDate(newDate)} 
    />
  );
};
```

단독 사용 예시(시간)
```
import { useState } from "react";

const TimePickerOnly = () => {
  const [time, setTime] = useState<string | null>(null);

  return (
    <CalendarTime 
      selectedTime={time} 
      onSelectTime={(newTime) => setTime(newTime)} 
    />
  );
};
```


## 🛠 내부 로직 (Selection Logic)
- Header Navigation: ◀, ▶ 버튼으로 월 단위 이동이 가능하며, 중앙의 년/월 클릭 시 선택 모드(Year -> Month -> Day)가 전환됩니다.
- Time Slot: 00:00부터 23:30까지 30분 단위의 시간 슬롯을 제공하며, 오전/오후 탭으로 구분됩니다.
- Selection Display: 날짜와 시간이 모두 선택되었을 때만 하단에 YYYY. MM. DD. HH:mm 선택됨 안내 바가 노출됩니다.