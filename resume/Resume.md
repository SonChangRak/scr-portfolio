# 손창락

## 데이터 플랫폼 · DevOps 엔지니어

[이메일](mailto:thsckdfkr@gmail.com) · [프로젝트 포트폴리오](../README.md) · [Notion 이력서](https://app.notion.com/p/4055fa85d31f801483d5cd8f6feec1b7)

AWS와 Kubernetes에서 데이터 작업이 실행되는 환경을 만들고 운영해 왔습니다. 웍스피어에서는 Databricks에서 돌던 Spark 작업을 EMR on EKS로 옮겼고, 배치 작업과 추천 API의 배포·운영도 맡았습니다. 동국시스템즈에서는 Snowflake 인프라 설정을 코드로 관리하고, Informatica 설치와 실습을 반복할 수 있는 로컬 환경을 만들고 있습니다.

## 대표 경험

- **Spark 실행 환경 전환** · Databricks에서 EMR on EKS로 옮기며 서버 초기화에 들던 비용을 줄여 전환 전 대비 플랫폼 비용을 약 30% 절감했습니다. 클러스터 준비부터 작업 완료까지 걸린 시간은 작업에 따라 약 20~30% 줄었습니다. [사례](../portfolio/01_EKS_Workload_Platform.md)
- **추천 API 배포** · EC2에서 운영하던 외부 추천 API를 EKS로 이전했습니다. GitLab Runner와 ECR을 연결해 환경별 배포 흐름을 구성하고, 배포 결과를 이미지 태그, EKS Rollout, ALB Health Check 순으로 확인했습니다. [사례](../portfolio/02_IaC_and_Delivery.md)
- **Spark 운영 자동화** · 전날 Spark 실행 이력을 수집해 실패, 장기 실행, 메모리 Spill 등 먼저 확인할 작업을 팀에 공유했습니다. Notion에는 상세 결과를 남기고 Slack에는 확인할 항목을 요약했습니다. [사례](../portfolio/03_Observability_and_Operations.md)
- **모델 배포 파이프라인** · Airflow로 Spark Feature 생성, SageMaker 학습·평가·등록을 연결했습니다. 평가 결과와 추론 이미지 변경 여부를 확인하는 단계를 거쳐 Endpoint를 변경하도록 구현했습니다. [사례](../portfolio/04_MLOps_Operations.md)

## 경력

### 동국시스템즈 | 매니저(M2)

**2026.10.01 ~ 재직 중 · 데이터 솔루션 환경 구축 및 기술 검증**

- Snowflake 인프라 설정을 OpenTofu 모듈로 나누고, 공통값과 리전별 입력값, 자원별 호출부를 분리했습니다. GitLab을 원격 state 저장소로 연결하고 기존 state를 기준으로 Warehouse 변경 계획을 확인했습니다.
- PowerCenter와 IDMC Secure Agent의 설치를 반복할 수 있도록 Docker 테스트 환경을 구성했습니다. 로컬에서 Secure Agent의 기동과 IDMC 등록 상태를 확인했습니다.
- PowerCenter·DQ·EDC 실습에 필요한 SQL, 매핑 XML, 리소스 설정표와 한글 가이드를 생성하는 Codex Skill을 만들었습니다. 실습을 이어서 할 수 있도록 공통 환경과 진행 상태를 저장하도록 구성했습니다.
- 서비스별 배포 설정을 재사용할 수 있도록 Docker Compose·Makefile·GitLab CI 템플릿을 구성했습니다. 원격 서버로 소스와 환경 설정을 전달하고 빌드·기동하는 Job을 연결했습니다.

### 웍스피어(구 잡코리아) | 매니저

**2022.01.17 ~ 2026.08.31 · 데이터 플랫폼 인프라와 서비스 운영**

#### 데이터 수집과 분석 환경

- Adjust API·MongoDB Atlas·RDS의 데이터를 S3에 적재하고 후속 ETL과 연결했습니다. EC2에서 Airflow를 운영하고 CloudFormation으로 EMR on EC2 분석 환경을 구성했습니다. [데이터 수집과 분석 환경](../portfolio/07_Data_Platform_Journey.md)
- Databricks Workspace와 Cluster Policy, 온프레미스 Hadoop·Spark·Hive 분석 환경을 구축하거나 운영했습니다.
- 로컬 JupyterLab의 PySpark 커널을 Spark Connect로 EMR Serverless에 연결했습니다. 애플리케이션과 세션 상태, Glue Catalog 테이블과 Athena 미리보기, S3 파일 위치를 확인할 수 있게 했습니다. [Spark Connect 분석 환경](../portfolio/06_Interactive_Analytics.md)

#### Kubernetes와 서비스 배포

- Databricks에서 실행하던 Spark 작업을 EMR on EKS로 옮겼습니다. EMR Virtual Cluster와 Driver·Executor의 리소스 및 Pod Template을 구성하고, YuniKorn 큐와 Karpenter NodePool로 Spark 작업의 배치와 노드 공급을 관리했습니다. [Spark 실행 환경 전환](../portfolio/01_EKS_Workload_Platform.md)
- Spark 작업과 일반 애플리케이션의 스케줄링을 분리했습니다. AWS Load Balancer Controller, Cluster Autoscaler, KEDA와 Metrics Server도 운영했습니다.
- 대외 추천 API를 EC2에서 EKS로 이전했습니다. GitLab Runner에서 이미지를 빌드해 ECR에 저장하고, 환경별 EKS 애플리케이션과 Lambda를 배포하도록 구성했습니다. AWS 자원은 Terraform·CloudFormation으로, Kubernetes 설정은 Helm으로 관리했습니다. [서비스 배포 사례](../portfolio/02_IaC_and_Delivery.md)
- Control Tower 기반 환경에서 VPC·서브넷을 구성하고, 공유받은 Transit Gateway에 Attachment를 연결했습니다. IAM 권한과 Security Group 규칙으로 자원 접근과 통신 범위를 정했습니다.

#### 모델 배포와 운영 자동화

- Airflow에서 Spark Feature 생성, SageMaker 학습·평가, Model Registry 등록과 Endpoint 변경을 단계별로 구성했습니다. 평가 결과와 추론 이미지 변경 여부에 따라 후속 배포를 분기했고, 평가 코드는 S3에, 추론 이미지는 ECR에 전달했습니다. [모델 배포 사례](../portfolio/04_MLOps_Operations.md)
- Spark 작업이 시작되지 않으면 Airflow 제출 상태, EMR Job Run, Pod 이벤트, 큐와 노드 상태를 차례로 확인했습니다. 시작 후에는 Spark Job·Stage와 리소스 사용량을 확인했습니다. Spark History Server·Datadog·Grafana·CloudWatch를 운영에 활용했습니다.
- 전날 Spark 실행 이력을 수집하고 장기 실행·실패 작업과 메모리 Spill을 Notion과 Slack에 공유했습니다. 운영자가 먼저 볼 작업을 고르고 상세 이력을 찾아갈 수 있게 했습니다. [운영 점검 자동화](../portfolio/03_Observability_and_Operations.md)
- CloudQuery로 AWS 자산을 수집해 PostgreSQL에 저장하고 NetBox·Grafana에서 조회할 수 있도록 구성했습니다. 수집한 자산 정보를 ISMS-P 심사 대응과 비용·장애 확인에 활용했습니다. [AWS 네트워크와 자산 관리](../portfolio/05_Hybrid_Cloud_and_Assets.md)

### 에이치엔아이엔씨 | 대리

**2021.09.01 ~ 2022.01.07 · 모바일 신원 인증 앱과 관리자 웹 개발**

- React Native로 신원 인증 앱을 개발했습니다.
- Thymeleaf를 사용해 관리자 웹을 개발했습니다.
- 앱에서 사용하는 자체 SDK를 Android Java와 iOS Swift로 수정하고 유지보수했습니다.

### 비플라이소프트 | 프로

**2020.04.06 ~ 2021.08.31 · 로제우스 뉴스 앱 백엔드 개발**

- Spring Boot로 뉴스 앱의 REST API를 개발하고, Python으로 뉴스 수집기를 작성했습니다.
- 수집한 뉴스를 Elasticsearch에 저장하고 검색할 수 있는 환경을 구성했습니다. 문서 유사도를 계산하는 모듈도 개발했습니다.
- Firebase Push API, MySQL Stored Procedure와 Node.js API 모듈을 개발했습니다.

### 더유니파이 | 과장

**2018.03.05 ~ 2020.04.03 · 고객사 웹 애플리케이션과 백엔드 개발**

- Spring과 전자정부프레임워크로 REST API와 관리자 웹을 개발했습니다.
- 택시운전자 앱, 재난안전통신망 ITSM, 자율주행 대시보드 등 고객사 프로젝트에 참여했습니다.

### 티이에이 | 주임

**2017.08.01 ~ 2018.02.28 · 시스템 운영과 Splunk 유지보수**

- 고객사 웹 대시보드와 Splunk 기반 로그 수집·분석 환경을 유지보수했습니다.
- 로그로 시스템 상태와 장애 원인을 확인하고 운영 지표를 공유했습니다.

### 경력의 변화

티이에이에서 시스템 운영을 시작했고, 인수합병 이후 같은 조직에서 더유니파이의 백엔드 개발 업무를 맡았습니다. 비플라이소프트에서 뉴스 수집·검색과 B2C 서비스 개발을 경험했고, 에이치엔아이엔씨에서 모바일 앱과 SDK까지 담당했습니다.

웍스피어에서는 서비스 개발 경험을 바탕으로 AWS·Kubernetes 인프라와 데이터 플랫폼 운영을 맡았습니다. 동국시스템즈에서는 Snowflake 인프라 구성과 Informatica 테스트 환경 구축, 반복 작업 자동화를 하고 있습니다.

## 주요 기술

| 구분 | 사용 기술 |
|---|---|
| 데이터 플랫폼 | Spark, Airflow, EMR on EKS, EMR Serverless, Databricks, S3, Glue, Athena, Snowflake, Informatica |
| 컨테이너·배포 | AWS, EKS, Kubernetes, Docker, YuniKorn, Karpenter, Terraform, OpenTofu, CloudFormation, Helm, GitLab CI/CD, ECR |
| 운영·개발 | Spark History Server, Datadog, CloudWatch, Grafana, Splunk, Python, Shell, Java, Spring Boot, SQL |
| ML 실행·배포 | SageMaker Training·Processing·Model Registry·Endpoint, Amazon Bedrock, n8n |

## 학력·교육·자격

- 용인대학교 컴퓨터과학과 졸업 · 2011.03 ~ 2018.08
- 쌍용교육센터 Framework를 활용한 빅데이터 전문가 과정 수료 · 2017.01.09 ~ 2017.06.23 · 960시간
- 정보처리기사 · 한국산업인력공단 · 2021.08.20
- 병역 · 육군 병장 만기전역 · 2011.12.13 ~ 2013.09.12
- 출근 가능 · 오퍼 확정 후 4주 이내
