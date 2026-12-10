# PowerCenter·DQ·EDC Lab Skill

> 제품별 실습 지식과 생성 절차를 Codex Skill로 정리하고, Oracle 기반 데이터 흐름·환경값·진행 상태를 연결한 실습 자료 생성 도구 구성.

## 요약

| 항목 | 내용 |
|---|---|
| 업무 맥락 | 동국시스템즈 Informatica 사용 가이드·Labs 제작 |
| 담당 | 실습 과정, 생성 스크립트, 환경 입력, 진행 상태와 검증 기준 설계 |
| 대상 | Informatica 10.5.3, PowerCenter·Data Quality·Enterprise Data Catalog |
| 기술 | Codex Skill, Python, Oracle SQL, PowerCenter XML, JSON, Markdown |
| 구성 | 제품별 15개 기본 실습, 세 제품 45개 과정과 핵심 연결 경로 구분 |

## 해결하려던 문제

제품별 가이드가 분리되어 있으면 앞 단계에서 만든 테이블과 결과를 다음 제품에서 어떻게 사용하는지 찾기 어렵습니다. 환경 입력과 데이터 계약을 공유하고, 현재 단계의 입력·산출물·확인 방법을 함께 제공하도록 구성했습니다.

## Skill 실행과 산출물

![Lab Skill 실습 준비와 제품 실행·검증 과정](../assets/diagrams/informatica-lab-skill-workflow.png)

파일 생성·검사와 실제 제품 적용을 별도 단계로 관리합니다. 생성기가 서버 서비스 생성이나 Repository 변경까지 자동 수행하는 구조는 아닙니다.

## 세 제품의 연결 경로

![Oracle 원천부터 PowerCenter·DQ 처리와 EDC 메타데이터 확인까지](../assets/diagrams/informatica-lab-data-lineage.png)

[draw.io 편집 원본](../assets/diagrams/portfolio-architecture.drawio)

실선은 실습 데이터 처리 흐름, 점선은 메타데이터 수집 경로입니다. EDC를 데이터 적재 엔진으로 설명하지 않습니다.

## 맡았던 일

- `powercenter-lab`, `dq-lab`, `edc-lab`을 제품별 직접 호출 Skill로 분리
- 공통 환경·데이터 계약을 같은 실습 작업 루트에서 재사용
- Oracle 준비 SQL, PowerCenter XML, 제품별 설정표와 한글 가이드 생성
- 메뉴·버튼·입력값·기대 결과·오류 확인 위치를 단계별로 안내
- 사용자 확인과 실제 결과가 있는 단계만 진행 상태에 기록
- 기존 산출물 재생성을 피하고 다음 미확인 단계에서 이어가는 흐름 구성
- 비밀번호·설치 파일·라이선스를 생성 패키지와 분리

## 산출물과 제품 검증의 구분

| 산출물 | 제공 범위 | 별도 확인 대상 |
|---|---|---|
| PowerCenter XML | 실습 매핑·세션·워크플로 후보 | 실제 Repository Import·실행·DB 결과 |
| DQ 가이드·SQL | 표준화·검사·매칭 과정과 대조 기준 | 라이선스·DIS 할당·실제 IDQ 변환 실행 |
| Developer native Export | 실제 제품 Export 기준본 보관·활용 절차 | 객체 호환성·Import·실행 성공 |
| EDC 리소스 JSON | 등록에 필요한 설정표 | 제품 Import 파일로 간주하지 않음 |
| 자산 설명 CSV | 실제 Export 구조를 보존한 보강 자료 생성 | 실제 자산 ID·속성 ID와 최종 반입 결과 |
| 진행 상태 | 확인 근거와 다음 단계 | 파일 생성만으로 제품 단계 완료 처리 금지 |

## 결과와 현재 경계

제품별 실습 지식·생성 절차·이어가기 기준을 재사용 가능한 Skill로 구성했습니다. 공통 데이터 경로를 유지하면서 PowerCenter 적재, DQ 품질 처리, EDC 메타데이터 확인을 연결했습니다.

45개 과정의 생성 가능 범위와 모든 과정의 실제 제품 실행 완료는 다른 상태입니다. 로컬 구조 검사, 제품 Import, 실행, DB 대조, EDC 계보 화면 확인을 각각의 검증 단계로 관리합니다.

## 관련 환경

[Informatica 로컬 테스트 환경](09_Informatica_Local_Test_Environment.md)을 설치·실행 기반으로 활용하고, Skill은 해당 환경에서 수행할 실습 자료와 절차를 준비하는 역할로 분리했습니다.
