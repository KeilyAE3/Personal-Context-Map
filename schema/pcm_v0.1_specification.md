# Personal Context Map (PCM) — Schema Specification v0.1.0

- 상태: 최초 분석 실험용 개념 아키텍처 및 형식 명세
- 일자: 2026-12-22
- 범위: 데이터 표현·추적·검증 규약. 데이터 추출, 개인화 엔진, 자동 갱신, 검색 인덱스 구현은 범위 밖이다.
- 본 문서의 예시 및 동반 예제는 합성 데이터이며 실제 개인에 대한 분석 결과가 아니다.

## 1. 목적과 채택 결정

PCM은 개인의 특성, 사실, 행동, 경험, 상태 및 이들 사이의 관계를 구조화하여 다른 LLM에 선택적으로 전달할 수 있도록 하는 개인 컨텍스트 모델이다. 개인의 모든 면을 포괄하는 완성된 온톨로지라고 가정하지 않는다.

| 확정된 설계 | 규칙 |
|---|---|
| 형식 | JSON; JSON Schema Draft 2020-12 |
| 분류 | 초기 8개 최상위 영역, 다중 소속과 계층형 분류 허용 |
| 관계 | ID 기반 그래프형 연결; 독립 Relation Record |
| 근거 | 독립 Evidence Link; 원천 데이터와 구조화된 정보의 양방향 탐색 |
| 정보 유형 | 분류와 독립적으로 관리 |
| 데이터 계층 | L0 원본, L1 관찰/사례, L2 개인 지식, L3 종합 |
| 시간 | 관찰·발생·유효 기간 및 정밀도 분리 |
| 상황 | 공통 보조 속성 scope로 유지; 독립 차원 승격 여부 보류 |
| 진화 | 분석 중 재분류·신규 분류 및 관계 제안 허용, 명시적 승인과 버전 기록 |
| 개인정보 | 실제 PCM, 원문, 발췌 및 상세 평가 결과는 공개 Git 저장소 외부에 보존 |

본 명세는 저장·분석의 구조를 규정한다. 정보의 진실성, 모든 사람에 대한 일반화 가능성, 개인화 성능은 후속 실험을 통해 평가한다.

## 2. 파일 배치 및 책임

```text
Personal-Context-Map/
├── schema/
│   ├── pcm_v0.1.schema.json
│   ├── pcm_v0.1.taxonomy.json
│   └── pcm_v0.1_specification.md
└── examples/
    └── pcm_v0.1_example.json
```

**schema**는 기계 검증 규칙, **taxonomy**는 버전별 분류 정의, **specification**은 필드 의미와 교차 검증 규칙, **example**은 합성 시험 fixture다. JSON Schema는 document_type으로 pcm_dataset과 pcm_taxonomy를 구분해 두 종류의 문서를 검증한다. 두 파일 간 의미적·참조적 제약은 별도 검사 대상이다. 물리적 저장 파일 포맷은 최초 실험에서 단일 PCM 데이터셋 JSON을 기본 교환 형식으로 사용하며, 별도 그래프 DB를 요구하지 않는다. 실제 데이터는 형제 디렉터리 PCM-Private/ 내부에만 저장한다.

## 3. 논리 구조 및 카디널리티

```mermaid
flowchart TB
  M[metadata: 버전 및 분석 실행]
  T[taxonomy: 분류 노드]
  C[contexts: L2/L3]
  O[observations: L1]
  S[source_index: L0 원본 위치/메시지]
  E[evidence_links]
  R[relations]
  P[schema_proposals]
  H[revision_history]
  M --> C
  C -->|category_refs| T
  O -->|category_refs| T
  C -->|derived_from| O
  C -->|L3에서 하위 L2 참조| C
  C <-->|evidence_refs / target_ref| E
  O <-->|evidence_refs / target_ref| E
  R <-->|evidence_refs / target_ref| E
  E -->|source_ref 및 message_refs| S
  R -->|source_id 및 target_id| C
  R -->|source_id 및 target_id| O
  P -->|affected_refs| C
  P -->|affected_refs| O
  H -->|object_ref| C
  S --> RAW[(PCM-Private/raw: 원본)]
```

