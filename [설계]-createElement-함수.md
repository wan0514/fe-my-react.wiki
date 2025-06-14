## createElement 함수 설계 (esbuild 기반)

### 설정 배경

- Vite + esbuild 환경에서는 babel 없이도 JSX를 사용할 수 있음
- `vite.config.js`에서 `esbuild.jsxFactory = 'createElement'` 설정을 통해 JSX가 자동으로 우리가 만든 `createElement` 함수로 변환되도록 지정함

### JSX 변환 흐름
```
<JSX> 코드
   ↓ (esbuild의 jsxFactory 설정)
createElement(type, config, ...children) 호출됨
```

### createElement 함수의 역할

- JSX 요소를 VNode 객체로 변환
- DOM은 직접 만들지 않음 → 실제 렌더링은 render 단계에서 수행

### 처리 구조
```
입력: 
  type      - 태그명 문자열 또는 함수형 컴포넌트
  config    - props 객체 (null 가능)
  children  - 자식 노드들

처리:
  - key, ref 추출
  - 텍스트/숫자 children은 TEXT_NODE 형태로 변환
  - 유효한 children이 1개면 단일 값, 2개 이상이면 배열
  - 나머지 props와 함께 VNode 구성

출력:
  {
    type,
    props: {
      ...나머지 props,
      children
    }
  }
```

---

## JSX → VNode → DOM 렌더링 흐름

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
   - 우리가 만든 createElement는 가상 DOM(VNode) 트리를 구성함

2. VNode 트리 생성  
   - type이 문자열이면 일반 태그  
   - type이 함수면 render 단계에서 실행하여 중첩된 VNode 반환

3. 렌더링  
   - render(vnode, container)에서 기존 DOM을 초기화  
   - createDom()을 통해 재귀적으로 실제 DOM 생성

4. 마운트  
   - 최종 DOM 트리를 container에 append