## JSX 파싱과 설정 방식 정리

JSX는 브라우저가 이해하지 못하는 문법이므로, 트랜스파일러가 JavaScript 코드로 변환해야 사용 가능함. 이 작업은 보통 Babel 또는 esbuild에 의해 수행됨.

---

### 1. JSX가 변환되는 형태

JSX는 아래처럼 변환된다:

```jsx
// JSX
const element = <h1 className="title">Hello</h1>;

// 변환 후 (classic runtime 기준)
const element = createElement('h1', { className: 'title' }, 'Hello');
```

> 변환된 함수가 무엇이냐에 따라 JSX 런타임 방식이 달라짐

---

### 2. JSX 런타임 설정

#### classic 방식 (React 17 이전)

- `createElement(...)` 호출 방식
- `import React from 'react'` 문이 필요함
- `jsxFactory`를 통해 `createElement` 함수 이름을 커스터마이징할 수 있음

#### automatic 방식 (React 17 이후)

- `jsx`, `jsxs`, `jsxDEV` 등의 함수 호출로 분기됨
- `import React` 하지 않아도 동작함 (자동 import 처리 포함)
- 코드가 더 최적화되고 가독성 좋아짐

```js
// 자동 변환된 코드 예시
import { jsx } from 'react/jsx-runtime';
jsx('h1', { children: 'Hello' });
```

---

### 3. Babel 설정 예시

```json
// classic
{
  "presets": [
    ["@babel/preset-react", { "runtime": "classic" }]
  ]
}

// automatic
{
  "presets": [
    ["@babel/preset-react", { "runtime": "automatic" }]
  ]
}
```

---

### 4. React 버전별 기본 런타임

| React 버전 | 기본 런타임 | 특징                         |
|------------|--------------|------------------------------|
| 16 이하    | classic       | 반드시 React import 필요     |
| 17 이상    | automatic     | 자동 import, 최적화 지원     |
| 18 이상    | automatic     | 동시성, 트랜지션 등 확장     |

---

### 5. esbuild에서의 JSX 설정 방식

esbuild는 기본적으로 classic 스타일을 사용하지만, 설정을 통해 조정 가능함.

```js
// vite.config.js
export default defineConfig({
  esbuild: {
    jsxFactory: 'createElement',
    jsxFragment: 'Fragment'
  }
});
```

- JSX는 전부 우리가 만든 `createElement()` 호출로 변환됨

---

### 6. createElement 자동 import 문제

- 다만 JSX를 사용하는 파일에서는 `createElement` 함수를 전역에서 사용할 수 있어야 함
- Babel의 automatic 방식에서는 이 처리가 자동으로 되지만, 현재는 classic 방식 + esbuild를 사용 중이므로 다음과 같은 문제가 있음:

```
문제: JSX 파일마다 수동으로 `import { createElement } from '...'`를 해야 함
```

---

### 7. 자동 import plugin 개발

- 수동 import의 번거로움을 해결하기 위해 자동 import를 구현할 필요가 있었음
- `@rollup/plugin-inject`를 사용하면 특정 식별자(`createElement`) 사용 시 자동으로 import 문을 삽입할 수 있음
- 그러나 절대 경로, alias 설정 등에서 제약이 있었음
- 따라서 해당 문제를 해결하기 위해 직접 `자동 import plugin`을 개발함

#### 나의 자동 import plugin 처리 흐름

- esbuild가 JSX를 `createElement(...)`로 변환함
- 해당 식별자를 사용하는 모든 JS/JSX 파일에 자동으로 import 문을 삽입
- Vite 플러그인 형태로 동작하며, 경로 문제를 해결하기 위해 `path.resolve`와 alias 처리도 함께 구성함

---

### 8. 결론

- JSX는 Babel 또는 esbuild에 의해 `createElement` 호출 코드로 변환됨
- classic 방식에서는 JSX를 사용할 때마다 `createElement`를 직접 import해야 함
- 이를 자동화하기 위해 플러그인을 개발하여 모든 JSX 파일에서 `createElement`를 전역처럼 사용할 수 있도록 처리함