- 하나의 등록된 정보에는 하나 이상 근거 연결이 있어야 한다. 동일한 원본은 여러 정보를 뒷받침할 수 있다(전체적으로 N:M). 근거 없는 가설만 draft로 허용하며 개인화 컨텍스트의 확정 사실처럼 활용하지 않는다.
- L0는 원본 위치 및 메시지 식별자 색인이다. 실제 원본은 변경하지 말고 보존한다. L1에는 실제 관찰/행동 사례를 기록한다. L2는 구조화된 개인 특성·사실·선호 등을 담고, L3는 하위 정보를 종합한다. 계층은 추상화 정도이지 신뢰도 등급이 아니다.
- Evidence Link의 target_ref는 CTX/OBS/REL을 모두 가리킬 수 있다. 이전 개념 초안에서 context_ref로 불렀던 필드를 일반화한 것이다. 각 링크는 정확히 한 대상과 하나의 원천 자료를 연결한다. 메시지 여러 개를 근거 범위로 선택할 수 있다.
- Relation Record는 한 방향의 정보 간 연결을 표현한다. 양쪽 정보 객체의 relational.relation_refs에는 그 관계 ID를 모두 포함한다(양방향 탐색 캐시). 근거 객체 자체는 중복 복사하지 않는다.
- category_refs는 하나 이상의 분류 노드를 참조할 수 있다. 분류되지 않은 정보도 보존하며 스키마 확장 후보로 보고한다.
- ID는 불변이다. 분류 노드의 ID에 포함된 점은 가독성을 위한 표기일 뿐이다. 계층의 의미는 parent_refs에 의해 결정되며 재분류 시 ID를 재사용하거나 이름 변경에 따라 교체하지 않는다.

## 4. 최상위 문서와 정보 단위

### 4.1 데이터셋

최상위 document_type = pcm_dataset.

| 필드 | 데이터 형태와 의미 |
|---|---|
| metadata | dataset_id, schema_version, taxonomy_version, synthetic, description, created_at, updated_at, analysis_runs |
| contexts | L2/L3 Context Record 배열 |
| observations | L1 Observation Record 배열 |
| relations | 독립 정보 관계 배열 |
| evidence_links | 원천 근거 연결 배열 |
| source_index | L0 원천 자료 색인 배열 |
| schema_proposals | 스키마 확장 또는 정규화 제안 배열 |
| revision_history | 변경 이벤트 배열 |

analysis_runs는 ID, 사용 모델, 시작 시각, 분석 대상 source_refs, 메모를 기록한다. 대규모 실행을 자동화하지 않아도 회차를 비교할 수 있다. dataset_id는 데이터셋 식별자이며 실제 개인 이름을 넣을 필요가 없다.

### 4.2 Context Record 및 Observation Record의 공통 필드

| 필드 | 의미 |
|---|---|
| id | CTX- 또는 OBS-로 시작하는 고유 ID |
| content | 하나의 의미 있는 주장 또는 관찰 |
| record_type | 정보의 종류. 분류 영역과 독립 |
| layer | OBS=L1, CTX=L2 또는 L3 |
| status | 생명주기 및 검토 상태 |
| classification | 분류적 차원 |
| relational | 관계적 차원 |
| epistemic | 인식론적 차원 |
| temporal | 시간적 차원 |
| scope | 적용 상황, 예외, 설명. 독립 차원이 아니라 보조 속성 |
| created_at, updated_at | PCM 레코드가 생성·수정된 시각(RFC 3339 date-time) |

한 레코드에 상충되는 여러 주장을 억지로 합치지 않는다. L1은 구체적 관찰 및 행동 사례, L2는 구조화된 특성과 지식, L3는 synthesis 타입의 종합으로 저장한다. L2의 infer는 L1 근거에서 출발하고 L3는 L1/L2에서 종합하며, 각각 원본 Evidence Link까지 추적할 수 있어야 한다.

### 4.3 기록 유형 및 생명주기

초기 record_type은 fact(사실), trait(성향), preference(선호), behavior(행동), experience(경험/사건), state(상태), belief(신념), goal(목표), synthesis(종합)이다. L1에는 fact, behavior, experience, state만 사용하며, 사례에 대한 추론적 성향은 L2에 표현한다. L3는 synthesis로 제한한다.

