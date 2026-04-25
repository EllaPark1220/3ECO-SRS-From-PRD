# Software Requirements Specification (SRS)
Document ID: SRS-001
Revision: 1.0
Date: 2026-04-24
Standard: ISO/IEC/IEEE 29148:2018

---

## 1. Introduction

### 1.1 Purpose
본 문서(SRS)는 '경제 판단력 교과서' MVP 플랫폼의 소프트웨어 요구사항을 정의합니다. 본 프로젝트의 주 목적은 체계감 부재(P1), 깊이 및 신뢰성 공백(P4, P5), 그리고 학생의 자기학습 경로 부재(P14)라는 핵심 Pain Point를 해결하여, 사용자의 누적 학습 도달 비율을 높이고 교사의 수업 준비 시간을 단축하는 것입니다. 본 문서는 개발자, 테스터, 이해관계자가 시스템의 기능적/비기능적 동작과 제약을 명확히 이해하도록 하는 단일 원천(Source of Truth)으로 기능합니다.

### 1.2 Scope
**In-Scope (범위 내)**
* Stage 1 파일럿을 위한 콘텐츠 10~25편 제공.
* 학습자 모드 및 교사 모드의 동시 런칭.
* 학습 궤적 기록을 위한 '진주 스탬프 맵' 기능 및 자율 선택적 학습 경로 제공.
* 영상, 글(스크립트 전문), 교안 PDF의 3매체 단일 원전 제공.
* 자기 학습 확인 루프를 위한 OX 체크 및 오답 시 자동 스크롤 기능.
* 10초 간격의 재생 위치 저장 및 단편 세션 재개 복원.
* WCAG AA 수준의 접근성 기준 충족 (색 대비, 자막, 글자 크기 조절).
* 후킹 금지 린터(정규식 및 LLM 2차 검증) 적용 파이프라인.

**Out-of-Scope (범위 외 - 영구 배제 및 Stage 1 제외)**
* 125편 전편 제작 및 종이책 출간.
* 구독형 페이월, 유료 프리미엄, 금융 상품 광고 및 PPL.
* 사용자 간 상호작용을 위한 댓글, 커뮤니티, 포럼 기능.
* 자극적 썸네일, 후킹 제목 및 AI 자유 생성 답변 기능.
* 배지, 랭킹 등 수집/경쟁 목적의 게임화 요소.
* 학습자 데이터 판매 및 영리 목적의 정보 제3자 제공.
* SaaS 영상 호스팅 이중화, 자체 CDN, 백업 시스템 (유튜브 단독 활용).
* 교사용 추가 안내문, 사용 가이드 제공 및 옵시디언/Notion 연동.

### 1.3 Definitions, Acronyms, Abbreviations
* **Persona (페르소나)**: 시스템의 핵심 사용자 군. 구조를 원하는 박지훈(P1), 신뢰와 깊이를 원하는 이수민(P5), 수업 자료가 필요한 교사 장은혜(P14), 단편 시간을 활용하는 오세은(P16), 접근성이 필요한 한정숙 등이 포함됨.
* **JTBD (Jobs to be Done)**: 사용자가 특정 상황에서 완수하고자 하는 과업.
* **AOS (Adjusted Opportunity Score) / DOS (Discovered Opportunity Score)**: 사용자 혁신기회 지표. 수치가 높을수록 우선적으로 해결해야 할 핵심 Pain Point를 의미함.
* **Validator**: 기능 개발 전 요구사항이나 명제가 타당한지 검증하는 단계나 기준.
* **진주 스탬프 맵**: 학습자가 스스로 선택하여 완료한 레슨의 궤적을 기록하고 시각화하는 인지 장치 (순서 강제 없음).
* **원칙 5 (1편=1교안=1장)**: 커리큘럼의 모듈화 완결성을 뜻하는 원칙으로, 각 레슨은 단일 PDF 교안을 가짐.

### 1.4 References (REF-XX)
* **REF-01**: PRD_경제판단력교과서_Final.md (MVP 기획 최종본, v0.5, 2026-04-24 업데이트).

