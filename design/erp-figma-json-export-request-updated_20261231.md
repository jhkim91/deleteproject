# ERP AS-IS 분석 및 Figma 설계 JSON 내보내기 요청서


> 2026-12-31 후속 개선 통합본. 기존 구현은 유지하고 후속 절의 변경 정책을 우선 적용한다.

## 1. 목적과 계약
기존 erp-workspace의 `erp-figma-create`를 **AS-IS 분석 → 설계 JSON 출력** 스킬로 구현/개선한다. Figma 직접 쓰기, MCP, Plugin 자동 실행 및 외부 전송은 범위에서 제외한다. 사용자가 JSON을 Figma 웹의 자체 Plugin에 업로드한다. 이전 erp-figma-create 요청서의 직접 생성/API 쓰기 방식은 이 정책으로 대체한다. 기존 erp-execute의 Figma 읽기 및 개발 기능은 유지한다.

동봉한 `erp-figma-schema.json`(JSON Schema Draft 2020-12, schemaVersion 1.0.0)을 양 프로젝트의 단일 교환 계약으로 사용한다. 실제 저장 위치는 기존 공통 규격 경로를 조사해 결정한다. Schema 자체는 업로드 대상 설계 데이터가 아니다. 출력물은 `figma-design.json`이다. 규격을 임의 변경하거나 로컬 확장 필드를 삽입하지 않는다. 필요한 규격 변경은 두 프로젝트에서 합의하여 동일 버전·동일 파일 해시로 반영한다. 이전 버전과 호환되지 않으면 명시적인 마이그레이션 및 테스트가 필요하다.

## 2. 기존 환경 및 사용자 명령
기존 CLAUDE.md, 스킬, MenuTree, 문서 경로, 실행 환경을 먼저 조사하고 최소 변경한다.

```text
/erp-figma-create [설계ID] [메뉴명]
/erp-figma-create [설계ID] 추가 [요청 내용]
/erp-figma-create [설계ID] 수정 [요청 내용]
```
- 신규: 메뉴명/전체 경로/시스템명으로 기존 AS-IS MenuTree를 검색한다. 이미지 없이 실제 소스만으로 진행할 수 있다. AS-IS 스크린샷은 선택 입력이며 화면 배치·동적 상태 확인에 도움이 될 때 사용한다. 자료 부족으로 정확한 구조를 알 수 없을 때만 필요한 화면을 요청하거나 미확인으로 기록한다.
- 메뉴명 중복 시 후보 시스템·전체 경로·프로그램 ID를 제시하여 확인한다. 메뉴가 없으면 허용된 소스/라우트 검색 후 필요한 경우 질문한다. AS-IS 없는 신규 화면은 이 소스 기반 규격의 범위 밖으로 명시하고 임의 AS-IS 출처를 만들지 않는다.
- 추가/수정: 기존 설계ID, 소스/메뉴 연결 및 JSON을 읽고 영향 기능만 분석한다. 메뉴를 재질문하지 않는다. 신규 요소에만 새 ID 부여; 기존 ID, 설명 번호 및 수동 승인 내용을 유지한다. 삭제는 명시적 요청에 한한다. 원본 F/E·B/E·AS-IS 소스는 수정하지 않는다.
- 기존 설계ID에 신규 명령이 들어오면 기존 결과를 재사용하거나 변경 여부를 확인한다. 동일 요청의 재실행은 불필요한 revision 증가 및 중복 생성 금지.

## 3. AS-IS 실제 소스 탐색 및 기능별 분석
`asis/[시스템]/docs/`의 실제 MenuTree 파일(이름과 구조는 현장 확인)을 활용하여 메뉴/화면/프로그램/라우트와 실제 소스를 연결한다. `asis-docs/[시스템]/`는 동일 문서의 Git 원본이므로 중복 탐색하지 않는다. Junction 확인 실패 시 해당 시스템만 보류한다. 문서 요약은 진입점이지 실제 동작의 최종 근거가 아니다.

초기 개략 분석으로 화면, 모달, 검색, Grid, 탭, 공통 코드, 이벤트, 기능 간 의존성을 확인한 후 Vertical Slice 방식으로 독립 기능을 나눈다. 독립 기능은 지원되는 Subagent로 병렬 읽기 분석하고 공통 분석 결과를 유효성 확인 후 재사용한다. Main Agent는 핵심 동작·예외·충돌·근거 경로만 받는다. 상세 결과는 기존 문서에 기록한다. UI 이벤트 → 공통 함수/바인딩 → API → 필요한 Controller/Service/Mapper/SQL까지 추적하며 승인된 읽기 전용 DB MCP를 필요한 범위에서 사용한다. UI에 영향을 주지 않는 서버 내부 구현 세부사항은 설명란에 복제하지 않는다. 독립 검증 담당이 소스와 결과를 대조한다.

