## 인프라

### 6차 데모 아키텍처
<details>
<summary>2025.11.06</summary>
<div markdown="1">

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/a13f2941-97dd-40c7-bb02-397b52a6c7ec" />

</div>
</details>

### 4차 데모 아키텍처
<details>
<summary>2025.08.29</summary>
<div markdown="1">

<img width="1000" alt="fittoring drawio (8)" src="https://github.com/user-attachments/assets/0df991fe-6c1e-4607-89ef-be84a957f2ab" />


</div>
</details>

### 3차 데모 아키텍처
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
