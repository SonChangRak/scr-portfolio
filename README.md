# 손창락

## DevOps Engineer | Data & AI Platform

AWS·Kubernetes에서 Spark 실행 환경을 운영하고, 추천 API·Lambda·EKS 서비스의 배포를 자동화한 경험. 데이터 워크로드의 실행 비용과 대기 시간, 서비스의 배포 상태를 함께 다룬 사례 모음.

- Email [thsckdfkr@gmail.com](mailto:thsckdfkr@gmail.com)
- [이력서](resume/Resume.md) · [Notion 이력서](https://app.notion.com/p/4055fa85d31f801483d5cd8f6feec1b7)

## 처음 읽는 순서

| 읽는 목적 | 시작 문서 | 다음으로 볼 사례 |
|---|---|---|
| 전체 경력 | [이력서](resume/Resume.md) | 아래 대표 사례 |
| 데이터 플랫폼 | [Spark 실행 환경 전환](portfolio/01_EKS_Workload_Platform.md) | [Spark Connect 분석 환경](portfolio/06_Interactive_Analytics.md) · [데이터 수집과 분석 환경](portfolio/07_Data_Platform_Journey.md) |
| DevOps | [추천 API·Lambda·EKS 배포](portfolio/02_IaC_and_Delivery.md) | [Spark 운영과 리포트](portfolio/03_Observability_and_Operations.md) · [AWS 네트워크와 자산 관리](portfolio/05_Hybrid_Cloud_and_Assets.md) |

## 대표 사례

| 사례 | 맡은 일과 결과 |
|---|---|
| [Databricks에서 EMR on EKS로 전환](portfolio/01_EKS_Workload_Platform.md) | Spark 실행 설정, YuniKorn 큐, Karpenter 노드 구성. Databricks 클러스터 기동·초기화 구간의 비용 부담 감소로 전환 전 대비 플랫폼 비용 약 **30% 절감**. 클러스터 준비부터 작업 완료까지의 소요 시간은 작업에 따라 약 **20~30% 단축**. |
| [추천 API·Lambda·EKS 배포 자동화](portfolio/02_IaC_and_Delivery.md) | 대외 추천 API의 실행 환경을 EC2에서 EKS로 전환. GitLab Runner와 ECR을 연결해 이미지 빌드·배포 자동화. EKS 배포 시 Rollout·ALB 상태와 애플리케이션 로그 확인. |
| [Spark 운영과 실행 이력 리포트](portfolio/03_Observability_and_Operations.md) | Airflow·EMR 작업 제출, Pod 스케줄링과 Spark 실행 단계별 점검. 전날 실패·지연 작업 목록을 Notion과 Slack에 전달해 운영자가 우선 확인할 작업 식별. |
| [SageMaker 학습·평가·배포](portfolio/04_MLOps_Operations.md) | Airflow에서 Feature 생성부터 모델 학습·평가·등록·Endpoint 변경까지 연결. 평가 결과와 추론 이미지 변경 여부에 따른 후속 작업 분기. |
| [Spark Connect 분석 환경](portfolio/06_Interactive_Analytics.md) | 로컬 JupyterLab의 PySpark 커널을 Spark Connect로 EMR Serverless에 연결. 분석 화면에서 애플리케이션 상태, Glue Catalog·Athena 미리보기, S3 탐색 제공. |

![EMR on EKS 기반 Spark 실행 구성](assets/cloud-native-spark-platform-components-redacted.png)

## 데이터 인프라와 운영 기반

| 사례 | 핵심 내용 |
|---|---|
| [AWS·온프레미스 환경과 자산 관리](portfolio/05_Hybrid_Cloud_and_Assets.md) | VPC·서브넷과 공유 Transit Gateway Attachment 구성. 클라우드 자산을 수집·조회하는 환경을 구축해 ISMS-P 심사 자료 확인에 활용. |
| [Data Lake부터 Spark 실행 환경까지](portfolio/07_Data_Platform_Journey.md) | S3 기반 데이터 수집, EMR on EC2·Databricks·온프레미스 Hadoop/Spark 구성, 배치 실행과 대화형 분석 환경의 분리. |

## 최근 기술 검증과 자동화

| 사례 | 구현과 확인 범위 |
|---|---|
| [Snowflake OpenTofu와 GitLab state](portfolio/08_Snowflake_OpenTofu.md) | 재사용 모듈과 GitLab HTTP backend 구성. 호출 예시 구문·포맷과 기존 Warehouse state 기준 plan 확인. |
| [Informatica 로컬 테스트 환경](portfolio/09_Informatica_Local_Test_Environment.md) | PowerCenter 설치용 Docker 환경과 IDMC Secure Agent 구성. Agent 로컬 기동·등록 확인. |
| [PowerCenter·DQ·EDC Lab Skill](portfolio/10_Informatica_Lab_Skills.md) | 제품별 실습 자료 생성과 공통 환경값 재사용. 확인한 실습 단계 기록과 이어가기. |
| [Container Boilerplate와 원격 배포](portfolio/11_Container_Boilerplate_Delivery.md) | GitLab CI에서 소스 동기화와 환경 설정 전달. 원격 서버의 이미지 빌드·Compose 실행을 잇는 공통 템플릿. |

## 아키텍처 다이어그램

| 사례 | 구성도 |
|---|---|
| Snowflake IaC | [OpenTofu와 GitLab state](assets/diagrams/snowflake-opentofu-architecture.png) |
| Informatica 로컬 환경 | [PowerCenter·Oracle DB·IDMC Secure Agent](assets/diagrams/informatica-docker-environment.png) |
| Informatica Lab Skill | [실습 준비와 실행](assets/diagrams/informatica-lab-skill-workflow.png) · [데이터 처리와 EDC 계보](assets/diagrams/informatica-lab-data-lineage.png) |
| 컨테이너 배포 | [GitLab과 원격 Docker 서버](assets/diagrams/gitlab-container-deployment.png) |

[draw.io 편집 원본](assets/diagrams/portfolio-architecture.drawio). draw.io의 **File → Open From → Device**에서 열고 필요한 탭 선택.

## 주요 경로

```text
scr-portfolio/
├── README.md          # 대표 사례와 직무별 읽는 순서
├── resume/            # 경력과 주요 결과
├── portfolio/         # 프로젝트별 설계·구현·운영 기록
└── assets/diagrams/   # 구성도 PNG 및 draw.io 원본
```

[향후 구상](portfolio/12_Roadmap.md)