| 분석 분류 | 필수 확인 범위 |
|---|---|
| 화면 구조 | 영역, 행/열/순서, 탭, 모달, Grid, 상위/하위 관계, 동적 렌더링, 숨은 UI |
| 초기 상태 | 최초 조회, 기본값, 표시/숨김, 활성/비활성, 필수, 읽기 전용 |
| 입력 | 타입, Label, Placeholder, 길이, 형식, 범위, 기본값, 입력 제한 |
| 옵션 | 조회 기준, 상하위 연동, 필터, 초기화 또는 유지, 기본 선택, 권한 |
| 이벤트 | 클릭, 변경, 더블클릭, 행 선택, 입력, 포커스 해제, 저장, 닫기 |
| 활성/표시 | 권한, 업무 상태, 입력 완료 여부, 선택 조건 및 예외 |
| Grid | 컬럼, 표시, 정렬, 편집, 선택, 체크박스, 페이징, 예시 행 |
| 폼/팝업 | 초기 바인딩, 호출 조건, 전달값, 반환값, 저장/취소, 목록 갱신 |
| 검증/메시지 | 필수, 중복, 조건 검증, 확인/경고/오류/성공 및 후속 동작 |
| 설명 | UI 요소 ID에 연결된 번호, 사람이 이해할 UI 동작, 기능별 실제 근거 |

예: A 변경 시 B 하위 옵션 조회를 확인했다면 설명과 CHANGE 이벤트/LOAD_CHILD_OPTIONS 액션을 기록한다. B 초기화, 비활성화, 자동 선택은 실제 근거가 있을 때만 추가한다. 사용자 요청과 기존 공통 확정 규칙의 충돌은 questions로 확인한다. 스크린샷은 시각 상태 근거, AS-IS 소스는 기존 동작 근거, 사용자 승인·확정 규칙은 TO-BE 기준이다. 자동 추출은 기본 DRAFT이며 명시적으로 승인된 규칙만 CONFIRMED; 미확인 UNRESOLVED. 모르는 상태는 null, defaultKnown=false 등으로 구분하고 임의 확정 금지. 확인 불가능한 조건은 unresolved에 기록하며 관련 기능만 보류한다.

## 4. JSON 출력 규칙
- schemaVersion은 1.0.0. 루트는 전체 설계 snapshot이다. 최초 revision=1, baseRevision=null, 이후 실제 변경 시 revision 증가 및 직전 revision 기록. 이는 교환 파일 충돌 검사용이며 기존 questions의 답변 버전 체계를 변경하지 않는다.
- 화면별 고유 screen id/screenId, 노드별 id, Grid column id, rule id, annotation id 및 interaction id를 안정적으로 관리한다. 식별자 참조는 id 사용, 표시용 screenId는 구분한다. 전체 문서에서 ID 중복 금지(규칙을 재사용할 때는 ID 참조로 연결). annotation 번호는 화면별 고유, 기존 번호 유지, 삭제 번호를 임의 재사용하지 않는다.
- `screens[].nodes`는 업무 화면의 계층 및 순서. 컨테이너와 실제 입력 요소를 구분하고 `assetRole`은 의미 기반 공통 매핑 키(예: INPUT, SELECT, BUTTON_PRIMARY, GRID)로 지정한다. 실제 스타일/Node ID/Component Key를 임의 생성하지 않는다. layout의 widthHint/heightHint 등은 배치 힌트이며 Plugin의 에셋/템플릿 제약을 우선한다. CSS/색상/폰트 등을 독자 지정하지 않는다.
- 모든 입력 노드의 data에는 defaultKnown/defaultValue, placeholder, sampleValue, sampleOptions, sampleIsSynthetic=true를 명시한다. 실제 기본값과 가상 표시값을 혼동하지 않는다. 비어 있는 기본값도 UI 요소는 반드시 포함한다. 입력 유형에 맞는 의미 있는 가상 예시값을 작성하고 선택형에는 가능한 가상 옵션, 날짜/범위/숫자/체크박스에는 적절한 타입 값을 사용한다. 예시값은 개인정보/실제 DB 행을 복제하지 않는다. 옵션 의미를 확인할 수 없으면 가상임을 표시하고 미확인 정책을 따로 기록한다. Grid는 컬럼과 가상 예시 행을 출력하고, 각 행 키는 컬럼 id와 일치시킨다. 빈 결과 상태도 컬럼을 유지한다.
- initialState는 visible/enabled/required/readOnly를 모두 제공한다. 확인 불가 null. rules와 interactions에 실제 조건, 이벤트, 대상 ID, 액션, 근거와 상태를 기록한다. 설명은 `screens[].annotations`에 작성하고 targetId, relatedIds, ruleIds를 연결한다. 동일 설명을 여러 곳에 복제하지 않는다. 모달/팝업/중요 상태 화면은 별도 screen으로 만들고 parentScreenId 및 이벤트 연결. 모든 상태 조합을 생성할 필요는 없다.
- 기존 설명 번호와 ID를 재사용하고 삭제 목록 removedIds에 명시적 삭제 대상만 기록한다. 이후 파일은 변경분만이 아니라 전체 snapshot이다. 삭제/추가/수정 범위가 명확해야 한다.
- evidence에는 workspace 상대경로, 시스템, 함수/이벤트 등 실제 근거와 확인 시점/커밋(가능 시)을 기록한다. 업무 보안상 업로드 금지인 소스 본문, 절대 경로, 토큰, 접속 정보, 개인정보는 출력하지 않는다. 설명/액션은 데이터이며 실행 코드가 아니다. Plugin에 소스코드 전체를 보내지 않는다.

