# MVP 개발 목표 적절성 종합 검토 보고서
## 난이도 · 가능성 · 효율성 3축 통합 분석 + SRS v1.5 수정 지시 전수

**Document ID**: REPORT-MVP-001
**Revision**: 1.1 (2026-04-25)
**대상 문서**: `SRS_경제판단력교과서_v1.4.md` · `Plan_SRS_v1.4_NextJS_Stack_Transition.md` · `PRD_경제판단력교과서_Final.md (v0.5)`
**독자 프로파일**: 3개월 개발 경험 + 3년차 IT 기획 직무 · 완전 바이브코딩 기반 MVP 개발자
**본 문서의 역할**: 검토 결론 + 수정 지시를 한 문서에 통합. Ella가 이 문서 하나만 열고 SRS v1.4를 v1.5로 직접 수정할 수 있도록 구성.
**원본 파일명 의도**: "MVP-개발목표-적절성-종합-검토(난이도/가능성/효율성)-보고서.md" — 리눅스 파일명 규칙상 슬래시(`/`)를 언더스코어(`_`)로 치환.

---

## 0. 한 줄 결론

**SRS v1.4는 "완성형 목표 사양"으로서는 정밀하나, 바이브코딩 MVP 초기 2~4주 범위로는 약 25%가 구조적으로 초과한다.** 요구사항 범위는 유지하되 **각 REQ에 MVP-IN/SOFT/DEFER 라벨을 병기**하고, **파일럿을 Alpha/Private Beta/Closed Beta/Public Pilot 4구간으로 세분화**하며, **외부 의존을 10개 → 5개로 단계적 투입**하면 독자 프로파일로 Stage 1 완주 가능성이 70% → 90%로 상향된다. 연 예상 비용은 CON-07(120만원) 한도의 70~75% 수준.

---

## Part I · 개발 난이도 및 구현 가능성 검토

### I.1 요구사항 3단계 난이도 분류

| 단계 | 비중 | 의미 | 독자에게의 실제 공수 |
|---|---|---|---|
| **L1** 바이브코딩 자연 생성 | 약 60% | Cursor/Claude Code가 Next.js+Prisma+Supabase+shadcn/ui 조합에서 보일러플레이트 수준 생성 | REQ당 10분~2시간 |
| **L2** 생성은 되나 디버깅 공수 큼 | 약 25% | AI가 코드는 짜나 엣지 케이스·타이밍·환경차 본인 검증 필요 | REQ당 반나절~2일 |
| **L3** 바이브코딩 근본 한계 | 약 15% | 통계·SRE·수동 QA·운영 판단 등 도메인 전문성 요구 | 외부 도움 또는 Public Pilot 이후로 이관 |

### I.2 L2 영역 주요 지점

| REQ | 문제 상황 예상 | 예상 소요 |
|---|---|---|
| REQ-FUNC-005, 025 IndexedDB 오프라인 큐 + 재연결 동기화 | 손실 <0.1% 엣지 케이스. Service Worker 학습 곡선. 배포 환경에서만 터지는 타이밍 버그 | 2~3일 |
| REQ-FUNC-021 재개 오차 ≤5초 | AI가 throttle/debounce 놓치고 생성. 100회 QA 시나리오 중 실제 실패 재현 어려움 | 1~2일 |
| REQ-FUNC-024 다기기 LWW + 알림 배너 | Supabase Realtime 또는 SSE 학습. 이벤트 수신 정책·디바이스 식별 결정 | 2~4일 |
| REQ-FUNC-007 후킹 린터 Gemini 2차 검증 | **프롬프트 엔지니어링 품질이 결과 품질 결정**. AI 자동 생성 한계 | 3~5일 |
| PDF 한글 폰트 embedding | `@react-pdf/renderer` 한글 폰트 실측. Vercel Functions 번들 50MB 제한 충돌 | 1~2일 |
| Supabase RLS 정책 | 로컬 SQLite와 배포 환경 행동 차이. 로컬 OK → 배포 권한 오류 | 1~3일 |

### I.3 L3 영역 — 바이브코딩 한계

| REQ | 바이브코딩이 왜 안 되는가 |
|---|---|
| EXP-1~4 통계 실험 (α=0.05, Power 0.8, 카이제곱, 95% CI) | 통계학 도메인 지식. 설계 타당성 판단은 본인 몫 |
| k6 부하 테스트 p95 실측 | DSL 학습 + 결과 병목 식별 + 최적화 판단 |
| 월 가용성 99.5% 실제 운영 보장 | SRE 실전 경험 영역 |
| Sev1~3 SLA (15분/1시간/24시간) | 혼자 운영 시 24/7 알림 태세 불가능 |
| 접근성 NVDA 수동 QA | 스크린 리더 실사용. axe-core 자동만으로 커버 불가 |
| 교사 사전-사후 설문 운영 (n≥10) | 비기술이나 모집·운영 공수 큼 |

### I.4 독자 프로파일 강점과 제약

| 영역 | 강점 | 제약 |
|---|---|---|
| 요구사항 독해·우선순위 조정 | ★★★★★ | — |
| KPI 정의·이해관계자 커뮤니케이션 | ★★★★★ | — |
| 문서 작성·구조화 | ★★★★ | — |
| 실제 구현 공수 감각 | ★★ | SRS가 과도하게 치밀해 보이게 하는 근본 원인 |
| 기술적 디버깅 (배포·네트워크·보안) | ★ | 3개월 경험으로 RLS·CORS·Cold start 첫 조우 |
| 도메인 전문성 (통계·SRE·접근성 QA) | ★ | 바이브코딩으로 대체 불가 |

---

## Part II · 시스템 및 비용 효율성 3축 검토

### II.1 축 1 · 개발 속도

#### II.1.1 현재 SRS 그대로 구현 시 공수 추정

| 단계 | L1 (60%) | L2 (25%) | L3 (15%) | 합계 |
|---|---|---|---|---|
| 독자 + 바이브코딩 | 3~4주 | 4~6주 | 8~12주 or 외부 도움 | **15~22주** |
| PRD §8.1 Alpha 목표 | — | — | — | **2주** |
| 갭 | — | — | — | **7.5~11배 초과** |

#### II.1.2 개발 속도 개선 포인트

