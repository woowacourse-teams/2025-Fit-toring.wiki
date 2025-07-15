# 스타일링 → Emotion/styled

<aside>
💡 Emotion은 **컴포넌트 중심 개발에 최적화된 CSS-in-JS 라이브러리**로, 동적 스타일링과 스코프 격리, 활발한 생태계 덕분에 가장 적합한 선택이다.

</aside>

### CSS-in-JS를 선택한 이유

- **CSS Preprocessor (SASS 등):** 컴포넌트 기반 개발에서 스타일과 로직이 분리되어 관리되는 문제가 여전히 존재
- **CSS Modules:** 클래스 이름의 전역 충돌을 막아주지만, 여전히 `.module.css` 파일을 별도로 관리해야 하며, 동적인 스타일링에는 한계가 존재

**CSS-in-JS**는 이러한 한계들을 극복하고, **자바스크립트 내에서 CSS를 직접 작성하여 컴포넌트와 스타일을 함께 관리**할 수 있게 해줌. 이는 컴포넌트 기반 개발 패러다임에 가장 잘 부합하며 다음과 같은 장점을 제공

- **스코프 격리:** 스타일이 특정 컴포넌트에 한정되어 전역 스코프 오염을 방지
- **동적 스타일링:** 자바스크립트의 모든 기능을 활용하여 props나 state에 따라 유연하게 스타일을 변경 가능

---

### Emotion/styled를 선택한 이유

1. **Styled Components의 사실상 지원 종료 및 Emotion으로의 통합 권고:**
가장 중요한 부분입니다. Styled Components는 현재 개발이 활발하지 않으며, [공식적으로 Emotion으로의 전환을 권고](https://www.google.com/search?q=https://styled-components.com/docs/faqs%23should-i-use-styled-components-or-emotion)
2. **높은 NPM 트렌드 및 활발한 커뮤니티:**
Emotion은 지속적으로 NPM 다운로드 수가 증가하고 있으며, 이는 활발한 개발과 넓은 사용자층을 의미한다. 많은 사용자가 의미하는 것은 레퍼런스가 풍부하다는 것을 의미한다. 문제가 발생했을 때 해결책을 찾기 용이하고, 새로운 기능 업데이트나 버그 수정이 빠르게 이루어질 가능성이 높음
3. **풍부한 기능 및 유연성:**
Emotion은 `styled` API뿐만 아니라 `css` prop, `css` 함수, `Global` 컴포넌트 등 다양한 스타일링 방식을 제공

# 패키지 매니저 → npm