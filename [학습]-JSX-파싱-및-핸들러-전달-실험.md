## createElement에서 이벤트 핸들러는 어떻게 저장되고 전달되는가?

JSX에서 이벤트 핸들러를 선언형으로 작성하면, 트랜스파일러는 이를 `props` 객체 안에 `onClick`, `onChange` 등의 **key-value 쌍**으로 전달한다.

---

### 1. 실험 목적

- 다양한 이벤트 핸들러를 JSX에서 작성했을 때,
  `createElement()`가 호출될 때 어떤 props 구조로 전달되는지 직접 확인하고자 함

- 추가로, 모든 핸들러를 `props.handler = { onClick: ..., onFocus: ... }` 형태로 모아서 처리하는 방식과 비교하여, **지금 방식(onClick 등 직접 props에 넣는 방식)이 더 자연스러운지** 검토

---

### 2. 실험 코드 (JSX)

```jsx
const element = (
  <button
    onClick={() => console.log('hi')}
    onfocus={() => {
      console.log('hello');
    }}
  >
    클릭
  </button>
);

const element2 = <input value="" onChange={console.log(dfdfd)} />;
```

---

### 3. 트랜스파일 결과 (esbuild가 변환한 코드)

```js
const element = /* @__PURE__ */ createElement(
  "button",
  {
    onClick: () => console.log("hi"),
    onfocus: () => {
      console.log("hello");
    }
  },
  "클릭"
);

const element2 = /* @__PURE__ */ createElement("input", {
  value: "",
  onChange: console.log(dfdfd)
});
```

---

### 4. 실험 방식

- JSX 파일을 작성한 후, esbuild를 통해 어떻게 변환되는지 직접 확인

#### 실행 방법:

```bash
npx esbuild test.jsx --outfile=out.js --format=esm --jsx-factory=createElement --jsx-fragment=Fragment
```

- 변환된 `out.js` 파일을 열어 createElement가 어떤 인자를 받는지 확인함

---

### 5. 확인한 사실

- JSX에서 선언한 이벤트 핸들러는 전부 **props 객체의 key-value 형태로 직접 들어감**
  - 즉, `onClick`, `onFocus` 등의 키는 별도의 `handler` 객체로 래핑되지 않음
- key 이름은 JSX에서 작성한 그대로 들어감
  - 대소문자 구분 주의: `onFocus`와 `onfocus`는 서로 다른 키로 처리됨

---

### 6. 핸들러를 handler 안에 모아두는 구조에 대한 생각

- `props.handler = { onClick: ..., onFocus: ... }` 형태로 수집하는 것은 명시적이지만,
  JSX → createElement 변환 흐름과 맞지 않음
- createElement는 JSX 파싱 시점에서 직접 props 키로 등록되므로, 나중에 `handler` 키로 다시 묶는 과정은 오히려 불필요한 변환이 됨
- 현재 방식(onClick 등으로 바로 props에 저장하는 것)이 더 직관적이고, JSX 문법과도 일치함

---

### 7. 결론

| 항목 | 내용 |
|------|------|
| JSX에서 이벤트 작성 방식 | `<button onClick={fn}>` 형태 |
| createElement로 변환 시 | `props.onClick = fn` 으로 직접 전달됨 |
| 핸들러 묶음 구조 사용 여부 | 기본 변환에서 사용되지 않음 |
| 실험 방법 | esbuild로 JSX → JS 직접 트랜스파일 후 구조 확인 |
| 배운 점 | JSX에서 작성한 key 그대로 props로 들어가며, 별도 래핑 없이 처리됨 |

---

이 실험을 통해, JSX → VNode 변환 과정에서 이벤트 핸들러가 어떻게 props에 저장되는지를 정확히 파악할 수 있었고, 설계 시 불필요한 중첩 구조(handler 키 사용 등)를 배제할 수 있는 기준이 생겼다.