status: draft(가설), active(현재 저장된 유효 레코드), disputed(상충/검토), superseded(후속 정보로 대체), withdrawn(철회). active는 데이터셋의 사용 상태이지, 시간적으로 현재 유효하거나 참이라는 보증이 아니다. disputed/superseded/withdrawn도 근거 추적을 보존한다. 사용자 요청에 따른 원본 삭제는 이력 보존보다 우선할 수 있으며, 관련 데이터 제거 정책은 후속 별도 규약으로 정의한다.

## 5. 네 가지 차원 및 보조 속성

### 5.1 Classification

| 필드 | 의미 |
|---|---|
| category_refs | taxonomy의 category ID 배열; 여러 분류 소속 가능 |
| tags | 자유 주제 태그(정식 분류의 대체물이 아님) |
| classification_status | classified / partially_classified / unclassified |
| taxonomy_version | 분류에 사용한 taxonomy 버전 |

classified에는 1개 이상, unclassified에는 0개의 category_refs가 있어야 한다. partially_classified는 현재 적합한 분류가 일부 있거나 아직 확정하지 못한 상태다. 근거 있는 미분류 정보를 폐기하거나 기존 분류로 강제로 편입하지 않는다.

초기 최상위 분류는 identity(정체성·배경), cognition(인지·사고), values(가치·동기), affect(감정·선호), knowledge(지식·역량), behavior(행동·습관), interaction(언어·상호작용), environment(환경·활동). taxonomy JSON의 루트 8개는 확정된 초기 체계이며 하위 분류는 첫 실험을 위한 가설이다. LongMemEval의 주요 사건은 identity.life_events / environment.activities, 상황은 environment.situational_context 및 scope, 자원·소유물은 environment.resources로 수용을 시도한다. 이러한 분류가 불충분하면 신규 상위 분류까지 제안할 수 있다.

### 5.2 Relational

relational.relation_refs는 해당 레코드에 연결된 모든 Relation Record ID의 목록이다. Relation Record의 source_id·target_id가 관계의 권위 있는 표현이며 양 끝의 relation_refs는 그 역참조를 유지한다.

| Relation 필드 | 의미 |
|---|---|
| id, source_id, target_id | 관계 ID, 시작 레코드, 대상 레코드 |
| relation_type | related_to, manifests_as, supports, contradicts, influences, supersedes |
| description | 왜 두 정보가 연결되는가 |
| evidence_refs | 관계 자체에 대한 원천 근거 ID |
| confidence, status | 확신도와 생명주기 |

related_to는 연관, manifests_as는 행동으로 나타남, supports는 뒷받침, contradicts는 상충, influences는 영향을 준다는 추론, supersedes는 새 정보가 과거 정보를 대체함을 의미한다. supersedes는 새 레코드에서 대체되는 과거 레코드로 향한다. 영향 관계를 확정적 인과관계로 부풀리지 않는다. 일반 관계 그래프는 순환할 수 있으나, taxonomy 부모 계층과 derived_from은 순환을 허용하지 않는다.

### 5.3 Epistemic

| 필드 | 의미 |
|---|---|
| epistemic_type | direct_statement / observed_behavior / inferred / synthesized |
| evidence_refs | 해당 정보에 연결되는 Evidence Link ID들 |
| derived_from | 정보 도출에 사용한 하위 레이어 기록 ID들 |
| confidence | unknown / low / medium / high |
| verification_status | unreviewed / source_checked / user_confirmed / user_rejected |
| reasoning_summary | 근거로부터의 도출 이유를 간단히 기술; 상세 추측을 사실로 저장하지 않음 |

direct_statement는 발화자가 진술한 내용이지 객관적 진실이 증명됐다는 뜻이 아니다. observed_behavior는 실제 요청·수정·승인 등 행동 사례다. AI 출력, 도구 출력, 사용자 발화를 구분한다. 모델이 제시한 서술만으로 사용자 특성을 사용자 직접 진술 또는 승인으로 분류하지 않는다. confidence는 분석자의 정성적 판단이며 확률로 해석하지 않는다. user_rejected 상태의 레코드는 active로 취급하지 않는다.

**Evidence Link**

