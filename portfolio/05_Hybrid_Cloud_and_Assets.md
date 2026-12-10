# AWS·온프레미스 분석 환경과 자산 관리

**웍스피어(구 잡코리아) · AWS 네트워크 구성, 분석 환경 운영, 자산 조회 자동화**

AWS와 온프레미스에서 분석 워크로드를 운영했습니다. AWS 환경이 늘면서 자산 정보를 확인하는 방식도 정리했습니다. 수집한 자산을 한곳에서 조회할 수 있는 환경을 만들어 ISMS-P 심사에 필요한 자료와 운영 상태를 확인하는 데 활용했습니다.

## AWS 네트워크와 접근 권한

Control Tower로 관리되는 멀티 계정 환경에서 VPC와 서브넷을 구성했습니다. 공유받은 Transit Gateway에 Attachment를 구성해 필요한 네트워크를 연결했습니다. IAM 권한과 Security Group 규칙으로 리소스 접근과 네트워크 통신 범위를 정했습니다.

## 클라우드 자산 조회

```text
AWS 자산 → CloudQuery 수집 → PostgreSQL 저장 → NetBox 관리 · Grafana 조회
```

Airflow DAG에서 자산 수집과 생성·조회·수정·삭제 작업을 실행하도록 구성했습니다. 데이터베이스와 API 접근에 필요한 자격정보는 AWS Secrets Manager에서 관리했습니다.

ISMS-P 심사 대응 시 수집한 자산 정보를 조회했습니다. 평소에는 운영 중인 리소스와 비용·장애 확인에 필요한 정보를 찾는 데도 활용했습니다.

## 분석 환경 운영

| 환경 | 담당한 구성 |
|---|---|
| AWS Data Lake·EMR on EC2 | Adjust API·MongoDB Atlas·RDS 데이터의 S3 적재, EC2 Airflow 운영, CloudFormation 기반 EMR 구성, SageMaker Notebook과 Active Directory 연동 |
| Databricks | Workspace와 Cluster Policy, Okta 사용자 연동, 서비스 계정 토큰 관리, Spot 사용에 필요한 AWS 할당량 관리 |
| 온프레미스 | Hadoop·Spark 환경, Hive·Zeppelin·JupyterHub 구성, Delta OSS 사용 방식 검토 |

[데이터 수집과 Spark 실행 환경의 변화](07_Data_Platform_Journey.md) · [Terraform·Helm과 애플리케이션 배포](02_IaC_and_Delivery.md)
