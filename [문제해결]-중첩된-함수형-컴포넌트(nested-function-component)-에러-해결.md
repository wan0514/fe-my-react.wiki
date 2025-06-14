## 중첩된 함수형 컴포넌트(nested function component) 에러 해결

### 문제 상황

- JSX에서 `<App />`처럼 함수형 컴포넌트를 사용했을 때는 정상적으로 렌더링됨
- 그러나 `<Parent><Child /></Parent>` 같은 구조의 **중첩 함수형 컴포넌트**는 렌더링되지 않거나, `createElement(type)` 호출 시 에러 발생

![image](https://github.com/user-attachments/assets/cd227ecd-b2bb-4cf7-8b06-26b93a51069a)


### 원인 분석

개발자도구 디버거를 이용해서 어떤 type이 전달되는지를 확인했고, type에 function이 들어감을 확인함!

- `type`이 문자열인 경우는 DOM 노드 생성으로 바로 처리 가능
- 하지만 `type`이 **함수인 경우** → 실행이 필요함 (`type(props)`)

> 문제는 중첩 구조에서 render 단계에서 이 함수 실행 분기를 빠뜨려 **함수형 컴포넌트를 DOM처럼 처리하려고 시도**하면서 발생

### 해결 방법

- render 내부에서 type이 function인지 확인
- 별도 함수 `evaluateFunctionComponent()`로 분기하여 **함수를 실행하고 VNode로 변환한 후 재귀 처리**

```js
function render(vnode, container) {
  if (typeof vnode.type === 'function') {
    vnode = evaluateFunctionComponent(vnode);
  }

  const dom = createDom(vnode);
  container.appendChild(dom);
}
```

### 배운 점

- JSX에서 중첩된 함수형 컴포넌트는 순차적으로 실행되어야 하며,
  type이 function인지 확인하는 분기 처리가 반드시 필요함
- React가 render 단계에서 컴포넌트를 평가(evaluate)하는 이유를 코드 수준에서 체감함