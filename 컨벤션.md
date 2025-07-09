# 백엔드 코드 컨벤션 및 협업 규칙

## 1. Import문 설정

- **순서 설정**  
  IntelliJ > Code Style > Java > Import Layout  
  `Layout static imports separately` 옵션을 적용하고, 다음 순서로 설정한다:
  
- **Wildcard 설정**  
IntelliJ > Code Style > Java > `Class count to use ...`, `Names count to use ...` 값을 `99`로 설정한다.

---

## 2. 스타일 파일

- IntelliJ > Code Style > Java > Schema에서 **WootecoStyle**을 선택해 전체 코드 스타일을 일괄 적용한다.

---

## 3. 패키지 구조

- **도메인 기반 패키지 구조**를 사용한다.

- **이유**  
계층형 구조는 클래스가 한 디렉토리에 몰리면서 가독성이 떨어진다.  
도메인 단위 구조는 기능 중심으로 구조화되어 파악이 쉽다.

---

## 4. Controller

- 상태 코드를 명확히 하기 위해 `ResponseEntity`를 사용한다.

---

## 5. Service

- DTO를 **파라미터**로 받고, **DTO를 반환**한다.
- **변경 감지 기능**을 활용한다.

---

## 6. Domain

- `equals`, `hashCode`, `toString` 메서드는 반드시 재정의한다.
- `equals`는 **id만 비교**한다.
- `id`는 **Long 타입**을 사용한다.

---

## 7. Repository

- `find` 결과가 없을 때 예외를 발생시키기 위해 `get` 메서드를 따로 작성한다.

---

## 8. DTO

- 정적 팩토리 메서드 네이밍 규칙:
- `from`: 파라미터 1개일 경우
- `of`: 파라미터 2개 이상일 경우
- `toEntity`, `toDomain` 메서드를 작성한다.

---

## 9. 오류 및 예외 처리

- `@ControllerAdvice`와 Handler를 사용해 처리한다.
- 에러 메시지는 **Enum으로 관리**한다.
- **커스텀 예외 클래스는 생성하지 않는다.**
- `ErrorHandler`로 들어오는 예외는 **로그로 남기고**, 추후 필요에 따라 판단해 로그를 남긴다.

---

## 10. 공통 스타일 가이드

### ✅ 메서드 순서

- `public` 메서드 아래에 관련된 `private` 메서드를 위치시킨다.
- `private`이 여러 번 재사용된다면, **처음 사용하는 `public` 메서드 아래에 위치**시킨다.
- 컨트롤러와 서비스의 메서드는 다음 CRUD 순서로 정렬한다:  
`create`, `read`, `update`, `delete`

### ✅ 개행 규칙

- 클래스의 첫 필드 선언 전 **한 줄 개행**
- 클래스 마지막 중괄호는 **마지막 메서드 중괄호 다음 줄에 위치**
- 메서드 내 개행은 **논리적 단위**로 나눈다

### ✅ 어노테이션 순서

- **중요한 어노테이션일수록 클래스 가까이 배치**
- `@Getter`, `@Setter` 등 **Lombok 자동 생성 어노테이션은 사용하지 않음**

### ✅ YML 설정

- **OSIV (Open Session In View) 설정은 꺼두고 시작**

---

## 11. 테스트 작성 규칙

### ✅ DisplayName 명명 규칙

- `[기능] 성공`: 생략 가능  
예) `회원가입 성공`
- `[기능] 실패: 조건`:  
예) `회원가입 실패: 이메일 중복인 경우`

### ✅ 테스트 메서드 이름

- 긍정 케이스: `메서드명_상황`  
예) `login`, `save_정상입력`
- 부정 케이스: `메서드명_실패이유_exception`  
예) `login_passwordMismatch_exception`

### ✅ 테스트 방식

- **TDD는 희망자만 진행**

#### Domain
- **유닛 테스트**를 진행한다.

#### Service
- **Fixture를 사용**해 테스트 작성
- **테스트용 DB 사용**

#### Controller
- **Fixture 사용**
- **E2E 테스트 방식** 적용
- **다이나믹 테스트**는 선택적으로 도입 가능

#### Repository
- 직접 쿼리를 작성한 경우에만 **테스트용 DB**로 테스트

---

## 12. 페어 프로그래밍

- **일주일 동안 페어 진행** 후, 추후 지속 여부를 결정한다.

---

## 13. 문서화

- 문서화는 **Notion**과 **Swagger UI**를 병행해 작성한다.