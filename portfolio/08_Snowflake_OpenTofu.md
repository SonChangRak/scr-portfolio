# Snowflake OpenTofu 기반 IaC와 GitLab state 관리

> Snowflake 인프라를 재사용 가능한 모듈로 정의하고, 실행 설정·인증·GitLab HTTP backend를 분리한 작업 환경 구성.

## 요약

| 항목 | 내용 |
|---|---|
| 업무 맥락 | 동국시스템즈에서 진행한 데이터 플랫폼 인프라 구성·기술 검증 |
| 담당 | 모듈 구성, 환경별 입력 구조, Docker 실행 환경, GitLab state 연결 |
| 기술 | Snowflake, OpenTofu, Terraform HCL, GitLab HTTP backend, Docker Compose, direnv |
| 현재 범위 | 모듈·example 구성, 인증·초기화·구문 검증과 기존 state 기준 변경 계획 확인 |

## 해결하려던 문제

Snowflake 자원마다 설정을 새로 작성하면 이름·태그·환경 입력 방식이 달라지고, 실행하는 셸에 따라 인증과 provider 설정이 누락될 수 있습니다. 공통 모듈과 실행 저장소를 나누고, 공통값·리전값·자원별 설정을 정해진 위치에서 확인하도록 구성했습니다.

## 구성과 처리 흐름

![OpenTofu 변경 계획과 GitLab state 관리 구성](../assets/diagrams/snowflake-opentofu-architecture.png)

[draw.io 편집 원본](../assets/diagrams/portfolio-architecture.drawio)

OpenTofu가 GitLab에서 state를 읽고 Snowflake provider를 통해 변경 계획을 확인하는 흐름입니다.

## 설계한 관리 경계

| 대상 | 관리 방식 | 목적 |
|---|---|---|
| 모듈 | 기능군별·버전별 디렉터리, `main.tf`·`variables.tf`·`outputs.tf`·`versions.tf` | 호출부와 자원 구현 분리 |
| 호출 예시 | 모듈별 `example.tofu` | 필요한 입력·호출 형식 확인 |
| 공통값 | `globals.tfvars` | 조직·프로젝트 공통 메타데이터 |
| 환경값 | 리전별 `locals.tfvars` | 클라우드·리전 설정 |
| 자원별 입력 | 실행 폴더의 `main.tofu` | state 이름·모듈 호출·자원 설정 |
| 인증 | Git 제외 환경 파일과 환경 변수 | 설정 공유와 실제 자격정보 분리 |
| state | GitLab HTTP backend | 실행 폴더별 상태 식별·공유 |
| 실행 도구 | Docker Compose와 provider 캐시 | 도구 버전·실행 환경 일관성 |

## 맡았던 일

- Snowflake provider 기준 인프라 기능군 47개와 공통 모듈 3개 구성
- 이름·표준 메타데이터·태그 처리를 위한 공통 모듈 구성
- 50개 `example.tofu`를 OpenTofu 직접 호출 형식으로 정리
- 공통 환경과 리전 환경을 상속하고, 자원별 설정을 호출부에 유지
- GitLab state 주소·인증과 공용 모듈 다운로드 설정 연결
- OpenTofu·Snowflake CLI·direnv를 사용하는 Docker 작업 환경 구성
- 인증·state·plan·캐시와 공유 설정의 Git 제외 기준 정리

## 확인한 문제와 조치

`HTTP remote state endpoint requires auth` 오류를 조사하면서 backend 주소뿐 아니라 현재 셸에 적용된 인증 환경을 확인했습니다. 루트 환경을 명시적으로 적용한 뒤 초기화와 구문 검증이 성공한 기록을 남겼습니다.

Snowflake CLI와 provider의 계정 변수 사용 방식도 나누어 확인하고, CLI 전용 연결 변수와 provider 설정을 구분했습니다.

## 검증 결과와 경계

| 구분 | 확인한 범위 |
|---|---|
| 모듈 호출 예시 | 50개 example의 구문·포맷 검증 |
| 연결·구문 | Snowflake CLI 연결 시험과 `tofu validate` 성공 기록 |
| 변경 계획 | 기존 state 기준 `-refresh=false -lock=false` plan 성공, Warehouse 설명 변경 1건 표시 |
| 실제 적용 | 위 검증에서 실제 자원 새로고침·Warehouse apply 미수행 |
| 협업 제어 | backend 잠금 설정 구성과 동시 실행 충돌 시험의 완료 여부 구분 필요 |

검증 결과는 기존 작업 기록 기준입니다. 구문 검증 성공을 모든 모듈의 실제 자원 생성 성공으로 설명하지 않습니다.

## 다음 확장

기존 모듈과 example을 근거로 `main.tofu`를 생성하는 Skill 구상. 현재 미구현이며, [향후 확장 계획](12_Roadmap.md)에 분리했습니다.