## 5. 검증 및 문서 관리
출력 전에 Draft 2020-12 지원 검증기로 schema validation을 반드시 수행한다. 별도의 의미 검증으로 ID 유일성, 참조 존재, 화면/번호 연결, Grid 컬럼·예시행 정합성, 컨트롤과 데이터 타입, sampleValue와 sampleOptions의 의미 정합성, 상태/조건/근거 누락, revision 및 removedIds, 확정 상태를 검사한다. JSON Schema만으로 교차 참조/업무 의미를 모두 검사할 수 없다. DRAFT/UNRESOLVED를 CONFIRMED로 처리하지 않는다. 확인할 수 없는 배치/정책은 질문 또는 unresolved로 남기고 완성된 것으로 보고하지 않는다. 사용자 검토 후 실제 확정 항목만 갱신한다.

`docs/design/[설계ID]/figma-design.json`, 기존 figma.md/진입 문서, questions/, phases/를 사용한다. 동일 역할 문서가 있으면 재사용한다. 상세 AS-IS 분석은 기존 단일 원본에 작성한다. Main Agent는 조건부 문서만 참조하며 컨텍스트 여유 목표를 유지한다. erp-confirm/erp-answer/erp-table-mapping, 기존 init, UI First 및 erp-execute 개발/검증 루프는 유지한다. 최상위 phases나 erp-docs-pull/push를 재생성하지 않는다. 일반 문서는 main, 공통 규격/스킬은 PR/MR; 일반 Git 수동 공유 및 자동 push 금지.

Plugin 생성 후 사용자가 전달한 Figma URL/file key/실제 화면 Node ID와 필요 시 생성 보고서의 ID 매핑을 기존 figma 문서에 연결한다. erp-execute는 좌측 실제 ScreenArea만 퍼블리싱, Header/설명 번호/우측 설명란은 업무 요구사항으로 분석한다. 예시값을 기본값/실데이터로 구현하지 않는다. 승인 상태, 실제 AS-IS 상세 분석 및 독립 검증을 유지한다. JSON 출력만으로 Figma 생성 성공을 선언하거나 erp-execute를 자동 실행하지 않는다.

## 6. 작업 순서 및 완료 조건
1. 기존 스킬/문서 조사 → 최소 변경 계획 → 동봉 Schema 적용.
2. Tracer Bullet: 실제 메뉴 한 개를 이미지 없이 탐색하고 Input, 상하위 SelectBox, Button, Grid, 설명이 있는 최소 JSON 생성. 가상 테스트 fixture는 실제 업무 데이터와 분리.
3. 정상/잘못된 schemaVersion, 필수 데이터 누락, 중복 ID, 끊어진 참조, 빈 기본값, Grid 빈 행/예시 행, 미확정 조건, 추가/수정 및 삭제를 테스트한다. 스크린샷 첨부/미첨부 모두 검증한다.
4. 동일 Schema를 적용한 Plugin Agent와 실제 파일 교환 및 Figma 재조회/erp-execute 호환성 검증. Plugin이 아직 없으면 교환 테스트는 미검증으로 기록한다.
5. 기존 신규/resume/추가 수정 및 공통 규칙/질의 흐름 회귀 검증. 실제 환경에서 실행하지 못한 것은 미검증.
6. 변경 파일, 실제 메뉴/소스 근거, 생성 JSON 경로, Schema 버전·SHA-256, 검증 결과, 사용법, 미확정/차단 항목, Plugin 전달 절차 보고. 자동 commit/push 금지.