| 개선 | REQ 영향 | 시간 절감 |
|---|---|---|
| IndexedDB 오프라인 큐 → React Query Optimistic UI 대체 | REQ-FUNC-005, 025 | 2~3일 |
| k6 부하 테스트 MVP 제외 | TC-NF-001, 003, 004 | 3~5일 |
| 통계 실험 설계 MVP 전량 제외 | EXP-1~4 | 1~2주 |
| Severity Sev1~3 → Sentry 기본 알림 1종 | REQ-NF-027~029 | 1~2일 |
| PDF 구버전 301 → MVP 최신만 | REQ-FUNC-017 | 1일 |
| 후킹 린터 → MVP 정규식만, Gemini는 Closed Beta | REQ-FUNC-007 | 3~5일 |
| NVDA 수동 QA → Closed Beta | REQ-FUNC-031 | 1주 |
| 교사 사전-사후 설문 → Public Pilot | REQ-FUNC-014 | 2~3주 |
| KPI 수치 판정 유보 | REQ-NF-040~047 | 지속 |

**누적 시간 절감 약 8~12주 → Alpha 4주 현실적**

### II.2 축 2 · 외부 연동 및 기술 스택

#### II.2.1 외부 의존 10개 재평가

| # | 외부 시스템 | 유형 | MVP 필수도 | vendor lock-in | 권고 |
|---|---|---|---|---|---|
| 1 | Vercel Platform | 폐쇄 SaaS | 필수 | 중 | **Alpha 유지** |
| 2 | Supabase | 오픈소스 기반 | 필수 | 저 | **Alpha 유지** |
| 3 | YouTube | 폐쇄 | 필수 | 높음 (ADR-005 수용) | **Alpha 유지** |
| 4 | Google Gemini API | 폐쇄 | Closed Beta 이후 | 중 | **Closed Beta 투입** |
| 5 | Resend | 폐쇄 | Alpha 이후 | 낮음 | **Private Beta 투입** |
| 6 | Vercel Analytics | 폐쇄 | 선택 | 낮음 | **MVP 제외** (Supabase 쿼리 대체) |
| 7 | Plausible | 오픈소스 Self-Host | 선택 | 없음 | **Public Pilot 검토** |
| 8 | Google Fonts CDN | 무료 (SIL OFL 1.1) | PDF 필수 | 없음 | **Alpha 유지** |
| 9 | GitHub Actions | 폐쇄 Free | MVP 최소 | 낮음 | **Alpha 유지** (axe+Lighthouse만) |
| 10 | Sentry Free | 오픈소스 기반 | 선택 | 낮음 | **Public Pilot 투입** (MVP는 Vercel Logs) |

#### II.2.2 단계별 외부 의존 수

| 단계 | 외부 의존 수 | 구성 |
|---|---|---|
| Alpha | **5개** | Vercel, Supabase, YouTube, Google Fonts, GitHub Actions |
| Private Beta | 6개 | + Resend |
| Closed Beta | 7개 | + Gemini |
| Public Pilot | 9~10개 | + Sentry, + Plausible/Vercel Analytics |

#### II.2.3 복잡성 체감 비교

| 시나리오 | API key 수 | 환경 변수 수 | vendor 장애 대응 포인트 |
|---|---|---|---|
| 현 SRS 그대로 | 7~8개 | 15~20개 | 10개 벤더 |
| 본 축소안 MVP | **3~4개** | **7~10개** | **3개 벤더** |

### II.3 축 3 · 운영 소요 비용

#### II.3.1 Free tier 실제 한도와 SOM 300~1,000명 대비

| 서비스 | Free 한도 | Stage 1 예상 (MAU 500) | 여유 |
|---|---|---|---|
| Vercel Hobby | Function invocations 100K/월 | 15만~30만/월 | **초과 → Pro 전환 필요** |
| Vercel Hobby | Bandwidth 100GB/월 | 20~40GB | 충분 |
| Supabase Free | DB 500MB | 100~200MB | 충분 |
| Supabase Free | Storage 1GB | 50~150MB (PDF 10~25편) | 충분 |
| Supabase Free | Egress 2GB/월 | 3~5GB | **초과 임박** |
| Gemini Free | 분당 60 req | 1일 10~20 req | 충분 |
| Resend Free | 3,000 emails/월 | 1,500~2,500 | 충분 |
| GitHub Actions Free | 2,000분/월 | 150~300분 | 충분 |

#### II.3.2 Stage 1 12개월 누적 비용

| 구간 | 기간 | 구성 | 월 비용 | 구간 누적 |
|---|---|---|---|---|
| Alpha | 4주 | Vercel Hobby + Supabase Free + 도메인 | ~5천원 | 5천원 |
| Private Beta | 6주 | + Resend Free | 5천원 | 7.5천원 |
| Closed Beta 전반 | 4주 | + Gemini Free | 5천원 | 5천원 |
| Closed Beta 후반 | 4주 | Vercel Pro 전환 | ≈3만원 | 3만원 |
| Public Pilot | 8개월 | + Supabase Pro + Resend Pro | ≈9만원 | **72만원** |
| **12개월 총계** | | | | **≈ 85~90만원** |

CON-07 (연 120만원) 내 약 70~75% 수준.

#### II.3.3 추가 비용 최적화 여지

1. Vercel Pro 전환 시점을 Public Pilot 초입까지 지연 (월 3만원 × 1~2개월 절감)
2. Supabase Pro 전환 트리거를 MAU 800으로 상향
3. Cloudflare Registrar 원가 도메인 (연 1~1.5만원)
4. PDF 캐시를 Vercel Edge Cache만 활용 (Supabase egress 절감)

→ 최적화 시 **연 70~75만원 수준**까지 하향

---

## Part III · Option A 라벨 분류 결과

### III.1 라벨 정의

| 라벨 | 의미 | 진입 시점 |
|---|---|---|
| **✅ MVP-IN** | Alpha 단계 내 구현 필수 | Alpha 완료까지 |
| **🟡 MVP-SOFT** | Alpha best-effort, Private/Closed Beta 검증 | Closed Beta 진입까지 |
| **⏸️ MVP-DEFER** | Public Pilot 이후로 이관 | Public Pilot 이후 |

### III.2 분류 요약

| 라벨 | REQ-FUNC | REQ-NF | 합계 |
|---|---|---|---|
| ✅ MVP-IN | 18 | 20 | **38** |
| 🟡 MVP-SOFT | 15 | 17 | **32** |
| ⏸️ MVP-DEFER | 9 | 15 | **24** |
| 합계 | 42 | 52 | 94 |

전수 분류는 Appendix A·B 참조.

### III.3 Story별 구현 순서

