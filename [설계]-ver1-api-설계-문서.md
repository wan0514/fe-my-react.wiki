
# 설계 문서

## 1. 개요
본 문서는 바닐라 JS 기반으로 구현된 가벼운 React 유사 프레임워크의 핵심 설계 및 동작 흐름을 정리합니다. 

api는 ver1으로 명명하며, 함수형 컴포넌트를 재사용할 경우 무조건 고유한 key를 부여하는 것을 전제로 합니다.

주요 모듈(요소 생성, 렌더링, 상태 관리, 이벤트 위임, 패치 알고리즘 등)의 역할과 상호 연관을 단계별로 설명합니다.

---

## 2. VNode 생성: `createElement.js`
- **함수**: `createElement(type, config, ...children)`
  - JSX로부터 `type`(DOM 태그 또는 함수형 컴포넌트), `props`, `children`을 취합하여 VNode 객체 생성
  - 문자열/숫자는 `createTextElement`로 `TEXT_ELEMENT` 타입 래핑
  - 단일/다중 children은 `props.children`에 단일값 또는 배열로 저장

- **텍스트 요소 래핑**: `createTextElement(text)`
  - `{ type: 'TEXT_ELEMENT', props: { nodeValue: text, children: [] } }` 형태 반환

```js
{ type, props: { ..., children: [...], nodeValue? } }
```

---

## 3. 컴포넌트 상태 저장: `componentState.js`
- **저장소**: `componentStateMap: WeakMap<object, State>`
- **키 관리**:
  - 원시 키(`string`, `number`, 등)는 `keyRegistry: Map<primitive, WeakRef<object>>`와 `FinalizationRegistry`로 더미 객체에 매핑하여 WeakMap 키로 사용
  - `toWeakKey(instanceKey)` 함수로 모든 키를 객체 참조로 변환

- **인터페이스**:
  - `getComponentState(instanceKey)` → `State`
  - `setComponentState(instanceKey, state)`

```ts
interface State {
  instanceKey: any;             // 각 컴포넌트 인스턴스 고유 식별자
  componentType: Function;      // 컴포넌트 함수 레퍼런스
  props: Record<string, any>;   // 최근 전달된 props
  hookIndex: number;            // 렌더링 시 훅 순서 관리
  stateBucket: any[];           // 각 useState 슬롯별 값
  dom: Node | null;             // 해당 컴포넌트의 루트 DOM 노드
  rerender: () => void;         // 상태 변경 시 호출할 콜백
}
```

---

## 4. 훅 컨텍스트: `context.js`
- **전역 변수**: `__CURRENT_STATE`
- **함수**:
  - `setCurrentState(state)` → 현재 렌더 중인 컴포넌트 상태 설정
  - `getCurrentState()` → 현 컨텍스트 `state` 반환

이 컨텍스트를 통해 `useState` 훅 호출 시 알맞은 `stateBucket` 참조가 가능해집니다.

---

## 5. 상태 훅: `useState.js`
1. `getCurrentState()`로 `state` 획득 후, `stateBucket[state.hookIndex]`에 초기값 할당
2. 클로저로 `currentIndex` 캡처한 `setState(nextValue)` 생성
   - 함수 형 업데이트 지원: `nextValue(prev)`
   - 동일성 검사: `Object.is(prev, next)` 같으면 리렌더 방지
   - 변경 시 `stateBucket[currentIndex] = next` 및 `state.rerender()` 호출
3. `state.hookIndex++` 후 `[stateBucket[currentIndex], setState]` 반환

이로써 각 훅 슬롯마다 독립적 상태 유지 및 안전한 재렌더 트리거 보장

---

## 6. 렌더링 흐름: `render.js`

### 6.1. `render(vnode, container)`
- `container.innerHTML = ''`로 초기화 후 유효성 검사(`isRenderable`)
- **함수형 컴포넌트**: `renderFunctionComponent` → VNode 평가 → `createDom` → `container.appendChild`
- **일반 엘리먼트/텍스트**: `createDom(vnode)` → `appendChild`
- 이벤트 위임 초기화: `initEventDelegation(container)`


### 6.2. `createDom(vnode)`
1. **함수형 처리**: `typeof type==='function'` → `renderFunctionComponent` 재귀 호출
2. **텍스트**: `TEXT_ELEMENT` → `document.createTextNode(nodeValue)`
3. **엘리먼트**: `document.createElement(type)`
   - `props` 순회하여 `className`, 속성 설정 (`children` 제외)
   - `dom.__vnode = vnode` 저장
   - 자식 `props.children` 재귀 `createDom` 호출 후 `appendChild`

이 과정을 통해 VNode 트리를 실제 DOM으로 전개합니다. 


### 6.3. 함수형 컴포넌트 평가: `renderFunctionComponent(vnode)`

`renderFunctionComponent`는 함수형 컴포넌트를 호출하고, 그 결과 VNode를 생성·렌더링 컨텍스트와 연결하는 역할을 합니다.

