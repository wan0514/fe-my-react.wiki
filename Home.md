# My React: 바닐라 JS로 React 원리 구현하기

이 프로젝트는 React의 작동 원리를 직접 구현하며 학습하고, 핵심 기능을 바닐라 JS로 재현하는 것을 목표로 합니다.  
이 위키에서는 설계 구조, 공부 내용, 문제 해결 과정 등을 정리합니다.

---

## 📐 설계 (Architecture)

React의 철학에 맞춰 내가 직접 설계한 기능 구조와 컴포넌트 흐름 등을 정리합니다.  
- [createElement 함수 설계](./설계/createElement)
- [JSX → VNode → DOM 렌더링 흐름](./설계/render-flow)
- [이벤트 위임 처리 구조](./설계/event-delegation)

---

## 📚 공부 (Study Notes)

JSX, 상태 관리, 이벤트 위임 등 핵심 개념을 학습하며 정리한 내용을 기록합니다.  
- [JSX 파싱과 Babel 설정](./공부/jsx-and-babel)
- [함수형 컴포넌트 렌더링 흐름](./공부/function-components)
- [React의 선언형 방식과 단방향 데이터 흐름](./공부/react-principles)

---

## 🛠️ 문제 해결 (Troubleshooting)

개발 도중 발생한 문제와 그에 대한 원인 분석, 해결 과정 등을 기록합니다.  
- [nested function component 에러 해결](./문제해결/nested-function-error)
- [JSX에서 createElement 자동 인식 문제](./문제해결/jsx-autoinject)
- [텍스트 노드 처리 방식 리팩토링](./문제해결/text-node-refactor)
