# SRS Revision 1.4 실행 계획서
## Next.js + Supabase + Vercel + Gemini 단일 스택 전환

**Document ID**: PLAN-SRS-001
**대상 SRS**: `SRS_경제판단력교과서_v1.3.md` → `v1.4`
**작성일**: 2026-04-25
**전환 근거**: Ella의 C-TEC-001~007 결정 (단일 풀스택 Next.js 기반 MVP)

---

## 0. 한 줄 요약

ADR-004(기술 스택 Pending) 를 **Next.js App Router + Supabase + Vercel + Vercel AI SDK/Gemini** 단일 스택으로 확정하고, 이 변경이 MVP 5개 사용자 스토리의 핵심 가치 전달을 훼손하지 않음을 검증했다. 문서 15개 지점을 일관 갱신하여 Revision 1.4로 발행한다.

---

## 1. 계획 개요

### 1.1 배경

| Revision | 날짜 | 핵심 변화 |
|---|---|---|
| 1.0 | 2026-04-24 | 최초 발행 (PRD v0.5 기반 SRS 완비) |
| 1.1 | 2026-04-25 | Use Case · Component · Class Diagram 3종 보완 |
| 1.2 | 2026-04-25 | MVP 인프라 비용 월 0~10만원 재정의 |
| 1.3 | 2026-04-25 | ADR-004 Pending Decision — 멱등성 Option B 확정 |
| **1.4** | **진행 중** | **ADR-004 Pending Decision — 기술 스택 확정 · 단일 풀스택 Next.js** |

### 1.2 전환 목적

1. ADR-004가 "Pending"으로 남아 있던 마지막 불확정 영역을 해소한다.
2. CON-07(월 0~10만원) · CON-08(단일 제작자 운영) 을 스택 선택 단계에서 구조적으로 강제한다.
3. 개발 파트너 합류 이전이라도 창업자 본인이 Stage 0 Exit 수준까지 독립 구현 가능한 환경을 만든다.

### 1.3 비범위 (Out of Plan)

- 기존 확정 ADR(001 개인사업자 / 002 CC BY-NC-SA / 003 순서 자율 / 005 유튜브 단독) 재검토
- PRD v0.5 본문 개정 (본 계획은 SRS 영역. PRD v0.6 승격은 별도 트랙)
- 새로운 기능 요구 추가 (REQ-FUNC/REQ-NF 증설 없음. 기존 요구사항의 구현 방식만 구체화)

---

## 2. 확정 결정 사항

### 2.1 기술 스택 (C-TEC-001~007, Ella 결정)

| ID | 결정 | SRS 영향 REQ |
|---|---|---|
| C-TEC-001 | Next.js App Router 단일 풀스택. FE/BE 분리 없음 | §3.2, §3.6 |
| C-TEC-002 | 서버 로직은 Server Actions / Route Handlers | §3.3, §6.1 |
| C-TEC-003 | DB: 로컬 Prisma+SQLite, 배포 Supabase(PostgreSQL) | §6.2 |
| C-TEC-004 | UI: Tailwind CSS + shadcn/ui | §4.2.6 접근성 |
| C-TEC-005 | LLM 오케스트레이션: Vercel AI SDK (Python 서버 없음) | REQ-FUNC-007 후킹 린터 |
| C-TEC-006 | LLM: Google Gemini API 기본. SDK 표준 인터페이스로 교체 가능 | REQ-FUNC-007 |
| C-TEC-007 | 배포: Vercel 단일 플랫폼. Git Push = 배포 | REQ-NF-050 (해석 필요) |

### 2.2 파생 결정 (권고안 전면 채택)

| ID | 결정 | 근거 |
|---|---|---|
| **D-CI** | CI 품질 게이트는 GitHub Actions 최소 설정(`.github/workflows/quality.yml` 1개)으로 유지. Vercel Preview Deploy와 병렬 운영 | REQ-NF-050 필수 게이트 충족 + C-TEC-007의 "배포 자동화" 본질 보존 |
| **D-AUTH** | 인증은 **Supabase Auth** 사용. 자체 bcrypt 관리 불요 | REQ-NF-017은 "Supabase Auth가 bcrypt 이상 수준 단방향 해시를 내부적으로 보장"으로 재서술. Edge Runtime 호환성 + 단일 제작자 운영 부담 최소화 |
| **D-TIER** | Stage 1 파일럿은 **Vercel Hobby + Supabase Free + Gemini Free + Resend Free** 조합으로 시작. 다음 트리거 중 하나라도 도달 시 유료 전환 검토 | CON-07 월 0원 출발 가능 |

