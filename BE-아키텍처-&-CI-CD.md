# 인프라

## 백엔드 인프라 아키텍처
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/ee54e204-2c6d-4344-b48a-837b4a2d7b85" />

### 전체 구조 개요

- **VPC** 안에서 모든 인프라가 동작합니다.
- **Public subnet**에는 외부에서 접근 가능한 리소스(모니터링 서버, ALB 등)가 있고,
    
    **Private subnet**에는 애플리케이션 서버와 DB가 존재합니다.
    
- 외부 사용자(User)는 **CloudFront → ALB → EC2 → RDS** 경로로 서비스를 이용합니다.

## 네트워크 계층

### 1. Internet Gateway

- 외부 사용자가 AWS 내부 네트워크로 접근할 수 있게 하는 관문입니다.
- [api.fittoring.com](http://api.fittoring.com/), [devapi.fittoring.com](http://devapi.fittoring.com/), monitoring.fittoring.store 도메인은 이 게이트웨이를 통해 들어옵니다.

### 2. NAT Gateway

- Private Subnet의 EC2가 외부(예: GitHub, Docker Hub)에 접근할 수 있도록 합니다.
- 내부 서버의 보안은 유지하면서 외부 통신을 가능하게 합니다.

### 3. ALB (Application Load Balancer)

- 여러 서버에 부하를 분산합니다.
- https://api.fittoring.com/ 요청은 운영 서버로, https://devapi.fittoring.com/ 요청은 개발 서버로 라우팅됩니다.

## **애플리케이션 계층**

### **1. EC2 Dev Server (개발용)**

- Private Subnet에 배치되어 외부 접근이 제한됨.
- Docker로 Spring Boot 개발 서버를 구동.
- RDS의 Reader DB를 참조하거나 Source DB에 접근하여 테스트.

### **2. EC2 Prod Server (운영용)**

- Private Subnet에 배치.
- Docker 기반 Spring Boot 운영 서버.
- Prod DB RDS를 사용하며, 서비스 요청을 처리.

### **3. EC2 Monitoring Server**

- Public Subnet에 위치.
- **Grafana**, **Prometheus**, **Loki**, **Tempo**가 Docker로 구동되어 로그, 메트릭, 트레이싱 데이터를 수집/시각화.
- Private Subnet의 Dev/Prod 서버에서 Prometheus로 메트릭을 push함.

## **데이터 계층**

- **Source DB RDS**: 기본 데이터베이스 (쓰기/읽기).
- **Reader DB RDS**: 읽기 전용 복제본으로, 트래픽 분산용.
- **Prod DB RDS**: 운영용 데이터베이스.

이 구조는 읽기 부하 분산과 장애 대비(Replica Failover)를 고려한 설계입니다.

## **배포 파이프라인 (CI/CD)**

- **GitHub → CodePipeline → CodeBuild → CodeDeploy**
    - GitHub에 푸시 → CodePipeline이 트리거됨.
    - CodeBuild에서 Docker 이미지를 빌드.
    - CodeDeploy를 통해 EC2 인스턴스에 배포.

자동 빌드·테스트·배포가 일괄적으로 수행됩니다.

## **기타 서비스**

- **CloudFront**: 정적 리소스(S3에 저장된 웹 리소스)를 캐싱하여 전 세계 사용자에게 빠르게 전달.
- **S3**: 이미지, 정적 파일, 배포 산출물 저장.
- **Lambda**: S3 업로드 후 처리(예: 썸네일 생성, 메타데이터 추출 등).
- **ACM (AWS Certificate Manager)**: HTTPS 인증서 관리.
- **WAF (Web Application Firewall)**: SQL Injection, XSS 같은 공격 방어.

---

### N차 데모 아키텍처 버전

**6차 데모 아키텍처**
<details>
<summary>2025.11.06</summary>
<div markdown="1">

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/a13f2941-97dd-40c7-bb02-397b52a6c7ec" />

</div>
</details>

**4차 데모 아키텍처**
<details>
<summary>2025.08.29</summary>
<div markdown="1">

<img width="1000" alt="fittoring drawio (8)" src="https://github.com/user-attachments/assets/0df991fe-6c1e-4607-89ef-be84a957f2ab" />


</div>
</details>

**3차 데모 아키텍처**
<details>
<summary>2025.08.08</summary>
<div markdown="1">

<img width="1000" alt="fittoring drawio (3)" src="https://github.com/user-attachments/assets/ad67e106-0a4b-4415-94d5-6fc71073b153" />


</div>
</details>

## CI/CD

### 6차 데모 CI/CD
<details>
<summary>2025.11.06</summary>
<div markdown="1">

### Continuous Integration

1. feature 브랜치에서 develop 브랜치로 Pull Request 생성
2. Github Actions로 해당 이벤트를 trigger 하여 Workflow 실행
3. Workflow 내에서 Docker 기반의 테스트용 MySQL 컨테이너 실행
4. Gradle의 clean build Task 통해 빌드 및 테스트 수행

<img width="1000" alt="fittoring_backend_ci drawio (3)" src="https://github.com/user-attachments/assets/af29e4db-c73a-4d93-b069-1c620b3b8b56" />

### Continuous Deployment

1. 배포 브랜치에 병합 → CodePipeline 실행
2. CodeBuild 실행 : API 문서 생성, 전체 프로젝트 빌드, DockerHub에 빌드 파일 및 이미지 변수 업로드
3. CodeDeploy 실행 : ASG 활용한 Blue/Green 배포 수행

<img width="1180" height="326" alt="image" src="https://github.com/user-attachments/assets/a9cd0036-3c67-4fdd-9ae0-76528211b168" />

</div>
</details>