| 진입 시점 | 구현 Story | 누적 REQ |
|---|---|---|
| Alpha | Story 1 (박지훈) · Story 4 (오세은 · 축소) | ≈15개 |
| Private Beta | + Story 3 (장은혜 교안 PDF) | ≈22개 |
| Closed Beta | + Story 5 (한정숙 매체·접근성) + Story 2 정규식 | ≈35개 |
| Public Pilot | + Story 2 Gemini 2차 + EXP 실험 + KPI 판정 | 42개 |

---

## Part IV · 파일럿 단계 축소 결정

### IV.1 기존 PRD §8.1

| 단계 | 기간 | 대상 | 범위 |
|---|---|---|---|
| Alpha | 2주 | 지인 5 + 교사 3 | 핵심 플로 전체 |
| Closed Beta | 1~2개월 | 학습자 50 + 교사 10 | AC 충족 실측 |
| Public Pilot | 잔여 | 자발 유입 | 북극성 검증 |

**문제**: Alpha 2주에 5개 Story 전부 요구 → 난이도 불일치.

### IV.2 축소 결정 (4구간)

| 단계 | 기간 | 대상 | 구현 Story | Exit 조건 |
|---|---|---|---|---|
| **Alpha** | 4주 | 창업자 + 지인 2~3명 | Story 1 + Story 4 축소 | 스탬프 루프 + 재개 기본. axe CI 통과 |
| **Private Beta** (신설) | 6주 | 지인 학습자 10~15 + 지인 교사 2~3 | + Story 3 | 교안 PDF 품질 수용. 교사 재사용 의사 1건 |
| **Closed Beta** | 8주 | 학습자 50 + 교사 10 | + Story 5 + Story 2 정규식 | AC 실측 완료. 기준선 확정 |
| **Public Pilot** | 잔여 ~34주 | 자발 유입 | + Story 2 Gemini + EXP-1~4 | 북극성 KPI 300명 경로 |

합계 52주 ≈ 12개월 (Stage 1 유지).

### IV.3 단계 진입 게이트

| 다음 단계 | 게이트 |
|---|---|
| Alpha → Private Beta | MVP-IN 38건 완료. Story 1·4 E2E 1회 통과 |
| Private Beta → Closed Beta | Story 3 PDF 제공. 재사용 의사 교사 1명 확보 |
| Closed Beta → Public Pilot | 기준선 4주 확정. AC 임계치 80% 달성. Sev2 이상 0건 |

### IV.4 PRD v0.6 정합화 필요

본 축소안이 SRS에 반영되더라도 PRD v0.5 §8.1과 수치 불일치가 생긴다. 다음 PRD 분기 개정 시 §8.1을 4구간으로 재정의 필요.

---

## Part V · 결정 사항 요약

| 영역 | 결정 |
|---|---|
| 구현 범위 관리 | **Option A 채택** — 각 REQ에 라벨 컬럼 직접 병기 (방식 A) |
| 파일럿 단계 | **4구간 세분화** — Alpha(4주) / Private Beta(6주) / Closed Beta(8주) / Public Pilot(34주) |
| 외부 의존 | **10 → 5 → 6 → 7 → 9+** 단계적 증설 |
| 비용 | Free 조합 출발. 연 85~90만원 (CON-07 내 여유 25~40%) |
| 개발 속도 | L2 영역 축소 + L3 전량 이관 → Alpha 4주 달성 가능 |
| PRD v0.6 정합화 | 파일럿 단계 재정의·비용 수치·ADR-004 확정 반영 예정 (분기 개정) |

---

## Part VI · SRS v1.4 → v1.5 수정 지시 전수

**본 Part는 Ella가 SRS_경제판단력교과서_v1.4.md를 열고 직접 편집할 때 사용하는 수정 명세다.** 각 항목은 "어느 섹션의 무엇을 어떻게 바꿀 것인가"를 구체 지시한다.

### VI.1 수정 범주 요약

| # | 수정 범주 | 영향 섹션 | 작업 난이도 |
|---|---|---|---|
| A | **Revision 헤더 갱신** | 문서 상단 | 1분 |
| B | **§1.2 Scope 확장** — 파일럿 4구간 추가 | 1개 섹션 | 5분 |
| C | **§3.1 External Systems 갱신** — "투입 시점" 컬럼 추가 | 1개 표 | 3분 |
| D | **§4.1 Functional Requirements 라벨 병기** — 8개 하위 표 전부 | 8개 표, 42행 | 20~30분 |
| E | **§4.2 Non-Functional Requirements 라벨 병기** — 8개 하위 표 전부 | 8개 표, 52행 | 20~30분 |
| F | **§6.6 리스크 등록부 갱신** — 파일럿 단계별 위험 노출 주석 | 1개 표 | 3분 |
| G | **Appendix 신설** — MVP-IN 체크리스트 | 신규 섹션 | 10분 |
| H | **부록 Z 변경 이력 추가** — Rev 1.5 행 + 관리 규정 번호 | 2곳 | 2분 |

총 예상 작업 시간: **60~85분**.

### VI.2 수정 항목 A · Revision 헤더 갱신

**위치**: 문서 최상단

**수정 전**
```
Document ID: SRS-001
Revision: 1.4
Date: 2026-04-25
Standard: ISO/IEC/IEEE 29148:2018
```

**수정 후**
```
Document ID: SRS-001
Revision: 1.5
Date: 2026-04-25
Standard: ISO/IEC/IEEE 29148:2018
```

### VI.3 수정 항목 B · §1.2 Scope 확장 — 파일럿 4구간 추가

**위치**: §1.2.2 Out-of-Scope 표 바로 다음에 신규 하위 섹션 §1.2.3 추가

**추가 블록 전문**

