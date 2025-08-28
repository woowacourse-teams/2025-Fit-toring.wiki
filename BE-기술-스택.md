# 기술 스택

## **Java 21 (LTS)**

- **가장 최신의 LTS(Long Term Support)** 버전으로 **보안/성능/언어 기능 면에서 유리함**
- 특별한 하위 호환성 이슈가 없다면, **구버전 사용의 명확한 이유가 없으므로 최신 LTS 선택**

## **Spring Boot**

- **Spring Boot는 Spring 기반의 설정 부담을 줄여주는 프레임워크**
    - 기존 Spring은 WAS 설정, 의존성 관리 등 수동 설정 부담이 큼.
    - spring-boot-starter-*를 통한 **자동 설정 및 의존성 관리**로 초기 개발 생산성 향상.
- **스프링 빈 설정 자동화**, 내장 WAS(Tomcat) 제공 등으로 **개발 속도와 운영 편의성** 확보.
- **최신 안정 릴리즈 사용**: v3.5.3 (2025.07.10 기준), **장기적으로 보안 및 기능 지원** 유리.

## **Build Tool: Gradle**

### **Gradle 선택 이유**

- **풍부한 래퍼런스**

## **Database: MySQL (운영/테스트)**

### **MySQL (운영)**

- **개발 친숙도 높음**: 대부분의 개발자들이 익숙하고, 학습 곡선이 낮음
- **간단한 읽기/쓰기 트랜잭션에 최적화**
- **관리 및 운영 편의성** (GUI: MySQL Workbench 등)

### **MySQL (테스트)**

- 운영 환경과 동일한 환경을 구축하기 위해서 동일 버전의 DB 사용

## **ORM: Spring Data JPA**

### **ORM 도입 이유**

- **객체지향적 데이터 접근** 가능 → SQL 작성 최소화
- DB 종속도 감소 → 유지보수성 향상

### **Spring Data JPA 선택 이유**

- Repository 인터페이스로 **반복적인 CRUD 자동화**
- **영속성 컨텍스트 및 트랜잭션 관리** 부담 완화
- Hibernate 고려했으나, **생산성과 추상화 수준을 고려해 Spring Data JPA 채택**

## **문서화**

### **현재**

- **Spring REST Docs + Swagger** 사용

### **Spring REST Docs 도입 이유**

- 기존 API 명세는 **Notion**을 활용
- 수동이므로 API에 변경이 발생해도 문서가 빠르게 업데이트 되지 않아서 혼란 발생
- 테스트 기반의 문서 자동화 도구 **Spring REST Docs** 도입

### **Swagger 도입 이유**

- 깔끔한 UI 반영을 위해 **Swagger 빌드 파일** 사용

## **테스트**

### **JUnit5 + AssertJ**

- Spring Boot에서 기본 지원
- 풍부한 문서 및 **친숙한 문법**
- AssertJ의 **가독성 높은 Fluent Assertion** 스타일 사용
- 여러 개의 테스트를 실행할 때는 SoftAssertions 사용

## **로깅: SLF4J + Logback**

- SLF4J는 **로깅 추상화 인터페이스** → 구현체 변경이 유연
- Logback은 SLF4J의 **기본 구현체**이자 현재 표준
- **log4j는 보안 이슈로 인해 비추천** (공식 지원 중단)

## **Lombok**

- Getter/Setter, Constructor, Builder 등 **반복되는 코드 제거**
- **도메인 모델 작성 시 간결성과 생산성 향상**

## **Docker**

- 개발환경 통합 및 일관성 확보
- 개발/테스트/배포 환경의 차이로 인한 **“내 컴퓨터에서는 되는데?” 문제 방지**
- 로컬에서 동일한 이미지 기반으로 실행하여, **개발 환경 이슈 방지**
- 모든 팀원이 동일한 환경에서 개발 가능