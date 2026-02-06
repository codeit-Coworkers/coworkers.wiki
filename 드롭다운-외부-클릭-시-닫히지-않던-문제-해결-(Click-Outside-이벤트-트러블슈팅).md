
## 문제

드롭다운 UI를 사용하면서, 예상과 다르게 동작하는 문제가 발생했다.
드롭다운이 열린 상태에서 다른 영역을 클릭하면 자동으로 닫혀야 하는데, 아무 곳이나 클릭해도 기존 드롭다운이 계속 열린 채로 남아 있는 현상이 발생했다.

<img width="513" height="378" alt="image" src="https://github.com/user-attachments/assets/7f8303a7-e1d2-4701-b97b-f478886e04fb" />


문제의 원인을 찾아보니 상위에 걸어둔 `e.stopPropagation()` 때문이었다.


## 일반적으로..

일반적으로 드롭다운 외부 클릭을 감지할 때는 document에 클릭 이벤트를 등록하고,
클릭된 요소가 드롭다운 내부가 아니면 닫히도록 구현한다. 보통 아래와 같은 형태의 코드가 사용된다.

그리고 이벤트가 발생했을 때 클릭된 요소가 드롭다운 내부인지 확인하고, 내부가 아니라면 닫는 방식이다.

<img width="580" height="277" alt="image" src="https://github.com/user-attachments/assets/d90eccee-36c0-46eb-86c4-0f298b105b55" />

이 방식은 대부분 정상적으로 동작하지만, 이번 경우에는 이벤트가 document까지 도달하지 못하는 상황이 발생했다. 바로 `e.stopPropagation()`때문이다.


## 브라우저의 이벤트는..

브라우저의 이벤트는 단순히 한 번 실행되는 것이 아니라, 일정한 흐름을 따라 전달된다.

이벤트는 먼저 document에서 시작해 클릭된 요소까지 내려오는 `캡처링 단계`,
실제 클릭된 요소에서 실행되는 `타겟 단계`, 그리고 다시 부모 요소를 따라 document까지 올라가는 `버블링 단계`를 거친다.

기본적으로 addEventListener는 버블링 단계에서 이벤트를 받도록 설정되어 있다.
즉, 클릭된 요소에서 이벤트가 실행된 뒤 다시 위로 올라왔을 때 document에서 감지하게 된다.

문제는 드롭다운을 감싸고 있는 `div`태그가 이벤트 전파를 중간에 막고 있었다는 점이다.
따라서 stopPropagation()이 실행되면서 이벤트가 document까지 올라가지 못했고, 결국 외부 클릭 감지가 동작하지 않게 된 것이다.

<img width="513" height="407" alt="image" src="https://github.com/user-attachments/assets/5cecf590-405f-4787-beda-d4771692aa9f" />

> 드롭다운 내부 클릭 → stopPropagation 실행 → 이벤트가 document까지 전달되지 않음 → outside click 감지 실패 → 드롭다운이 닫히지 않음.


## 해결

이 문제를 해결하기 위해 이벤트를 버블링 단계가 아니라 캡처링 단계에서 감지하도록 수정했다.
즉, 이벤트가 내려오는 과정에서 document가 이벤트를 받도록 변경한 것이다.

<img width="607" height="182" alt="image" src="https://github.com/user-attachments/assets/7dd180bf-553c-4dc1-b0ef-828cf36ef134" />


이렇게 변경하면 이벤트가 `실제 클릭 요소에 도달하기 전`에 `document가 먼저 이벤트를 감지`하게 되므로, 
내부에서 `stopPropagation`이 호출되더라도 외부 클릭 감지가 정상적으로 동작하게 된다.

결과적으로 드롭다운 외부를 클릭했을 때 정상적으로 닫히는 동작을 복구할 수 있었고,
여러 드롭다운이 동시에 열려 있지 않게 동작하게 되었다.

<img width="435" height="319" alt="image" src="https://github.com/user-attachments/assets/85795f8d-f4de-40ce-866c-ecdff4492423" />