**함수형 컴포넌트의 상태 관리**와 **재렌더 로직**을 구성하는 주요 함수는 아래와 같습니다.

  - `renderFunctionComponent`: 최초 렌더 → VNode 생성  
  - `initComponentInstance`: 컴포넌트 상태 저장소 초기화  
  - `createRerenderCallback`: 상태 변경 시 재실행·패치

***


#### 1. `renderFunctionComponent(vnode)`

- **Input**  
  - `vnode`: `{ type: ComponentFunction, props: { …, key? }, dom? }`  
- **Output**  
  - 컴포넌트 함수 호출 결과로 나온 새로운 VNode 트리  

- **주요 흐름**  
  1. **인스턴스 키 결정**  
     - `instanceKey = props.key ?? type`  
     - 키가 있으면 이를, 없으면 함수 레퍼런스를 키로 사용  
  2. **상태 조회/초기화**  
     - `state = getComponentState(instanceKey)`  
     - 없으면 `initComponentInstance(instanceKey, vnode.type)` 호출하여 새 `state` 생성  
  3. **props 업데이트**  
     - `state.props = vnode.props`  
     - 이후 훅(`useState`, `useEffect` 등)들이 이 `props`를 참조  
  4. **훅 컨텍스트 준비**  
     - `prepareHookContext(state)` → 내부에서  
       - `state.hookIndex = 0`  
       - `setCurrentState(state)` (현재 훅 실행 대상 컴포넌트 지정)  
  5. **컴포넌트 함수 호출**  
     - `return state.componentType(state.props)`  
     - 사용자 정의 함수형 컴포넌트를 실제 실행하여 새로운 VNode 트리 반환  


#### 2. `initComponentInstance(instanceKey, componentType)`

- **역할**  
  - 컴포넌트별로 관리할 `state` 객체를 최초 한 번만 생성하고 저장  
- **Input**  
  - `instanceKey`: 위에서 결정된 고유 키  
  - `componentType`: 호출할 컴포넌트 함수  
- **Output**  
  - 새로운 `state` 객체(내부 저장소에 등록됨)  

- **주요 동작**  
  1. 상태 객체 (`state`) 생성
   ```ts
   state {
     instanceKey: any;             // 각 컴포넌트 인스턴스 고유 식별자
     componentType: Function;      // 컴포넌트 함수 레퍼런스
     props: Record<string, any>;   // 최근 전달된 props
     hookIndex: number;            // 렌더링 시 훅 순서 관리
     stateBucket: any[];           // 각 useState 슬롯별 값
     dom: Node | null;             // 해당 컴포넌트의 루트 DOM 노드
     rerender: () => void;         // 상태 변경 시 호출할 콜백
   }
   ``` 
  2. `state.rerender = createRerenderCallback(state)`  
     - 이 컴포넌트가 상태 변경 시 자신을 다시 렌더링할 함수 연결  
  3. `setComponentState(instanceKey, state)`  
     - 전역 상태 저장소에 `state` 등록  


#### 3. `createRerenderCallback(state)`

- **역할**  
  - `useState` 등에서 반환된 `setState`가 호출되면, 이 함수를 통해 컴포넌트를 **재실행·패치**하도록 연결  
- **Input**  
  - `state`: 해당 컴포넌트 인스턴스의 상태 객체  
- **Output**  
  - `rerender()` 함수  

- **rerender 내부 흐름**  
  1. **훅 컨텍스트 초기화**  
     - `prepareHookContext(state)` → 훅 인덱스 리셋 등  
  2. **새 VNode 생성**  
     - `nextVNode = state.componentType(state.props)`  
     - 최신 `props`로 컴포넌트 함수 다시 호출  
  3. **패치 수행**  
     - `newDom = patch(state.dom, nextVNode)`  
     - 이전에 렌더된 DOM(`state.dom`)을 새 VNode와 비교·갱신  
  4. **DOM 참조 갱신**  
     - `state.dom = newDom`  

이로써 컴포넌트 내부에서 `setState` 호출 시, 해당 컴포넌트만 다시 렌더되고 패치되어 화면이 갱신됩니다.  

---

## 7. 패치 알고리즘: `patch.js`

패치 알고리즘은 이전 VNode 트리와 새로운 VNode 트리 간의 차이를 계산하여 실제 DOM에 최소한의 변경만 적용하도록 설계되었습니다. 주요 단계는 다음과 같습니다.

1. **노드 비교 시작**  
   - `patch(oldVNode, newVNode, parentDOM)` 형태로 호출됩니다.  
   - `oldVNode.dom` 또는 `parentDOM.childNodes[index]`에서 기존 DOM 참조를 획득합니다.  
   - `newVNode.dom`은 아직 없으므로 필요 시 새로 할당됩니다.

