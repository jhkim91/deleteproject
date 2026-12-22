# erp-execute 스킬 생성 요청서

> 이 문서는 기존 스킬과 회사 프로젝트에 접근 가능한 개발 Agent에게 전달하는 실행 요청서이다. 실제 프로젝트와 설치 환경을 먼저 조사하고, 아래 요구사항을 충족하는 독립적인 스킬을 설계·생성·검증한다.

## 1. 목적

현재 사용 중인 `figma-design`, `asis-design`, `tobe-match`, `poteto-mode`를 분석하고 유용한 로직과 엔지니어링 원칙을 통합하여 차세대 ERP 프로젝트 전용 `erp-execute` 스킬을 생성한다.

- 사용자에게는 `/erp-execute`라는 단일 진입점을 제공한다.
- 내부적으로 플레이북과 Subagent를 활용하여 분석 → 비교 → 사용자 질의 → 설계 → 계획 → 구현 → 독립 검증 → 재실행을 수행한다.
- 기존 스킬을 별도 설치하지 않아도 실행 가능하도록 외부 스킬 의존성을 제거한다.
- 기존 스킬 파일은 수정·삭제하지 않는다. 원본 라이선스 및 출처 표기 요구사항을 확인한다.
- 분석·구현·검증의 입출력 규격과 작업 재개 절차를 표준화한다.

## 2. 프로젝트 환경 및 전제

- 여러 AS-IS 시스템(약 3~5개)을 하나의 TO-BE로 통합하는 차세대 프로젝트이다.
- TO-BE F/E, B/E 소스는 작업폴더에 존재한다. AS-IS 프로젝트는 C:, D: 등 서로 다른 경로에 위치하며 작업폴더의 `asis/` 하위에 디렉터리 정션(Junction)으로 연결되어 있다.
- 각 AS-IS 프로젝트에는 기존 메뉴 구조(menu tree)를 정리한 문서가 있다.
- TO-BE의 `docs/`에는 F/E, B/E 및 공통 개발 규칙과 설계ID별 문서가 존재한다.
- AS-IS와 TO-BE의 화면, 업무 정책, DB 구조는 다를 수 있다. TO-BE 신규 기능 및 기존 기능 변경·통합·제거가 가능하다.
- AS-IS와 TO-BE의 각 DB에 접근하는 DB MCP가 설정되어 있다. 실제 연결 정보와 사용 가능 권한은 실행 환경에서 확인한다.
- Prisma Browser 환경으로 Figma MCP 접근이 불가능하다. 허용된 브라우저 접근, 화면 이미지, 레이어 복사, CSS 정보만 사용하고 회사 보안 정책을 우회하지 않는다.
- 기존 프로젝트의 아키텍처, 공통 모듈, UI 컴포넌트, API 패턴 및 개발 규칙을 우선 적용한다.

## 3. 스킬 생성 전 조사

현재 설치된 `figma-design`, `asis-design`, `tobe-match`, `poteto-mode`의 SKILL.md, 플레이북, 참조 문서, 직접·간접 의존 스킬을 조사한다. 기존 문서 구조, 메뉴 트리, F/E·B/E 경로, AGENTS.md/CLAUDE.md, DB MCP 및 Subagent 지원 환경도 확인한다.

유지할 기능: 기존 소스 및 패턴 분석, Figma 퍼블리싱 분석, 메뉴 기반 AS-IS 추적, 업무 로직 비교, 계획, 구현, 검증, 실패 후 재실행, 작업 이력 및 컨텍스트 복구.

불필요한 외부 모델·스킬 의존성은 제거하고 필요한 규칙은 내부 플레이북에 통합한다. 파일 생성 전 유지할 로직, 제거할 의존성, 문서 구조, 실행 흐름, DB 안전 규칙, Subagent 구성, 검증 및 재개 방식에 관한 계획을 제시하고 중요한 설계 결정을 사용자에게 확인한다.

## 4. 실행 인터페이스

```text
/erp-execute [설계ID]
/erp-execute [설계ID] resume
/erp-execute [설계ID] update
/erp-execute [설계ID] verify
/erp-execute [설계ID] pending
/erp-execute [설계ID] status
```

- 기본: 신규 작업 또는 기존 진행 상태에 따른 실행
- resume: 중단된 단계부터 재개
- update: 변경된 요구사항의 영향 범위를 분석하여 반영
- verify: 기존 구현 독립 검증 (수정은 구현 단계로 반환)
- pending: 미확정 항목 재질의
- status: 진행 상태 및 미완료 항목 조회

