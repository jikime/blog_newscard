# 프로젝트 안내 — 콘텐츠 제작 하네스 모음

이 프로젝트에는 두 개의 하네스가 있습니다. 요청 성격에 따라 알맞은 오케스트레이터로 먼저 연결하세요.

- **① 판매 블로그** (`sales-blog-orchestrator`) — 판매형 블로그 글 + 이미지
- **② 카드뉴스** (`card-news-orchestrator`) — 입력 이미지를 codex_image로 편집한 SNS 카드뉴스 + 캡션

---

## 하네스 ① 판매형 블로그 작성

범용 상품·서비스 판매용 블로그를 **마스터 포맷**(`artifacts/references/master-format.md`)에 맞춰, **이미지까지 포함한 발행용 글**로 반복 생성하는 하네스입니다. 흐름은 입력 검증 → 작성 → 검수 → 이미지 생성 → 최종 조립입니다.

## 자연어 라우팅 (먼저 읽기)
아래 성격의 요청이면 스킬명을 직접 입력하지 않아도 **`sales-blog-orchestrator` 스킬을 먼저 사용**한다.

- "판매 블로그 써줘", "상품/서비스 블로그 작성해줘", "마스터 포맷으로 블로그", "이미지까지 블로그 만들어줘" → 초기 실행
- "이미지만 다시", "검수만 다시", "이 섹션만 다시 써", "도입 보완", "이전 글 기반 수정", "재실행/업데이트" → 부분 재실행
- 직접 호출 예: `sales-blog-orchestrator` 스킬 실행
- 단순 맞춤법 교정이나 비판매성 글은 이 하네스 대상이 아니다.

### 이미지 생성 규칙
블로그 이미지(대표·섹션)는 **반드시 `codex-image` 스킬로 생성**한다. `blog-image-maker` 에이전트가 `blog-image-generation` 매뉴얼을 따라 최대 5장 병렬로 만든다. 다른 이미지 생성 경로는 쓰지 않는다.

## 팀 구성 (일상 언어)
- `blog-input-planner` — 입력 변수를 모으고 빈칸을 확인 대상으로 분리하는 **자료 담당**
- `blog-writer` — 마스터 포맷대로 본문 초안을 쓰는 **작성자**
- `blog-reviewer` — SEO·사실성·체크리스트를 교차 검증하는 **검수자**
- `blog-image-maker` — codex_image로 이미지를 만드는 **이미지 담당**
- `sales-blog-orchestrator` — 전체 순서·팀 운영·승인 게이트를 묶는 **진행표**

## 주요 위치
| 목적 | 위치 |
|---|---|
| 전체 진행표(입구) | `.claude/skills/sales-blog-orchestrator/SKILL.md` |
| 작업 매뉴얼 | `.claude/skills/{blog-input-intake, blog-draft-writing, blog-qa-check, blog-image-generation}/SKILL.md` |
| 팀원 역할 카드 | `.claude/agents/*.md` |
| 기준 포맷(SSOT) | `artifacts/references/master-format.md` |
| 산출물 지도 | `artifacts/README.md` |
| 최종 글 | `artifacts/final/{slug}-blog.md` |
| 개선 기록 | `artifacts/improvement-log.md` |

## 원칙 (공통)
- 파일 생성/대규모 변경은 **청사진 → 승인 → 구성** 순서를 지킨다.
- **사실성 보존**: 검증되지 않은 수치·후기·기관명·논문·전문가를 만들지 않는다(검수자 차단 항목).
- 발행/게시 전 **사람 승인 게이트**를 통과한다. `final`은 자동 발행하지 않는다.
- 중간 결과는 대화가 아니라 `artifacts/` 파일로 남긴다.
- 이미지(블로그 이미지·카드 이미지)는 반드시 **codex_image 스킬**로 만든다.

---

## 하네스 ② 카드뉴스 제작

사용자가 입력한 **이미지를 codex_image로 편집**하고 카드 문구를 이미지에 렌더해 **SNS 카드뉴스 슬라이드**를 만들고, **`card-news.md` 규격**(`artifacts/references/card-news.md`)대로 Instagram·Facebook·Threads 캡션을 생성하는 하네스입니다. 흐름은 카드 스크립트 → (캡션 ∥ 카드 이미지) → 검수 → 최종 미리보기입니다.

### 자연어 라우팅 (먼저 읽기)
아래 성격의 요청이면 **`card-news-orchestrator` 스킬을 먼저 사용**한다.
- "카드뉴스 만들어줘", "이 이미지로 SNS 카드뉴스", "인스타 카드뉴스", "이미지 편집해서 카드뉴스", "블로그를 카드뉴스로" → 초기 실행
- "스레드 캡션만 다시", "N번 카드만 다시", "정사각만 다시", "이미지 바꿔서 다시", "재실행/업데이트" → 부분 재실행

### 팀 구성 (일상 언어)
- `card-content-planner` — 블로그+이미지에서 핵심을 뽑아 카드 스크립트를 짜는 **기획자**
- `sns-caption-writer` — 플랫폼별 캡션을 쓰고 글자 수를 실측하는 **캡션 작성자**
- `card-image-maker` — codex_image로 입력 이미지를 편집·문구 렌더하는 **카드 디자이너**
- `card-reviewer` — 글자 수·한글 가독성·수치를 검증하는 **검수자**
- `card-news-orchestrator` — 전체 순서·팀 운영·승인 게이트를 묶는 **진행표**

### 주의 (codex_image 한계)
codex_image는 생성 도구라 ① 입력 이미지 편집 충실도가 변동될 수 있고 ② 한글을 이미지에 직접 렌더하면 깨짐·오타가 잦으며 ③ 정확 해상도 강제가 어렵다. 그래서 카드 디자이너는 **생성 후 `sips`로 규격 정규화**하고, 검수자가 **PNG를 직접 열어 한글 렌더를 확인**하며, 2회 실패 시 대안(`gpt-image2`/`gemini-3-pro-imagegen`)을 안내한다.

### 주요 위치
| 목적 | 위치 |
|---|---|
| 전체 진행표(입구) | `.claude/skills/card-news-orchestrator/SKILL.md` |
| 작업 매뉴얼 | `.claude/skills/{card-content-planning, sns-caption-writing, card-image-editing, card-news-qa}/SKILL.md` |
| 기준 규격(SSOT) | `artifacts/references/card-news.md` |
| 사용자 입력 | `artifacts/inputs/source/{slug}/` (입력 이미지 + 블로그 글) |
| 최종 미리보기 | `artifacts/final/{slug}-cardnews.html` |

## 변경 이력
- 2026-06-13 — 하네스 ① 판매 블로그 신규 구축. Agent 4 / Skill 5 / artifacts 골격. 이미지 생성 codex_image 연동.
- 2026-06-13 — 하네스 ① 첫 실행(interior-commercial) 완주. blog-image-generation 스킬에 PNG 직접 검증·재시도 단계 보강.
- 2026-06-13 — 하네스 ② 카드뉴스 신규 구축. Agent 4 / Skill 5 추가. 입력 이미지 codex_image 편집 + 카드 문구 렌더 + 규격 정규화, card-news.md 규격 캡션, 한글 렌더 검수·재시도 게이트 포함.