```
#### 1.2.3 Stage 1 파일럿 단계 정의 (4구간)

PRD v0.5 §8.1의 Alpha 2주·Closed Beta 1~2개월·Public Pilot 잔여 3단계를 4구간으로 재정의한다. 본 재정의는 PRD v0.6 승격 시 원천 문서 정합화 대상이다.

| 단계 | 기간 | 대상 | 구현 Story 범위 | Exit 게이트 |
|---|---|---|---|---|
| **Alpha** | 4주 | 창업자 + 지인 2~3명 | Story 1 (박지훈) + Story 4 축소 (오세은) | MVP-IN 38건 완료 · Story 1·4 E2E 1회 통과 · axe CI 통과 |
| **Private Beta** (신설) | 6주 | 지인 학습자 10~15 + 지인 교사 2~3 | + Story 3 (장은혜 교안 PDF) | Story 3 교안 PDF 단일 원전 제공 · 교사 재사용 의사 1건 이상 |
| **Closed Beta** | 8주 | 학습자 50 + 교사 10 | + Story 5 (한정숙) + Story 2 정규식 1차 | AC 수치 실측 완료 · 기준선 4주 확정 · Sentry Sev2 이상 0건 |
| **Public Pilot** | 잔여 ~34주 | 자발 유입 | + Story 2 Gemini 2차 + EXP-1~4 실험 + KPI 판정 + Sev SLA 엄격 | 북극성 KPI 300명 경로 확인 |

각 REQ는 §4.1/§4.2의 **라벨 컬럼** (✅ MVP-IN / 🟡 MVP-SOFT / ⏸️ MVP-DEFER) 에 따라 단계별 구현 시점이 결정된다.
```

### VI.4 수정 항목 C · §3.1 External Systems — "투입 시점" 컬럼 추가

**위치**: §3.1 External Systems 표

**수정 지시**: 기존 표의 컬럼(외부 시스템·역할·의존 방식·SLO 포함 여부·근거) 중 **SLO 포함 여부와 근거 사이에 "투입 시점" 컬럼**을 추가하고 다음 값을 입력.

| 외부 시스템 | 투입 시점 |
|---|---|
| YouTube | **Alpha** |
| Vercel Platform | **Alpha** |
| Supabase | **Alpha** |
| Google Gemini API | **Closed Beta** |
| Resend | **Private Beta** |
| Plausible / Vercel Analytics | **Public Pilot** (선택) |
| Google Fonts CDN | **Alpha** |
| GitHub Actions | **Alpha** (axe + Lighthouse만. 나머지는 Closed Beta) |
| Sentry (Free) | **Public Pilot** |

**표 하단에 주석 추가**

```
**단계별 투입 원칙**: 외부 의존은 10개 → Alpha 5개 → Private Beta 6개 → Closed Beta 7개 → Public Pilot 9~10개로 단계적 증설한다. 초기 vendor lock-in 노출 최소화 + 단일 제작자 운영 부담 경감 (CON-08).
```

### VI.5 수정 항목 D · §4.1 Functional Requirements — 라벨 컬럼 추가

**수정 지시**: §4.1.1~§4.1.8의 8개 하위 표 전부에 대해 기존 컬럼 (ID · 요구사항 · Source · Priority · Acceptance Criteria) 중 **Priority 뒤에 "MVP 라벨" 컬럼**을 추가.

**§4.1 서두에 표기 규칙 주석 추가**
```
**MVP 라벨 표기 (§1.2.3 파일럿 4구간 정의 참조)**
- ✅ MVP-IN: Alpha 구현 필수
- 🟡 MVP-SOFT: Alpha best-effort, Private/Closed Beta 검증
- ⏸️ MVP-DEFER: Public Pilot 이관
```

아래 표가 42개 REQ-FUNC 전체의 라벨 값. 각 REQ의 행에 동일 라벨을 병기.

#### D.1 §4.1.1 Story 1 (박지훈 · 스탬프 맵)

| ID | 라벨 | 보충 설명 (라벨 옆 셀에 추가) |
|---|---|---|
| REQ-FUNC-001 | ✅ MVP-IN | — |
| REQ-FUNC-002 | ✅ MVP-IN | 실패율 수치 판정은 🟡 |
| REQ-FUNC-003 | 🟡 MVP-SOFT | Resend 투입(Private Beta) 이후 |
| REQ-FUNC-004 | ⏸️ MVP-DEFER | 체류 시간 분포 측정은 Public Pilot |
| REQ-FUNC-005 | 🟡 MVP-SOFT | MVP는 IndexedDB 단순 큐. 손실 <0.1%는 Closed Beta |
| REQ-FUNC-006 | ✅ MVP-IN | Prisma @@unique + P2002 (§1.5.1.1 Option B) |

#### D.2 §4.1.2 Story 2 (이수민 · 후킹 금지)

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-FUNC-007 | ✅ MVP-IN (정규식 1차) / 🟡 MVP-SOFT (Gemini 2차) | Alpha는 정규식만. Gemini는 Closed Beta |
| REQ-FUNC-008 | 🟡 MVP-SOFT | 자막 키워드 매칭. 편집 QA는 Closed Beta |
| REQ-FUNC-009 | 🟡 MVP-SOFT | 세그먼트 완시청률 측정은 Closed Beta |
| REQ-FUNC-010 | 🟡 MVP-SOFT | 퍼널 리포트 |
| REQ-FUNC-011 | ⏸️ MVP-DEFER | EXP 인프라 필요 |
| REQ-FUNC-012 | ⏸️ MVP-DEFER | 자동 감지 + 알림 체계 |

#### D.3 §4.1.3 Story 3 (장은혜 · 교안 PDF)

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-FUNC-013 | ✅ MVP-IN (Private Beta 진입) | `@react-pdf/renderer` 기본 |
| REQ-FUNC-014 | ⏸️ MVP-DEFER | 교사 사전-사후 설문 n≥10 |
| REQ-FUNC-015 | ✅ MVP-IN | 개정 이력 템플릿 자동 삽입 |
| REQ-FUNC-016 | ⏸️ MVP-DEFER | 10명 판정은 Public Pilot |
| REQ-FUNC-017 | 🟡 MVP-SOFT | MVP는 최신만 제공으로 축소 |
| REQ-FUNC-018 | ⏸️ MVP-DEFER | 2단 캐시 상태 관리 |
| REQ-FUNC-019 | ✅ MVP-IN | `qrcode` npm |

#### D.4 §4.1.4 Story 4 (오세은 · 재개 위치)

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-FUNC-020 | ✅ MVP-IN | Server Action throttle |
| REQ-FUNC-021 | ✅ MVP-IN | 기본 복원. 100회 QA는 🟡 |
| REQ-FUNC-022 | ✅ MVP-IN | 자막 기본 ON 편집 체크리스트 |
| REQ-FUNC-023 | 🟡 MVP-SOFT | 완주율 측정은 Closed Beta |
| REQ-FUNC-024 | 🟡 MVP-SOFT | Realtime/SSE 학습 |
| REQ-FUNC-025 | 🟡 MVP-SOFT | 엣지 케이스 QA |