설계ID가 없으면 질문한다. 동일 설계ID 문서 및 작업 이력이 존재하면 먼저 읽고 이미 확정한 입력을 반복 질문하지 않는다. CLI별 실제 명령 및 Subagent 등록 방식에 맞게 구성한다.

## 5. 전체 실행 흐름

```mermaid
flowchart TD
    A[설계ID 및 기존 작업 확인] --> B[TO-BE 메뉴 경로 입력]
    B --> C[AS-IS 시스템 및 메뉴 입력: 없으면 생략]
    C --> D[Figma URL 또는 이미지 입력]
    D --> E[TO-BE Figma 분석 Subagent]
    D --> F[AS-IS 프로젝트별 분석 Subagent + 각 DB MCP]
    E --> G[분석문서 및 기능 목록 수집]
    F --> G
    G --> H[TO-BE 메인 테이블 질의]
    H --> I[TO-BE DB MCP 분석 및 테이블 매핑]
    I --> J[메인 Agent 기능 비교 및 충돌 탐지]
    J --> K[사용자 질의 및 보류 항목 기록]
    K --> L[TO-BE 통합 설계 및 검증 기준 확정]
    L --> M[PLAN]
    M --> N[AS-IS 실제 소스 상세 재분석]
    N --> O{추가 업무 정책 확인 필요?}
    O -->|Yes| K
    O -->|No| P[IMPLEMENT F/E 및 B/E]
    P --> Q[독립 VERIFY]
    Q --> R{검증 결과}
    R -->|FAIL 또는 해결 가능한 UNVERIFIED| M
    R -->|설계 문제| K
    R -->|해결 불가능한 장애| S[BLOCKED 기록]
    R -->|모든 필수 조건 PASS| T[완료 및 문서 갱신]
```

AS-IS 없는 신규 화면은 AS-IS 분석 및 해당 매핑 단계를 생략한다. TO-BE DB가 필요 없는 화면도 근거를 기록하고 해당 단계를 생략한다. 단순 수정에서는 필요한 플레이북만 실행한다.

## 6. 사용자 입력 수집

1. **설계ID**: 기존 문서·상태·작업 이력 확인, 신규/재개 판단.
2. **TO-BE 메뉴 경로**: F/E·B/E 구현 디렉터리, 메뉴 및 라우팅 구조, 유사 화면, 공통 컴포넌트를 실제 코드에서 확인한다. 메뉴명만으로 폴더 위치를 추정하지 않는다.
3. **AS-IS 시스템 및 메뉴 경로**: 복수 입력 지원. 예: `system-a: 시스템관리 > 사용자관리`. 없음 또는 빈 입력(Enter)이면 생략. 각 프로젝트의 menu tree로 소스 진입점을 찾는다.
4. **Figma URL 또는 이미지**: 필요시 레이어, CSS 복사 데이터, 화면 설명, 추가 요구사항 요청. URL 접근 불가 시 허용된 이미지·텍스트를 사용한다.
5. **TO-BE 메인 테이블**: TO-BE 및 AS-IS 초기 분석 이후 질문한다. 연관 테이블은 소스와 DB MCP에서 찾아 제시하고, 업무적으로 의미가 불확실한 관계만 추가 확인한다.
6. **업무 정책 질의**: 분석 및 매핑 결과에서 상충·누락·변경·미확정 항목을 선별하여 질문한다. 모든 질의에 미확정/추후 처리 선택지를 제공한다.
7. **구현**: 확정된 범위에 대해 계획 → 구현 → 검증 루프를 수행한다.

## 7. Subagent 운영 및 결과 전달

TO-BE Figma 분석과 AS-IS 소스 분석을 병렬 위임한다. AS-IS는 시스템별 Subagent를 실행하여 서로 다른 로직과 DB 정보가 혼용되지 않게 한다.

역할:
- Main Agent: 상태 관리, 분석 결과 통합, 사용자 질의, 최종 설계, 계획, 실행 제어
- figma-analyst: 화면 및 퍼블리싱 분석
- asis-analyst: AS-IS별 기능·소스 탐색 가이드·DB 분석
- db-analyst: TO-BE DB 분석 및 데이터 매핑
- frontend-developer / backend-developer: 구현 (필요 시 분리)
- verifier: 독립 검증, 실패 및 증거 반환 (코드 수정 금지)