**유료 전환 트리거 (D-TIER)**

1. MAU 1,000 명 도달 (Supabase Free 프로젝트 한도 접근)
2. 월 외부 메일 발송 2,500건 초과 (Resend Free 3,000건의 83%)
3. 라이선스 수익 실현 (Vercel Hobby "non-commercial" 정책 저촉)
4. 백업·복구 RPO/RTO 실제 위반 1회 발생
5. Vercel Functions 월 실행 100K 회 초과 (Hobby 한도 접근)

### 2.3 대안 기각 근거

| 기각 대안 | 기각 이유 |
|---|---|
| Next.js + 별도 Express/FastAPI BE | C-TEC-001 정면 위배. 단일 제작자 운영 부담 증가. |
| Django/Rails 풀스택 | LLM 오케스트레이션에 Vercel AI SDK 장점 포기. Vercel 배포 최적화 상실. |
| Cloudflare Workers + D1 | Prisma 지원 부분적. 생태계 성숙도 낮음. Supabase 대비 학습 자원 적음. |
| Firebase + Next.js | Prisma·SQL 생태계 벗어남. 복잡한 KPI 쿼리(REQ-NF-040~047) 에 NoSQL 부적합. |

---

## 3. MVP 핵심 사용자 경험 (가치 전달) 훼손 검토

### 3.1 검토 방법론

세 축에서 교차 검증한다.

1. **Story 축**: PRD §3의 5개 사용자 스토리. 각 페르소나의 Pain 해소가 새 스택에서 동일 수준으로 달성되는가.
2. **원칙 축**: PRD 5대 원칙 (이해 우선 · 무료 · 신뢰 · 3매체 유기체 · 1편=1교안=1장) 정합성.
3. **KPI 축**: 북극성 KPI 및 보조 KPI 7종의 측정·달성 가능성.

판정 기준:
- ✅ **훼손 없음**: 기존 SRS의 AC·NFR 임계치를 새 스택이 동일 수준 이상으로 충족
- ⚠️ **주의 지점**: 운영 설정으로 해결 가능하되 Plan 명시 필요
- ❌ **훼손 있음**: 기술 스택 한계로 사용자 체감 저하 발생 — 본 검토에서 해당 없음

### 3.2 Story별 검토

#### Story 1 · 박지훈 (P1 체계감 · 스탬프 맵)

| 차원 | 기존 SRS | 새 스택 구현 | 판정 |
|---|---|---|---|
| 핵심 가치 | "뭘 배웠는지" 한눈에 가시화 | 동일 | — |
| 스탬프 렌더 p95 ≤500ms (REQ-NF-003) | 독립 API 서비스 | Next.js Server Action + Prisma + Supabase pooler. 단일 round-trip. Warm 상태에서 실측 기대치 100~300ms | ✅ |
| OX 제출 멱등 (REQ-FUNC-006 · INV-05) | Stamp UNIQUE (Rev 1.3 Option B) | Prisma `@@unique([userId, lessonId])` + `P2002` 에러를 200 응답 변환. 3~5줄 | ✅ |
| 10편 달성 설문 발송 (REQ-FUNC-003) | 외부 이메일 SaaS | Resend Free + Server Action 트리거 | ✅ |
| 오프라인 큐 (REQ-FUNC-005) | IndexedDB | 클라이언트 사이드는 프레임워크 독립. 동일 구현 | ✅ |
| **체감**: "선이 그어지는 감각" | — | 동일 | **훼손 없음** |

#### Story 2 · 이수민 (P5·P4 · 후킹 금지 · 깊이 증명)

