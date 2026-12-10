# Spark 운영 점검 리포트 자동화

**웍스피어(구 잡코리아) · 실행 이력 수집, 리포트 구성, 장애 지점 확인**

Spark 작업이 늘어나면서 운영자가 전날 실행 결과를 하나씩 열어보는 데 시간이 걸렸습니다. 전일 이력을 자동으로 모아 Notion에 상세 리포트를 남기고, 실패나 장기 실행 등 먼저 확인할 작업은 Slack으로 공유하도록 구성했습니다.

## 수집과 리포트 생성

![Spark 운영 리포트 Workflow](../assets/ai-assisted-spark-operations-workflow-redacted.png)

```text
EventBridge → Lambda → Spark History Server 조회 → DynamoDB 저장
DynamoDB 실행 이력 → n8n · Amazon Bedrock 분석 → Notion 상세 리포트 · Slack 요약
```

EventBridge로 Lambda를 실행해 전날 Spark Application 이력을 조회하고 DynamoDB에 저장했습니다. n8n에서 정기 실행과 수동 실행을 구성했고, 필요한 경우 Spark History Server MCP로 Job·Stage의 세부 정보를 추가로 조회하도록 연결했습니다.

## 운영자가 확인하는 내용

![Spark 운영 리포트](../assets/ai-assisted-spark-operations-report-redacted.png)

리포트에는 Application 성공·실패, 장기 실행과 반복 실행 여부, Job·Stage 실패, 메모리 Spill 정보를 담았습니다. Slack에서 우선 확인할 작업을 고르고, Notion 리포트에서 상세 내역을 찾을 수 있게 했습니다. 작업 중지나 설정 변경은 운영자가 실행 상태와 원인을 확인한 뒤 결정하는 방식으로 운영했습니다.

| 증상 | 첫 확인 위치 | 이어서 확인할 항목 |
|---|---|---|
| 작업이 제출되지 않음 | Airflow Task 상태·로그 | EMR Job Run 생성 여부 |
| Spark가 시작되지 않음 | Kubernetes Pod 이벤트 | 리소스 요청, 스케줄러 큐, 노드 공급 |
| 실행 중 느려짐·실패 | Spark History Server | Job·Stage, Shuffle, Spill, Data Skew |
| 인프라 상태 이상 | Datadog·CloudWatch | Kubernetes와 AWS 리소스 상태 |

전날 점검을 한 리포트에서 시작할 수 있게 됐습니다. 실패한 작업은 Airflow에서 먼저 확인하고, Spark가 이미 시작된 작업은 실행 단계와 리소스 사용량부터 확인했습니다.
