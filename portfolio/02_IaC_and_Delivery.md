# 추천 API의 EKS 이전과 배포 자동화

**웍스피어(구 잡코리아) · AWS 인프라 구성과 애플리케이션 배포 운영**

EC2에서 운영하던 외부 추천 API를 EKS로 옮겼습니다. GitLab Runner에서 이미지를 빌드해 ECR에 저장하고 EKS와 Lambda에 배포하는 흐름을 구성했습니다. 운영할 때는 어느 저장소의 이미지 태그가 어느 환경에서 실행 중인지 확인할 수 있게 했습니다.

## 인프라와 애플리케이션 구성

Terraform·Helm과 GitLab 배포 환경 구성 · 2024.09 ~ 2024.12

| 변경 대상 | 관리 위치 |
|---|---|
| AWS 리소스 | Terraform · CloudFormation |
| Kubernetes 애플리케이션과 설정 | Helm |
| 이미지 빌드와 저장 | GitLab Runner · ECR |
| 환경별 배포 | GitLab CI Workflow |

서비스 저장소에 GitLab Workflow를 연결하고, 빌드와 배포 명령을 Shell Script로 정리했습니다. CI/CD가 없던 서비스에도 같은 흐름을 적용할 수 있도록 내부 ECR에서 컨테이너 이미지와 Helm Chart를 관리했습니다.

Control Tower 기반 멀티 계정 환경에서는 VPC와 서브넷을 구성하고, 공유받은 Transit Gateway에 연결하는 Attachment를 구성했습니다.

## EKS 애플리케이션 배포

![EKS Application 배포](../assets/eks-application-delivery-redacted.png)

```text
서비스 저장소 → GitLab Runner → ECR → 환경별 EKS 배포 → ALB → 애플리케이션
```

EKS 배포 뒤에는 Rollout, ALB Health Check, 애플리케이션 로그를 확인했습니다. 요청이 애플리케이션까지 도달한 뒤에도 문제가 있으면 OpenSearch 검색, SageMaker Endpoint 호출, ElastiCache 연결을 각각 확인했습니다.

## Lambda 이미지 배포

![Lambda Container Image 배포](../assets/lambda-container-delivery-redacted.png)

```text
코드 Push → GitLab Runner 이미지 빌드 → ECR → 대상 환경 ECR → Lambda 이미지 변경
```

Lambda가 실행할 이미지를 확정한 뒤 대상 환경의 ECR로 전달하도록 구성했습니다. 빌드가 끝난 시점과 대상 환경에 적용된 시점을 이미지 태그와 실행 상태로 확인했습니다.

## 배포 실패를 확인한 순서

1. GitLab Workflow에 해당 Job이 실행됐는지, Runner에서 어느 단계가 실패했는지 확인했습니다.
2. 빌드한 태그가 ECR에 올라갔는지, 대상 환경에서 같은 이미지를 Pull할 수 있는지 확인했습니다.
3. Lambda 이미지 변경과 EKS Rollout 상태를 확인한 뒤 ALB, 애플리케이션 로그와 연결 서비스 상태를 확인했습니다.

빌드, 이미지 전달, 배포, 요청 처리까지 확인 위치를 정리했습니다. 이 기준으로 파이프라인 실패와 배포 이후의 애플리케이션 문제를 구분했습니다.
