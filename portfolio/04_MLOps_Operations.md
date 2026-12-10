# Airflow와 SageMaker 기반 모델 배포

**웍스피어(구 잡코리아) · ML 실행 흐름과 운영 배포 구성**

Spark에서 Feature를 생성하고 SageMaker에서 학습·평가한 뒤 Endpoint를 변경하는 흐름을 Airflow DAG로 구성했습니다. 제가 맡은 범위는 실행 순서, 평가 결과에 따른 분기, 평가 코드와 추론 이미지 배포였습니다.

## 학습에서 Endpoint까지

![ML 워크로드 실행과 배포](../assets/mlops-lifecycle-airflow-sagemaker.png)

| 단계 | 실행 내용 | 실패 시 확인 위치 |
|---|---|---|
| Feature 생성 | EMR on EKS의 Spark 작업 실행, SageMaker Feature Store 적재 | Airflow Task, EMR Job 상태, 적재 상태 |
| 학습 | SageMaker Training Job 실행 | 학습 로그·입력 Feature |
| 평가 | Processing Job에서 평가 코드 실행, 출력 Metric 확인 | Processing 로그·S3 평가 코드·출력 Metric |
| 등록 | 후속 분기 조건이 충족되면 Model Registry 등록, SageMaker Model 생성 | Model Package 정보·권한 |
| 배포 | Endpoint Configuration 생성, 기존 Endpoint 변경 | ECR 이미지, Model, Endpoint Configuration |

학습 성공 뒤 Processing Job에서 평가 코드를 실행했습니다. 평가 결과와 추론 이미지의 변경 여부를 확인해 후속 등록·배포 여부를 결정하도록 구성했습니다. 단계를 Airflow Task로 나눠 학습, 평가, 등록 중 어디에서 문제가 생겼는지 실행 이력에서 확인할 수 있게 했습니다.

## 코드와 이미지 전달

평가 코드는 GitLab Workflow로 S3에 전달하고, 추론 이미지는 GitLab Runner에서 빌드해 ECR에 저장했습니다. 평가 실패 때는 S3의 실행 코드를, 배포 실패 때는 SageMaker Model이 참조한 ECR 이미지를 확인할 수 있도록 변경 단위를 분리했습니다.

## 추천 API의 런타임

![EKS Application과 SageMaker Endpoint](../assets/eks-application-delivery-redacted.png)

환경별 EKS 애플리케이션은 ALB로 요청을 받고 SageMaker Endpoint, OpenSearch, ElastiCache에 연결됐습니다. 모델이 배포된 뒤의 호출 문제는 EKS 애플리케이션 로그와 Endpoint 상태에서 확인했습니다. [애플리케이션 배포 사례](02_IaC_and_Delivery.md)
