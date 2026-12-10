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

**2022.01.17 ~ 2026.08.31 · 데이터 플랫폼 인프라 구축 및 운영**

- EMR on EKS에서 Spark Driver와 Executor가 실행되도록 가상 클러스터와 Pod Template을 구성했습니다. Spark와 일반 애플리케이션의 스케줄링을 분리하고 Spark 작업에 맞는 Karpenter NodePool을 구성했습니다.
- AWS 자원은 Terraform·CloudFormation, Kubernetes 구성은 Helm으로 관리했습니다. GitLab Runner에서 이미지를 빌드해 ECR에 저장하고, 환경별 EKS 애플리케이션과 Lambda 배포를 구성했습니다.
- Control Tower 기반 환경에서 VPC·서브넷을 구성하고, 공유받은 Transit Gateway에 Attachment를 연결했습니다. IAM 권한과 Security Group 규칙으로 자원 접근과 통신 범위를 정했습니다.
- 작업이 시작되지 않을 때는 Airflow 제출 상태, Pod 이벤트, 큐, 노드 조건을 차례로 확인했습니다. 시작 후에는 Spark Job·Stage와 리소스 사용량을 확인했습니다. 전일 이력 수집과 점검 리포트를 자동화했습니다.
- Airflow에서 Feature 생성부터 SageMaker Training·Processing, Model Registry 등록과 Endpoint 업데이트까지 단계를 나눴습니다. S3의 평가 코드와 ECR의 추론 이미지를 별도 배포 단위로 관리했습니다.
- 로컬 JupyterLab의 PySpark 커널에서 Spark Connect로 EMR Serverless에 연결했습니다. 한 화면에서 Application·Session 상태, Glue Catalog, Athena 미리보기, S3 파일 위치를 확인할 수 있게 구성했습니다. [사례](../portfolio/06_Interactive_Analytics.md)
- Adjust API·MongoDB Atlas·RDS 데이터를 S3에 적재하고 후속 ETL과 연결했습니다. EMR on EC2, Databricks, 온프레미스 Hadoop·Spark 분석 환경을 구축하거나 운영했습니다. [사례](../portfolio/07_Data_Platform_Journey.md)
- CloudQuery로 AWS 자산을 수집해 PostgreSQL에 저장하고 NetBox·Grafana에 연결했습니다. 수집한 자산 정보를 ISMS-P 심사 대응과 비용·장애 확인에 활용했습니다. [사례](../portfolio/05_Hybrid_Cloud_and_Assets.md)

### 이전 경력

| 기간 | 소속 | 담당 업무 |
|---|---|---|
| 2021.09.01 ~ 2022.01.07 | 에이치엔아이엔씨 · 대리 | React Native 신원 인증 앱, Thymeleaf 관리자 웹 개발. Android Java·iOS Swift SDK 유지보수 |
| 2020.04.06 ~ 2021.08.31 | 비플라이소프트 · 프로 | 뉴스 앱의 Spring Boot API와 Python 수집기 개발. Elasticsearch 검색과 문서 유사도 모듈 구현. Firebase Push API, MySQL Stored Procedure, Node.js API 모듈 개발 |
| 2018.03.05 ~ 2020.04.03 | 더유니파이 · 과장 | Spring·전자정부프레임워크 기반 API와 관리자 웹 개발. 택시운전자 앱, 재난안전통신망 ITSM, 자율주행 대시보드 구축 참여 |
| 2017.08.01 ~ 2018.02.28 | 티이에이 · 주임 | 고객사 대시보드와 Splunk 로그 수집·분석 환경 유지보수. 로그 기반 시스템 상태와 장애 원인 확인 |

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
