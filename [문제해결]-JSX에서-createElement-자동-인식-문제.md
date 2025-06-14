## JSX에서 createElement 자동 인식 문제 해결

### 1. 문제 상황

- JSX를 사용하기 위해 `esbuild.jsxFactory = 'createElement'` 설정을 했지만,
  JSX가 사용하는 `createElement` 식별자를 자동으로 인식하지 못함
- 그 결과 JSX 파일마다 `import { createElement } from ...`를 직접 작성해야 하는 번거로움이 발생함

---

### 2. 배경

프로젝트 초기에는 JSX 문법을 사용하기 위해 `createElement`를 매번 import하는 대신, 다음과 같은 전역 설정 방식(`setupGlobals.js`)을 도입했음:

```js
// setupGlobals.js
if (typeof window !== 'undefined') {
  window.createElement = createElement;
}
```

하지만 이 방식은 근본적으로 다음과 같은 문제를 안고 있었음:

- 전역 오염(Global Pollution): 다른 코드나 외부 라이브러리와 충돌 가능성 존재
- 명시성 부족(Low Explicitness): 코드만 보고는 `createElement`의 출처를 알기 어려움
- 테스트 환경 의존성 증가: Node, JSDOM 환경에서는 `window`가 없어 오류 발생

---

### 3. 해결 전략

이 문제를 해결하기 위해 **자동 import 방식**을 도입하고자 했고,  
처음에는 공식 플러그인인 [`@rollup/plugin-inject`](https://github.com/rollup/plugins/tree/master/packages/inject)를 활용함

#### 그러나 다음과 같은 CI 환경 이슈 발생:

- `@rollup/plugin-inject`는 내부적으로 OS별 native optional dependency를 사용함
- `npm ci`는 optional dependency를 설치하지 않음 ([관련 이슈](https://github.com/npm/cli/issues/4828))
- 결과적으로 GitHub Actions에서 `MODULE_NOT_FOUND` 에러로 테스트가 실패함

---

### 4. 해결 과정

1. **Vite가 내부적으로 Rollup을 어떻게 사용하는지 분석**
   - `.jsx` 파일에 개입 가능한 `transform()` 훅을 발견

2. **Rollup 플러그인 구조 학습**
   - `name`, `transform` 등 기본 인터페이스를 익히고, 직접 문자열을 삽입하는 방식으로 구현 가능함을 확인

3. **직접 커스텀 플러그인 개발**
   - 외부 의존성 없이 동작하는 `autoImportPlugin` 제작
   - 식별자(`identifier`)와 import 경로(`from`)를 인자로 받아 유연하게 작동
   - `path.resolve()`는 `vite.config.js`에서 처리하도록 하여 역할을 분리함

---

### 5. 최종 결과

- 전역 오염 없이 JSX를 사용할 수 있게 되었고,
- 테스트/CI 환경에서도 일관되고 안정적으로 동작하며,
- 학습 목적에도 부합하는 간결하고 명확한 **커스텀 자동 import 플러그인**을 구현함

#### 관련 커밋 / PR

- 구현 커밋: [`a1b2c3d`](https://github.com/wan0514/fe-my-react/commit/6a8d559)
- 관련 PR: [#28 - ✨Feat: auto import plugin](https://github.com/wan0514/fe-my-react/pull/28)

---

### 6. 배운 점

- JSX 파싱에서 `jsxFactory`는 단지 어떤 함수 이름을 쓸지 정할 뿐, 해당 식별자를 실제로 정의해주지는 않음
- 따라서 자동 import는 별도의 빌드 도구 설정이나 플러그인으로 명시적으로 처리해야 함
- 실제 빌드 파이프라인의 구조를 이해하고, 직접 개입할 수 있다는 점에서 큰 학습 효과를 얻음