Subagent는 자연어 요약만 반환하지 않는다. 표준화된 분석문서와 구조화된 기능 목록을 저장한 후 상태, 문서 경로, 기능ID 목록, 업무 규칙 및 테이블 수, 미확정·추가 분석 필요 항목을 반환한다.

```yaml
status: COMPLETE
system: ASIS-A
design_id: ERP-001
documents:
  - asis/system-a/docs/design/ERP-001/analysis.md
  - asis/system-a/docs/design/ERP-001/source-map.md
  - asis/system-a/docs/design/ERP-001/features.yaml
  - asis/system-a/docs/design/ERP-001/database.md
  - asis/system-a/docs/design/ERP-001/queries.sql
summary:
  features: 24
  tables: 8
  unknown_items: 3
```

위 수치와 경로는 형식 예시이다. Main Agent는 실제 파일 존재 여부와 필수 데이터의 완전성을 검사하고, 모든 기능 목록을 비교한다. 필요한 항목의 상세 문서·원본 소스·DB를 직접 확인하거나 추가 분석을 위임한다. Subagent 실패/누락 시 완료로 간주하지 않는다. Subagent 미지원 또는 MCP/브라우저 접근 제한 시 Main Agent가 허용된 도구로 순차 실행한다.

## 8. TO-BE Figma 분석

저장 위치: `docs/design/[설계ID]/`

### 화면 및 기능

화면 영역, 레이아웃, 검색 조건, 버튼, Grid, 팝업, 탭, 입력 폼, 화면 이동, 컴포넌트 계층, 확인 가능한 이벤트·상태·기본값·입출력·신규 요구사항을 분석한다. 각 기능에 고유하고 안정적인 기능ID를 부여하고 원본 근거를 기록한다.

### 퍼블리싱

- Width/Height, Min/Max, Padding/Margin/Gap
- Grid 컬럼별 Width, Header/Row Height, 정렬
- Font Size/Weight/Color, Background/Border/Radius
- Auto Layout, Fixed/Fill/Hug, 스크롤·반응형 처리
- 공통 UI 컴포넌트 사용 여부

실제 CSS/레이어에서 확인한 값, 이미지 추정값, 미확인 값을 구분한다. 이미지에 표시되지 않은 업무 로직을 추측하지 않는다. Figma 자료 접근이 불가하거나 정확한 값을 확인할 수 없으면 UNKNOWN으로 기록한다.

## 9. AS-IS 초기 분석 및 소스 탐색 가이드

저장 위치: `asis/[프로젝트명]/docs/design/[설계ID]/`

AS-IS 분석문서는 완전한 역설계 문서가 아니라 실제 소스를 탐색하는 Reference Map이다. 초기 분석은 넓게 수행하고 실제 구현 단계에서 필요한 기능을 깊게 분석한다.

초기 분석 범위: 메뉴 및 URL, 화면 진입점, 검색 조건, CRUD, 버튼 이벤트, 화면 이동, 주요 업무 정책·권한·조회 범위·유효성 검사·상태 변경·예외, API, Controller, Service, Mapper, SQL, 공통 함수, 관련 테이블, 외부 연동.

`source-map.md`에는 기능ID별 다음 사항을 기록한다.
- 주요 업무 규칙 및 분석 근거
- F/E·B/E 상대경로, 클래스·메서드명, API 경로, Mapper 경로, SQL ID
- 관련 공통 함수와 관련 테이블
- 구현 시 반드시 재확인해야 하는 내부 로직
- 분석 범위, 미확인 항목 및 분석 상태 (CONFIRMED/PARTIAL/UNKNOWN 등)
- Git commit 및 작업 트리 변경 여부

AS-IS 소스코드는 수정·삭제하지 않는다. AS-IS 프로젝트에서는 허용된 `docs/design/` 하위 문서만 작성·갱신한다. Junction은 원본 경로에 즉시 반영되므로 실제 경로와 쓰기 범위를 검증한다. TO-BE에는 AS-IS 문서의 참조 경로만 저장하고 같은 문서를 중복 관리하지 않는다.

## 10. DB MCP 기반 데이터베이스 분석

### 10.1 연결 식별

