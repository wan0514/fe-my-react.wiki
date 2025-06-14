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
