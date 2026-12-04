---
title: "CI 테스트와 staging 환경 만들기 실습 기록"
date: 2026-12-04 10:09:01 +0900
categories: [GitHub]
tags: [CI, GitHub Actions, staging, Cloud Run, pytest, 학습기록]
---

> 모두의연구소 AI 에이전트 과정 학습 기록입니다.
> Claude와의 대화 내용을 Claude가 초안으로 정리하고, 제가 검토·수정했습니다.
{: .prompt-info }

5노드 「CI 테스트와 staging 환경 만들기」 실습 기록입니다. 2026-12-03 12:30~17:30에 했습니다.

- 실습 앱: 앞 노드에서 Cloud Run에 배포한 `friend-agent` (하루친구 앱)
- 저장소: <https://github.com/ctaleez51-art/friend-agent>
- 실행 환경: Windows PowerShell. `gcloud` 대신 `gcloud.cmd`, 가상환경은 켜지 않고 `.venv\Scripts\python.exe` 를 직접 불러 씀

## 실습 재생 페이지

실습하면서 남긴 기록 32개를 순서대로 다시 볼 수 있게 만든 페이지입니다.

- [실습 재생 페이지 열기]({{ site.baseurl }}/assets/files/ci-staging-practice-replay.html)

## 스텝별 기록

| 스텝 | 한 일 | 결과 |
| --- | --- | --- |
| 1 | 교안 읽기 | - |
| 2 | 시작 상태 확인, pytest 설치, 템플릿 테스트 | 서비스·변수 5개·deploy.yml·최근 배포 ✓, `10 passed` |
| 2 | 약속 시각 테스트(E07) `tests/test_reminder_time.py` 추가 | `11 passed` |
| 2 | 시간대 패치를 `try/timezone` 브랜치에 넣고 한국 시간으로 테스트 | 버그가 있는데도 `11 passed` (PowerShell은 `TZ=UTC` 가 안 돼서 비교는 3스텝 CI로) |
| 2 | 테스트 파일 PR #8 → main 머지 | 자동 배포 ✓ 1m45s |
| 3 | `ci.yml` PR #9 | CI `test` ✓ 22s, `11 passed` → main 머지 |
| 3 | 시간대 버그 PR #10 | CI ✗ `1 failed, 10 passed`, 08:00 대신 17:00. 머지 안 하고 닫음 |
| 4-1 | staging 키 | 새 키 없이 production과 같은 시크릿 `llm-api-key` 를 쓰기로 정함 |
| 4-2 | `friend-agent-staging` 생성 (`ENV=staging`, 최대 인스턴스 1) | "테스트 환경 (staging)" 배너 확인 |
| 4-3 | GitHub 환경 staging·production, production 승인자 지정, 환경별 `SERVICE`·`ENV` | 완료. 관리자 우회 칸은 교안대로 켜 둠 |
| 4-4 | `staging` 브랜치 생성, `deploy.yml` 을 두 환경용으로 바꾸는 PR #11 (→ staging) | CI ✓ |
| 4-5 | PR #11 staging 머지 | `test` → `deploy` 순서로 staging만 배포, production 그대로 |
| 4-6 | staging→main PR #12 머지, production 배포 승인을 내가 직접 누름 | production의 `env` 가 `local` → `production` 으로 바뀌어 개발용 패널이 꺼짐 |
| 5 | main·staging 브랜치 보호 (PR 필수, `test` 필수, 관리자에게도 적용) | main 직접 push → `GH006` 거절 |
| 6 | 문제 A(위기 표현 판정) PR #13 | CI ✗ 109 안내 없음, 머지 막힘, 닫음 |
| 6 | 문제 B(날씨 키워드) PR #14 | CI ✗ 날씨 도구 안 고름, 머지 막힘, 닫음 |
| 6 | 문제 C(시간대) PR #15 | CI ✗, 머지 버튼 비활성화 확인, 닫음 |
| 6 | 문제 D(보내기 버튼 숨김) PR #16 → staging | CI ✓인데 staging에서 버튼이 사라짐. 되돌리기 PR #17로 복구, main으로 안 보냄 |
| 6 골라서 해 보기 | 안 함 | "도전: 내 앱에 CI 붙이기"는 세무신고앱에 나중에 하기로 함 |
| 7 | 건너뜀 | 실습 없음 |

## 끝난 상태

- 내 PC는 `staging` 브랜치, GitHub과 같음
- production은 main 커밋 `95a67a8` (ENV=production), staging은 PR #17 머지 커밋

## 나중에 할 것

- 세무신고앱에 CI 붙이기: "이런 입력에는 이렇게 나와야 한다" 예시를 하나 정해 테스트로 만들고, PR마다 그 테스트를 돌리는 GitHub Actions 워크플로를 붙인다. 일부러 망가뜨린 PR에서 CI가 실패하는지까지 확인한다.
