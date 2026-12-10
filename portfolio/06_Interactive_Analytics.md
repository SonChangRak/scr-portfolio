# Spark Connect 기반 분석 작업 환경

**웍스피어(구 잡코리아) · JupyterLab과 EMR Serverless 연동**

Notebook에서 분석을 시작하려면 Spark 실행 환경과 접근 권한을 확인하고, Glue·Athena·S3를 오가며 데이터를 찾아야 했습니다. EMR Serverless 7.13과 Spark Connect를 이용해 실행 상태 확인, Notebook 작업, 데이터 탐색을 한 포털에서 이어갈 수 있도록 구성했습니다.

## 작업 환경

```text
로컬 JupyterLab / PySpark Kernel → Spark Connect Client → EMR Serverless Spark Session
                                                        ├─ Glue Data Catalog
                                                        └─ S3 데이터
```

Notebook의 파일과 개발 환경은 로컬 JupyterLab에 유지했습니다. PySpark 커널에서 Spark Connect로 연결해 Spark 연산은 EMR Serverless에서 실행되도록 구성했습니다. 사용자에게 할당된 Spark Application을 시작·중지하고 세션 상태를 확인하는 기능을 연결했습니다.

![Spark Application 관리](../assets/interactive-analytics-cluster-management-redacted.png)

![JupyterLab과 Spark Connect](../assets/interactive-analytics-jupyterlab-redacted.png)

## 데이터 찾기와 미리보기

Glue Data Catalog의 Database·Table·Column을 조회하고 선택한 테이블을 Athena 또는 Spark로 미리보도록 연결했습니다. S3 Explorer에서 Bucket·Prefix·Object를 조회해 Notebook에서 사용할 데이터 위치를 찾을 수 있게 했습니다.

![Data Explorer](../assets/interactive-analytics-data-explorer-redacted.png)

![S3 Explorer](../assets/interactive-analytics-s3-explorer-redacted.png)

## 접속과 조회 문제 확인

| 증상 | 확인한 항목 |
|---|---|
| Application이 시작되지 않음 | Application ID, 실행 Role, EMR Serverless 상태 |
| Spark 세션이 연결되지 않음 | 세션 설정·인증 정보, Application 상태 |
| 테이블이 보이지 않음 | Glue Catalog 권한과 테이블 존재 여부 |
| 미리보기가 동작하지 않음 | Athena Workgroup 또는 Spark Session, S3 접근 권한 |
| S3 탐색이 실패함 | AWS 인증 상태, Bucket Policy |

반복 ETL은 EMR on EKS에서 운영하고, Notebook에서 필요할 때 Spark를 쓰는 분석·개발에는 EMR Serverless를 사용했습니다. [데이터 플랫폼과 실행 환경 구성](07_Data_Platform_Journey.md)