### 1.5 Constraints and Assumptions
* **CON-01 (법적/운영 제약)**: 개인사업자 체제로 운영되며 법인 설립은 배제함 (ADR-001).
* **CON-02 (라이선스 제약)**: 모든 콘텐츠는 CC BY-NC-SA 4.0 라이선스를 기본 적용함 (ADR-002).
* **CON-03 (인프라 제약)**: 영상 호스팅은 유튜브를 단독으로 사용하며 플랫폼 종속성을 수익 창출 통로로 역이용함 (ADR-005).
* **CON-04 (학습 경로 자율성)**: 커리큘럼의 학습 순서를 시스템적으로 강제하지 않으며(부분 공개 금지 폐기), 전적으로 사용자의 자율에 맡김 (ADR-003).
* **ASM-01 (가정)**: 개발 파트너 확보 후 세부 기술 스택(웹 프레임워크, DB 등)을 결정함 (ADR-004).
* **ASM-02 (가정)**: 창업자가 12개월의 Stage 1 기간 동안 프로젝트를 전담할 자원을 확보함.

---

## 2. Stakeholders

| Role (역할) | Responsibility (책임) | Interest (관심사) |
| :--- | :--- | :--- |
| **핵심 학습자 (Q1-A/B/C)** | 제공된 레슨 시청, OX 문제 풀이, 자율적인 학습 경로 개척. | 체계적인 학습 궤적 파악, 후킹 없는 진중한 콘텐츠, 본인 페이스에 맞는 접근성(큰 글씨, 스크립트) 및 세션 재개 기능. |
| **교사 (장은혜)** | 수업 중 콘텐츠 실사용, 1차시 단위 교안 배포 및 활용. | 자료 수집 및 편집 시간을 30분 이하로 단축, 검증된 단일 원전(PDF+QR+개정이력)의 즉각적인 획득. |
| **관리자/창업가** | 시스템 전반의 운영, 콘텐츠 파이프라인 관리, KPI 모니터링. | 서버 비용 통제, 에러 예산 관리, 유튜브 채널 연동 유지, 단일 제작자 페이스 붕괴 방지. |

---

## 3. System Context and Interfaces

### 3.1 External Systems
* **YouTube**: 비디오 콘텐츠의 단독 호스팅, 스트리밍 제공, 임베디드 플레이어 서빙.
* **이메일 발송 SaaS**: 뉴스레터 전송 및 설문조사 이메일 발송 처리.
* **오픈소스 분석 도구**: PII 수집을 최소화한 프라이버시 우선 사용자 이벤트 로깅 및 트래픽 분석.

### 3.2 Client Applications
* **Web Browser (Mobile/Desktop)**: 반응형 웹을 통한 학습자 및 교사 인터페이스 제공. 로컬 스토리지(IndexedDB)를 활용한 오프라인 큐잉 동기화 지원.

### 3.3 API Overview
내부 클라이언트-서버 간 통신을 위한 핵심 REST API 개요입니다. (상세 명세는 Appendix 6.1 참조)
* `GET /api/lesson/{id}`: 레슨 상세 메타데이터 및 3매체 정보 조회.
* `POST /api/progress/save`: 10초 주기 재생 위치 저장 (오프라인 시 로컬 큐잉 후 동기화).
* `POST /api/ox/submit`: OX 문제 답안 제출 및 스탬프 발급 판정.
* `GET /api/stamp/map`: 사용자별 획득 스탬프 이력 및 누적 데이터 조회.
* `GET /api/teacher/kit/{id}`: 특정 레슨의 단일 교안 PDF 획득.

### 3.4 Interaction Sequences
시스템의 핵심 가치를 전달하는 '학습 및 스탬프 획득 플로우'에 대한 시퀀스입니다.

```mermaid
sequenceDiagram
    autonumber
    actor Learner
    participant WebClient
    participant APIServer
    participant Database

    Learner->>WebClient: 1. 레슨 시청 완료 및 OX 체크 제출
    WebClient->>APIServer: 2. POST /api/ox/submit (answers)
    APIServer->>APIServer: 3. 정답 여부 검증 및 멱등성 체크 (5초 룰)
    alt All Correct
        APIServer->>Database: 4. UPDATE progress (ox_completed=true, stamp_earned=true)
        Database-->>APIServer: 5. DB 반영 성공
        APIServer-->>WebClient: 6. {passed: true, stamp_earned: true}
        WebClient-->>Learner: 7. 진주 스탬프 맵 즉시 렌더링 (p95 < 500ms)
    else Incorrect
        APIServer-->>WebClient: 8. {passed: false, scroll_to_section: "anchor_id"}
        WebClient-->>Learner: 9. 오답 스크립트 위치로 자동 스크롤
    end
```