사용 가능한 DB MCP 목록을 확인하고 각 AS-IS 프로젝트 및 TO-BE와 연결의 대응 관계를 확정한다. MCP 식별자, DB 종류, 환경, 데이터베이스명, 스키마를 확인한다. 연결 대상을 확정할 수 없으면 사용자에게 질문하고 조회를 보류한다. 서로 다른 시스템의 DB 정보를 혼용하지 않는다.

### 10.2 AS-IS DB 분석

AS-IS 분석 Subagent는 SQL/Mapper/Entity/Repository에서 관련 테이블을 식별하고 해당 시스템의 DB MCP를 통해 실제 정보를 확인한다.

- 테이블 및 컬럼명, 설명, 타입, PK/FK, Nullable, Default, Index, Unique
- 사용 컬럼, 테이블별 목적, 조회/변경 대상 구분
- JOIN 조건, 공통 코드 관계, 관련 기능ID와 SQL ID
- 명시적 FK와 소스에서 발견한 논리적 JOIN 관계 구분
- 소스에서 확인한 테이블과 실제 DB 정보 대조

테이블 또는 컬럼이 없거나 확인할 수 없으면 불일치/미확인 상태로 기록한다. 결과는 각 AS-IS 프로젝트의 `database.md`, `queries.sql`에 저장한다.

### 10.3 TO-BE DB 분석

사용자에게 메인 테이블을 입력받아 TO-BE DB MCP에서 검증한다. 관련 테이블, PK/FK, JOIN, 공통 코드, 조직·사용자·권한·첨부·이력 테이블, 신규/필수 컬럼, 기존 Mapper 및 Entity 사용 사례를 필요한 범위에서 분석한다.

실제 DB와 TO-BE 소스를 대조하고 존재하지 않는 테이블이나 컬럼을 임의로 생성하거나 존재한다고 가정하지 않는다.

### 10.4 AS-IS ↔ TO-BE 데이터 매핑

`table-mapping.md`에 다음 사항을 기록한다.
- 테이블 및 컬럼 대응 관계, 관련 기능ID
- 타입·코드값·상태값·PK·JOIN 변경
- 테이블 분리/통합, 신규/제거 컬럼
- 데이터 변환 및 업무 의미 변경
- 실제 소스 및 DB 확인 근거, 확정/미확정 상태

유사한 컬럼명만으로 같은 업무 의미라고 판단하지 않는다. 확정할 수 없는 업무 매핑은 사용자 질의 대상으로 분류한다.

### 10.5 DB 문서 및 직접 조회용 SQL

각 시스템의 `database.md`에 다음 내용을 기록한다.

| 항목 | 기록 내용 |
|---|---|
| 연결 | 시스템ID, DB MCP 식별자, DB 종류, 환경, DB명/스키마 |
| 테이블 | 실제 테이블명, 사용 목적, 메인/연관 구분 |
| 컬럼 | 기능에 사용되는 컬럼명, 타입, 의미, 제약조건 |
| 관계 | PK/FK, 논리적 JOIN 조건, 공통 코드 |
| 사용 근거 | 기능ID, 소스 상대경로, SQL ID, SELECT/INSERT/UPDATE/DELETE 사용 여부 |
| 확인 | 소스 확인 여부, MCP 확인 여부, 확인 일시, 불일치/미확인 사항 |
| 조회 | 사용자가 직접 실행할 수 있는 조회 SQL 참조 |

`queries.sql`에는 DB 방언에 맞는 읽기 전용 조회 SQL을 기록한다. 각 쿼리에 시스템, DB/스키마, 기능ID, 목적, 파라미터, 예상 결과, 실행 검증 여부를 주석으로 작성한다. 실제 조회되지 않은 SQL은 UNVERIFIED로 표시한다. 기존 SQL의 중요한 JOIN 및 WHERE 조건을 확인하여 사용자가 데이터 비교 및 장애 분석에 활용할 수 있도록 한다.

예시 (가상 MariaDB 스키마이며 실제 환경에서 확인하여 대체):

```sql
-- System: TO-BE | DB MCP: tobe-db | Database: ERP_DEV
-- Design: ERP-001 | Feature: F-001
-- Purpose: 사용자 및 소속 부서 조회
-- Parameter: 조회할 사용자ID (예시 문자열 교체)
-- Expected: 해당 사용자와 소속 부서 정보
-- Execution status: UNVERIFIED
SELECT U.USER_ID, U.DEPT_ID, D.DEPT_NM, U.STATUS_CD
FROM ERP_DEV.TB_USER U
LEFT JOIN ERP_DEV.TB_DEPT D ON U.DEPT_ID = D.DEPT_ID
WHERE U.USER_ID = '조회할 사용자ID'
LIMIT 100;
```