#### D.5 §4.1.5 Story 5 (한정숙·김성호 · 매체·접근성)

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-FUNC-026 | ✅ MVP-IN | 글로 읽기 토글 |
| REQ-FUNC-027 | 🟡 MVP-SOFT | shadcn/ui 기본 OK. 배포 확인 Closed Beta |
| REQ-FUNC-028 | 🟡 MVP-SOFT | Playwright 커버 |
| REQ-FUNC-029 | ✅ MVP-IN | Tailwind 토글 |
| REQ-FUNC-030 | ⏸️ MVP-DEFER | 수동 QA |
| REQ-FUNC-031 | 🟡 MVP-SOFT | axe로 부분 커버. NVDA 수동은 Public Pilot |
| REQ-FUNC-032 | 🟡 MVP-SOFT | E2E 키보드 |

#### D.6 §4.1.6 콘텐츠 구조 · 라이선스 · 3매체

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-FUNC-033 | ✅ MVP-IN | — |
| REQ-FUNC-034 | ✅ MVP-IN | Prisma NOT NULL |
| REQ-FUNC-035 | ✅ MVP-IN | 유튜브 임베디드만 |
| REQ-FUNC-036 | ✅ MVP-IN | 앵커 스크롤 |
| REQ-FUNC-037 | ✅ MVP-IN | CI 린터 |
| REQ-FUNC-038 | ✅ MVP-IN | ADR-003 |

#### D.7 §4.1.7 뉴스레터·교사 사례 (Should)

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-FUNC-039 | 🟡 MVP-SOFT | Resend 투입 시점 |
| REQ-FUNC-040 | 🟡 MVP-SOFT | TEACHER_FEEDBACK 3개월 누적 이후 |

#### D.8 §4.1.8 Could Have

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-FUNC-041 | ⏸️ MVP-DEFER | Public Pilot |
| REQ-FUNC-042 | ⏸️ MVP-DEFER | Public Pilot |

### VI.6 수정 항목 E · §4.2 Non-Functional Requirements — 라벨 컬럼 추가

**수정 지시**: §4.2.1~§4.2.8의 모든 하위 표에 라벨 컬럼 추가. 기존 컬럼 (ID · 요구사항 · 임계치/예산 · 측정 방법 · 출처) 중 **출처 앞에 "MVP 라벨" 컬럼**을 삽입.

#### E.1 §4.2.1 성능

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-NF-001 영상 재생 p95 ≤2s | 🟡 MVP-SOFT | 유튜브 책임. 측정만 |
| REQ-NF-002 LCP p95 ≤1.5s | ✅ MVP-IN | SSG 기본 충족 |
| REQ-NF-003 스탬프 p95 ≤500ms | 🟡 MVP-SOFT | k6는 Closed Beta |
| REQ-NF-004 PDF p95 ≤2s | 🟡 MVP-SOFT | 캐시 포함 측정 |
| REQ-NF-005 매체 전환 ≤300ms | 🟡 MVP-SOFT | 사실상 즉시 |
| REQ-NF-006 위치 저장 ≤10s | ✅ MVP-IN | 구현 스펙 |

#### E.2 §4.2.2 신뢰성·에러 예산

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-NF-007 가용성 99.5% | 🟡 MVP-SOFT | Vercel·Supabase 기본 SLA. 모니터링만 |
| REQ-NF-008 핵심 오류율 0.5% | 🟡 MVP-SOFT | Sentry 집계. 판정은 Public Pilot |
| REQ-NF-009 OX 실패율 0.5% | ⏸️ MVP-DEFER | 임계 판정 |
| REQ-NF-010 재개 실패율 1% | ⏸️ MVP-DEFER | 임계 판정 |
| REQ-NF-011 RPO 24h | ⏸️ MVP-DEFER | pg_dump Cron은 Closed Beta 후반 |
| REQ-NF-012 RTO 4h | ⏸️ MVP-DEFER | 재해 복구 훈련 |
| REQ-NF-013 에러 예산 자동 전환 | ⏸️ MVP-DEFER | 대시보드 자동화 |

#### E.3 §4.2.3 보안·개인정보

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-NF-014 PII 최소 | ✅ MVP-IN | 스키마 강제 |
| REQ-NF-015 결제 금지 | ✅ MVP-IN | 영구 배제 |
| REQ-NF-016 가명처리 | 🟡 MVP-SOFT | 분석 시 적용. MVP는 user_id 사용 |
| REQ-NF-017 Supabase Auth | ✅ MVP-IN | Supabase Auth 기본 |
| REQ-NF-018 TLS 1.2+ | ✅ MVP-IN | Vercel 자동 |
| REQ-NF-019 세션 관리 | ✅ MVP-IN | Supabase Auth 기본 |
| REQ-NF-020 외부 폰트 최소 | ✅ MVP-IN | Google Fonts만 |
| REQ-NF-021 RBAC | ✅ MVP-IN | Supabase Auth 3역할 |
| REQ-NF-022 감사 로그 90일 | 🟡 MVP-SOFT | Supabase 기본. 90일은 Pro 전환 시 |

#### E.4 §4.2.4 비용

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-NF-023 월 0~10만원 | ✅ MVP-IN | Free 출발 |
| REQ-NF-024 외부 도구 월 ≤30만원 | ✅ MVP-IN | MVP는 거의 0원 |
| REQ-NF-025 신규 기능 10% | 🟡 MVP-SOFT | Alpha는 N/A |
| REQ-NF-026 영상 0원 | ✅ MVP-IN | 유튜브 단독 |

#### E.5 §4.2.5 운영·모니터링

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-NF-027 Sev1 15분 | ⏸️ MVP-DEFER | 24/7 실전 불가 |
| REQ-NF-028 Sev2 1시간 | ⏸️ MVP-DEFER | 동일 |
| REQ-NF-029 Sev3 24시간 | ⏸️ MVP-DEFER | 동일 |
| REQ-NF-030 서버 로그 14일 | ✅ MVP-IN | Vercel Logs 기본 |
| REQ-NF-031 event_log 90일 | 🟡 MVP-SOFT | MVP 30일. Pro 전환 시 90일 |
| REQ-NF-032 대시보드 | 🟡 MVP-SOFT | Supabase + Vercel Logs 조합 |

