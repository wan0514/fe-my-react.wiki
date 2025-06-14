## render 함수의 역할과 작동 흐름 이해

이 문서는 바닐라 JS로 React의 `render` 함수 구조를 구현하고 실험하며 학습한 내용을 정리한 것이다.  
VNode 트리 순회, DOM API 매핑, children 처리 방식, React와의 구조적 유사성까지 단계별로 정리했다.

---

### 1. render 함수는 어떤 역할을 하는가?

- `render(vnode, container)`는 JSX를 통해 만들어진 Virtual DOM(VNode)을 기반으로, 실제 DOM을 생성하고 이를 지정된 컨테이너에 마운트하는 역할을 한다.
- React에서는 이 render가 초기 마운트뿐 아니라 이후 변경된 Virtual DOM을 실제 DOM과 비교(diff)하여 갱신하는 역할도 포함하지만, 현재 구현에서는 **최초 마운트 전용 역할**을 담당한다.
- 핵심적으로 `render`는 다음과 같은 세 가지 기능을 갖는다:
  1. VNode를 기반으로 실제 DOM을 생성한다
  2. 지정된 container를 초기화한다
  3. 생성한 DOM을 container에 append한다

---

### 2. 전체 흐름: JSX → VNode → DOM 트리

JSX로 작성된 코드 예:

```jsx
const element = <h1 className="title">Hello</h1>;
```

1. 이 JSX는 `esbuild.jsxFactory = 'createElement'` 설정에 의해 `createElement('h1', { className: 'title' }, 'Hello')`로 변환된다.
2. `createElement`는 이 정보를 담은 **VNode 객체**를 반환한다.
3. `render(vnode, container)`가 호출되면:
   - VNode를 기반으로 실제 DOM을 생성 (`createDom` 함수 내부에서 수행)
   - 기존 container 내부를 초기화
   - 생성한 DOM을 container에 append

이때 `createDom` 함수는 재귀적으로 호출되어 VNode 트리를 모두 순회하며 DOM 트리를 구성한다.

---

### 3. DOM API와 VNode 구조의 연결

React의 렌더링 흐름은 결국 다음 DOM API들로 수렴된다:

| 기능 | 사용한 DOM API |
|------|----------------|
| 태그 생성 | `document.createElement(tagName)` |
| 텍스트 생성 | `document.createTextNode(value)` |
| 속성 설정 | `setAttribute(key, value)` |
| 자식 연결 | `appendChild(childDom)` |

→ 우리는 VNode의 `type`, `props`, `children` 값을 읽어 위 API를 순차적으로 실행하게 된다.

---

### 4. children 처리 방식에 대한 이해

JSX에서 children은 다양하게 표현될 수 있다:

```jsx
<div>
  hello
  <span>world</span>
</div>
```

- 이 경우 `<div>`의 children은 `[ "hello", <span>...</span> ]` 으로 파싱된다
- 중요한 점은 React 내부에서 모든 children을 **배열 형태로 통일**하여 처리한다는 점이다
  - 하나일 경우에도 배열로 감싸서 일관성 있게 관리함
  - 이는 재귀 렌더링이나 diff 알고리즘 구현 시 큰 이점이 된다

우리는 이를 반영하여 `createElement` 단계에서 children을 배열로 통일되도록 구현하고,  
`createDom`에서 이를 `forEach`로 재귀 순회하며 DOM을 구성한다.

---

### 5. 재귀 트리 구조 이해

VNode는 본질적으로 트리 구조이다.  
`createDom(vnode)` 함수는 이 구조를 그대로 따라 재귀적으로 호출되며 전체 DOM 트리를 구성한다.

예:

```js
function createDom(vnode) {
  if (vnode.type === 'TEXT_ELEMENT') {
    return document.createTextNode(vnode.props.nodeValue);
  }

  const dom = document.createElement(vnode.type);

  // props 설정
  Object.entries(vnode.props).forEach(([key, value]) => {
    if (key !== 'children') dom.setAttribute(key, value);
  });

  // 자식 재귀 호출
  vnode.props.children.forEach(child => {
    const childDom = createDom(child);
    dom.appendChild(childDom);
  });

  return dom;
}
```

→ 결국 `render`는 단 하나의 루트 VNode를 받아, **트리 전체를 실제 DOM으로 순회 생성하는 재귀 진입점**이다.

---

### 6. 마운트 방식 이해

마지막 단계는 생성된 DOM 트리를 특정 container에 마운트하는 것이다.

```js
function render(vnode, container) {
  container.innerHTML = ''; // 초기화
  const dom = createDom(vnode);
  container.appendChild(dom);
}
```

- 이 초기화 방식은 간단하지만, 이후 diff 알고리즘이 도입되면 변경된 부분만 반영하도록 바뀌게 될 것이다.
- 현재는 **가장 단순한 Full Replace 방식**으로 이해했다.

---

### 7. 배운 점 정리

- `render`는 JSX에서 만들어진 VNode를 DOM으로 연결하는 핵심 흐름의 중심 함수
- 모든 children을 배열로 통일하고, 재귀 호출로 트리 구조를 순회해야 Virtual DOM 구조에 맞는 렌더링이 가능함
- DOM API를 최소한으로 사용하면서도 React 구조와 유사한 렌더링 시스템을 구현할 수 있음
- 이후 diff, patch, hydration 등의 고급 기능을 설계하기 위한 기초가 됨
