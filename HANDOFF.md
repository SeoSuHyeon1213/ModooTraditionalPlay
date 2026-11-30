# 인수인계 — 모두의 전통놀이 (Unity VR, 사방치기) (2026-11-30 작성)

> 교육기관 계정 만료에 대비해 작성한 인수인계 문서입니다. 협업 지침은 `CLAUDE.md`와 `AGENTS.md`, 구현 항목은 `docs/사방치기_구현_체크리스트.md`와 `docs/사방치기_개선_가이드라인.md`에 있습니다.

## 한 줄 요약
낙안읍성 배경에서 전통놀이(현재는 사방치기)를 VR로 체험하는 게임입니다.

## 환경
- Unity **6000.3.10f1**, XR Interaction Toolkit, UltimateXR, OpenXR / AndroidXR
- GitHub: `https://github.com/SeoSuHyeon1213/ModooTraditionalPlay`
- Unity 제어는 Unity Pipeline 패키지로 합니다(unity-mcp에서 바꿈).
- 역할 분담: GPT는 지휘와 이미지, Claude는 구현과 검증, **씬 배치와 Inspector 연결은 사용자**가 합니다.

## 지금 상태 (2026-11-29 기준)
- 마지막 머지: PR #1(사방치기 XR 잡기 투척, 전진 QTE, 땅따먹기, 경계선)
- 작업 브랜치는 삭제했고 `main`으로 정리했습니다.
- **커밋하지 않은 수정 12개**(XR 설정, Terrain, 폰트, ProjectSettings 등)와 **stash 1개**가 있습니다.

## 다음 할 일
- 체크리스트 대부분이 아직 `[ ]`입니다. 프로토타입이 있어도 **Inspector 연결과 Play 검증 전에는 완료로 표시하지 않는 규칙**입니다.
- 우선순위가 높은 항목:
  - [ ] 시작 UI → SpawnPoint 이동, 게임 상태 관리(준비, 위치 선택, 파워, 투척, 전진, 회전, 복귀, 망 줍기, 땅따먹기, 클리어)
  - [ ] 1~8번 칸 판정, 하늘 구역, 경계선 접촉, LandingPoint 배치
  - [ ] 오른손 Ray로 목표 위치 지정, 파워 게이지(0~100 왕복, 칸별 필요 파워 ±10)

## 계정 이전 체크
- [ ] GPT를 학교 계정으로 쓰고 있었다면 새 계정에서 `CLAUDE.md`의 우편함 규칙(`docs/ai-mailbox/`)을 다시 알려 주세요.