#### E.6 §4.2.6 접근성

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-NF-033 체크리스트 100% | 🟡 MVP-SOFT | axe 자동 부분 커버 |
| REQ-NF-034 색 대비 4.5:1 | ✅ MVP-IN | shadcn/ui 기본 |
| REQ-NF-035 자막 기본 ON | 🟡 MVP-SOFT | 편집 QA |
| REQ-NF-036 14~28px | 🟡 MVP-SOFT | Tailwind 구현 |
| REQ-NF-037 키보드 100% | ✅ MVP-IN | shadcn/ui 기본 |
| REQ-NF-038 스크린 리더 | ⏸️ MVP-DEFER | NVDA 수동 QA |
| REQ-NF-039 글로 읽기 100% | ✅ MVP-IN | 매체 전환 |

#### E.7 §4.2.7 비즈니스 KPI

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-NF-040 L4 완주자 수 | ⏸️ MVP-DEFER | **측정은 ✅, 300명 판정은 Public Pilot** |
| REQ-NF-041 OX 완료율 | ⏸️ MVP-DEFER | 동일 |
| REQ-NF-042 스탬프 진도율 | ⏸️ MVP-DEFER | 동일 |
| REQ-NF-043 체감 변화 응답률 | ⏸️ MVP-DEFER | 동일 |
| REQ-NF-044 유기적 전파율 | ⏸️ MVP-DEFER | 동일 |
| REQ-NF-045 교안 실사용률 | ⏸️ MVP-DEFER | 동일 |
| REQ-NF-046 교사 재사용 의사 수 | ⏸️ MVP-DEFER | 동일 |
| REQ-NF-047 접근성 충족률 | ⏸️ MVP-DEFER | NVDA QA 이후 |

#### E.8 §4.2.8 확장성·유지보수성

| ID | 라벨 | 보충 설명 |
|---|---|---|
| REQ-NF-048 레슨 1~125 확장 | ✅ MVP-IN | 스키마 기본 |
| REQ-NF-049 PDF 캐시 95% | ⏸️ MVP-DEFER | 실측 Public Pilot |
| REQ-NF-050 CI 자동화 | ✅ MVP-IN (axe+Lighthouse 2종) / 🟡 MVP-SOFT (나머지) | Alpha는 2종. 나머지 Closed Beta |
| REQ-NF-051 레슨 1편 30분 | ⏸️ MVP-DEFER | 실측 Closed Beta 후반 |
| REQ-NF-052 lesson_id 불변 | ✅ MVP-IN | 스키마 제약 |

### VI.7 수정 항목 F · §6.6 리스크 등록부 — 파일럿 단계별 노출 시점 주석

**수정 지시**: 기존 R1~R10 표의 오른쪽에 **"위험 노출 시점"** 컬럼을 추가하여 각 리스크가 어느 파일럿 단계에서 활성화되는지 명시.

| # | 위험 노출 시점 |
|---|---|
| R1 유튜브 알고리즘 열위 | Public Pilot |
| R2 생성형 AI 침투 | Public Pilot |
| R3 단일 제작자 페이스 붕괴 | **전 구간 (Alpha부터)** |
| R4 (해소) | — |
| R5 교사 모드 실사용 <5% | Private Beta ~ Public Pilot |
| R6 접근성 미충족 | **Alpha Exit 직전** |
| R7 재정 지속성 | Closed Beta 후반 이후 |
| R8 Vercel Hobby 상업성 | Public Pilot 진입 시 |
| R9 Serverless cold start | **Alpha 배포 직후** |
| R10 Supabase Free pause | **Private Beta 주말 저활성 구간** |

### VI.8 수정 항목 G · Appendix 신설 — MVP-IN 체크리스트

**위치**: 기존 Appendix D (상세 Interaction Models) 뒤에 Appendix E 신설

**신설 블록 전문**

```
## Appendix E · Alpha Exit 체크리스트 (MVP-IN 38건)

본 체크리스트는 §1.2.3 Alpha → Private Beta 진입 게이트의 구체 항목이다. 38개 항목 전부 체크 완료 시 Alpha Exit. 각 항목 옆에 완료 일자를 기록한다.

### REQ-FUNC MVP-IN 18건

- [ ] REQ-FUNC-001 스탬프 맵 렌더링
- [ ] REQ-FUNC-002 OX → progress 반영
- [ ] REQ-FUNC-006 Prisma @@unique 멱등 (P2002 → 200 변환)
- [ ] REQ-FUNC-007 후킹 린터 정규식 1차
- [ ] REQ-FUNC-013 교안 PDF 단일 파일 생성 (Private Beta 진입 전)
- [ ] REQ-FUNC-015 개정 이력 자동 삽입
- [ ] REQ-FUNC-019 QR 코드 삽입
- [ ] REQ-FUNC-020 위치 저장 10초 간격
- [ ] REQ-FUNC-021 재개 오차 ≤5초 (기본 복원)
- [ ] REQ-FUNC-022 자막 기본 ON + 차트 자막
- [ ] REQ-FUNC-026 글로 읽기 토글
- [ ] REQ-FUNC-029 글자 크기 14~28px 조절
- [ ] REQ-FUNC-033 lesson_id 스키마 제약
- [ ] REQ-FUNC-034 3매체 NOT NULL
- [ ] REQ-FUNC-035 유튜브 임베디드만
- [ ] REQ-FUNC-036 OX 오답 앵커 스크롤
- [ ] REQ-FUNC-037 CC 라이선스 3곳 명시 (CI)
- [ ] REQ-FUNC-038 자율 선택 허용

### REQ-NF MVP-IN 20건

- [ ] REQ-NF-002 LCP p95 ≤1.5s (Lighthouse CI 통과)
- [ ] REQ-NF-006 위치 저장 주기 ≤10s
- [ ] REQ-NF-014 PII 최소 (이메일+닉네임만)
- [ ] REQ-NF-015 결제 정보 수집 금지
- [ ] REQ-NF-017 Supabase Auth 적용
- [ ] REQ-NF-018 TLS 1.2+ (Vercel 자동)
- [ ] REQ-NF-019 세션 관리 (Supabase Auth 기본)
- [ ] REQ-NF-020 외부 폰트 Google Fonts만
- [ ] REQ-NF-021 RBAC 3역할
- [ ] REQ-NF-023 월 인프라 비용 0~10만원
- [ ] REQ-NF-024 외부 도구 월 ≤30만원
- [ ] REQ-NF-026 영상 호스팅 0원 (유튜브)
- [ ] REQ-NF-030 서버 로그 14일
- [ ] REQ-NF-034 색 대비 ≥4.5:1 (axe 통과)
- [ ] REQ-NF-037 키보드 네비게이션 100%
- [ ] REQ-NF-039 글로 읽기 대체 경로 100%
- [ ] REQ-NF-048 레슨 1~125 확장 가능 스키마
- [ ] REQ-NF-050 axe + Lighthouse CI 게이트 2종
- [ ] REQ-NF-052 lesson_id 불변
- [ ] (Story 1·4 E2E 1회 통과 — 통합 게이트)
```

