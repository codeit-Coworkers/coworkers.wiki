
## 목차

1. [HOC가 뭔데?](#1-hoc가-뭔데)
2. [왜 HOC를 쓰는 건데?](#2-왜-hoc를-쓰는-건데)
3. [우리 프로젝트에서 어떻게 쓰고 있나?](#3-우리-프로젝트에서-어떻게-쓰고-있나)
4. [withAuth 코드 뜯어보기](#4-withauth-코드-뜯어보기)
5. [withLoggedInRedirect 코드 뜯어보기](#5-withloggedinredirect-코드-뜯어보기)
6. [router.tsx에서 적용하는 법](#6-routertsx에서-적용하는-법)
7. [전체 흐름 정리](#7-전체-흐름-정리)

---

## 1. HOC가 뭔데?

HOC는 **Higher-Order Component(고차 컴포넌트)** 의 줄임말이다.

이름이 어려워 보이지만 개념은 간단하다.

> **컴포넌트를 받아서, 기능을 추가한 새 컴포넌트를 리턴하는 함수**

비유하면 이렇다:

```
일반 햄버거  →  [ 치즈 추가 기계 ]  →  치즈버거
일반 컴포넌트 →  [ withAuth 함수 ]  →  로그인 체크가 붙은 컴포넌트
```

코드로 보면:

```tsx
// Team 컴포넌트를 withAuth에 넣으면
const ProtectedTeam = withAuth(Team);

// 로그인 체크 기능이 붙은 ProtectedTeam이 나온다
// Team 자체 코드는 하나도 안 바뀜!
```

---

## 2. 왜 HOC를 쓰는 건데?

만약 HOC 없이 로그인 체크를 한다면, **보호할 페이지마다 같은 코드를 복붙**해야 한다:

```tsx
// Team.tsx
function Team() {
  const isLoggedIn = useAuthStore((state) => state.isLoggedIn);
  const navigate = useNavigate();
  useEffect(() => {
    if (!isLoggedIn) navigate("/login", { replace: true });
  }, [isLoggedIn, navigate]);
  if (!isLoggedIn) return null;

  // ... 진짜 Team 로직
}

// MySettings.tsx - 똑같은 코드 또 복붙
function MySettings() {
  const isLoggedIn = useAuthStore((state) => state.isLoggedIn);
  const navigate = useNavigate();
  useEffect(() => {
    if (!isLoggedIn) navigate("/login", { replace: true });
  }, [isLoggedIn, navigate]);
  if (!isLoggedIn) return null;

  // ... 진짜 MySettings 로직
}

// Boards.tsx - 또 복붙...
// ListPage.tsx - 또 복붙...
// 10개 페이지에 전부...
```

문제점:
- 10개 페이지에 똑같은 코드가 10번 들어감
- 리다이렉트 경로를 바꾸고 싶으면? 10군데 다 수정해야 함
- 실수로 하나 빼먹으면? 그 페이지만 보호가 안 됨

HOC를 쓰면:

```tsx
// 로그인 체크 로직은 withAuth.tsx 한 곳에만 있고
// 각 페이지는 감싸기만 하면 끝
const ProtectedTeam = withAuth(Team);
const ProtectedMySettings = withAuth(MySettings);
const ProtectedBoards = withAuth(Boards);
```

**한 곳에서 관리, 어디서든 재사용.** 이게 HOC의 핵심이다.

---

## 3. 우리 프로젝트에서 어떻게 쓰고 있나?

HOC 2개를 만들었다:

| HOC | 파일 | 역할 |
|-----|------|------|
| `withAuth` | `src/hoc/withAuth.tsx` | 비로그인이면 `/login`으로 보냄 |
| `withLoggedInRedirect` | `src/hoc/withLoggedInRedirect.tsx` | 로그인 상태면 `/team`으로 보냄 |

적용 대상:

| 페이지 | HOC | 이유 |
|--------|-----|------|
| Team, EditTeam, MyHistory | withAuth | 로그인해야 볼 수 있는 페이지 |
| JoinTeam, AddTeam | withAuth | 로그인해야 볼 수 있는 페이지 |
| Boards, BoardWrite, BoardDetail | withAuth | 로그인해야 볼 수 있는 페이지 |
| MySettings | withAuth | 로그인해야 볼 수 있는 페이지 |
| ListPage | withAuth | 로그인해야 볼 수 있는 페이지 |
| LoginPage | withLoggedInRedirect | 이미 로그인했으면 갈 필요 없음 |

보호 안 하는 페이지 (누구나 접근 가능):
- `/` (랜딩 페이지)
- `/reset-password` (비밀번호 재설정)
- `/login/kakao` (카카오 OAuth 리다이렉트)

---

## 4. withAuth 코드 뜯어보기

`src/hoc/withAuth.tsx` 전체 코드:

```tsx
import { type ComponentType, useEffect } from "react";
import { useNavigate } from "react-router-dom";
import { useAuthStore } from "@/stores/useAuthStore";

export default function withAuth<Props extends object>(
  Component: ComponentType<Props>,
) {
  return function AuthenticatedComponent(props: Props) {
    const isLoggedIn = useAuthStore((state) => state.isLoggedIn);
    const navigate = useNavigate();

    useEffect(() => {
      if (!isLoggedIn) {
        navigate("/login", { replace: true });
      }
    }, [isLoggedIn, navigate]);

    if (!isLoggedIn) return null;

    return <Component {...props} />;
  };
}
```

한 줄 한 줄 설명:

### `withAuth<Props extends object>(Component: ComponentType<Props>)`

- `withAuth`는 함수다. 컴포넌트를 인자로 받는다.
- `ComponentType<Props>`는 React가 제공하는 타입인데, "React 컴포넌트면 다 OK"라는 뜻이다.
- `<Props extends object>`는 TypeScript 제네릭이다. 감싸진 컴포넌트의 props 타입을 그대로 유지해준다.

```tsx
// 예: Team이 { id: string } props를 받는다면
const ProtectedTeam = withAuth(Team);
<ProtectedTeam id="123" />  // ✅ id 타입 체크가 그대로 작동함
```

### `useAuthStore((state) => state.isLoggedIn)`

- `useAuthStore`에서 `isLoggedIn` 값만 꺼내온다.
- `state`는 store의 전체 상태 객체 `{ isLoggedIn, login, logout }`이고, 거기서 `isLoggedIn`만 선택한 것이다.
- 왜 `(state) => state.isLoggedIn`으로 하냐? 이렇게 하면 `isLoggedIn`**만 바뀔 때만** 리렌더링된다. 불필요한 리렌더링 방지!

### `useEffect` 부분

```tsx
useEffect(() => {
  if (!isLoggedIn) {
    navigate("/login", { replace: true });
  }
}, [isLoggedIn, navigate]);
```

- `isLoggedIn`이 `false`이면 `/login`으로 리다이렉트한다.
- `replace: true`는 브라우저 히스토리를 교체한다는 뜻이다. 뒤로가기 눌러도 보호 페이지로 못 돌아옴.
- `[isLoggedIn, navigate]`는 의존성 배열이다. `isLoggedIn`이 바뀔 때마다 이 effect가 다시 실행된다.
- 이게 왜 중요하냐? **로그인 상태에서 로그아웃하면** `isLoggedIn`이 `true → false`로 바뀌고, 그 순간 이 effect가 다시 실행되면서 자동으로 `/login`으로 보내진다.

### `if (!isLoggedIn) return null`

```tsx
if (!isLoggedIn) return null;
```

- 로그인 안 되어있으면 **아무것도 안 보여준다.**
- 이게 없으면? `useEffect`로 리다이렉트하기 전에 보호 페이지가 **잠깐 보였다가** 사라진다 (화면 깜빡임).
- `return null`로 먼저 막아놓고, `useEffect`가 리다이렉트를 처리한다.

### `return <Component {...props} />`

```tsx
return <Component {...props} />;
```

- 로그인 되어있으면 원래 컴포넌트를 **그대로** 보여준다.
- `{...props}`는 전달받은 props를 그대로 펼쳐서 넘겨준다.
- `withAuth(Team)`이면 여기서 `<Team {...props} />`가 되는 것이다.

---

## 5. withLoggedInRedirect 코드 뜯어보기

`src/hoc/withLoggedInRedirect.tsx` 전체 코드:

```tsx
import { type ComponentType, useEffect } from "react";
import { useNavigate } from "react-router-dom";
import { useAuthStore } from "@/stores/useAuthStore";

export default function withLoggedInRedirect<Props extends object>(
  Component: ComponentType<Props>,
) {
  return function LoggedInRedirectComponent(props: Props) {
    const isLoggedIn = useAuthStore((state) => state.isLoggedIn);
    const navigate = useNavigate();

    useEffect(() => {
      if (isLoggedIn) {
        navigate("/team", { replace: true });
      }
    }, [isLoggedIn, navigate]);

    if (isLoggedIn) return null;

    return <Component {...props} />;
  };
}
```

withAuth와 구조가 **완전히 똑같고**, 조건만 반대다:

| | withAuth | withLoggedInRedirect |
|--|---------|---------------------|
| 체크 조건 | `!isLoggedIn` (로그인 안 됨) | `isLoggedIn` (로그인 됨) |
| 리다이렉트 | → `/login` | → `/team` |
| 용도 | 비로그인 유저 차단 | 로그인 유저가 로그인 페이지 접근 차단 |

왜 필요하냐? 이미 로그인한 유저가 `/login` 페이지에 갈 이유가 없다. 가려고 하면 `/team`으로 보내주는 게 자연스럽다.

---

## 6. router.tsx에서 적용하는 법

`src/app/router.tsx`에서 이렇게 적용한다:

```tsx
import withAuth from "@/hoc/withAuth";
import withLoggedInRedirect from "@/hoc/withLoggedInRedirect";

// 1단계: HOC로 감싼 컴포넌트를 미리 만든다
const ProtectedTeam = withAuth(Team);
const ProtectedBoards = withAuth(Boards);
const GuestLoginPage = withLoggedInRedirect(LoginPage);
// ... 나머지도 동일

// 2단계: 라우트에서 원래 컴포넌트 대신 감싼 컴포넌트를 쓴다
{
  path: "team",
  children: [
    { index: true, element: <ProtectedTeam /> },      // Team → ProtectedTeam
    { path: ":id", element: <ProtectedTeam /> },
    // ...
  ],
},
{
  path: "login",
  children: [
    { index: true, element: <GuestLoginPage /> },      // LoginPage → GuestLoginPage
  ],
},
```

새로운 보호 페이지를 추가하고 싶으면:

```tsx
// 1. import 하고
import NewPage from "@/pages/NewPage";

// 2. withAuth로 감싸고
const ProtectedNewPage = withAuth(NewPage);

// 3. 라우트에 넣으면 끝
{ path: "new-page", element: <ProtectedNewPage /> }
```

---

## 7. 전체 흐름 정리

### 비로그인 유저가 /team에 접근하면?

```
1. /team 접근
2. ProtectedTeam (= withAuth(Team)) 렌더링 시도
3. useAuthStore에서 isLoggedIn 확인 → false
4. return null → 화면에 아무것도 안 보임 (깜빡임 방지)
5. useEffect 실행 → navigate("/login", { replace: true })
6. /login 페이지로 이동
```

### 로그인 유저가 /team에 접근하면?

```
1. /team 접근
2. ProtectedTeam (= withAuth(Team)) 렌더링 시도
3. useAuthStore에서 isLoggedIn 확인 → true
4. return <Team {...props} /> → 정상적으로 Team 페이지 보여줌
```

### 로그인 유저가 /login에 접근하면?

```
1. /login 접근
2. GuestLoginPage (= withLoggedInRedirect(LoginPage)) 렌더링 시도
3. useAuthStore에서 isLoggedIn 확인 → true
4. return null → 화면에 아무것도 안 보임
5. useEffect 실행 → navigate("/team", { replace: true })
6. /team 페이지로 이동
```

### 보호 페이지에서 로그아웃하면?

```
1. /team 에서 로그아웃 버튼 클릭
2. useAuthStore의 logout() 호출 → isLoggedIn이 false로 변경
3. withAuth 안의 useEffect가 isLoggedIn 변화 감지
4. navigate("/login", { replace: true }) 실행
5. /login 페이지로 자동 이동
```
