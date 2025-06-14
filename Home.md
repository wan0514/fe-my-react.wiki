# My React: 바닐라 JS로 React 원리 구현하기

이 프로젝트는 React의 작동 원리를 직접 구현하며 학습하고, 핵심 기능을 바닐라 JS로 재현하는 것을 목표로 합니다.  
이 위키에서는 설계 구조, 공부 내용, 문제 해결 과정 등을 정리합니다.

---

## 📐 설계 (Architecture)

React의 철학에 맞춰 내가 직접 설계한 기능 구조와 컴포넌트 흐름 등을 정리합니다.  
- [createElement 함수 설계](https://github.com/wan0514/fe-my-react/wiki/%5B%EC%84%A4%EA%B3%84%5D-createElement-%ED%95%A8%EC%88%98)
- [JSX → VNode → DOM 렌더링 흐름](https://github.com/wan0514/fe-my-react/wiki/%5B%EC%84%A4%EA%B3%84%5D-JSX-%E2%86%92-VNode-%E2%86%92-DOM-%EB%A0%8C%EB%8D%94%EB%A7%81-%ED%9D%90%EB%A6%84)
- [이벤트 위임 처리 구조](https://github.com/wan0514/fe-my-react/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%9C%84%EC%9E%84(Event-Delegation))

---

## 📚 공부 (Study Notes)

JSX, 상태 관리, 이벤트 위임 등 핵심 개념을 학습하며 정리한 내용을 기록합니다.  
- [JSX 파싱과 Babel 설정(esbuild 차이점)](./공부/jsx-and-babel)
- [함수형 컴포넌트 렌더링 흐름](./공부/function-components)
- [리액트의 이벤트 등록 방식](./공부/event-delegation)

---

## 🛠️ 문제 해결 (Troubleshooting)

개발 도중 발생한 문제와 그에 대한 원인 분석, 해결 과정 등을 기록합니다.  
- [nested function component 에러 해결](./문제해결/nested-function-error)
- [JSX에서 createElement 자동 인식 문제](./문제해결/jsx-autoinject)
- [텍스트 노드 처리 방식 리팩토링](./문제해결/text-node-refactor)