---

## 4. Specific Requirements

### 4.1 Functional Requirements

| ID | Source Story | Description | Priority | Acceptance Criteria (AC) |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-FUNC-001** | Story 1 (P1 체계감) | 시스템은 L001~L125 형식의 고유 불변 레슨 ID를 기반으로 커리큘럼 체계를 제공해야 한다. | Must | 레슨 ID 체계로 메타데이터(스크립트, 영상 URL, PDF URL)가 정확히 매핑될 것. |
| **REQ-FUNC-002** | Story 1 (P1 체계감) | 시스템은 학습 완료 시 즉시 갱신되는 진주 스탬프 맵(궤적 기록)을 제공해야 한다. | Must | 임의 레슨 완료/OX 통과 시 스탬프 렌더링 응답이 p95 500ms 이내일 것. 체류 시간은 15~60초일 것. |
| **REQ-FUNC-003** | Story 1 (P1 체계감) | 시스템은 OX 제출 요청에 대해 5초 내 재전송 시 멱등성을 보장해야 한다. | Must | 중복 제출에 의한 중복 스탬프 발급 건수가 0건일 것. |
| **REQ-FUNC-004** | Story 2 (P5/P4 신뢰) | 시스템은 배포 전 후킹성 어휘(숫자 약속, 자극어)를 차단하는 린터 파이프라인을 실행해야 한다. | Must | 정규식+LLM 기반 금지어 린터 통과율 100% 필수. 린터 우회 리포트 > 5% 시 배포 자동 중단 기능. |
| **REQ-FUNC-005** | Story 3 (P14/P13 교사) | 시스템은 교사 모드에서 영상 링크, QR코드, OX 문항, 개정 이력이 통합된 단일 PDF를 제공해야 한다. | Must | PDF 다운로드 시 파일 수신 p95 2초 이하. PDF 1페이지에 출처/갱신일 100% 포함. |
| **REQ-FUNC-006** | Story 3 (P14/P13 교사) | 시스템은 구버전 PDF URL로 접근 시 최신 버전 PDF로 301 리디렉션 해야 한다. | Must | 구버전 직접 노출 0건을 보장할 것. |
| **REQ-FUNC-007** | Story 4 (P16 단편화) | 시스템은 시청 중인 레슨의 재생 위치를 10초 간격으로 백엔드에 저장해야 한다. | Must | 재개 시 마지막 저장 대비 오차 5초 이하. 2기기 동시 재생 시 Last-Write-Wins 적용. |
| **REQ-FUNC-008** | Story 4 (P16 단편화) | 오프라인 발생 시 재생 위치와 이벤트를 IndexedDB에 로컬 큐잉하고 재연결 시 1분 내 동기화해야 한다. | Must | 네트워크 단절 복원 후 데이터 유실률 < 0.1%. |
| **REQ-FUNC-009** | Story 5 (P15 접근성) | "글로 읽기" 및 "큰 글씨" 토글 시 14~28px 조절과 WCAG AA 색 대비를 충족하는 텍스트 뷰를 렌더링해야 한다. | Must | 매체 전환 응답 시간 p95 300ms 이하. 200% 확대 시 가로 스크롤 발생 0건. |
| **REQ-FUNC-010** | Should Have 근거 | 시스템은 사용자 가입/등록 시 이메일을 연동하여 뉴스레터 SaaS로 직접 유입 경로를 제공해야 한다. | Should | 외부 이메일 SaaS API 연동 정상 작동 및 PII 수집 최소화(이메일, 닉네임만) 준수. |

### 4.2 Non-Functional Requirements

