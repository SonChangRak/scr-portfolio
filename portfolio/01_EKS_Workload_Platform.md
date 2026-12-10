# Databricks에서 EMR on EKS로 Spark 실행 환경 전환

**웍스피어(구 잡코리아) · 2024.12 ~ 2025.12 · Spark 실행 인프라 구성 및 운영**

Databricks에서 실행하던 Spark 작업을 EMR on EKS로 옮겼습니다. Databricks에서 서버를 띄울 때 초기화에 들던 비용이 줄면서 전환 전 환경 대비 플랫폼 비용이 약 30% 감소했습니다. 클러스터 준비부터 작업 완료까지 걸린 시간은 작업에 따라 약 20~30% 줄었습니다.

## 해결할 문제

Spark가 EKS에서 실행되려면 Driver와 Executor의 리소스 요구량을 정하고, Pod가 배치될 큐와 노드를 준비해야 했습니다. 실행이 늦어지면 Airflow 제출부터 노드 공급, 실제 Spark 처리까지 어느 단계에서 대기하는지 확인할 수 있어야 했습니다.

## 맡은 범위와 설계

![EKS 기반 워크로드 플랫폼](../assets/cloud-native-spark-platform-components-redacted.png)

| 단계 | 구성 | 맡은 일 |
|---|---|---|
| 작업 제출 | Airflow → EMR Virtual Cluster | Airflow에서 Spark 작업을 제출하고 EMR Job Run 상태를 확인할 수 있도록 연동 |
| Spark 실행 | Driver·Executor Pod | EMR Virtual Cluster 구성, Driver·Executor 리소스와 Pod Template 정리 |
| Pod 배치 | YuniKorn · Kubernetes 기본 스케줄러 | Spark 작업의 큐와 일반 Pod의 배치 기준 분리 |
| 노드 공급 | Karpenter · Cluster Autoscaler | Spark 작업 특성에 맞는 NodePool 구성 |
| 상태 확인 | Spark History Server · Datadog | Spark 실행 이력과 Kubernetes 상태 확인 |
| 구성 관리 | Terraform · Helm | AWS 리소스와 Kubernetes 구성요소 관리 |

같은 플랫폼에서 KEDA와 Metrics Server로 애플리케이션의 Pod 확장을 관리했고, AWS Load Balancer Controller를 운영했습니다.

## 지연과 실패를 확인한 순서

1. **제출** · Airflow 작업과 EMR Job Run 상태를 확인했습니다.
2. **대기** · Driver Pod 이벤트와 리소스 요청량, YuniKorn 큐 상태를 확인했습니다. 배치할 노드가 부족하면 Karpenter가 필요한 조건의 노드를 공급할 수 있는지 확인했습니다.
3. **실행** · Spark가 시작된 뒤에는 Job·Stage, Executor 수와 병렬성, Shuffle·Spill을 확인했습니다. 일부 Task만 오래 걸리면 Data Skew와 Pod 배치를 함께 봤습니다.

같은 지연이라도 제출 실패, Pod 대기, Spark 처리 지연에 따라 볼 로그와 설정이 달랐습니다. 이 순서로 어느 단계에서 지연이 시작됐는지 먼저 좁혔습니다.

## 결과

- Databricks 기반 Spark 환경 대비 플랫폼 비용 약 30% 절감. 서버를 띄울 때 초기화에 들던 비용 감소
- 클러스터 준비부터 작업 완료까지 걸린 시간은 작업에 따라 약 20~30% 단축
- Airflow 제출, Pod 스케줄링, 노드 공급, Spark 처리로 나눈 점검 순서 정리

[분석 환경의 변화와 실행 환경 선택 기준](07_Data_Platform_Journey.md) · [Spark 실행 이력 수집과 운영 리포트](03_Observability_and_Operations.md)
