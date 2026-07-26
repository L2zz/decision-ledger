# decision-ledger

[English](README.md) · **한국어**

Decision Ledger는 하나의 동작을 정의합니다 — **"이 결정, 알고 승인하는 건가요?"**
최종 전제 게이트와 그 Decision Record를 함께 소유합니다. 결정이 효력을 갖기 직전에 — finding 억셉, PR 열기, push, 머지 — 결정자를 증거
앞에 세우고, 결론이 아니라 전제를 확인하고, 결정을 이유와 함께 기록합니다. 이
동작은 억셉이 일어나는 곳 어디에나 적용됩니다: 에이전트와의 대화, 로컬 최종
리뷰, 그리고 GitHub PR(gh 래퍼). 이 게이트가 도는 곳에서 "억셉"은 더 이상
"누군가 yes를 클릭했다"가 아니라 — **핵심 내용을 이해했고 책임질 준비가 되어
있다**는 뜻이 됩니다.

**요약**

| | |
|---|---|
| 핵심 동작 | 억셉 직전, 결정자를 증거 앞에 세우고 전제를 확인시킨 뒤 이유와 함께 기록합니다 |
| 표면 | 대화 세션(PR 열기·push·위험 커맨드 직전) · 로컬 최종 리뷰 · GitHub PR(gh 래퍼) |
| 무엇이 아닌가 | AI 리뷰어가 아닙니다(리뷰 코멘트 0 생성) — 대신 결정해 주지도 않습니다 |
| 기록 | 이슈당 Decision Record 하나: 누가 · 무엇을 · 왜 · 어떤 증거를 보고 |
| 성숙도 | v0.1 프로토타입(Claude Code 스킬); 라이브 테스트 PR 1건에서 수동 검증, 자동화 테스트 없음 |
| 필요한 것 | [Claude Code](https://claude.com/claude-code) (+ GitHub 표면은 인증된 `gh` CLI) |

**목차**

1. [배경](#1-배경)
2. [핵심 동작](#2-핵심-동작)
3. [표면](#3-표면)
4. [예시](#4-예시)
5. [기록 (Decision Record)](#5-기록-decision-record)
6. [설계 불변식](#6-설계-불변식)
7. [빠른 시작](#7-빠른-시작)
8. [관련 연구·참조](#8-관련-연구참조)
9. [라이선스](#9-라이선스)

## 1. 배경

### 코인 플립 — 이해 없이 억셉하기

Duolingo는 사람 감독관들이 잘못된 AI 경보를 어떻게 다루는지 연구했습니다
([Belzak et al. 2025](https://aclanthology.org/2025.aimecon-wip.11.pdf)).
감독관 모르게 가짜 치팅 신호를 실제 시험 리뷰 큐에 심었더니, 원래 가이드라인
아래에서는 가짜 신호의 약 **50%** 만 거절했습니다 — 동전 던지기입니다. 가이드라인을
*보강 증거* 중심으로 고치자 — AI 신호를 판결이 아니라 *검증해야 할 경보*로 다루게
하자 — 가짜 신호 거절률이 **71%** 로 올랐습니다(진짜 신호 거절도 소폭 늘어나는
트레이드오프 포함). 모델 교체도, UI 개편도 아닌 프레이밍 변경이었습니다.

같은 코인 플립이 AI 보조 개발의 억셉 순간마다 흐릅니다. PR 리뷰 finding을,
에이전트가 제안한 커맨드를, 제대로 이해하지 못한 채 승인해 본 적이 아마 있을
겁니다. 이 프로젝트는 그 자각에서 시작했습니다.

### 무엇이 돕는가 — 설명이 아니라 강제 장치

AI 보조 의사결정 통제 연구의 두 가지 발견입니다
([Buçinca et al. 2021](https://arxiv.org/abs/2102.09692)):

- **설명만으로는 과신(overreliance)이 줄지 않았습니다.** 이 연구들에서 사람들은
  근거가 붙어 있든 없든 틀린 AI 제안을 비슷한 비율로 받아들였습니다.
- **인지적 강제 장치(cognitive forcing function)는 줄였습니다.** 억셉 전에 증거를
  가지고 *무언가 하게* — 확인하게, 답하게 — 만들면 같은 환경에서 과신이 유의미하게
  줄었습니다. 단, 가장 효과적인 개입일수록 사용자 만족도가 가장 낮았습니다 —
  그래서 **드물고 선택적**이어야 합니다. 아니면 사람들이 우회합니다.

### 빠져 있는 레이어

AI 도구는 *제안*을 늘렸지, *이해*를 늘리지 않았습니다. GitHub의 "Approve"도,
권한 프롬프트의 "yes"도 클릭일 뿐 — 판단된 승인과 도장 찍기(rubber stamp)를
구분해 주지 않습니다. 인접 영역에는 이미 기록 양식이 있습니다 — 아키텍처 결정에는
[ADR](https://github.com/joelparkerhenderson/architecture-decision-record)이,
정적분석 finding에는 교환 포맷([SARIF](https://sarifweb.azurewebsites.net/))이
있습니다 — 그런데 **승인이라는 결정**을 이해 강제와 함께 기록하는 양식은 없습니다.
Decision Ledger가 그 레이어입니다.

## 2. 핵심 동작

표면과 무관하게, 동작은 한 번만 정의됩니다:

```
결정이 효력을 갖기 직전에만                        ← 드물고 선택적 (최종 관문)
  1) 결정자를 증거 앞에 세운다                     ← 실제 diff · 실제 코멘트 · 실제 대상
  2) 결론이 아니라 전제를 묻는다                   ← "이 finding이 딛고 선 것을 확인했나?"
  3) 위험한 전이에는 이유를 요구한다               ← 없으면 되묻고 보류. 지어내지 않음
  4) 결정을 이유와 함께 기록한다                   ← 레코드: 누가·무엇을·왜·어떤 증거
```

아래 세 표면은 이 동작 하나를 각자의 억셉 순간에 감싼 래퍼입니다.

### 게이트 메커니즘

게이트는 ledger 옆에 따로 겹쳐 놓는 제품이 아닙니다. 각 억셉 대상마다 실제 증거를
보는 사람이 구체적인 전제에 능동적으로 답합니다: `confirmed`, `checked — it is
wrong`, `skip`. 잘못됨 확인은 `premise_outcome: checked_wrong`으로 기록할 뿐 자동으로
결정으로 바꾸지 않고, 건너뜀은 `premise_outcome: skipped`으로 기록하며 항목을
`unreviewed`로 남깁니다. GitHub에서는 아래 세 사람이 조작하는 체크박스를 모두
렌더하고, 정확히 하나가 체크돼야 파서가 레코드를 갱신합니다. 0개 또는 여러 개면
게이트를 다시 엽니다. 대화에서는 같은 machine value로 인터랙티브 응답을 받습니다.
에이전트가 대신 체크하지 않습니다. 같은 이벤트에 범용 LGTM 게이트를 하나 더 돌리는
것은 금지합니다. 마찰이 겹치면 검증이 아니라 클릭스루를 학습시키기 때문입니다.

```md
- [ ] `premise:confirmed` — 독립적으로 확인함
- [ ] `premise:checked_wrong` — 전제 또는 증거가 잘못됨
- [ ] `premise:skipped` — 이 이슈를 unreviewed로 남김
```

## 3. 표면

### 대화 세션 — 억셉 순간의 게이트

에이전트와 작업하다 최종 순간이 올 때: "이제 PR 올릴까?", push 직전, 위험한
커맨드 승인 직전. 게이트는 요약 카드가 아니라 실제 대상을 폅니다 — 어느 레포의
어느 브랜치에 무엇이 들어가는지, 이 커맨드가 실제로 무엇을 건드리는지 — 그리고
전제를 확인한 뒤에만 진행합니다.

### 로컬 최종 리뷰 — PR 이전

push 전에 로컬 리뷰(자체 리뷰, 다른 모델 교차 리뷰)의 finding을 소비해 같은
게이트를 돌리고, ledger를 같은 레코드 포맷으로 `.decisions/<branch>.yaml`(브랜치명의
슬래시는 `-`로 정규화)에 남깁니다.

### GitHub PR — gh 래퍼

PR에 이미 달린 리뷰 코멘트(CodeRabbit, Codex, Claude, 사람 — 인라인 + 톱레벨)를
API로 읽습니다. 도구 쪽 협조는 필요 없습니다. 리뷰어들이 같은 문제를 지적한
finding은 이슈 하나로 병합하고(같은 버그에 대한 Codex #12 + CodeRabbit #8 → 이슈
하나), 모든 원본 코멘트 딥링크를 증거로 유지합니다. 결정은 게이트를 거쳐 PR
본문의 `### Review Decisions` 섹션에 기록됩니다 — 사람용 체크리스트 + 기계용 숨김
JSON, 한곳에.

계획(v0.2): 에이전트 세션이 없는 팀원도 평범한 PR 코멘트로 결정할 수 있게 하는
**기록원(scribe) GitHub Action**. 사람이 실제로 말한 결정만 기록하고, 이유가
없으면 되묻습니다 — 결정을 생성·보완·승격하지 않습니다. 리뷰 코멘트의 체크박스
이벤트는 GitHub Actions를 발화시키지 않는 것으로 실측됐기 때문에, 이벤트 추적이
아니라 수렴(reconcile) 루프로 설계합니다.

## 4. 예시

대화 표면에서, PR 열기 직전:

```
사용자: 이제 PR 올리자
게이트: 이 PR은 feat/retry-refactor → main 입니다. 열기 전에 두 가지가 미결입니다.
        - retry-002 · 성공해도 n회 재시도 (accepted_risk 요청됨) — 이유가 아직
          없습니다. 왜 감수해도 되나요?
        - diff에 마이그레이션 1건 포함 — 롤백 경로를 확인했나요?
사용자: retry-002는 do_request가 멱등이라 무해. 마이그레이션은 down 스크립트 확인함
게이트: 기록했습니다 (2/2). PR을 엽니다.
```

GitHub 표면에서, PR 본문에 기록된 ledger — 아래는 라이브 테스트 PR에서 검증된
흐름 그대로입니다:

```md
### Review Decisions <!-- decision-ledger -->

Decided **2/4** · `accepted_risk` / `dismissed` require a reason.

**retry-001 · retry() discards success/failure · `requires_fix` — decided by jihoon**
- [x] requires_fix — sources: Codex, CodeRabbit · evidence: [Codex](#discussion_r…) · [CodeRabbit](#discussion_r…)

**retry-004 · naming nit · `unreviewed` — bare "lgtm" rejected, reason requested**
- [ ] `premise:confirmed` — 독립적으로 확인함
- [ ] `premise:checked_wrong` — 전제 또는 증거가 잘못됨
- [ ] `premise:skipped` — 이 이슈를 unreviewed로 남김
- sources: human:jihoon · evidence: [comment](#issuecomment-…)

<!-- decision-ledger:data
[{"id":"retry-001","premise_outcome":"confirmed","status":"requires_fix", …}]
-->
```

두 번째 이슈에 주목해 주세요: 이유 없는 "lgtm"은 기각(`dismissed`)으로 넘어가지
못하고 `unreviewed`로 남아 이유를 되묻습니다. 이것이 게이트의 존재 이유입니다.

## 5. 기록 (Decision Record)

이슈 하나가 **Decision Record** 하나로 저장됩니다:

```json
{
  "id": "retry-001",
  "title": "retry() discards success/failure (returns None)",
  "premise_outcome": "confirmed",
  "status": "requires_fix",
  "reason": "",
  "confidence": "high",
  "evidence": ["github://comment/3563220095", "github://comment/3563220112"],
  "sources": ["codex", "coderabbit"],
  "decided_by": "jihoon",
  "recommendation": "requires_fix"
}
```

| status | 뜻 | 이유 필수 |
|---|---|---|
| `unreviewed` | 아직 사람의 결정 없음 | — |
| `requires_fix` | finding이 유효함; 머지 전 수정 | 아니오 |
| `accepted_risk` | 인지하고 감수함, 이유 명시 | **예** |
| `dismissed` | 오탐으로 판정 | **예** |
| `resolved` | `requires_fix`였다가 수정 완료 | 아니오 |

`premise_outcome`은 증거 확인을 결정과 별도로 기록합니다: `unconfirmed`(필드가 없는
기존 레코드 포함), `confirmed`, `checked_wrong`, `skipped`. `confirmed`일 때만 결정
status를 정할 수 있으며, `checked_wrong`과 `skipped`는 `unreviewed`를 유지합니다.

`confidence`는 결정자에게 닿기 전에 finding이 실제로 얼마나 검증됐는지를
표시합니다(`high` = 추적·재현됨, `speculative` = 패턴 매칭만). speculative 이슈가
먼저 표시되어, 근거가 약한 finding이 추적된 finding과 같은 권위로 다뤄지는 대신
검증부터 받게 됩니다.

크로스툴 프로토콜 채택은 명시적으로 **목표가 아닙니다**. Decision Record는 먼저 당신 결정의
책임 기록입니다. 언젠가 다른 도구가 읽거나 내보낸다면 보너스일 뿐, 의존성이
아닙니다.

## 6. 설계 불변식

이 도구가 "더 보기 좋은 도장 찍기"로 퇴행하지 않게 지키는 규칙들입니다.

1. **결론이 아니라 전제를 묻습니다.** "이거 억셉?"이나 제네릭한 "확실합니까?"가
   아니라 — 항상 이 결정이 딛고 선 구체적인 것을 묻습니다.
2. **증거 앞에서 결정합니다.** 결정은 실제 diff와 실제 코멘트 앞에서 —
   PR 화면에서, 또는 로컬로 코드를 펼쳐 놓고 — 내립니다. 증거에서 떼어낸 깔끔한
   선택지 카드는 단계만 늘어난 코인 플립입니다.
3. **위험 감수·기각에는 이유가 필수입니다.** 맨숭한 "ok/lgtm"은 절대
   `accepted_risk`가 되지 않습니다 — 이유를 되묻습니다. 이유를 대신 지어내는 일은
   없습니다.
4. **기계가 쓰고, 사람이 읽습니다.** 마찰은 *판단*에 있어야지 데이터 입력에 있으면
   안 됩니다. 사람은 결정을 평문으로 말하고, 체크리스트·JSON·진행 카운트는 기계가
   씁니다. ledger 마크다운을 손으로 고치는 사람은 없어야 합니다.
5. **드물고 선택적으로.** 게이트는 최종 순간(PR 열기/머지, push, 비가역 결정)에만
   돕니다 — 모든 제안마다 뜨면, 게이트를 클릭으로 넘기는 훈련만 시킵니다.
6. **정직한 확신 표시.** 검증된 finding과 추측(speculative)은 구분해 표시하고
   (`confidence` 필드), 추측부터 결정자의 주의를 받습니다.
7. **최종 게이트는 하나입니다.** 전제 확인 UX는 Decision Ledger의 Gate 단계이며,
   같은 이벤트에 병렬 최종 게이트가 발화하면 안 됩니다.

## 7. 빠른 시작

> **성숙도 안내**: 초기 프로토타입입니다. 이 저장소의 스킬 파일 하나를 Claude
> Code에 복사하면 바로 쓸 수 있지만, 아직 패키징·릴리스 전입니다.

```bash
mkdir -p ~/.claude/skills/decision-ledger
curl -fsSL https://raw.githubusercontent.com/L2zz/decision-ledger/main/SKILL.md \
  -o ~/.claude/skills/decision-ledger/SKILL.md
```

그다음 Claude Code 세션에서, 최종 순간에:

```
"이제 PR 올리자" · "final review" · "아직 결정 안 된 이슈만 보여줘"
```

게이트가 현재 표면을 감지해(대화 결정인지, 로컬 리뷰인지, 열린 PR인지) 같은
동작을 돌립니다. 재실행은 멱등입니다 — 기존 ledger를 갱신하지 중복 생성하지
않습니다.

## 8. 관련 연구·참조

- [Belzak et al. 2025 — "When Machines Mislead"](https://aclanthology.org/2025.aimecon-wip.11.pdf):
  Duolingo 감독 연구(증거 중심 가이드라인 아래 가짜 신호 거절 50%→71%, 명시된
  트레이드오프 포함). 좋은 2차 정리는 [ZenML LLMOps 데이터베이스](https://www.zenml.io/llmops-database/engineering-human-ai-interaction-for-high-stakes-exam-proctoring)에 있습니다.
- [Buçinca et al. 2021 — cognitive forcing functions](https://arxiv.org/abs/2102.09692):
  이 프로젝트가 구현하는 메커니즘; 해당 환경에서 설명만으로는 과신이 줄지
  않았다는 근거이기도 합니다.
- [ADR](https://github.com/joelparkerhenderson/architecture-decision-record):
  기록 양식. 여기서는 아키텍처 선택 단위가 아니라 승인 결정 단위로 적용합니다.
- [SARIF](https://sarifweb.azurewebsites.net/): finding 교환의 인접 표준.
  Decision Ledger는 현재 PR 리뷰 코멘트를 소비하며 SARIF 파일은 읽지 않습니다.
  SARIF 입력이 추가된다면 소스 하나가 더해지는 것이지 재발명이 아닙니다.
- AI 코드리뷰 도구들(CodeRabbit, Codex, Greptile, …): 이 프로젝트가 소비하는
  finding을 생산합니다. Decision Ledger의 틈새는 더 좁고 다릅니다: 어떤 도구를 쓰든
  그 위에서, 명시적인 사람의 결정을 — 증거·이유와 함께 — 기록하는 것.

## 9. 라이선스

[MIT](LICENSE).
