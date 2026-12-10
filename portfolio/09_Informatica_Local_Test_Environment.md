# Informatica PowerCenter·IDMC Secure Agent 로컬 테스트 환경

> Docker 기반 설치 준비 환경과 단계별 스크립트를 구성해 PowerCenter 및 Secure Agent의 로컬 설치·연결·상태 확인 절차 정리.

## 요약

| 항목 | 내용 |
|---|---|
| 업무 맥락 | 동국시스템즈 데이터 솔루션 테스트 환경 구축 |
| 담당 | Docker 실행 환경, OS·계정·라이브러리 준비, 설치·연결·상태 확인 가이드 |
| 기술 | Docker Compose, Oracle Linux, systemd, Oracle DB·Client, PowerCenter, IDMC Secure Agent, Shell Script |
| 사용 목적 | 설치 절차 확인, 제품 설정 실습, 기술 검증 |

## 해결하려던 문제

Informatica 제품은 OS 패키지와 실행 계정뿐 아니라 Repository DB, Oracle Client, 서비스와 네트워크 설정을 함께 준비해야 합니다. 설치 단계와 실행 계정을 나누고, 필요한 조건과 확인 방법을 같은 프로젝트에서 찾도록 정리했습니다.

## 환경 구성

![PowerCenter·Oracle DB와 IDMC Secure Agent의 로컬 Docker 환경](../assets/diagrams/informatica-docker-environment.png)

[draw.io 편집 원본](../assets/diagrams/portfolio-architecture.drawio)

Oracle DB와 PowerCenter는 별도 Compose 프로젝트이며, Secure Agent도 독립된 프로젝트로 관리합니다. 그림의 Oracle DB 연결은 PowerCenter 환경의 연결이며, Secure Agent의 원본 DB 연결 시험을 의미하지 않습니다.

## PowerCenter에서 맡았던 일

- Oracle DB와 서버 컨테이너를 분리하고 Domain·Repository용 스키마 준비 절차 정리
- Oracle Linux 기반 패키지·사용자·디렉터리·systemd 환경 구성
- root 준비 → infa 계정 Oracle Client 설치 → 필요한 root 후처리 → 제품 설치 순서 정리
- PowerCenter·DQ 서비스 선택과 실제 환경 설정값의 역할 설명
- 연결·기동·로그 확인 절차 및 설치된 컨테이너의 재사용 방법 문서화

## Secure Agent에서 맡았던 일

- 준비·사전 점검·설치를 단계별 스크립트로 분리
- 디렉터리 권한·디스크·설치 파일·POD HTTPS 도달 여부 확인
- infa 계정의 로그인 환경과 설치 경로 구성
- 설치 파일과 등록 토큰을 이미지에 포함하지 않도록 분리
- 설치 후 서비스 시작·종료와 등록 상태 확인 절차 정리

## 상태 확인과 검증 경계

| 구분 | 확인한 범위 |
|---|---|
| 설치 준비 | 계정·환경 등록과 사전 점검 스크립트, 입력 오류 차단 검증 기록 |
| Secure Agent 기동 | 후속 설치 작업에서 `getstatus` → `READY` 확인 기록 |
| IDMC 등록 | 같은 작업에서 `isConfigured` → `true` 확인 기록 |
| 하위 서비스·데이터 처리 | 기동·등록과 별개인 서비스별 정상 상태 및 실제 연결·작업 실행 검증 |
| PowerCenter | 로컬 설치 환경과 설치·서비스 구성 절차 구축. 모든 패치·업그레이드 조합의 검증 완료를 의미하지 않음 |

사전 준비 단계의 검증 문서와 후속 실제 설치·등록 기록을 구분했습니다. `READY`와 등록 성공만으로 커넥터 연결이나 데이터 처리 성공을 주장하지 않습니다.

## 데이터 보존과 적용 범위

| 발생 조건 | 영향 | 조치 |
|---|---|---|
| 설치된 컨테이너 정지·시작 | 컨테이너 내부 설치 내용 유지 | 기존 컨테이너 재사용 |
| 별도 마운트 없는 제품 컨테이너 삭제·재생성 | 설치본·설정·등록 정보 유실 가능 | 필요한 경로 백업, 재설치·재등록 범위 확인 |
| Oracle DB 컨테이너 재생성 | DB 명명 볼륨 보존 여부에 따라 영향 결정 | DB 볼륨과 제품 설치 경로를 구분해 확인 |

현재 Secure Agent 설치 경로에는 named volume이 없고, PowerCenter 제품 설치 경로도 컨테이너 내부에 있습니다. Docker 구성의 재현성과 설치 완료 상태의 영속성을 구분해 설명했습니다.

본 사례는 로컬 기술 검증 환경입니다. 제품별 지원 조합과 운영 환경 적용 가능성은 별도 확인 대상입니다.