| 필드 | 의미 |
|---|---|
| id, target_ref | 연결 ID 및 증거 대상(CTX/OBS/REL) |
| source_ref, message_refs | 원천 자료 ID와 관련 메시지 ID 배열 |
| anchor | 문서 위치 또는 원본 범위 등 보조 위치 표시(메시지 참조가 없으면 필요) |
| excerpt | 필요한 경우에만 짧은 원문 발췌, 미보존 시 null |
| evidence_type | direct_statement / behavior_case / user_correction / user_approval / external_record / assistant_output |
| polarity | supports / contradicts / uncertain |
| relevance | low / medium / high |
| explanation | 원본과 대상 정보 사이의 구체적 관련성 |

원천에서 증거 대상까지 역으로 확인할 때 source_ref로 Evidence Link를 검색한다. 원본 자체에 역링크를 추가하여 변경하지 않는다. 근거를 찾으려면 대상의 evidence_refs에서 시작한다. 양 방향 참조는 일치해야 한다. 서로 다른 대상의 동일 원본 인용은 허용되며, 반복 언급을 독립적인 근거 수와 동일시하지 않는다. 근거가 있는 상충 사례도 보존한다. 주관적 해석을 객관적 사실로 저장하지 말고 그 범위와 근거를 표현한다.

### 5.4 Temporal

| 필드 | 의미 |
|---|---|
| first_observed_at, last_observed_at | 관련 원천 대화에서 최초·마지막 관찰된 시점 |
| event_at | 실제 사건 발생 시점 |
| valid_from, valid_until | 해당 상태가 적용되기 시작/종료한 시점 |
| temporal_type | persistent_trait / persistent_preference / temporary_state / single_event / repeated_behavior / historical_fact / ongoing_activity / unknown |
| temporal_status | current / historical / unconfirmed / not_applicable |

각 시간 값은 null 또는 TimePoint 객체다. TimePoint의 precision은 year, month, day, datetime; value는 각각 YYYY, YYYY-MM, YYYY-MM-DD, RFC 3339 date-time; approximate는 불확실하거나 대략적인 값을 구별한다. 시간 정밀도는 필드마다 다를 수 있어 별도의 공통 time_precision 컬럼 대신 각 값에 precision을 포함했다. 하루·월·연도만 명시된 경우 임의의 날짜나 시간으로 정밀도를 높이지 않는다. 여러 날짜의 범위는 가능한 경우 valid_from/valid_until을 활용하되, v0.1은 모든 모호한 날짜 표현의 완전한 시간 논리를 구현하지 않는다. 원문 표현이 더 상세한 경우 근거를 유지한다. null은 정보 미상 또는 적용 불가능이며 무기한 유효함을 의미하지 않는다. 서로 비교 가능한 값에 대해서만 순서를 확인하고 불명확한 경우 경고를 기록한다. 단지 마지막 관찰이 최근이라는 이유만으로 current로 단정하지 않는다.

### 5.5 Scope (공통 보조 속성)

applicable_contexts(적용 상황), exceptions(알려진 예외), scope_description(적용 범위 설명). 빈 배열 또는 null은 일반적·무조건적 적용이 아니라 범위 미상일 수 있다. 실제 분석에서 독립 상황적 차원 필요성을 검토한 뒤 변경한다.

## 6. 원천 데이터 색인

Source Index 항목: id(SRC), layer=L0, source_type(conversation/document/activity_record/other), title, synthetic, locator, observed_at, messages. messages에는 id(MSG), original_message_id, speaker(user/assistant/system/tool/other/unknown), observed_at이 있다. 합성 자료에 한해 inline_text로 원문을 포함할 수 있다. 실제 대화의 원문은 raw 영역에 그대로 보존하며 색인의 locator와 원본 ID로 찾아갈 수 있어야 한다.

locator.kind:
- private_file: PCM-Private/를 기준으로 하는 안전한 relative_path 및 original_ref. 상대 경로는 원본의 파일/세션 위치를 복원하는 용도다. 경로 해석 결과가 PCM-Private 외부로 벗어나지 않아야 한다.
- synthetic_inline: 합성 예제의 messages.inline_text(실제 자료에는 금지).
- external_reference: 별도 자료의 보호된 식별자 reference. 인증정보 또는 접근 토큰을 저장하지 않는다.

