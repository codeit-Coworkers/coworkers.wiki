# 에러 처리 시스템 가이드

<img width="664" height="875" alt="image" src="https://github.com/user-attachments/assets/e72c2b77-a8da-40f8-97f0-0cb9a7176b30" />

## 테스트 방법

`/test/error-boundary` 페이지에서 각 에러 케이스 테스트 가능:
- 400 에러 → FetchBoundary 에러 UI
- 500 에러 → FetchBoundary 에러 UI + 다시 시도 버튼
- 401 에러 → 전체 화면 에러 UI
- Mutation 에러 → Toast 표시



## 목차
1. [사용법 (빠른 시작)](#1-사용법-빠른-시작)
2. [전체 구조](#2-전체-구조)
3. [에러 흐름](#3-에러-흐름)
4. [파일별 역할](#4-파일별-역할)
5. [상세 설명](#5-상세-설명)

---

## 1. 사용법 (빠른 시작)

### useQuery 사용 시 (데이터 조회)

```tsx
import { useSuspenseQuery } from "@tanstack/react-query";
import { FetchBoundary } from "@/providers/boundary";
import { fetchClient } from "@/lib/fetchClient";

// 컴포넌트 내부: 성공 케이스만 작성하면 됨
function UserProfile({ userId }: { userId: string }) {
  const { data } = useSuspenseQuery({
    queryKey: ["user", userId],
    queryFn: () => fetchClient(`/api/users/${userId}`),
  });

  return <div>{data.name}</div>;
}

// 사용하는 곳: FetchBoundary로 감싸기
function UserPage() {
  return (
    <FetchBoundary>
      <UserProfile userId="123" />
    </FetchBoundary>
  );
}
```

**결과:**
- 로딩 중 → 기본 로딩`(DefaultLoadingFallback)` UI 표시
- 성공 → UserProfile 렌더링
- 에러 → "다시 시도" 버튼이 있는 에러`(DefaultErrorFallback)` UI 표시
- 401 에러 → 전체 화면 에러`(GlobalErrorFallback)` + 로그인 페이지 이동 버튼

### useMutation 사용 시 (데이터 변경)

```tsx
import { useMutation } from "@tanstack/react-query";
import { fetchClient } from "@/lib/fetchClient";

function UpdateButton() {
  const mutation = useMutation({
    mutationFn: (data) => fetchClient("/api/update", {
      method: "POST",
      body: JSON.stringify(data),
    }),
    onSuccess: () => {
      alert("성공!");
    },
    // onError는 작성하지 않아도 됨 → 자동으로 Toast 표시
  });

  return <button onClick={() => mutation.mutate({ name: "새 이름" })}>수정</button>;
}
```

**결과:**
- 에러 발생 시 → 하단에 Toast 자동 표시 (예: `[400] 잘못된 요청입니다.`)

### 커스텀 로딩/에러 UI

```tsx
// 커스텀 로딩 UI
<FetchBoundary loadingFallback={<MySpinner />}>
  <UserProfile />
</FetchBoundary>

// 커스텀 에러 UI
<FetchBoundary errorFallback={<p>데이터를 불러올 수 없습니다</p>}>
  <UserProfile />
</FetchBoundary>

// 둘 다 커스텀
<FetchBoundary
  loadingFallback={<MySpinner />}
  errorFallback={<p>에러!</p>}
>
  <UserProfile />
</FetchBoundary>
```

---

## 2. 전체 구조

```
main.tsx
├── QueryClientProvider
│   ├── RouterProvider
│   │   └── errorElement: GlobalErrorFallback  ← 401 등 치명적 에러
│   │       └── 각 페이지
│   │           └── FetchBoundary  ← 개별 컴포넌트 에러
│   │               └── useSuspenseQuery 사용 컴포넌트
│   │
│   └── ToastContainer  ← mutation 에러 표시
```

### 핵심 원리

| 상황 | 처리 방식 | 결과 |
|------|-----------|------|
| `useQuery` 에러 | FetchBoundary가 잡음 | 해당 영역만 에러 UI |
| `useQuery` 401 에러 | GlobalErrorFallback으로 전파 | 전체 화면 에러 UI |
| `useMutation` 에러 | queryClient에서 Toast 표시 | 하단 Toast |

---

## 3. 에러 흐름

### Query 에러 흐름 (데이터 조회)

```
fetchClient에서 에러 발생 (예: 500 에러)
    ↓
HttpError throw
    ↓
useSuspenseQuery가 에러를 상위로 전파 (throwOnError: true)
    ↓
FetchBoundary의 ErrorBoundary가 catch
    ↓
DefaultErrorFallback 렌더링 ("다시 시도" 버튼)
```

### Query 401 에러 흐름 (인증 필요)

```
fetchClient에서 401 에러 발생
    ↓
HttpError throw
    ↓
useSuspenseQuery가 에러를 상위로 전파
    ↓
FetchBoundary의 ErrorBoundary가 catch
    ↓
DefaultErrorFallback에서 requireLogin 확인 → throw로 재전파
    ↓
GlobalErrorFallback이 catch (전체 화면)
    ↓
"로그인으로 이동" 버튼 표시
```

### Mutation 에러 흐름 (데이터 변경)

```
fetchClient에서 에러 발생
    ↓
HttpError throw
    ↓
useMutation이 에러를 queryClient로 전달 (throwOnError: false)
    ↓
queryClient의 onError 콜백 실행
    ↓
useToastStore.show() 호출
    ↓
ToastContainer가 Toast 렌더링
```

---

## 4. 파일별 역할

### 에러 처리 핵심 파일

| 파일 | 위치 | 역할 |
|------|------|------|
| `fetchClient.ts` | lib/ | fetch 래퍼. HTTP 에러를 HttpError로 변환 |
| `errorCode.ts` | utils/ | 에러 코드 정의 + 에러 객체를 UI용 데이터로 변환 |
| `queryClient.ts` | lib/ | React Query 설정. query는 throw, mutation은 toast |

### Boundary 컴포넌트

| 파일 | 위치 | 역할 |
|------|------|------|
| `FetchBoundary.tsx` | providers/boundary/ | ErrorBoundary + Suspense 조합. 개별 컴포넌트용 |
| `DefaultErrorFallback.tsx` | providers/boundary/ | FetchBoundary 기본 에러 UI. "다시 시도" 버튼 |
| `GlobalErrorFallback.tsx` | providers/boundary/ | 라우터 레벨 에러 UI. 401 등 치명적 에러용 |
| `DefaultLoadingFallback.tsx` | providers/boundary/ | 기본 로딩 UI |

### Toast 관련

| 파일 | 위치 | 역할 |
|------|------|------|
| `useToastStore.ts` | stores/ | Toast 상태 관리 (zustand) |
| `ToastContainer.tsx` | providers/ | Toast 렌더링. main.tsx에서 사용 |

---

## 5. 상세 설명

### fetchClient.ts

```ts
// fetch는 4xx, 5xx를 에러로 throw하지 않음
// → 직접 HttpError로 변환해서 throw해야 React Query가 에러로 인식

export class HttpError extends Error {
  status: number;      // HTTP 상태 코드 (400, 401, 500 등)
  statusText: string;  // 상태 텍스트
  data: { code?: number; message?: string } | null;  // 서버 응답 body
}

export async function fetchClient<T>(url: string, options?: RequestInit): Promise<T> {
  const response = await fetch(url, options);

  if (!response.ok) {
    // 4xx, 5xx → HttpError throw
    throw new HttpError(response.status, response.statusText, await response.json());
  }

  return response.json();
}
```

### errorCode.ts

```ts
// 에러 코드별 UI에 표시할 메시지 정의
export const ERROR_CODE = {
  default: { code: "ERROR", message: "알 수 없는 오류가 발생했습니다." },
  TypeError: { code: "통신 에러", message: "서버가 응답하지 않습니다." },
  400: { code: "400", message: "잘못된 요청입니다." },
  401: { code: "401", message: "인증이 필요합니다.", requireLogin: true },
  // ...
};

// 에러 객체 → UI용 데이터 변환
export function getErrorDataByCode(error: unknown) {
  if (error instanceof HttpError) {
    // 1순위: 서버가 보낸 에러 코드
    // 2순위: HTTP 상태 코드
  }
  // ...
}
```

### queryClient.ts

```ts
export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      throwOnError: true,  // 에러를 ErrorBoundary로 전파
      retry: 1,
    },
    mutations: {
      throwOnError: false,  // 에러를 전파하지 않음
      onError: (error) => {
        // Toast로 표시
        useToastStore.getState().show(`[${errorData.code}] ${errorData.message}`);
      },
    },
  },
});
```

### FetchBoundary.tsx

```tsx
// ErrorBoundary + Suspense 조합
// → 로딩/에러 처리를 선언적으로

export function FetchBoundary({ children, loadingFallback, errorFallback }) {
  return (
    <ErrorBoundary FallbackComponent={FetchErrorFallback}>
      <Suspense fallback={loadingFallback ?? <DefaultLoadingFallback />}>
        {children}
      </Suspense>
    </ErrorBoundary>
  );
}
```

### FetchErrorFallback.tsx

```tsx
export function FetchErrorFallback({ error, resetErrorBoundary }) {
  const errorData = getErrorDataByCode(error);

  // 401 에러는 상위로 전파 → GlobalErrorFallback이 처리
  if (errorData.requireLogin) {
    throw error;
  }

  // 일반 에러는 여기서 처리
  return (
    <div>
      <p>{errorData.message}</p>
      <button onClick={resetErrorBoundary}>다시 시도</button>
    </div>
  );
}
```

---

## 에러 코드 추가하기

백엔드와 협의한 에러 코드가 있다면 `errorCode.ts`에 추가:

```ts
export const ERROR_CODE = {
  // 기존 코드들...

  // 새로운 에러 코드 추가
  4001: { code: "4001", message: "요청 데이터가 올바르지 않습니다." },
  4011: { code: "4011", message: "로그인이 만료되었습니다.", requireLogin: true },
};
```


## 참고 문서: https://lasbe.tistory.com/204