| 차원 | 기존 SRS | 새 스택 구현 | 판정 |
|---|---|---|---|
| 핵심 가치 | 첫 30초 내 후킹 없음·깊이 증명으로 신뢰 회복 | 동일 | — |
| 후킹 린터 (REQ-FUNC-007) | 정규식 + LLM 2차 (Python 가정) | Vercel AI SDK + Gemini. GitHub Actions 내 실행. Python 서버 불요 | ✅ |
| 30초 개념 정의 자동 검증 (REQ-FUNC-008) | 자막 텍스트 키워드 매칭 | 동일 구현. AI SDK로 키워드 매칭 + LLM 2차 판정도 통합 가능 | ✅ |
| 첫 영상 LCP (REQ-NF-002 ≤1.5s) | 웹 프레임워크 독립 | Next.js App Router + Vercel Edge Network + 정적 생성 가능 영역은 SSG. 실측 기대치 800ms~1.2s | ✅ |
| **Cold Start 리스크 (신규 고려)** | — | Vercel Functions cold start 500ms~2s. 드문 첫 방문 시 첫 interaction에 영향. 첫 30초 **내러티브 시청**은 유튜브 임베디드(iframe)로 외부 호스팅이라 영향 받지 않음. | ⚠️ |
| 이수민 유형 완시청률 측정 (REQ-FUNC-009) | 분석 도구 | Vercel Analytics + Server Action으로 세그먼트 태그 기록 | ✅ |
| **체감**: "또 이탈하지 않을 신뢰" | — | 유튜브 임베디드 재생이라 영상 자체의 재생 지연은 스택 무관. 후킹 린터 품질은 Gemini로도 동등 이상 확보 가능 | **훼손 없음** |

**⚠️ 주의 지점**: Cold start가 발동하는 시나리오는 "30분 이상 트래픽 없던 엔드포인트에 첫 요청"이다. 이수민 유형이 유입되는 랜딩(S2) 은 SSG + Edge 캐시로 사실상 cold start 영향 밖. 진입 후 Server Action 첫 호출 시 200~500ms 지연 가능하나 "첫 30초" 는 영상 시청 구간이므로 직접 충돌 없음.

**완화 조치 (Plan에 포함)**: Vercel Cron으로 `/api/lesson/sample` 엔드포인트를 5분 간격 ping 하여 Function warm 상태 유지. 비용 0원, 실행 시간 <100ms.

#### Story 3 · 장은혜 (P14·P13 · 교사 · PDF)

| 차원 | 기존 SRS | 새 스택 구현 | 판정 |
|---|---|---|---|
| 핵심 가치 | 수업 준비 120~240분 → 60분 이하 | 동일 | — |
| 교안 PDF 생성 p95 ≤2s (REQ-NF-004) | 내부 PDF 서버 | Route Handler + `@react-pdf/renderer` 또는 `puppeteer-core`+`@sparticuz/chromium` (Vercel 지원). 템플릿 기반 JSX 렌더링 | ✅ |
| 캐시 HIT ≥95% (REQ-NF-049) | 자체 캐시 | Vercel Edge Cache + Supabase Storage 2단 캐시. HIT 시 응답 <300ms | ✅ |
| 구버전 301 리디렉트 (REQ-FUNC-017) | URL 체계 | Next.js `redirect()` + DB 조회 | ✅ |
| 개정 이력 자동 삽입 (REQ-FUNC-015) | PDF 렌더 단계 | `@react-pdf/renderer` JSX 컴포넌트로 자동 삽입 | ✅ |
| QR 코드 (REQ-FUNC-019) | 서버 생성 | `qrcode` 또는 `react-qr-code` npm 패키지. 스택 독립 | ✅ |
| **체감**: "단일 PDF, 검증된 원전" | — | PDF 품질은 렌더 엔진 선택의 함수. `@react-pdf/renderer` 는 한국어 폰트 지원 양호 | **훼손 없음** |

**⚠️ 주의 지점**: `@react-pdf/renderer` 는 한국어 폰트 embedding이 필요하다 (Pretendard, Noto Sans KR 등). Vercel Functions 실행 환경에 폰트 파일을 정적으로 포함해야 하며 번들 크기 50MB 제한에 주의.