### 10.6 DB 안전 규칙

- 분석 및 검증용 DB MCP는 읽기 전용 계정 사용을 원칙으로 한다. 실제 권한이 확보되지 않으면 해당 작업을 보류한다.
- SELECT 및 메타데이터 조회만 수행한다. SELECT 형태라도 부수 효과가 있는 함수·프로시저, 잠금 또는 파일 출력 등은 금지한다.
- INSERT/UPDATE/DELETE/MERGE, CREATE/ALTER/DROP/TRUNCATE 등 DB 변경 명령 실행 금지.
- 필요한 컬럼과 최소 행만 조회하고 대용량 무제한 조회 금지.
- 개인정보, 비밀번호, 토큰, 접속 문자열, 실제 민감 데이터는 문서에 남기지 않는다.
- DB 접근 불가 시 스키마를 추측하지 않고 BLOCKED 또는 UNKNOWN으로 기록한다.
- DB 구조 변경이 필요하면 변경 계획 및 SQL 초안만 작성하고 별도 승인을 요청한다. 실제 변경 및 쓰기 테스트는 명시적으로 승인된 격리 테스트 환경에서만 별도 수행한다.

## 11. 공통 분석 데이터 규격

TO-BE와 AS-IS가 같은 기능 비교 규격을 사용하도록 한다. 기능명만 비교하지 않고 내부 업무 규칙 및 속성 단위로 비교한다. 출처별 기능ID를 안정적으로 유지하고 매핑에는 양쪽 ID를 연결한다.

```yaml
feature_id: UI-001
feature_name: 부서 검색
type: search_condition
ui:
  width: 240px
  multiple: true
  default: 전체
behavior:
  include_children: UNKNOWN
  permission_scope: UNKNOWN
  search_trigger: UNKNOWN
source:
  type: figma
  layer: 검색영역/부서
```

위 값은 규격 예시이다. AS-IS도 동일한 비교 필드를 사용하되 실제 소스 경로, 메서드, SQL ID, DB 근거, 분석 상태를 추가한다. UNKNOWN(미확인), ABSENT(없음이 확인됨), PENDING(결정 보류), NOT_APPLICABLE(해당 없음)을 명확히 구분한다.

JSON Schema 등 실제 검증 가능한 규격을 제공하고, 필수 필드 누락과 중복 ID, 끊어진 참조, 잘못된 상태 값을 검출하도록 한다. Markdown과 구조화 데이터의 동일 정보는 하나를 기준 원본으로 정하여 불일치를 방지한다.

## 12. 통합 비교 및 사용자 의사결정

Main Agent는 Figma 분석, 각 AS-IS 기능 목록·소스 가이드·DB 분석, TO-BE DB 정보, 프로젝트 규칙을 확인하여 통합 비교한다.

| 분류 | 의미 |
|---|---|
| KEEP | 기존 기능 유지 |
| NEW | TO-BE 신규 기능 |
| MODIFY | 기존 기능 변경 |
| MERGE | 복수 AS-IS 기능 통합 |
| REMOVE | 기존 기능 제거 확정 |
| UNKNOWN | 근거 부족 / 확인 불가 |
| PENDING | 사용자 결정 보류 |

Figma에서 보이지 않는다는 이유로 AS-IS 기능을 REMOVE 처리하지 않는다. TO-BE에만 있는 신규 기능을 정상 요구사항으로 처리한다. 모든 출처의 기능이 매핑에 포함되었는지 확인하고 누락되거나 비교 근거가 부족한 항목을 추가 분석한다.

질의 대상: AS-IS에만 있는 기능, 업무 정책 충돌, 복수 AS-IS 간 차이, 기존 항목의 용도 변경, 권한/조회 범위, 유효성 검사, 상태값/공통 코드, 테이블/컬럼 의미 변경, 신규 기능의 불명확한 업무 정책.

질의에는 질의ID, 관련 기능ID, AS-IS 동작, TO-BE 확인 내용, 차이점, 소스·DB 근거, 선택지, 추천 및 근거, 영향 범위를 포함한다. 각 질문에 미확정/추후 처리 선택지를 제공한다.

