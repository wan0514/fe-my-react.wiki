# 이벤트 위임(Event Delegation) 설계

## 목표

React의 이벤트 시스템처럼, 모든 DOM 노드에 이벤트를 직접 등록하지 않고  
**루트 노드에 이벤트를 한 번만 등록한 뒤**, 이벤트가 발생한 target 기준으로  
해당 vnode의 props에 있는 핸들러를 찾아 실행하는 구조를 구현한다.

---

## 이벤트 위임이 필요한 이유

- 다수의 노드에 `addEventListener`를 각각 붙이면 **메모리 낭비** 및 **정리 어려움**
- 컴포넌트가 상태 변화로 인해 DOM을 제거/교체할 때 **이벤트 정리 누락 위험**
- 동일한 이벤트를 여러 노드에 등록해야 할 경우, **코드 중복 발생**

> 따라서 React는 이벤트를 루트에 위임하고, `event.target`을 기준으로 적절한 핸들러를 찾는다.

---

## 설계 구조

### 1. 루트 이벤트 등록

```js
const registeredEvents = new Set();

function addRootEvent(type, root) {
  if (registeredEvents.has(type)) return;

  root.addEventListener(type, dispatchEvent);
  registeredEvents.add(type);
}
```

### 2. 공용 이벤트 디스패처

```js
function dispatchEvent(event) {
  const type = event.type; // 예: 'click'
  const handlerKey = 'on' + type[0].toUpperCase() + type.slice(1); // 'onClick'

  let current = event.target;

  while (current) {
    const vnode = current._vnode;

    if (vnode?.props?.[handlerKey]) {
      vnode.props[handlerKey](event);
      break;
    }
    current = current.parentNode;
  }
}
```

---

## 핵심 아이디어

| 단계 | 설명 |
|------|------|
| 1 | JSX → `createElement(type, props)` 호출 시 `onClick` 같은 이벤트 핸들러가 `props`에 포함됨 |
| 2 | DOM 생성 시, 해당 노드에 `._vnode = vnode` 형태로 vnode를 바인딩 |
| 3 | 루트 노드에서 이벤트를 감지하고, `event.target`에서 시작해 부모로 순회 |
| 4 | `vnode.props['onClick']` 같은 키를 통해 적절한 핸들러를 찾고 실행 |

---

## 예시

```jsx
const vnode = createElement('button', { onClick: () => console.log('clicked') });
const dom = createDom(vnode);
document.body.appendChild(dom);

addRootEvent('click', document.body); // 한 번만 호출
```

---

## 향후 고려사항

- `SyntheticEvent`처럼 `stopPropagation`, `preventDefault` 등을 래핑할지 여부
- 버블링되지 않는 이벤트(`focus`, `blur`)는 별도 처리 필요
- useCapture 방식은 일단 생략하고 이후 도입 고려

---

## 요약

> 이벤트 위임 방식은 성능, 메모리 효율, 재사용성 측면에서 매우 유리하며  
> React는 이를 기반으로 복잡한 이벤트 시스템을 통합적으로 제어한다.

현재 우리는 이 구조를 바닐라 JS로 구현하여 React의 핵심 원리를 복습하고,  
더 나아가 상태 기반 랜더링과도 연결될 수 있도록 준비 중이다.