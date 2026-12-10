# Container Boilerplate와 GitLab Workflow 기반 배포 자동화

> Docker Compose·Makefile·GitLab CI 템플릿을 조합해 서비스별 설정을 바꾸어 사용할 수 있는 원격 컨테이너 배포 절차 구성.

## 요약

| 항목 | 내용 |
|---|---|
| 업무 맥락 | 동국시스템즈 컨테이너 실행·배포 환경 표준화 |
| 담당 | Boilerplate, 공통 CI 템플릿, 원격 명령과 사용 가이드 구성 |
| 기술 | GitLab CI/CD, GitLab Runner, Docker Compose, Makefile, SSH, SCP, rsync, Registry |
| 현재 범위 | 소스 동기화 → 환경 파일 전달 → 원격 빌드 → 실행 Job 연결 |

## 해결하려던 문제

서비스마다 동기화·환경 파일 생성·빌드·기동 명령을 새로 작성하면 배포 방식이 달라집니다. Fork한 프로젝트에서 이미지·대상 서버·경로·포트·볼륨을 바꾸어 사용할 수 있도록 공통 실행 절차를 구성했습니다.

## Registry 방식의 실행 흐름

![GitLab Runner와 원격 서버의 Registry 배포 흐름](../assets/diagrams/gitlab-container-deployment.png)

[draw.io 편집 원본](../assets/diagrams/portfolio-architecture.drawio)

이미지 빌드는 GitLab Runner 내부가 아니라 SSH로 연결한 원격 서버에서 수행합니다. Registry 경로는 수동 시작 Job 이후 `needs`로 빌드·실행을 연결한 구성입니다.

## 파일별 책임

| 파일 | 역할 |
|---|---|
| `.gitlab-ci.yml` | 대상 서버·경로·이미지 변수, Job과 단계 의존성 |
| `.gitlab/ci/rsync.yml` | 소스 동기화 공통 템플릿 |
| `.gitlab/ci/container.yml` | 환경 파일 전달·Make 호출 공통 템플릿 |
| `Makefile` | 변수 검사, SSH·SCP·rsync와 원격 Compose 명령 |
| `Dockerfile` | 서비스 이미지 정의 |
| `docker-compose.yml` | 이미지·포트·볼륨·컨테이너 구성 |
| `.env.example` | 치환할 설정의 공유 템플릿 |

## 배포 방식과 현재 조건

| 구분 | Registry 방식 | Local 방식 |
|---|---|---|
| 빌드 위치 | 원격 배포 서버 | 원격 배포 서버 |
| 이미지 보관 | Registry에 push | 원격 서버에만 보관 |
| 실행 | `--pull always --no-build` | `--pull never --no-build`로 옵션 변경 필요 |
| 적용 방식 | Registry Job 경로 유지 | Local Job 경로 유지 |

현재 템플릿에는 두 경로가 함께 정의되어 있고 자동 선택 `rules`는 없습니다. 실제 사용 전 한 경로만 유지해야 하며, 두 경로를 함께 실행하면 동일 경로·환경 파일·컨테이너 이름의 충돌 가능성이 있습니다.

## 맡았던 일

- 서비스별 Fork와 변수 변경으로 사용할 수 있는 배포 기본 틀 구성
- 소스 전송 전 dry-run과 실제 동기화 Job 분리
- `.env.example`에서 지정 변수만 치환하고 환경 파일을 원격으로 전달
- 공통 CI 정의와 서비스별 Job 변수를 분리
- 환경 파일 → 빌드 → 실행 순서를 `needs`로 연결
- 필수 변수 누락 시 중단하도록 Make 검사 구성
- 수동 서비스 중지 Job과 Registry·Local 사용 조건 문서화

## 운영 조건과 검증 경계

| 조건 | 현재 동작·영향 |
|---|---|
| `.env` 소스 동기화 | rsync 제외 후 전용 Job에서 생성·전송 |
| 배포 실행 | `compose down` 후 `up`, 서비스 중단 구간 발생 가능 |
| Registry 시작 | 현재 수동 시작, 이후 Job 의존성으로 진행 |
| 배포 대상 브랜치 | 공통 템플릿에 제한 미설정, 서비스별 규칙 설정 필요 |
| 이미지 버전 | 기본 stable, 릴리스·커밋별 태그는 적용 시 선택 |
| 배포 성공 판단 | Job·실행 명령 구성과 실제 서비스 응답·복구 시험 결과 구분 |

템플릿 구현을 모든 서비스의 운영 배포·무중단·자동 롤백 검증 완료로 설명하지 않습니다. 서비스별 설정과 실제 배포 결과는 별도 확인 범위입니다.

## 기존 배포 경험과의 연결

[Terraform·Helm·GitLab 기반 배포 환경](02_IaC_and_Delivery.md)은 기존 AWS Lambda·EKS 배포 경험입니다. 본 사례는 SSH 접근 가능한 서버와 Compose 서비스를 대상으로 한 후속 템플릿이며, 실행 위치·배포 방식·검증 범위를 나누어 정리했습니다.
