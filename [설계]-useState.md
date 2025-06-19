# 📐 useState 구현 설계 흐름 및 주요 고민 일지

> React의 핵심 개념을 바닐라 JS로 직접 구현하면서 마주한 구조적 문제와, 이를 어떻게 해결했는지를 정리한 기록입니다.

---

## 🧩 초기 설계: 상태를 vnode에 넣기

- 처음에는 `vnode.state = ...` 형태로 상태 값을 vnode 객체에 직접 부여
- 그러나 **문제 발생**:
  - 리렌더링 시 새로운 vnode가 생성되기 때문에 이전에 저장한 상태가 유실됨
  - 즉, 상태 보존이 불가능
- 해결 방향:
  - 상태를 vnode 내부에 저장하는 방식은 적합하지 않다고 판단

---

## 🔁 리렌더링 시 상태 유지 문제

- 상태를 유지하려면 리렌더 시에도 이전 vnode의 상태를 새로운 vnode로 "옮겨줘야" 했음
- **문제**:
  - 컴포넌트가 중첩되면 vnode 구조가 깊어지고 상태를 옮겨주는 로직이 매우 복잡해짐
- 결론:
  - **vnode는 상태 저장소로 부적합** → 상태는 별도로 관리하자

---

## 🧠 새로운 설계: 상태는 따로, 함수로 연결

- 상태를 따로 보관하되, 어떤 컴포넌트와 연결되어야 함
- 관찰 포인트:
  - 함수형 컴포넌트는 "같은 함수"가 렌더링 시점에도 동일한 참조를 유지함
- 결정:
  - 함수 자체를 **고유한 key**로 보고, 해당 key로 상태를 연결

```js
const componentStateMap = new WeakMap(); // 함수 컴포넌트 → 상태 저장소
```

- WeakMap을 선택한 이유:
  - 함수 참조가 GC 대상이 되면 자동으로 상태도 제거됨
  - 수동 메모리 관리 없이 효율적인 상태 관리 가능

---

## 🎯 현재 렌더링 중인 컴포넌트 추적

- useState가 실행될 때, 어떤 컴포넌트의 렌더링 중인지 알아야 함
- 해결책:
  - `__CURRENT_STATE`라는 전역 컨텍스트에 현재 상태 저장소를 설정
  - evaluateFunctionComponent 내부에서 `setCurrentState(state)` 호출

```js
function evaluateFunctionComponent(vnode) {
  const state = getOrCreateComponentState(vnode.type);
  setCurrentState(state); // useState가 참조 가능
  return vnode.type(vnode.props);
}
```

---

## ⚙️ setState에서 어떻게 리렌더링?

- useState가 반환하는 `setState`가 어떤 컴포넌트를 리렌더링해야 하는지 알아야 함
- 고민:
  - setter에 매번 외부에서 컴포넌트 정보를 넣어줄 수는 없음
- 해결책:
  - 상태 저장소에 `rerender` 함수를 클로저로 저장

```js
state.rerender = () => {
  state.hookIndex = 0;
  setCurrentState(state);
  const newVNode = Component(props);
  const newDom = createDom(newVNode);
  oldVNode.__dom.replaceWith(newDom);
  oldVNode.__dom = newDom; // 최신화
}
```

- useState의 setter는 현재 state를 참조하고 있으므로,
  `state.rerender()`만 호출하면 자동으로 해당 컴포넌트 리렌더링 가능

---

## 🔄 리렌더링 시 DOM 교체 문제

- 상태 변경 후 `replaceWith()`로 새로운 DOM을 교체해야 함
- 문제:
  - vnode는 변경되기 때문에 `__dom`을 기억하지 않으면 교체 불가
- 해결:
  - 함수형 컴포넌트의 vnode에 `__dom`을 명시적으로 넣어줌
  - 이 DOM이 리렌더 시 기준이 되어, 정확한 위치에 교체 가능

---

## 🧷 vnode ↔ dom 간의 구조적 연결

- vnode는 실제 dom을 알아야 교체 가능하고
- 이벤트 위임을 위해 dom도 vnode를 알아야 함
- 설계 방향:
  - 함수형 vnode: `vnode.__dom = 실제 DOM`
  - 일반 DOM: `dom.__vnode = vnode` (이벤트 위임용)

---

## ✅ 최종 결과 요약

- `useState()`는 현재 랜더링 중인 컴포넌트의 상태를 정확히 추적
- `setState()`는 해당 컴포넌트를 정확히 리렌더
- 상태는 `WeakMap<ComponentFn, State>`으로 안전하고 효율적으로 보관
- vnode와 DOM 연결을 통해 리렌더링 정확히 동작

---

## 📌 회고 및 느낀점

- 상태를 vnode에 저장하려 했던 시도는 구조적 한계를 드러냈고,
- 함수 참조 자체를 상태의 기준으로 삼으면서 해결 실마리를 찾음
- 리렌더링, hookIndex 관리, DOM 교체 모두 클로저 기반으로 단순화함
- 실제 리액트 구조의 근간을 체감하면서, 추상화된 로직 뒤의 설계를 이해할 수 있었음