원본 데이터는 append-only로 취급하고 추출본은 별도로 관리한다. 공개 예제에서 실제 대화 내용·파일경로·계정정보를 사용하지 않는다. 데이터셋의 synthetic 플래그는 주장에 불과하므로 공개 전에는 사람의 검토가 별도로 필요하다.

## 7. 분류 체계의 진화 및 변경 이력

Taxonomy 문서에는 document_type=pcm_taxonomy, schema_version, taxonomy_version, description, nodes가 있다. 각 node에는 id, label_ko, label_en, description, parent_refs, status(active/deprecated), aliases, replaced_by가 있다. 루트는 parent_refs가 빈 배열인 노드다. 복수 부모는 가능하지만 자기 참조나 순환은 허용하지 않는다. 폐기된 노드는 기존 참조를 위해 보존하고 필요시 replaced_by를 지정한다.

Schema Proposal: id, level(new_record/subcategory/relation_type/top_level_category/common_dimension), status(pending/approved/rejected/deferred), affected_refs, candidate_label, problem, proposed_change, rationale, created_at, decision_reason. 미분류 정보 또는 현재 구조의 한계를 대상으로 제안한다. 승인 전에는 정식 taxonomy나 JSON Schema에 자의적으로 적용하지 않는다. 신규 정보는 원천 근거를 유지한 채 미분류/가설로 보존할 수 있다.

Revision Record: id, object_ref, object_type, action, summary, changed_at, run_ref. 리포지토리에는 공개 스키마 및 설계 변경 기록만 저장한다. 개인 레코드의 개정 이력은 비공개 데이터셋에 남긴다. 이전 스냅샷을 보존하고 변경은 의미·참조가 깨지지 않게 검토한다. 실제 세부 마이그레이션은 버전 변경 시 정의한다.

## 8. 검증 규약

### 8.1 기계적 형식 검사

JSON Schema Draft 2020-12 validator와 format checking을 사용한다. schema 자체의 meta-schema 검사, taxonomy 및 example 두 문서 검증을 수행한다. 추가 키는 기본적으로 거부한다. 모든 정식 필드는 명시적으로 표현하며 값이 미상인 nullable 속성은 null을 사용한다. ID 참조 배열은 중복을 허용하지 않는다. 형식 검사 외의 논리 검증은 다음 목록에 의존한다.

### 8.2 별도 교차 검증 (최소 필수)

1. dataset 및 taxonomy 버전 호환 확인. dataset의 metadata.taxonomy_version, 각 classification.taxonomy_version은 제공된 taxonomy 버전과 일치해야 한다.
2. 각 데이터 집합 및 메시지 ID의 유일성; 모든 ID 참조의 대상 존재 여부. analysis_run/source_refs, proposal/affected_refs, revision/run_ref 역시 포함한다. revision/object_ref는 object_type에 대응하는 ID 또는 schema/taxonomy 버전 식별자를 참조할 수 있다.
3. 모든 evidence_link.target_ref가 존재하는 CTX/OBS/REL을 가리키고 대상의 evidence_refs에 정확히 한 번 포함되는지 확인한다. 역참조 방향도 확인한다. source_ref에 속하지 않는 message_refs를 금지한다. 대화 자료에서는 적어도 한 메시지 참조를 요구한다.
4. 모든 등록된 L1 및 draft가 아닌 L2/L3, 관계에는 적어도 하나의 원천 근거가 있어야 한다. active 주장/관계에는 하나 이상 supporting evidence를 요구하되, 이는 참이라는 증명이 아니다. draft가 가설이라면 근거가 없을 수 있고 컨텍스트 전달의 확정 근거에서는 제외한다.
5. 관계 endpoints가 존재하고 서로 다르며 양쪽 relational.relation_refs에 있는지 확인한다. 관계 ID 참조가 실제 endpoints에 부합하는지도 확인한다.
6. derived_from의 모든 참조는 존재하고 낮은 레이어만 향해야 한다(L2→L1, L3→L1/L2; L1 없음). 상호 모순된 자기참조·순환을 금지한다. 추론 L2 및 종합 L3에는 하위 근거가 존재해야 한다.
7. taxonomy 노드의 부모/대체 참조가 존재하고, 부모 그래프가 비순환이며, 활성 하위 노드가 폐기된 분류를 무의미하게 참조하지 않는지 점검한다. v0.1 최상위 활성 루트는 확정된 8개와 일치해야 한다. deprecated category 참조는 이전 버전 보존 목적일 수 있으므로 경고 후 검토한다.
8. 비교 가능한 시간에서 first_observed_at ≤ last_observed_at, valid_from ≤ valid_until, created_at ≤ updated_at인지 검증한다. 서로 다른 정밀도나 대략적인 날짜가 섞일 경우 날짜가 불명확하면 경고하고 부정확한 보정은 하지 않는다. 예제의 원본 시간과 구별된 event_at을 확인한다.
9. synthetic example에는 출처를 포함하여 실제 개인 데이터가 없고 모든 inline source가 synthetic인지 확인한다. 정상 개인 원본은 공개 저장소 밖에 보관하고 소스 locator의 private_file 경로는 PCM-Private 내부로만 해석한다. 링크 또는 외부 자료에는 불필요한 민감정보를 기록하지 않는다.
10. 관련 변경 이벤트 및 분석 실행의 ID가 일관적인지 확인하고 중복, 의미상 같은 주장, 상충, 시간적 유효성, 인과 관계의 과잉 추론을 별도 보고한다(자동 합치기/삭제 금지).