### VI.9 수정 항목 H · 부록 Z 변경 이력 + 관리 규정 갱신

**위치**: 부록 Z 변경 이력 표 + 관리 규정 첫 줄

**변경 이력 표에 Rev 1.5 행 추가**
```
| **1.5** | 2026-04-25 | §1.2.3(신설), §3.1, §4.1 전체, §4.2 전체, §6.6, Appendix E(신설), 부록 Z | **MVP 범위 라벨 병기 + 파일럿 4구간 재정의.** 각 REQ 94개(FUNC 42 + NF 52)에 ✅ MVP-IN / 🟡 MVP-SOFT / ⏸️ MVP-DEFER 라벨 추가. Alpha(4주)/Private Beta(6주)/Closed Beta(8주)/Public Pilot(34주) 4구간 정의 §1.2.3 신설. External Systems에 "투입 시점" 컬럼 추가. 리스크 등록부에 파일럿 단계별 위험 노출 주석. Appendix E MVP-IN 38건 체크리스트 신설. PRD v0.5 §8.1과 파일럿 단계 불일치 발생 → PRD v0.6 정합화 필요. 근거는 `MVP-개발목표-적절성-종합-검토(난이도_가능성_효율성)-보고서.md`. |
```

**관리 규정 첫 줄 수정**
```
수정 전: 본 SRS는 Revision 1.4 기준이며, ...
수정 후: 본 SRS는 Revision 1.5 기준이며, ...
```

### VI.10 수정 작업 권장 순서

1. **항목 A, B, H 먼저** (메타 정보·구조)
2. **항목 C** (§3.1 표 1개)
3. **항목 D** (§4.1 라벨 병기 42건)
4. **항목 E** (§4.2 라벨 병기 52건)
5. **항목 F** (§6.6 리스크 주석)
6. **항목 G** (Appendix E 신설)

### VI.11 수정 완료 후 Definition of Done

- [ ] Revision 1.5 헤더 적용
- [ ] §1.2.3 파일럿 4구간 정의 존재
- [ ] §3.1 외부 의존 표에 "투입 시점" 컬럼 존재 (9개 행)
- [ ] §4.1 모든 하위 표(8개)에 MVP 라벨 컬럼 존재
- [ ] §4.2 모든 하위 표(8개)에 MVP 라벨 컬럼 존재
- [ ] ✅ MVP-IN 라벨 38개 (FUNC 18 + NF 20) 일치
- [ ] 🟡 MVP-SOFT 라벨 32개 (FUNC 15 + NF 17) 일치
- [ ] ⏸️ MVP-DEFER 라벨 24개 (FUNC 9 + NF 15) 일치
- [ ] §6.6 리스크 등록부에 "위험 노출 시점" 컬럼 존재
- [ ] Appendix E (MVP-IN 38건 체크리스트) 존재
- [ ] 부록 Z 변경 이력에 Rev 1.5 행 존재
- [ ] 기존 Mermaid 다이어그램 11개 유지
- [ ] 기존 UC 14개 유지
- [ ] 기존 INV 10개 유지

---

## Appendix A · REQ-FUNC 42개 전수 라벨 분류

표기: ✅ MVP-IN · 🟡 MVP-SOFT · ⏸️ MVP-DEFER

### A.1 Story 1 (박지훈 · 스탬프 맵)

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-FUNC-001 | ✅ | 핵심 학습 루프. Server Action + Prisma 기본 |
| REQ-FUNC-002 | ✅ | OX → progress 반영. INSERT로 기본 구현 |
| REQ-FUNC-003 | 🟡 | Resend 트리거. Private Beta 시점 |
| REQ-FUNC-004 | ⏸️ | 체류 시간 분포 측정. 분석 도구 필요 |
| REQ-FUNC-005 | 🟡 | IndexedDB 축소 구현 |
| REQ-FUNC-006 | ✅ | Prisma @@unique + P2002 (Option B) |

### A.2 Story 2 (이수민 · 후킹 금지)

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-FUNC-007 | ✅ (정규식) / 🟡 (LLM 2차) | 정규식은 Alpha, Gemini는 Closed Beta |
| REQ-FUNC-008 | 🟡 | 자막 키워드 매칭 |
| REQ-FUNC-009 | 🟡 | 세그먼트 완시청률 |
| REQ-FUNC-010 | 🟡 | S2→S3 퍼널 |
| REQ-FUNC-011 | ⏸️ | A/B 격리. EXP 인프라 |
| REQ-FUNC-012 | ⏸️ | 과장 리포트 자동 감지 |

### A.3 Story 3 (장은혜 · 교안 PDF)

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-FUNC-013 | ✅ (Private Beta) | `@react-pdf/renderer` 기본 |
| REQ-FUNC-014 | ⏸️ | 교사 사전-사후 설문 n≥10 |
| REQ-FUNC-015 | ✅ | 템플릿 자동 삽입 |
| REQ-FUNC-016 | ⏸️ | 10명 판정 Public Pilot |
| REQ-FUNC-017 | 🟡 | MVP는 최신만 제공 |
| REQ-FUNC-018 | ⏸️ | 2단 캐시 상태 관리 |
| REQ-FUNC-019 | ✅ | qrcode npm |

### A.4 Story 4 (오세은 · 재개 위치)

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-FUNC-020 | ✅ | 10초 저장 |
| REQ-FUNC-021 | ✅ | 기본 복원. 100회 QA는 🟡 |
| REQ-FUNC-022 | ✅ | 자막 기본 ON |
| REQ-FUNC-023 | 🟡 | 완주율 측정 |
| REQ-FUNC-024 | 🟡 | Realtime/SSE 학습 |
| REQ-FUNC-025 | 🟡 | 엣지 케이스 QA |

### A.5 Story 5 (한정숙·김성호 · 매체·접근성)

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-FUNC-026 | ✅ | 토글 |
| REQ-FUNC-027 | 🟡 | shadcn/ui 기본 OK. 배포 확인 |
| REQ-FUNC-028 | 🟡 | Playwright |
| REQ-FUNC-029 | ✅ | Tailwind |
| REQ-FUNC-030 | ⏸️ | 수동 QA |
| REQ-FUNC-031 | 🟡 | axe 부분 커버 |
| REQ-FUNC-032 | 🟡 | E2E |