- 사용자 질의 및 확정 답변은 TO-BE `decisions.md`에만 기록한다.
- 미선택 항목은 `pending.md`에 기록한다. AS-IS 분석문서에 TO-BE 정책을 혼합하지 않는다.
- 다른 기능에 영향이 없는 보류 항목은 제외하고 확정된 범위의 구현을 진행할 수 있다.
- 핵심 테이블, 권한, 데이터 정합성 등 의존성이 있는 미확정 항목은 관련 작업만 BLOCKED 처리한다.
- 이미 답변한 내용은 반복 질문하지 않는다.

## 13. 최종 TO-BE 통합 설계

`tobe.md`에는 화면·퍼블리싱, 기능별 요구사항, 업무 정책, F/E·B/E 구현 위치, API 계약, Request/Response DTO, 데이터 타입, 테이블/컬럼 매핑, 조회/저장, 권한, 유효성 검사, 예외 처리, 공통 기능 재사용, 신규/변경/제외/보류 기능 및 기능별 검증 조건을 기록한다.

최종 TO-BE 설계와 사용자 확정 결정이 구현·검증의 기준이다. AS-IS는 기존 동작의 근거이며 무조건 복제할 대상이 아니다. KEEP은 AS-IS의 유지할 업무 동작, NEW/MODIFY/MERGE는 확정된 TO-BE 요구사항을 기준으로 검증한다.

구현 결과에 맞추어 확정된 요구사항이나 검증 기준을 임의 변경하지 않는다. 설계 변경이 필요하면 사유·영향을 기록하고 업무 정책 변경은 사용자 확인 후 반영한다.

## 14. PLAN 및 구현 중 AS-IS 상세 재분석

poteto-mode의 유용한 계획·엔지니어링 원칙을 적용한다. 기존 프로젝트 구조·유사 구현·공통 모듈 조사, 영향 범위와 변경 파일 식별, 기능별 작업 분리, 의존성 확인, API/DB 계약 확정, 구현 순서 및 완료 조건·검증 방법 정의를 수행하고 `phases/`에 기록한다.

AS-IS 기반 기능은 구현 전에 반드시 source-map을 참조하여 실제 소스를 다시 추적한다.

```text
화면 → 이벤트 → API → Controller → Service → 공통 함수 → Mapper → SQL → DB
```

조건 분기, 권한, 유효성 검사, 공통 함수 내부, 숨겨진 업무 규칙, 트랜잭션, 데이터 변환, SQL 필터/JOIN, 예외, 상태 변경 및 부수 효과를 필요한 범위까지 확인한다. DB MCP도 필요시 재사용한다.

분석문서에 없는 로직을 없다고 판단하지 않는다. 추가 발견 시 다음과 같이 분기한다.
- 확정된 정책 범위의 기술 세부사항: 기존 프로젝트 규칙에 따라 반영.
- 신규 업무 정책 또는 설계 충돌: Main Agent에 반환하고 사용자 질의 및 설계 단계로 복귀.
- 미확정: pending.md 기록 후 관련 작업만 보류.

추가 확인된 AS-IS 사실은 해당 AS-IS 분석문서에 보완하고 TO-BE 결정은 TO-BE 문서에 기록한다. 검증 조건에도 승인된 변경을 반영한 후 재계획한다.

## 15. IMPLEMENT

- 필요에 따라 F/E 및 B/E Subagent를 분리한다. 병렬 실행 전 API URL, DTO, 데이터 타입, 오류 계약을 확정한다.
- 각 Subagent의 수정 가능 경로를 지정하고 동일 파일 동시 수정 및 문서 충돌을 방지한다.
- 공통 컴포넌트와 기존 개발 패턴을 우선 사용하고 확인된 Figma 퍼블리싱 속성을 적용한다.
- 요청 범위 외 수정 및 기존 사용자 변경사항 덮어쓰기를 금지한다.
- 실제 구현 정보는 implementation.md와 phases에 기록한다. 원본 설계와 검증 기준은 임의 수정하지 않는다.

## 16. VERIFY: 독립 검증

Verifier는 구현 Agent의 성공 보고에 의존하지 않고 확정된 TO-BE 설계, 완료 조건, 실제 소스, Figma 근거, 유지하기로 확정한 AS-IS 실제 소스, DB 문서 및 필요한 MCP 조회, 실제 테스트 결과를 직접 확인한다.