**완화 조치**: `@sparticuz/chromium` + puppeteer 대안도 병행 검증. MVP 10~25편 기준으로는 `@react-pdf/renderer`가 cold start·번들 모두 유리.

#### Story 4 · 오세은 (P16·NP3 · 재개 위치)

| 차원 | 기존 SRS | 새 스택 구현 | 판정 |
|---|---|---|---|
| 핵심 가치 | 단편 세션(5~10분) 누적으로 학습 연결 | 동일 | — |
| 위치 저장 주기 ≤10s (REQ-FUNC-020) | POST API | Server Action. Prisma UPSERT. | ✅ |
| 재개 오차 ≤5s (REQ-FUNC-021) | DB 조회 | 동일 | ✅ |
| 다기기 LWW (REQ-FUNC-024) | 앱 레벨 로직 | `updated_at` 비교 기반. Prisma 원자 연산 | ✅ |
| IndexedDB 큐잉 (REQ-FUNC-025) | 클라이언트 | 프레임워크 독립. 동일 | ✅ |
| 서버 장애 시 1분 내 동기화 | — | Supabase 장애 시 큐가 쌓이고 복구 후 flush. Supabase Free 가용성 이슈가 가장 큰 리스크 | ⚠️ |
| **체감**: "돌아와도 이어지는 감각" | — | 핵심 구현 방식은 스택 무관 | **훼손 없음** |

**⚠️ 주의 지점 (Supabase Free)**: 7일 비활성 시 프로젝트 pause. 파일럿 초기 주말 저활성 구간에 실제 발생 가능.

**완화 조치**: Vercel Cron으로 주 1회 `SELECT 1` 핑 → pause 방지. 비용 0원. 또한 REQ-NF-011 RPO ≤24h를 위해 `pg_dump`를 Vercel Cron + Supabase Storage 조합으로 일 1회 실행.

#### Story 5 · 한정숙·김성호 (매체 선택권·접근성)

| 차원 | 기존 SRS | 새 스택 구현 | 판정 |
|---|---|---|---|
| 핵심 가치 | WCAG AA · 매체 선택 · 큰 글씨 | 동일 | — |
| 매체 전환 p95 ≤300ms (REQ-NF-005) | CSR/SSR 독립 | Next.js `useState` + 스크립트는 이미 서버에서 fetch된 상태. 사실상 즉시 | ✅ |
| WCAG AA 색 대비 (REQ-NF-034) | — | shadcn/ui 기본 토큰은 **AA를 기본 통과**. Tailwind `prose` 조정 필요 없음 | ✅ |
| 자막 일시정지 유지 (REQ-FUNC-028) | 유튜브 플레이어 API | iframe API 래퍼. 스택 독립 | ✅ |
| 14~28px 조절 (REQ-FUNC-029) | CSS 변수 | Tailwind `text-[14px]` → `text-[28px]` 토글. `User.accessibilityMode` Supabase 저장 | ✅ |
| 스크린 리더 순서 (REQ-FUNC-031) | axe-core | shadcn/ui 컴포넌트는 Radix UI 기반 — 스크린 리더 접근성 **기본 통과**. axe-core는 CI에서 재검증 | ✅✅ (개선) |
| **체감**: "내 페이스로 학습" | — | shadcn/ui 선택으로 접근성은 **오히려 개선**. 개발 공수 대비 품질 상향 | **훼손 없음** (오히려 개선) |

### 3.3 원칙별 정합성 검토

| 원칙 | 정합 여부 | 설명 |
|---|---|---|
| 원칙 1 (이해가 먼저) | ✅ | LLM 사용은 "후킹 린터 2차 검증"뿐. 학습자 대면 기능에 LLM 없음. Gemini 선택이 "AI 즉답"으로 흐르지 않는다. |
| 원칙 2 (무료) | ✅ | Free tier 조합으로 월 0원 출발 가능. CON-07 재강화. |
| 원칙 3 (속도보다 신뢰) | ✅ | 후킹 린터를 Gemini로 구현해도 규칙(금지어 + 2차 LLM)은 동일. 린터 결과의 결정권은 창업자에게 있음. |
| 원칙 4 (3매체 유기체) | ✅ | 영상(유튜브)·글(Prisma text)·PDF(`@react-pdf/renderer`) 의 `lesson_id` 1:1:1 관계는 스키마로 강제. |
| 원칙 5 (1편=1교안=1장) | ✅ | `TeacherKit.lesson_id` PK 제약 유지. Prisma 스키마로 동등 표현. |

