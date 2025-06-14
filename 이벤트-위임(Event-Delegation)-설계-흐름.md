

### 목표

모든 이벤트를 루트(root) 노드에 단 한 번만 바인딩한 뒤,  
이벤트 발생 시 `event.target` 기준으로 적절한 핸들러를 탐색해 실행한다.

---

### 전체 구조 요약

```
[JSX onClick 전달]
       ↓
[createElement]
  └── props = { onClick: fn }
       ↓
[createDom]
  └── DOM node._vnode = vnode
       ↓
[DOM 트리 생성 완료]
       ↓
[addRootEvent (루트 노드에 1회 이벤트 등록)]
       ↓
[유저 클릭 발생]
       ↓
[event.target ⬅️ 브라우저가 알려주는 클릭 대상]
       ↓
[_vnode 탐색 시작 → 상위 노드로 순회]
       ↓
[props[handlerKey] 확인]
       ↓
[핸들러 실행]
```

---

### 이벤트 위임 작동 방식 (Flow)

```
User Click
  ↓
event.target DOM 노드
  ↓
해당 노드의 _vnode 확인
  ↓
  ↳ 있으면 → props에서 핸들러 실행
  ↳ 없으면 → 부모 노드로 올라가며 반복
```

---

### 처리 흐름

1. JSX에서 onClick 등 이벤트 핸들러는 props에 포함됨  
2. createDom 시 vnode를 DOM node에 `.vnode` 또는 `._vnode` 등으로 저장  
3. 루트 노드에 이벤트를 등록 (`click`, `input`, 등 필요한 타입만 1회 등록)  
4. 이벤트 발생 시, `event.target`을 기준으로 상위 노드로 순회  
5. `.props`에 해당 핸들러가 있으면 실행  

---

### 설계의 핵심 아이디어

- 이벤트를 루트에만 등록하면 바인딩 수를 줄일 수 있음
- vnode 참조를 통해 이벤트 핸들러 위치를 정확하게 찾아낼 수 있음
- 이벤트 타입에 따라 `onClick`, `onChange` 등 키 값을 동적으로 계산해 구분

---

### 참고: React 방식과의 유사성

- React도 실제로 루트에 이벤트를 한 번만 바인딩
- 이벤트 발생 시 target부터 시작해 상위로 올라가며 vnode 기반 핸들러 탐색
- SyntheticEvent 등을 통해 추가적인 일관성 제어는 현재 구현 단계에서 제외
>리액트에서 이벤트 객체를 랩핑하는 이유가 브라우저마다 다른 이벤트 인터페이스를 통일하고 제어를 쉽게 하기 위함인데, 학습 차원에서 해당 부분까지 고려하는 것보다 기본적인 흐름을 이해하는 것이 더 중요하다고 판단되어 구현에서 제외함

---

## 향후 확장 고려

- stopPropagation, preventDefault 래핑할 필요성?
- focus/blur처럼 버블링이 되지 않는 이벤트는 어떻게 처리할지?