| ID | Category | Description | Target Metric/SLA |
| :--- | :--- | :--- | :--- |
| **REQ-NF-001** | 성능 (Performance) | LCP 기반 SaaS 페이지 초기 렌더링 시간. | p95 ≤ 1.5초. |
| **REQ-NF-002** | 성능 (Performance) | 유튜브 임베디드 영상 재생 시작 지연 시간. | p95 ≤ 2.0초. |
| **REQ-NF-003** | 가용성 (Availability) | SaaS 서비스 전체 월 단위 가용성 목표치 (유튜브 플랫폼 자체 장애 제외). | 월 가용성 ≥ 99.5% (월 최대 216분 다운타임 허용). |
| **REQ-NF-004** | 신뢰성 (Reliability) | 핵심 트랜잭션 (로그인, 시청, OX, 스탬프, PDF 다운로드) 오류율. | 오류율 ≤ 0.5% (MAU 100만 기준 월 최대 5,000건 허용). |
| **REQ-NF-005** | 복구성 (Disaster Recovery)| 학습 진도 데이터 복구 목표 (RPO) 및 SaaS 서비스 복구 시간 (RTO). | RPO ≤ 24시간, RTO ≤ 4시간. |
| **REQ-NF-006** | 보안 (Security) | 암호화 및 개인 식별 정보 처리 규정. | 패스워드 bcrypt 단방향 해시, 모든 로깅의 개인 식별 해제(Pseudonymization). |
| **REQ-NF-007** | 비용 (Cost Limit) | 서버, CDN, DB 운영 유지보수 비용 상한선 설정. | 연 300~1,000만원 (월 25~80만원) 이내. |
| **REQ-NF-008** | 모니터링 (Monitoring) | Severity 1 (Critical: 가용성 <99.0% 또는 오류 >2%) 발생 시 SLA 대응. | 즉시 푸시/알림. 15분 내 응답 및 1시간 내 완화 시작. |
| **REQ-NF-009** | 접근성 (Accessibility) | Stage 0 배포 전 axe-core 기반 접근성 자동화 체크리스트 통과율. | CI 파이프라인에서 체크리스트 100% 만족 시 배포 허용. |
| **REQ-NF-010** | 에러 예산 (Error Budget) | 에러 예산 소진도에 따른 배포 정책 자동화 제어. | 월 예산 80% 소진 시 경고(기능 출시 검토), 100% 소진 시 기능 배포 동결. |

---

## 5. Traceability Matrix

| Story ID | Requirement ID | Test Case ID |
| :--- | :--- | :--- |
| Story 1 (P1 체계감) | REQ-FUNC-001 | TC-001 (레슨 ID 매핑 정합성 검증) |
| Story 1 (P1 체계감) | REQ-FUNC-002 | TC-002 (스탬프 응답 속도 부하 테스트 k6) |
| Story 1 (P1 체계감) | REQ-FUNC-003 | TC-003 (동시 전송 시 멱등성 보장 테스트) |
| Story 2 (P5/P4 신뢰) | REQ-FUNC-004 | TC-004 (금지어 포함 콘텐츠 CI/CD 파이프라인 차단 테스트) |
| Story 3 (P14 교사) | REQ-FUNC-005 | TC-005 (PDF 생성 및 메타데이터 자동 삽입 검증) |
| Story 3 (P14 교사) | REQ-FUNC-006 | TC-006 (구버전 URL 접근 시 301 리디렉션 HTTP 상태 검증) |
| Story 4 (P16 단편화)| REQ-FUNC-007 | TC-007 (재개 위치 복원 오차율 및 Last-Write-Wins 검증) |
| Story 4 (P16 단편화)| REQ-FUNC-008 | TC-008 (오프라인 상태 IndexedDB 저장 및 온라인 전환 시 동기화 테스트) |
| Story 5 (P15 접근성)| REQ-FUNC-009 | TC-009 (매체 전환 지연 시간 및 브라우저 확대 시 레이아웃 깨짐 검증) |
| Should Have | REQ-FUNC-010 | TC-010 (이메일 수집 및 외부 뉴스레터 API 페이로드 로깅 검증) |

---

## 6. Appendix