### 3.4 KPI 측정 가능성 검토

| KPI | 측정 방식 (새 스택) | 판정 |
|---|---|---|
| 북극성 — L4 완주자 수 (REQ-NF-040) | `SELECT COUNT(DISTINCT user_id) FROM stamp GROUP BY user_id HAVING COUNT(*) >= 10` — Prisma raw query 또는 Supabase SQL 직접 | ✅ |
| OX 완료율 (REQ-NF-041) | `lesson_progress` 집계 | ✅ |
| 스탬프 진도율 (REQ-NF-042) | 동일 | ✅ |
| 체감 변화 응답률 (REQ-NF-043) | `survey_response.answers` JSON 필터 | ✅ |
| 유기적 전파율 (REQ-NF-044) | `share_event` 테이블 + Vercel Analytics referrer | ✅ |
| 교안 실사용률 (REQ-NF-045) | `teacher_feedback` 집계 | ✅ |
| 교사 재사용 의사 (REQ-NF-046) | 동일 | ✅ |
| 접근성 충족률 (REQ-NF-047) | axe-core CI 리포트 | ✅ |

Supabase의 SQL 편집기·Dashboard가 주간 리뷰 대시보드(§5.5 REQ-NF-032) 구성 비용을 0원으로 낮춘다.

### 3.5 훼손 검토 종합 결론

| 판정 구간 | 개수 | 비고 |
|---|---|---|
| ✅ 훼손 없음 | 5/5 Stories, 5/5 원칙, 8/8 KPI | 동등 이상 충족 |
| ⚠️ 주의 지점 (운영 설정으로 해결) | 3건 | Cold start / Supabase pause / PDF 한글 폰트 |
| ❌ 훼손 있음 | **0건** | — |

**결론**: 본 스택 전환은 MVP 핵심 사용자 경험 5개 Story · 5대 원칙 · 8개 KPI 어느 축에서도 가치 전달을 훼손하지 않는다. 오히려 Story 5(접근성) 는 shadcn/ui 채택으로 구현 비용 대비 품질이 상향된다. 3건의 주의 지점은 전부 "Vercel Cron 설정", "폰트 embedding 선택", "2단 캐시 설정" 수준의 운영 결정으로 Phase 3 작업 내에서 해소된다.

---

## 4. SRS 변경 영향 맵 (15개 지점)

각 지점의 **변경 전 상태 → 변경 후 상태 → 영향 REQ** 를 명시한다.