2. **타입(Type) 비교**  
   - `oldVNode.type !== newVNode.type`이면 완전히 다른 노드로 간주하여  
     ```js
     const newDOM = createDom(newVNode);
     oldDOM.replaceWith(newDOM);
     newVNode.dom = newDOM;
     ```  
   - 교체 후 해당 서브트리는 더 이상의 diff 없이 새로 생성됩니다.

3. **텍스트 노드 처리**  
   - 양쪽 `type === TEXT_ELEMENT`일 때  
     ```js
     if (oldVNode.props.nodeValue !== newVNode.props.nodeValue) {
       oldDOM.nodeValue = newVNode.props.nodeValue;
     }
     newVNode.dom = oldDOM;
     ```  
   - 텍스트 내용만 변경하여 DOM 접근 비용 최소화.

4. **일반 엘리먼트(Element) 처리**

- **Props(속성) 갱신**  
  - **삭제**: 이전 VNode에 있는데 새 VNode에 없는 속성 제거  
  - **추가/변경**: 새 VNode 속성 중 이전 값과 다르거나 신규인 것 설정  

- **Children(자식 노드) 갱신**  
  1. 이전·새 `children` 정리 (null/false 제거)  
  2. **Keyed vs Unkeyed**  
     - **Keyed**: 각 VNode에 `props.key`가 있으면, 이 `key`를 기준으로 기존 자식과 매칭  
     - **Unkeyed**: `key`가 없으면 인덱스(index)를 기준으로 매칭  
  3. 기존 DOM 자식들을 `Map<keyOrIndex, childDom>`에 저장  
  4. 새 VNode `children` 순회  
     - **매칭되는 DOM이 있으면** 재귀 `patch(matchedDom, childVNode)`  
     - **매칭되는 DOM이 없으면** `createDom(childVNode)` 후 `appendChild`  
  5. 마지막에 `Map`에 남은(새로운 자식에 포함되지 않은) DOM 노드는 `removeChild`  
5. **VNode 참조 업데이트**
   - 최종적으로 생성된 dom 반환
   - 컴포넌트 상태(`state.dom`)도 같은 참조로 업데이트(다음 리랜더링시 state.dom을 참조하기 위함)

---

## 8. 이벤트 위임: `event.js` & `dom.js`
- **이벤트 매핑**: `eventMap: { click: 'onClick', ... }`
- **`initEventDelegation(root)`**:
  - 이미 위임(`__delegated`)된 루트는 제외
  - 각 이벤트 타입에 `root.addEventListener` 등록 → `handleDelegatedEvent`
- **`handleDelegatedEvent`**:
  - `createSyntheticEvent`로 `stopPropagation` 오버라이드
  - `event.target`부터 루트까지 `node.__vnode.props[onX]` 검사, 호출
  - `__stopped` 플래그로 버블링 제어
- **키 검사**: `isEventHandler(key)`로 `on*` 여부 및 `eventMap` 값 확인
---

## 9. 인스턴스 키 및 상태 매핑

- **`instanceKey`**  
  컴포넌트 인스턴스를 고유하게 구분하기 위한 식별자입니다.  
  - 우선순위: `props.key` → 컴포넌트 함수(`type`) 참조  
  - 이 키가 같으면 같은 상태 객체를 재사용합니다.

- **매핑 방식**  
  `instanceKey`를 직접 키로 사용하지 않고,  
  `toWeakKey(instanceKey)` 함수를 통해 생성된 객체를 `WeakMap`의 키로 사용합니다.  
  - `WeakMap`에 저장하면, 참조가 사라지는 컴포넌트 상태는 가비지 컬렉션 대상이 되어 메모리 누수를 방지합니다.

- **상태 객체 (`state`)**  
  각 컴포넌트 인스턴스마다 하나씩 생성되며, 아래 정보를 보유합니다:  
  - `componentType` : 렌더할 컴포넌트 함수  
  - `props`         : 가장 마지막에 전달된 props 객체  
  - `hookIndex`     : 현재 훅 호출 위치(다음 훅을 위한 인덱스)  
  - `stateBucket`   : `useState` 이 내부 상태를 저장하는 배열  
  - `dom`           : 이 컴포넌트가 렌더링한 최상위 DOM 노드  
  - `rerender`      : 상태 업데이트 시 이 컴포넌트만 다시 렌더링하는 콜백 함수
---

## 10. 최초 마운트부터 상태 업데이트까지 흐름 요약
1. `render(<App />, root)` → VNode 생성 → `createDom`/`appendChild`
2. 컴포넌트 실행 시 `initComponentInstance`로 `state` 설정
3. `useState` 훅 호출 → `stateBucket`에 초기값 저장 및 `setter` 생성
4. 초기 렌더 완료 후, 버튼 클릭 등 `setState` 호출 → `stateBucket` 갱신
5. `state.rerender()` → `patch` 기반 부분 업데이트
6. `state.dom` 갱신