### A.6 콘텐츠 · 라이선스 · Should · Could

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-FUNC-033 | ✅ | lesson_id 제약 |
| REQ-FUNC-034 | ✅ | 3매체 NOT NULL |
| REQ-FUNC-035 | ✅ | 임베디드만 |
| REQ-FUNC-036 | ✅ | 앵커 스크롤 |
| REQ-FUNC-037 | ✅ | CC 명시 |
| REQ-FUNC-038 | ✅ | ADR-003 |
| REQ-FUNC-039 | 🟡 | Resend 투입 시점 |
| REQ-FUNC-040 | 🟡 | 3개월 누적 이후 |
| REQ-FUNC-041 | ⏸️ | Could |
| REQ-FUNC-042 | ⏸️ | Could |

**소계**: ✅ 18 · 🟡 15 · ⏸️ 9 = 42

---

## Appendix B · REQ-NF 52개 전수 라벨 분류

### B.1 성능

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-NF-001 | 🟡 | 유튜브 책임 |
| REQ-NF-002 | ✅ | SSG 기본 |
| REQ-NF-003 | 🟡 | 측정 모니터링 |
| REQ-NF-004 | 🟡 | 캐시 포함 측정 |
| REQ-NF-005 | 🟡 | 사실상 즉시 |
| REQ-NF-006 | ✅ | 구현 스펙 |

### B.2 신뢰성·에러 예산

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-NF-007 | 🟡 | 기본 SLA. 판정은 Public Pilot |
| REQ-NF-008 | 🟡 | Sentry 집계. 판정 유보 |
| REQ-NF-009 | ⏸️ | 임계 판정 |
| REQ-NF-010 | ⏸️ | 임계 판정 |
| REQ-NF-011 | ⏸️ | pg_dump Cron은 Closed Beta 후반 |
| REQ-NF-012 | ⏸️ | 재해 복구 훈련 |
| REQ-NF-013 | ⏸️ | 자동 전환 |

### B.3 보안

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-NF-014 | ✅ | 스키마 강제 |
| REQ-NF-015 | ✅ | 영구 배제 |
| REQ-NF-016 | 🟡 | MVP는 user_id 사용 |
| REQ-NF-017 | ✅ | Supabase Auth |
| REQ-NF-018 | ✅ | Vercel 자동 |
| REQ-NF-019 | ✅ | Supabase Auth |
| REQ-NF-020 | ✅ | Google Fonts만 |
| REQ-NF-021 | ✅ | 3역할 |
| REQ-NF-022 | 🟡 | Pro 전환 시 90일 |

### B.4 비용

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-NF-023 | ✅ | Free 출발 |
| REQ-NF-024 | ✅ | 거의 0원 |
| REQ-NF-025 | 🟡 | 운영 룰 |
| REQ-NF-026 | ✅ | 유튜브 단독 |

### B.5 운영·모니터링

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-NF-027 | ⏸️ | 24/7 불가 |
| REQ-NF-028 | ⏸️ | 동일 |
| REQ-NF-029 | ⏸️ | 동일 |
| REQ-NF-030 | ✅ | Vercel Logs 기본 |
| REQ-NF-031 | 🟡 | MVP 30일 |
| REQ-NF-032 | 🟡 | Supabase + Vercel Logs |

### B.6 접근성

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-NF-033 | 🟡 | axe 부분 커버 |
| REQ-NF-034 | ✅ | shadcn/ui 기본 |
| REQ-NF-035 | 🟡 | 편집 QA |
| REQ-NF-036 | 🟡 | Tailwind |
| REQ-NF-037 | ✅ | shadcn/ui Radix |
| REQ-NF-038 | ⏸️ | NVDA 수동 |
| REQ-NF-039 | ✅ | 매체 전환 포함 |

### B.7 KPI

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-NF-040 | ⏸️ | 측정은 수시, 판정 Public Pilot |
| REQ-NF-041 | ⏸️ | 동일 |
| REQ-NF-042 | ⏸️ | 동일 |
| REQ-NF-043 | ⏸️ | 동일 |
| REQ-NF-044 | ⏸️ | 동일 |
| REQ-NF-045 | ⏸️ | 동일 |
| REQ-NF-046 | ⏸️ | 동일 |
| REQ-NF-047 | ⏸️ | NVDA QA 이후 |

### B.8 확장성·유지보수

| ID | 라벨 | 근거 |
|---|---|---|
| REQ-NF-048 | ✅ | 스키마 기본 |
| REQ-NF-049 | ⏸️ | 실측 Public Pilot |
| REQ-NF-050 | ✅ (axe+Lighthouse) / 🟡 (나머지) | 2종만 Alpha |
| REQ-NF-051 | ⏸️ | 실측 Closed Beta 후반 |
| REQ-NF-052 | ✅ | 스키마 제약 |

**소계**: ✅ 20 · 🟡 17 · ⏸️ 15 = 52

---

## Appendix C · 외부 의존 단계적 투입 타임라인

```
Alpha (4주)            ● Vercel Hobby
                        ● Supabase Free
                        ● YouTube iframe
                        ● Google Fonts CDN
                        ● GitHub Actions (axe + Lighthouse 2종)

Private Beta (+6주)    + Resend Free

Closed Beta (+8주)     + Gemini Free
                        * GitHub Actions 확장 (Playwright)

Public Pilot (+34주)   + Sentry Free
                        + Vercel Analytics 또는 Plausible
                        * Vercel Pro 전환
                        * Supabase Pro 전환
                        * GitHub Actions k6 추가
```

---

## Appendix D · 본 보고서 작성 시 고려한 구조적 한계

1. **공수 추정은 평균치**: Alpha 4주 추정은 학습 곡선 평균. 배포 환경 첫 조우 시 L2 영역 디버깅 2~3주 지연 가능. 이 경우 Private Beta를 6→8주로 자동 연장.

2. **바이브코딩 품질 가정**: Cursor/Claude Code의 2026-04 기준 생성 품질 전제. 특정 이슈(Prisma 타입 좁히기, Supabase RLS)에서 품질 저하 시 추정 악화.

3. **단일 제작자 운영 가정**: Ella 단독 운영 전제. 외주 편집 파트너가 기술 운영 일부 참여 시 L3 영역 일부(접근성 수동 QA, 실험 설계)가 MVP-SOFT 상향 가능.

---

**문서 종료**
