# My React: 바닐라 JS로 React 원리 구현하기

이 프로젝트는 React의 작동 원리를 직접 구현하며 학습하고, 핵심 기능을 바닐라 JS로 재현하는 것을 목표로 합니다.  
이 위키에서는 설계 구조, 공부 내용, 문제 해결 과정 등을 정리합니다.

---

## 🚀 프로젝트 회고

프로젝트를 진행하며 겪은 시행착오와 주요 아키텍처 변경 사항에 대한 회고입니다.
- **[[회고] ver1의 한계와 ver2 VNode 아키텍처로의 전환](https://github.com/wan0514/fe-my-react/wiki/%5B%EB%AC%B8%EC%A0%9C%EC%99%80-%ED%95%B4%EA%B2%B0%5D-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%83%81%ED%83%9C-%EB%A7%B5%ED%95%91-%EC%84%A4%EA%B3%84-%ED%9A%8C%EA%B3%A0-%EB%B0%8F-%EC%9E%AC%EC%84%A4%EA%B3%84-%EB%B0%A9%ED%96%A5)**

---

## 🛠️ 문제 해결 (Troubleshooting)

개발 도중 발생한 문제와 그에 대한 원인 분석, 해결 과정 등을 기록합니다.  
- [nested function component 에러 해결](https://github.com/wan0514/fe-my-react/wiki/%5B%EB%AC%B8%EC%A0%9C%ED%95%B4%EA%B2%B0%5D-%EC%A4%91%EC%B2%A9%EB%90%9C-%ED%95%A8%EC%88%98%ED%98%95-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8(nested-function-component)-%EC%97%90%EB%9F%AC-%ED%95%B4%EA%B2%B0)
- [JSX에서 createElement 자동 인식 문제](https://github.com/wan0514/fe-my-react/wiki/%5B%EB%AC%B8%EC%A0%9C%ED%95%B4%EA%B2%B0%5D-JSX%EC%97%90%EC%84%9C-createElement-%EC%9E%90%EB%8F%99-%EC%9D%B8%EC%8B%9D-%EB%AC%B8%EC%A0%9C)
- [텍스트 노드 처리 방식 리팩토링](https://github.com/wan0514/fe-my-react/wiki/%5B%EB%AC%B8%EC%A0%9C%ED%95%B4%EA%B2%B0%5D-%ED%85%8D%EC%8A%A4%ED%8A%B8-%EB%85%B8%EB%93%9C-%EC%B2%98%EB%A6%AC-%EB%B0%A9%EC%8B%9D-%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81)

---

## 📐 설계 (Architecture)

React의 철학에 맞춰 내가 직접 설계한 기능 구조와 컴포넌트 흐름 등을 정리합니다.  
- [createElement 함수 설계](https://github.com/wan0514/fe-my-react/wiki/%5B%EC%84%A4%EA%B3%84%5D-createElement-%ED%95%A8%EC%88%98)
- [JSX → VNode → DOM 렌더링 흐름](https://github.com/wan0514/fe-my-react/wiki/%5B%EC%84%A4%EA%B3%84%5D-JSX-%E2%86%92-VNode-%E2%86%92-DOM-%EB%A0%8C%EB%8D%94%EB%A7%81-%ED%9D%90%EB%A6%84)
- [이벤트 위임 처리 구조](https://github.com/wan0514/fe-my-react/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%9C%84%EC%9E%84(Event-Delegation))

---

## 📚 공부 (Study Notes)

JSX, 상태 관리, 이벤트 위임 등 핵심 개념을 학습하며 정리한 내용을 기록합니다.  
- [JSX는 어떻게 파싱되는 것이며 Babel의 역할은 무엇인가? (Esbuild와의 차이점)](https://github.com/wan0514/fe-my-react/wiki/[학습]-jsx는-어떻게-파싱되는-것이며-Babel의-역할은-무엇인가%3F-(Esbuild와의-차이점))
- [JSX 파싱 및 핸들러 전달 실험](https://github.com/wan0514/fe-my-react/wiki/[학습]-JSX-파싱-및-핸들러-전달-실험)
- [함수형 컴포넌트 렌더링 흐름](https://github.com/wan0514/fe-my-react/wiki/[학습]-함수형-컴포넌트-렌더링-흐름)
- [이벤트 위임 방식 학습](https://github.com/wan0514/fe-my-react/wiki/[학습]-이벤트-위임(Event-Delegation)-방식)