검증 범위:
- 화면 일치, Grid 컬럼 Width/정렬, Padding/Gap/Font/Color 등 퍼블리싱
- 신규·유지·변경·통합 기능, 제외 기능 미제공, 정상/예외 동작
- 권한, 유효성 검사, 상태 변경, 기존 업무 규칙 누락
- API 계약, DTO/타입, SQL·테이블·컬럼·JOIN 매핑, DB 정합성
- 공통 개발 규칙, 빌드, 타입 검사, 단위/통합/화면/회귀 테스트

각 검증에 기능ID·조건ID, 기대 결과, 실제 결과, 테스트 명령/조회/파일 등 증거, 상태를 기록한다. Verifier는 소스나 검증 기준을 직접 수정하지 않는다. 사용 가능한 테스트 환경과 권한 범위에서만 실행한다.

## 17. 실행 루프 및 완료 조건

`PLAN → IMPLEMENT → VERIFY → RECONCILE → 필요한 경우 재실행`

| 상태 | 의미 |
|---|---|
| PASS | 실제 검증 성공 |
| FAIL | 실제 검증 실패 |
| UNVERIFIED | 아직 검증하지 않음 |
| BLOCKED | 환경·권한·설계 미확정 등으로 검증 불가 |
| NOT_APPLICABLE | 근거를 기록한 비대상 항목 |

필수 검증 항목이 FAIL 또는 해결 가능한 UNVERIFIED이면 원인 분석, 재계획, 구현 수정, 재검증을 반복한다. 업무 정책 문제라면 사용자 질의 단계로 돌아간다. 동일 실패가 반복되며 진전이 없다면 접근 방식을 재검토하고 해결 불가능한 장애는 BLOCKED로 기록한다. 무한 반복하지 않는다.

실제 검증 증거 없이 PASS/COMPLETE 선언 금지. 모든 필수 요구사항이 충족된 경우에만 전체 완료 처리한다. 보류 또는 BLOCKED 항목이 있으면 확정 범위 완료와 전체 완료를 구분하고 미해결 항목을 보고한다.

## 18. 문서 저장 구조

```text
workspace/
├── frontend/                       # 실제 F/E 경로 확인
├── backend/                        # 실제 B/E 경로 확인
├── docs/
│   └── design/[설계ID]/
│       ├── index.md                # 상태 및 참조 문서 진입점
│       ├── figma.md                # TO-BE 화면·퍼블 원본 분석
│       ├── features.yaml           # TO-BE 기능 목록
│       ├── database.md             # TO-BE DB 분석
│       ├── queries.sql             # 직접 조회용 SQL
│       ├── table-mapping.md        # AS-IS ↔ TO-BE DB 매핑
│       ├── mapping.md              # 기능 비교 및 통합
│       ├── decisions.md            # 사용자 질의 및 확정 답변
│       ├── pending.md              # 미확정 및 보류 항목
│       ├── tobe.md                 # 최종 구현·검증 기준
│       ├── implementation.md       # 실제 구현 정보
│       ├── verification.md         # 검증 조건 및 증거
│       └── assets/                 # 허용된 Figma 자료
├── asis/
│   └── [프로젝트명]/                # Junction: 각 원본 프로젝트
│       └── docs/design/[설계ID]/
│           ├── index.md
│           ├── analysis.md
│           ├── source-map.md
│           ├── features.yaml
│           ├── database.md
│           └── queries.sql
└── phases/[설계ID]/[작업ID].md      # 계획 및 작업 이력
```

기존 프로젝트의 문서 규칙을 확인하여 실제 경로를 조정한다. AS-IS 문서는 각 AS-IS 프로젝트에만 저장하고 TO-BE index.md에서 참조한다. 필요한 문서만 생성하며 중복 문서화를 피한다. 분석문서는 분석 단계에서, 통합 설계는 승인된 설계 단계에서, 구현·검증 결과는 실행 단계에서 갱신한다.

## 19. 컨텍스트 복구 및 작업 재개

각 단계 완료 시 설계ID, 작업ID, 입력값, 완료/진행/미완료 단계, Subagent 산출물 경로, 결정·보류 항목, 소스 분석 기준(Git commit/작업 트리), Figma 자료 버전, DB 확인 상태, 변경 파일, 검증 결과 및 다음 작업을 저장한다.