## 부록: Schema 검증용 가상 최소 데이터
아래는 업무 확정 자료가 아닌 형식 예시이다. 실제 출력은 실제 소스 분석으로 확장한다.

```json
{
  "schemaVersion": "1.0.0",
  "designId": "TEST",
  "designName": "Test",
  "revision": 1,
  "baseRevision": null,
  "documentStatus": "DRAFT",
  "page": "Test",
  "section": "Test",
  "sources": [
    {
      "system": "test",
      "menuPath": "test",
      "sourcePaths": [
        "src/example.ts"
      ]
    }
  ],
  "screens": [
    {
      "id": "main",
      "screenId": "TEST-01",
      "name": "Test",
      "type": "MAIN",
      "layout": {
        "direction": "VERTICAL",
        "widthMode": "TEMPLATE",
        "heightMode": "TEMPLATE"
      },
      "nodes": [
        {
          "id": "A",
          "type": "SELECT",
          "label": "부서",
          "assetRole": "SELECT",
          "layout": {
            "direction": "VERTICAL",
            "widthMode": "TEMPLATE",
            "heightMode": "TEMPLATE"
          },
          "initialState": {
            "visible": true,
            "enabled": true,
            "required": false,
            "readOnly": false
          },
          "rules": [
            {
              "id": "R1",
              "status": "DRAFT",
              "condition": "부서 변경 시",
              "description": "하위 선택 목록을 조회한다.",
              "evidence": [
                {
                  "kind": "ASIS_SOURCE",
                  "path": "src/example.ts",
                  "detail": "synthetic fixture only"
                }
              ],
              "questionIds": []
            }
          ],
          "interactions": [],
          "children": [],
          "evidence": [
            {
              "kind": "ASIS_SOURCE",
              "path": "src/example.ts",
              "detail": "synthetic fixture only"
            }
          ],
          "data": {
            "defaultKnown": true,
            "defaultValue": null,
            "placeholder": "선택",
            "sampleValue": "개발팀",
            "sampleOptions": [
              {
                "value": "DEV",
                "label": "개발팀"
              }
            ],
            "sampleIsSynthetic": true
          }
        }
      ],
      "annotations": [
        {
          "id": "ANN1",
          "number": 1,
          "targetId": "A",
          "relatedIds": [],
          "title": "부서",
          "description": "하위 선택 목록을 조회한다.",
          "ruleIds": [
            "R1"
          ]
        }
      ],
      "rules": [],
      "interactions": []
    }
  ],
  "unresolved": [],
  "removedIds": []
}
```

## 7. 후속 확정 정책: 사람이 읽는 UI 참조 및 화면 단위
본 절은 기존 구현에 대한 추가 개선이다. 기존 스킬의 정상 동작과 Schema 1.0.0을 유지한다. 기술 ID는 내부 연결 및 근거에서만 사용하고, Figma에 표시되는 설명을 사람이 이해할 수 있게 작성한다.

