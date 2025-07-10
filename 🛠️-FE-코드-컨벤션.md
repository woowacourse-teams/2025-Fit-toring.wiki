# 프론트엔드 컨벤션 및 협업 규칙

## 💬 코드 리뷰
- PR 올라오면 다음날까지 무조건 보고 리뷰 남기기?
- 최대한 읽는 사람을 생각해서 쓰기. 자세한 내용, 논의하고 싶은 내용 등 적어두기
- 컨벤션, 구조 개선, 대안 및 근거 제공, 존댓말
- 두명다 승인해야 머지간

## 🗂️ 폴더 구조
- 목적조직: Co-location 방식
        
```markdown
        📁 src
        ├── 📁 domain                            # 도메인 기반 기능 폴더
        │   ├── 📁 cart                          # 장바구니 도메인
        │   │   ├── 📁 hooks                     # cart 관련 커스텀 훅
        │   │   ├── 📁 apis                      # cart 관련 API 함수
        │   │   ├── 📁 components                # cart 전용 컴포넌트 (대문자 시작)
        │   │   │   └── 📁 CartItem
        │   │   ├── 📁 pages                     # cart 관련 페이지
        │   │   └── 📁 utils                     # cart 전용 유틸 함수
        │
        │   ├── 📁 shoppingProduct              # 상품 도메인
        │   │   ├── 📁 hooks
        │   │   ├── 📁 apis
        │   │   ├── 📁 components
        │   │   ├── 📁 pages
        │   │   └── 📁 utils
        │
        │   └── 📁 common                       # 각 도메인 내부 전용 공통 모듈
        │       ├── 📁 hooks
        │       ├── 📁 apis
        │       ├── 📁 components
        │       └── 📁 utils
        │
        ├── 📁 common                           # 전역 공통 모듈 (어디서나 사용 가능)
        │   ├── 📁 hooks
        │   ├── 📁 apis
        │   │   └── 📄 apiClient.ts             # 공통 API 클라이언트
        │   ├── 📁 components
        │   └── 📁 utils
        │
        ├── 📄 main.tsx                         # 진입점
        └── ...
        
```
        
- 폴더명, 변수명
        - li 태그를 쓰면 list (ex. cardList)
        - 아니면 s 붙이기(ex. buttons)
    
    **도메인 2개에서만 사용하는 훅이나 유틸 등이 있을 때는 어떻게 할지?**
    
    - 참고사항
        - https://frontend-fundamentals.com/code-quality/code/examples/code-directory.html

## ✅ 타입스크립트

- interface
  - 확장해야할 때
  - 객체

- type
  - 단순한 **원시값(Primitive Type)**이나 **튜플(Tuple)**, **유니언(Union)** 타입을 선언
- children 무조건 PropsWithChildren
  - 무조건 jsx가 와야할때는 React.ReactElement
- 객체에는 as const
- 꼭 필요한 경우를 제외하고 타입 단언은 지양

## ✅ css 속성 순서

- stylint
- Naver Site CSS 속성 선언 순서

## ✅ 조건문

- 한 줄이여도 중괄호
- 삼항연산자 중첩 금지
- 기본적으로 early return 지향 (유동적으로)

## ✅ handleClick, onClick
    
```tsx
    // 상황
    // 모달 닫는 버튼에 이제 모달 닫는 함수 넘겼음
    Modal handleCloseModal = handleCloseModal
    
    Modal
    <Button ???={handleCloseModal} />
    
    ---
    
    const Button = ({ ??? }) =>{
    
     <button onClick ={ ???}></>
    }
    
```
    
- 컴포넌트만 function(함수 선언문), 나머지(함수, 훅, util 등)는 다 화살표
- 매개변수 개수(2개 미만은 변수로, 3개 이상부터 객체로)

## ✅ 변수명 (축약, Container, Wrapper, Box)

-  Image는 Img로!
- 외에는 다 축약 금지
- boolean값
- 컴포넌트, 타입
  - 파스칼 케이스
- 함수, 변수
  - 카멜 케이스