| # | 섹션 | 변경 전 | 변경 후 | 영향 REQ |
|---|---|---|---|---|
| 1 | §1.5.1 ADR-004 표 행 | "구체 스택은 개발 파트너 확보 후 결정" | "단일 풀스택 Next.js + Supabase + Vercel + Vercel AI SDK/Gemini 확정 (§1.5.1.2)" | ADR-004 |
| 2 | §1.5.1.2 (신설) | — | "ADR-004 Technology Stack — 확정" 하위 섹션. C-TEC-001~007 전문, D-CI/D-AUTH/D-TIER 파생 결정, 기각 대안, 유료 전환 트리거 5건 수록 | ADR-004 |
| 3 | §1.5.2 CON-07 | 월 0~10만원 (문자 설명) | 실제 구성 예시 표 (Free 조합 월 0원 / Hobby+Pro 조합 월 ≈6.5만원) 삽입 | REQ-NF-023 |
| 4 | §3.1 External Systems | PDF 생성 서버(내부), 이메일 SaaS 일반, 오픈소스 분석기 | Next.js Route Handler + `@react-pdf/renderer` (내재), Resend, Vercel Analytics + Plausible, Supabase(신규), Gemini API(신규) | REQ-NF-001~006 |
| 5 | §3.2 Client Applications | Web 반응형 | Next.js App Router SSG/SSR/CSR 혼합. shadcn/ui 컴포넌트 기반 | REQ-FUNC-026~032 |
| 6 | §3.3 / §6.1 API | REST 통일 | Server Action(내부 타입 안전) vs Route Handler(공개 GET/PDF) 구분 가이드. 엔드포인트 표에 구분 컬럼 추가 | 전 API REQ |
| 7 | §3.6.1 Component Diagram | Client/Edge/Application 3-tier 독립 | Next.js 통합 레이어로 재구성. Supabase 블록, Vercel AI SDK+Gemini 블록, GitHub Actions CI 블록 추가 | §3.6 전체 |
| 8 | §3.6.2 책임 매트릭스 | 역할 단위 기술 | 각 컴포넌트 → 구체 기술(Prisma, Server Action, `@react-pdf/renderer`, Resend, Vercel Cron) 매핑. Supabase Auth 행 신설 | 전 REQ-NF |
| 9 | §4.2.3 REQ-NF-017 | "bcrypt 이상 단방향 해시" | "Supabase Auth를 사용하여 bcrypt 이상 수준의 단방향 해시를 구조적으로 보장" (D-AUTH 반영) | REQ-NF-017 |
| 10 | §4.2.4 REQ-NF-023 | 월 0~10만원 단일 수치 | 무료/유료 2시나리오 표. 유료 전환 트리거 5건 참조 | REQ-NF-023 |
| 11 | §4.2.5 Observability | 일반 APM · 모니터링 | Vercel Analytics + Sentry Free + Supabase Dashboard + Vercel Logs 조합 명시 | REQ-NF-027~032 |
| 12 | §4.2.8 REQ-NF-050 | "CI 필수 게이트" | GitHub Actions `.github/workflows/quality.yml` 1개 파일로 axe-core/Lighthouse/후킹 린터/Playwright/k6 통합 실행 명시. Vercel Preview Deploy와 병렬 | REQ-NF-050 |
| 13 | §6.2 Entity & Data Model | SQL 테이블 정의 | 각 테이블에 Prisma 스키마 대응 주석. `@@unique`·`@default`·관계 표기를 Prisma DSL로 병기 | INV-01~10 |
| 14 | §6.4 외부 의존 | 일반 SaaS | Supabase(DB·Auth·Storage), Resend(메일), Vercel Analytics + Plausible(분석), Gemini API(LLM), GitHub Actions(CI) 구체화 | R1~R7 재검 |
| 15 | §6.6 리스크 등록부 | R1~R7 | R8(Vercel Hobby 상업성 제약)·R9(Serverless cold start)·R10(Supabase Free 7일 pause) 신규 추가. 각 완화책 명시 | — |

부록 Z 변경 이력에 Rev 1.4 항목 1건 추가.

---

## 5. 실행 시퀀스

5개 Phase로 분할한다. 각 Phase는 `str_replace` 기반 편집 단위이며 검증 체크포인트를 갖는다.

### Phase 1 · ADR-004 확정 (영향 지점 #1, #2)
- §1.5.1 ADR-004 표 행 수정
- §1.5.1.2 신설 — C-TEC-001~007 전문, D-CI/D-AUTH/D-TIER, 기각 대안, 유료 전환 트리거
- **검증**: Option B 섹션(§1.5.1.1) 과 번호 체계 충돌 없음 확인

### Phase 2 · Constraints / NFR 조정 (영향 지점 #3, #9, #10, #12)
- §1.5.2 CON-07 구성 예시 표 삽입
- §4.2.3 REQ-NF-017 재서술 (Supabase Auth)
- §4.2.4 REQ-NF-023 2시나리오 표
- §4.2.8 REQ-NF-050 GitHub Actions 설정 경로 명시
- **검증**: PRD v0.5 정합 주의 주석 유지

### Phase 3 · System Context / Component View 재구성 (영향 지점 #4, #5, #6, #7, #8, #11)
- §3.1 External Systems 재작성 (Supabase·Gemini 추가)
- §3.2 Client Applications — shadcn/ui · Tailwind 명시
- §3.3 / §6.1 API 구분 컬럼(Server Action | Route Handler) 추가
- §3.6.1 Component Diagram Mermaid 재작성
- §3.6.2 책임 매트릭스 기술 매핑
- §4.2.5 Observability 도구 체인 명시
- **검증**: Mermaid 렌더 무결성 수동 확인. 기존 8개 다이어그램 포함 총 11개 유지