index.md와 phases를 읽으면 컨텍스트 초기화 후 재개할 수 있어야 한다. 기존 분석 이후 소스·Figma·DB 구조·설계가 변경되었는지 확인하고 영향 범위만 재분석한다. 이전 PASS도 변경 영향이 있으면 무효화하고 다시 검증한다.

## 20. 스킬 내부 구조 (권장)

```text
erp-execute/
├── SKILL.md
├── playbooks/
│   ├── intake.md
│   ├── figma-analysis.md
│   ├── asis-analysis.md
│   ├── database-analysis.md
│   ├── reconcile.md
│   ├── decision.md
│   ├── design.md
│   ├── plan.md
│   ├── implement.md
│   ├── verify.md
│   └── resume.md
├── agents/
│   ├── figma-analyst.md
│   ├── asis-analyst.md
│   ├── db-analyst.md
│   ├── frontend-developer.md
│   ├── backend-developer.md
│   └── verifier.md
├── schemas/
│   ├── feature.schema.json
│   ├── database.schema.json
│   ├── mapping.schema.json
│   ├── decision.schema.json
│   ├── verification.schema.json
│   └── state.schema.json
├── templates/
├── scripts/
└── README.md
```

SKILL.md는 전체 흐름 제어 및 단계 선택에 집중한다. 필요한 시점에 해당 플레이북·스키마·템플릿만 읽는다. `agents/`는 역할 지침이며 실제 등록·호출 방식은 CLI 환경에 맞춘다. 스키마·상태 전이·완료 조건 검증을 가능한 범위에서 스크립트로 강제한다. 프롬프트만으로 검증 루프의 실행을 완전히 보장한다고 주장하지 않는다.

## 21. 생성 후 자체 검증

다음 시나리오를 실제 테스트 또는 명시적인 시뮬레이션으로 점검한다.

1. AS-IS 없는 신규 화면
2. 단일 AS-IS 기반 화면
3. 복수 AS-IS 통합 화면
4. 업무 정책 충돌 및 신규·제거 기능
5. AS-IS/TO-BE 테이블·컬럼 변경
6. DB MCP 연결 실패 및 잘못된 연결 대상
7. 소스와 실제 DB 테이블/컬럼 불일치
8. 사용자 미확정 항목 및 관련 기능 보류
9. 구현 중 추가 AS-IS 업무 규칙 발견 및 재질의
10. 검증 실패 후 구현 수정 및 재검증
11. 컨텍스트 초기화 후 재개
12. 기존 화면 설계 변경과 기존 검증 무효화
13. Figma 접근 불가 및 이미지 기반 분석
14. Subagent 실패·산출물 누락·지원하지 않는 환경
15. AS-IS 소스 수정 금지 및 Junction 경로 제한
16. 외부 스킬 미설치 상태에서 독립 실행

문서 경로, 플레이북 참조, 스키마, 상태 전이, 실행 분기, 기능 매핑 누락 여부, DB 읽기 전용 규칙을 확인한다. 실제 실행 검증과 시뮬레이션을 구분하고 미검증은 그대로 보고한다.

## 22. 최종 산출물 및 보고

스킬 생성 계획을 제시하고 중요한 결정을 확인받은 뒤 파일을 생성한다. 생성 완료 후 자체 검증을 실행하고 다음을 보고한다.

- 생성된 파일 목록과 설치 위치
- 기존 스킬에서 유지한 기능 및 제거한 의존성
- 실행 방법과 사용 예시
- DB MCP별 연결 식별·권한 확인 결과
- Subagent 실행 및 결과 전달 방식
- 실제 검증 결과와 증거
- 미검증·제한 사항 및 추가 설정 필요 항목

## 23. 핵심 원칙 요약

| 정보 | 역할 |
|---|---|
| Figma | TO-BE 화면 설계의 근거 |
| AS-IS 분석문서 | 실제 소스 탐색 가이드 |
| AS-IS 실제 소스 | 기존 업무 동작의 근거 |
| 각 DB MCP | 해당 시스템의 실제 DB 구조 확인 근거 |
| decisions.md | 사용자 업무 정책 결정 |
| tobe.md | 확정된 구현 및 검증 기준 |
| phases | 실행 상태 및 컨텍스트 복구 |
| verification.md | 실제 검증 증거 |

**초기 분석은 넓게, 구현 단계의 분석은 깊게, 검증은 독립적으로 수행한다. TO-BE의 확정 요구사항을 최우선으로 적용하고, 실제 소스와 DB를 필요한 시점에 확인한다.**