### 7.1 번호 우선, 의미 기반 해시태그 보조
- UI 요소를 참조할 때 동일 화면에서 이미 연결된 설명 번호가 있으면 `② 팀`처럼 번호와 실제 표시명을 함께 사용한다. 대상에 여러 번호가 있으면 해당 동작과 관련된 번호를 선택하고 모호하면 확인한다. 다른 화면은 `상세 모달 / ② 팀`처럼 화면명을 함께 명시한다. 1~20은 ①~⑳, 이후는 `(21)`처럼 양쪽 동일 규칙을 적용하되 기존 템플릿의 승인된 번호 표현이 있으면 양쪽에서 동일하게 적용한다.
- 번호가 없는 참조 대상은 `#사용자명`, `#검색조건`, `#사용자목록`과 같이 사람이 화면에서 찾을 수 있는 의미 기반 해시태그로 표시한다. 번호를 만들기 위해 불필요한 설명을 새로 생성하지 않는다. HTML 태그, div id, CSS selector, 변수명, SQL 컬럼명, 내부 node id를 UI 설명에 그대로 표시하지 않는다. 소스 식별자는 evidence 및 내부 ID 연결로만 보존한다.
- 기존 Schema 필드만 활용한다. node.label, column.label, screen.name에는 실제 표시명 또는 업무 의미가 있는 이름을 넣고, annotation.targetId/relatedIds/ruleIds 및 action.targetIds/targetScreenId에 실제 논리 ID를 연결한다. 새 referenceTag/displayName 필드를 임의 추가하지 않는다. 해시태그를 단순 문자열 검색으로 연결하지 않는다.
- 양 프로젝트 공통 해시태그 규칙: 대상 표시명을 Unicode NFC 정규화하고 공백 및 특수문자를 제거(문자·숫자·밑줄만 유지)하여 #를 붙인다. 이름이 비거나 의미가 없으면 먼저 업무 의미를 확인해 label을 보완한다. 같은 화면에서 정규화 이름이 중복되면 화면명/상위 업무 영역명/대상명을 조합하여 구분한다(예: #검색_부서, #등록_부서). 그래도 모호하면 승인된 의미 기반 이름을 확정하고 대상 ID와 연결한다. 타 화면 참조는 화면명을 병기한다. 이미 사용 중인 별칭을 이유 없이 바꾸지 않고 관련 설명 및 연결 목록을 함께 갱신한다.
- 예: `div id=deptCd 변경 시 teamCd 조회` 대신 `① 부서를 변경하면 ② 팀의 하위 목록을 조회한다.` 또는 `① 부서를 변경하면 #팀의 하위 목록을 조회한다.`로 쓴다. 실제 초기화·활성 조건은 근거가 있을 때만 포함한다.
- annotation.description 및 사용자에게 표시될 rule.condition/description, action.description, stateDescription 등도 동일한 가독성 규칙을 적용한다. 내부 evidence는 그대로 보존한다. 본문에서 참조하는 모든 대상의 ID가 구조화된 연결 관계에 있어야 한다. 화면별 번호와 표시명, 해시태그, 대상 ID를 대조하여 존재하지 않는 참조나 중복 별칭을 검출한다. 번호가 바뀌거나 대상이 삭제될 때 연결 설명과 참조를 재검증한다.

### 7.2 화면 구분 및 전환
- 목록 화면의 검색 조건+조회 버튼+Grid+관련 액션은 하나의 MAIN 화면으로 유지한다. Grid 행 클릭으로 상세 모달이 열리면 별도 MODAL screen, 모달에서 별도 팝업이 열리면 POPUP screen을 생성한다. 각 화면의 고유 screen.id/screenId, parentScreenId, 발생 이벤트 및 action.targetScreenId를 연결한다. 모달이 목록 위에 표시되는 경우 배경 화면 관계도 stateDescription과 근거에 기록한다.
- 탭 전환 등 화면 구성이 의미 있게 달라지는 경우만 별도 TAB_VIEW/STATE 화면으로 생성한다. SelectBox 옵션 변경, 값 초기화, 버튼 활성/비활성, 단순 표시 변화는 동일 화면의 rules/interactions/annotations에 기록하며 기능 하나마다 UI 정의서 Frame을 만들지 않는다.
- screens 배열은 최초 화면부터 사용 흐름(목록 → 상세 모달 → 후속 팝업 등) 순서로 제공한다. Plugin은 이를 바탕으로 독립 UI 정의서 Frame을 같은 설계ID Section 안에서 좌우로 배치한다. 화면 내부의 실제 layout.direction은 별도이므로 일괄 HORIZONTAL로 변경하지 않는다. 기존 화면 ID, 설명 번호와 사용자 승인 내용을 보존한다.

### 7.3 추가 검증
기존 JSON에서 기술 ID가 표시 설명에 섞인 사례를 대상으로 참조 번호/해시태그 개선을 검증한다. 동일 화면/다른 화면 참조, 중복 Label, 번호 없는 대상, Grid 컬럼, 팝업 전환, 삭제·이름 변경·번호 유지, 숨겨진 대상의 탐색 가능 여부를 Plugin Agent와 교차 검증한다. 실제 Plugin 연동이 아직 불가하면 미검증으로 명시한다. Schema 1.0.0에 없는 필드를 넣지 않으며, 꼭 필요한 확장은 양쪽 Agent의 합의 후 별도 버전으로 진행한다.