### Phase 4 · Data / API 정합 (영향 지점 #13, #14)
- §6.2 Prisma 스키마 주석 병기
- §6.4 외부 의존 목록 구체화
- **검증**: INV-01~10 전부 Prisma 제약으로 표현 가능한지 1:1 매핑 확인

### Phase 5 · 리스크·변경이력 마감 (영향 지점 #15 + 부록 Z)
- §6.6 리스크 등록부에 R8/R9/R10 추가
- 부록 Z 변경 이력 Rev 1.4 추가
- 관리 규정 Revision 번호 1.4 갱신
- 파일명 `SRS_경제판단력교과서_v1.4.md` 로 리네임
- **검증**: `grep -c` 기반 최종 무결성 체크 (REQ-FUNC 42 / REQ-NF 52 / UC 14 / INV 10 / Mermaid 11 유지)

---

## 6. 검증 기준 (Definition of Done)

Revision 1.4 발행 직전 다음을 전부 충족해야 한다.

### 6.1 문서 무결성

- [ ] REQ-FUNC 42건 유지 (증감 없음)
- [ ] REQ-NF 52건 유지 (증감 없음)
- [ ] UC-01~14 14건 유지
- [ ] INV-01~10 10건 유지
- [ ] Mermaid 다이어그램 총 11개 이상
- [ ] Traceability Matrix 깨진 참조 0건

### 6.2 결정 반영 완전성

- [ ] C-TEC-001~007 전부 §1.5.1.2 본문에 수록
- [ ] D-CI / D-AUTH / D-TIER 파생 결정 §1.5.1.2에 명시
- [ ] 유료 전환 트리거 5건 문서화
- [ ] 기각 대안 4건 근거 기록

### 6.3 사용자 경험 훼손 검토 반영

- [ ] 3건의 주의 지점 각각에 완화 조치가 구체 섹션으로 연결됨
  - Cold start → Vercel Cron warm-up (§3.6, §6.6 R9)
  - Supabase pause → 주 1회 ping + 일 1회 `pg_dump` (§6.4, §6.6 R10)
  - PDF 한글 폰트 → `@react-pdf/renderer` + Pretendard embedding (§3.1, §3.6.2)

### 6.4 PRD 정합성

- [ ] PRD v0.5 와 상이한 수치·결정 지점 전부 "PRD v0.6 정합화 필요" 주석 유지
- [ ] ADR-004 본문 확정이 PRD §7.4 ADR-004("SRS 영역으로 이관") 와 충돌 없음 확인

---

## 7. 리스크 및 롤백 전략

### 7.1 실행 리스크

| 리스크 | 발생 가능성 | 영향 | 완화 |
|---|---|---|---|
| Mermaid 렌더러 호환성 (복잡한 Component Diagram) | 중 | 중 | GitHub·VSCode·Notion 3개 렌더러에서 각각 확인 |
| Phase 3 에서 Traceability Matrix 참조 깨짐 | 중 | 고 | 각 REQ ID를 `grep` 으로 변경 전후 매칭 |
| `@react-pdf/renderer` 한글 폰트 이슈 실측 | 중 | 중 | MVP 구현 단계에서 검증. Plan 수준에서는 대안(`puppeteer-core`) 병기 |
| Supabase Free 파일럿 MAU 초과 | 저 (Stage 1 SOM 300~1,000) | 중 | D-TIER 트리거 1번으로 사전 감지 |
| Vercel Hobby non-commercial 정책 변경 | 저 | 중 | Rev 발행 시점 Vercel 공식 약관 재확인 |

### 7.2 롤백 전략

Revision 1.4 발행 후 2주 내 critical 이슈 발생 시:

- **소규모 (문구·수치)**: Revision 1.4.1 패치 발행
- **중규모 (스택 선택 재검토)**: ADR-004 에 "재평가 트리거 도달" 주석 추가 후 Revision 1.5 발행
- **대규모 (스택 자체 부적합)**: v1.3 복원 + 새 ADR(ADR-006 스택 재결정) 신설. 그러나 §3의 훼손 검토가 이 가능성을 사실상 배제한다.

---

## 8. 다음 스텝

Ella 확인 후 다음 순서로 진행한다.

1. **이 Plan 문서 승인** → Revision 1.4 작업 착수 권한 확보
2. **Phase 1 실행** (ADR-004 확정 2지점)
3. **Phase 2~5 순차 실행** (§5 시퀀스)
4. **Revision 1.4 발행** 및 `present_files`
5. **PRD v0.6 정합화 백로그 기록** — 본 Plan 자체를 PRD v0.6 개정 회의 자료로 재활용 가능

---

## 부록 A · 본 Plan 작성 시 가정

- `SRS_경제판단력교과서_v1.3.md` 가 현재 유효 버전이며 Ella의 합의 하에 있다.
- PRD v0.5 는 §5.4(비용)·§7.4(ADR-004)에서 SRS v1.2~v1.4와 수치·결정 불일치를 가지며, 이는 PRD v0.6 승격으로 해소한다.
- Stage 1 파일럿 기간(12개월) 내 기술 스택 재변경은 없다고 가정한다. Stage 2 진입 시 재평가.

## 부록 B · 참고 (Mermaid · 새 Component View 스케치)

```mermaid
graph TB
    classDef user fill:#F4EDE1,color:#0B2A4A,stroke:#0B2A4A
    classDef nextjs fill:#000,color:#fff,stroke:#000
    classDef data fill:#3ECF8E,color:#fff,stroke:#3ECF8E
    classDef vercel fill:#0070F3,color:#fff,stroke:#0070F3
    classDef ci fill:#B58A00,color:#fff,stroke:#B58A00
    classDef ext fill:#E97B73,color:#fff,stroke:#E97B73

    U["👤 학습자 / 교사"]

    subgraph Vercel["Vercel Platform"]
        subgraph NextApp["Next.js App Router 단일 풀스택"]
            RSC["RSC · Pages<br/>(shadcn/ui · Tailwind)"]
            SA["Server Actions<br/>(진도·OX·스탬프)"]
            RH["Route Handlers<br/>(PDF · 공개 GET)"]
            AISDK["Vercel AI SDK<br/>(후킹 린터)"]
            CRON["Vercel Cron<br/>(warm-up · ping · pg_dump)"]
        end
        VA["Vercel Analytics"]
    end

    subgraph Supabase["Supabase"]
        SAUTH["Supabase Auth<br/>(RBAC · 세션)"]
        PG[("PostgreSQL<br/>+ Prisma Schema")]
        STORE[("Storage<br/>PDF 캐시 · 백업")]
    end

    subgraph ExtSvc["External Services"]
        YT[/"YouTube<br/>임베디드"/]
        GEMINI[/"Google Gemini API"/]
        RESEND[/"Resend<br/>(메일)"/]
        PLAUSIBLE[/"Plausible<br/>(privacy-first 분석)"/]
    end

    subgraph CIGate["GitHub Actions CI"]
        AXE["axe-core"]
        LH["Lighthouse"]
        HOOK["후킹 린터<br/>(정규식 + Gemini)"]
        PW["Playwright"]
        K6["k6"]
    end

    U --> RSC
    RSC --> SA
    RSC --> RH
    SA --> PG
    RH --> PG
    RH --> STORE
    SA --> SAUTH
    AISDK --> GEMINI
    SA --> RESEND
    CRON --> PG
    CRON --> SA
    VA -.수집.-> RSC
    RSC -. iframe .-> YT
    RSC -.선택.-> PLAUSIBLE
    CIGate -. 배포 차단 게이트 .-> NextApp

    class U user
    class RSC,SA,RH,AISDK,CRON nextjs
    class SAUTH,PG,STORE data
    class VA vercel
    class YT,GEMINI,RESEND,PLAUSIBLE ext
    class AXE,LH,HOOK,PW,K6 ci
```

---

**문서 종료**
