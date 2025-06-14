## 🧩 JSX → VNode → DOM 렌더링 흐름

### 전체 구조
```
JSX
 ↓
createElement 호출 → VNode 트리 생성
 ↓
render(vnode, container)
 ↓
VNode → DOM 변환 (createDom 재귀 호출)
 ↓
최종 DOM 트리 → container.appendChild
```

### 각 단계 요약

1. JSX → VNode
   - esbuild가 `<App />` → `createElement(App, null)`로 변환
   - 우리가 만든 `createElement`는 가상 DOM(VNode) 트리를 구성

2. VNode 트리 생성
   - type이 문자열이면 일반 태그
   - type이 함수면 이후 `render()`에서 실행하여 중첩된 VNode를 반환

3. 렌더링
   - `render(vnode, container)`에서 DOM 초기화 후 렌더링 시작
   - `createDom()`을 통해 재귀적으로 실제 DOM을 생성

4. 마운트
   - 완성된 DOM 트리를 container에 append