### 6.1 API Endpoint List
| Endpoint | Method | Input (Payload/Query) | Output (Response) | Constraints/Notes |
| :--- | :--- | :--- | :--- | :--- |
| `/api/lesson/{id}` | GET | `lesson_id` (Path) | JSON: 유튜브 ID, 스크립트 텍스트, PDF URL, 개정이력. | 인증 선택적 허용 (미로그인 시 스탬프 기록 비활성화). |
| `/api/progress/save` | POST | `{lesson_id, position_sec}` | `{ok: bool}`. | 10초 간격 내 요청은 서버에서 병합 처리. |
| `/api/ox/submit` | POST | `{lesson_id, answers[]}` | `{passed: bool, stamp_earned: bool, scroll_to_section: string}`. | 5초 내 재요청 시 멱등 처리 수행. |
| `/api/stamp/map` | GET | `user_id` (Auth token) | Array of completed `lesson_id`. | 1분 캐시 적용. |
| `/api/teacher/kit/{id}` | GET | `lesson_id` (Path) | PDF File stream (Inline). | 최신 개정본 서빙. 구버전은 301 처리. |
| `/api/teacher/feedback` | POST| `{lesson_id, will_reuse, comment}`| `{ok: true}`. | 인증 필수, 교사 KPI 누적용. |
| `/api/survey/submit` | POST | `{survey_id, answers{}}` | `{ok: true}`. | 분기 1회 제한 방어 로직 적용. |

### 6.2 Entity & Data Model
시스템의 핵심 데이터 모델 구조입니다.

| Entity | Primary Key | Foreign Keys | Key Attributes | Constraints & Notes |
| :--- | :--- | :--- | :--- | :--- |
| **USER** | `id` (uuid) | - | `email`, `nickname`, `role`, `accessibility_mode`, `media_preference`, `created_at` | 이메일 기반 Unique 보장. 최소 PII 원칙 준수. |
| **LESSON** | `lesson_id` (string) | `module_id` | `title`, `youtube_video_id`, `script`, `pdf_kit_url`, `revision_last_updated`, `revision_notes` | ID 형식 'L001'. 단일 PDF URL 필수 보유. 변경 불가 원칙. |
| **LESSON_PROGRESS** | `id` (uuid) | `user_id`, `lesson_id` | `last_position_sec`, `ox_completed`, `stamp_earned`, `updated_at` | `last_position_sec`은 10초 간격 갱신. |
| **STAMP** | `id` (uuid) | `user_id`, `lesson_id` | `earned_at` | 진주 스탬프 맵 렌더링의 원천 데이터. |
| **TEACHER_KIT** | `lesson_id` | - | `pages`, `revision_log_page_url` | 1레슨=1교안 구조 강제 매핑 테이블. |
| **TEACHER_FEEDBACK** | `id` (uuid) | `teacher_id`, `lesson_id` | `used_in_class`, `will_reuse`, `comment`, `reported_at` | 교사 재사용률 목표 (북극성 KPI) 추적용 테이블. |
| **SURVEY_RESPONSE** | `id` (uuid) | `user_id` | `survey_id`, `answers` (JSON), `submitted_at` | 분기 단위 학습자 체감 변화 추적용. |

### 6.3 Detailed Interaction Models
교사 모드의 '단일 교안 PDF 생성 및 장애 대응' 플로우입니다 (Story 3 AC5, AC6 기반).

```mermaid
sequenceDiagram
    autonumber
    actor Teacher
    participant WebClient
    participant APIGateway
    participant PDFService
    participant Cache/DB

    Teacher->>WebClient: 1. 구버전 PDF 다운로드 링크 클릭
    WebClient->>APIGateway: 2. GET /api/teacher/kit/L005?version=1.0
    APIGateway->>Cache/DB: 3. 레슨 L005의 최신 메타데이터 확인
    Cache/DB-->>APIGateway: 4. 최신 버전 v2.0 정보 반환
    APIGateway-->>WebClient: 5. 301 Redirect to /api/teacher/kit/L005?version=2.0
    WebClient->>APIGateway: 6. GET 요청 재수행 (v2.0)
    APIGateway->>PDFService: 7. 최신 교안 생성 요청
    alt PDF 생성 성공
        PDFService-->>APIGateway: 8. 생성된 최신 PDF 스트림 반환
        APIGateway-->>WebClient: 9. HTTP 200 OK (PDF Data)
        WebClient-->>Teacher: 10. 파일 다운로드 (p95 < 2초)
    else PDF 생성 서버 오류 (500)
        PDFService-->>APIGateway: 11. Error 500
        APIGateway->>Cache/DB: 12. 사전에 스토리지에 백업된 캐시 버전 요청
        Cache/DB-->>APIGateway: 13. 캐시 PDF 반환
        APIGateway-->>WebClient: 14. HTTP 200 OK (Cache PDF) 및 내부 에러 로깅 수행
    end
```