검증기를 만들 경우 positive test(동봉 합성 예제)과 negative tests(중복 ID, dangling 참조, 다른 source의 message 참조, 근거 없는 active, 부모 순환, derived_from 역방향, 시간 순서 오류, 형식 오류)를 분리한다. 결과는 JSON 구조의 유효성, 교차 규칙 준수 여부, 의미·증거 타당성(수동 검토)의 세 가지로 구분한다. 스키마 통과는 사실의 진실성이나 개인화 성공을 의미하지 않는다.

### 8.3 최초 실험 후 평가 예정

실제 사용자의 승인·수정, 근거 직접 확인, 과거/현재 구별, 관련 컨텍스트의 선택, 동일 과제에서 PCM 미제공/제공 모델 비교 등을 검토한다. 평가 기준, 분석 데이터 분할 및 실험 프로토콜은 별도의 문서에서 확정한다.

## 9. 선행 연구와 설계 결정의 근거

아래 논문을 구현 명세 자체로 간주하지 않고 설계 영감 및 기존 연구의 결과로 참조한다.

- Salemi et al., 2024, *LaMP: When Large Language Models Meet Personalization* — https://aclanthology.org/2024.acl-long.399/ . Section 2(사용자 과거 입력/출력 자료를 통한 개인화), Section 3(관련 항목 제공), Section 4.3/Table 4(개인화의 평가). PCM에서는 실제 행동 사례를 단순 요약으로 대체하지 않고 근거로 연결하는 설계에 참고했다.
- Wu et al., 2025, *LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory* — https://arxiv.org/abs/2410.10813 . Sections 4.2, 5.2, 5.3, 5.4; Appendix A.1/Table 5. 원천 자료와 구조화된 정보의 공존, 시간 구분, 일부 개인 정보 분류를 참고했다. 논문은 PCM 계층·스키마의 유효성을 직접 검증하지 않는다.
- Lo et al., 2024, *End-to-End Ontology Learning with Large Language Models* — https://arxiv.org/abs/2410.23584 . Sections 3.1–3.2, 4.2, 5.3, 6. 부분 그래프와 온톨로지 평가 및 구조적 한계를 참고했다. 논문의 학습 모델, 빈도 기반 가지치기, 평가 지표는 이번 구현의 요구사항이 아니다.

## 10. v0.1 초안의 경계

하위 분류 30개, 구체 Enum 값, JSON 문서의 root discriminator, 필드 사용조건, ID 규약, 증거 연결 필드 일반화, 시간값별 precision 표현 및 최초 단일 교환 문서 형식은 승인된 개념을 실행 가능한 형태로 구체화하기 위한 초기 구현 결정이다. 실제 원본 데이터를 관찰하기 전 만든 가설적 구조로, 초기 실험에서 재검토한다. 신뢰성·개인정보 보호·모델 간 성능이 검증된 것으로 주장하지 않는다.
