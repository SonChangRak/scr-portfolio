# Data Lake에서 Cloud-native Spark Platform까지

> AWS Data Lake를 시작으로 EMR on EC2, Databricks, On-Premise Hadoop/Spark, EMR on EKS와 EMR Serverless까지 분석 환경을 바꿔왔습니다.

## 1. AWS Data Lake와 수집

데이터를 날짜 단위로 S3에 적재하고 이후 분석 작업에서 다시 사용할 수 있는 구조를 만들었습니다.

- Adjust API 데이터 수집과 날짜별 S3 적재
- MongoDB Atlas 데이터를 S3로 적재
- RDS 조회 결과를 S3에 적재
- S3 수집 구조와 후속 ETL 연결
- Kinesis 기반 실시간 수집 구조 검토

![데이터 수집과 ETL 흐름](../assets/data-ingestion-etl-flow.png)

## 2. EMR on EC2 분석 환경

S3에 적재된 데이터를 분석가가 직접 다룰 수 있도록 EMR 기반 분석 환경을 구성했습니다.

- AS-IS / TO-BE 분석을 통한 분석 데이터 분류
- EMR 환경 설계와 구축
- SageMaker Notebook Instance 구성
- EC2 기반 Airflow 설치와 운영
- CloudFormation 기반 EMR 생성과 설정 관리
- CloudWatch 기반 서버 상태 확인
- Active Directory 기반 사용자 관리 연동

## 3. Databricks

여러 분석 작업이 동시에 실행될 때 자원 경합을 줄이고 분석가와 Pipeline이 필요한 Resource를 나눠 사용하도록 Databricks 기반 실행 환경을 구성했습니다.

- Databricks Workspace와 접근 프로세스 구성
- 분석·Pipeline용 Cluster Spec과 Cluster Policy 구성
- 서비스 계정 Token을 Secrets Manager에서 관리
- Okta 기반 사용자 연동
- Spot Instance 사용을 위한 AWS Service Quotas 관리

## 4. On-Premise Hadoop/Spark

Cloud 분석 비용을 줄이면서 기존 데이터를 계속 사용할 수 있도록 On-Premise 분석 환경을 구성했습니다.

- Hadoop과 Spark 환경 설계·구축
- Delta OSS 기반 데이터 사용 방식 검토
- Hive, Zeppelin과 JupyterHub 구성
- Cloud와 On-Premise 데이터를 함께 사용할 구조 검토

## 5. EMR on EKS와 EMR Serverless

Batch 처리 환경은 EMR on EKS로 옮겼고, 상시 Cluster가 필요하지 않은 분석·개발 작업에는 EMR Serverless와 Spark Connect를 사용했습니다.

| 환경 | 사용한 기준 |
|---|---|
| EMR on EKS | 반복 실행되는 ETL, Kubernetes Resource 제어와 공통 운영 환경이 필요한 작업 |
| EMR Serverless | 필요할 때 실행하는 분석·개발 작업, Notebook과 Compute를 분리할 작업 |

## 정리

반복 배치는 EMR on EKS에서 운영해 Pod 배치와 노드 공급을 조정할 수 있게 했습니다. 대화형 분석에는 [Spark Connect와 EMR Serverless](06_Interactive_Analytics.md)를 사용해 로컬 Notebook과 Spark 실행 자원을 분리했습니다. 배치 환경의 비용과 소요 시간 비교는 [Databricks에서 EMR on EKS로 전환한 사례](01_EKS_Workload_Platform.md)에 정리했습니다.
