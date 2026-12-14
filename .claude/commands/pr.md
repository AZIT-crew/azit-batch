---
description: 현재 브랜치를 /review로 점검하고 PR 초안을 만든 뒤, 사용자 검수를 받고 develop 대상으로 PR 생성
argument-hint: "[--draft] [PR에 꼭 넣을 내용이나 관련 이슈 번호]"
---

현재 브랜치로 PR을 올립니다. **사용자 승인 없이 push하거나 PR을 생성하지 마세요.**

추가 요청: $ARGUMENTS

## 1. 사전 확인

- 현재 브랜치가 `develop`이나 `main`이면 멈추고, 작업 브랜치를 만들지 사용자에게 묻습니다. 브랜치 이름은 기존 규칙대로 `{type}/{kebab-case}` 형식입니다(예: `feature/social-account-#9`, `chore/gabia-db-secrets-develop`).
- 커밋하지 않은 변경이 있으면 목록을 보여주고, 커밋할지 제외할지 묻습니다. 커밋 메시지는 기존 규칙대로 `type: 한국어 요약` 형식입니다(예: `fix: 주문 만료 잡 코드 리뷰 반영`).
  - 제외하기로 하면, 사전 리뷰가 작업 트리의 파일을 읽기 때문에 그대로 두면 제외한 변경까지 검토됩니다. 잠시 stash로 치워 둘지 묻고, 승인하면 `git stash push --include-untracked -m "pr-excluded-<타임스탬프>"`를 실행합니다.
    - 명령이 실패하거나 실행 뒤에도 `git status --porcelain`이 비어 있지 않으면, 리뷰를 진행하지 말고 남은 변경 목록과 함께 직접 정리하도록 안내한 뒤 멈춥니다.
    - 성공하면 `git stash list`에서 방금 만든 메시지의 항목을 찾아 그 커밋 SHA를 기록합니다.
  - 복원은 PR 생성까지 끝나거나 중간에 멈출 때, **이번에 기록한 항목이 있을 때만** 합니다. 기록이 없으면 stash를 건드리지 않습니다.
    - 기록한 SHA에 해당하는 `stash@{n}`을 다시 찾아 `git stash pop --index stash@{n}`으로 staged 상태까지 복원합니다.
    - 충돌하면 stash는 그대로 남으므로, 해당 항목 이름을 알려주고 직접 해결하도록 안내합니다.
- `git fetch origin develop` 후 `git log --oneline origin/develop..HEAD`로 이 PR에 들어갈 커밋을 확인합니다. 커밋이 없으면 멈춥니다.

## 2. 사전 리뷰

`.claude/commands/review.md`를 읽고 리뷰 범위를 `origin/develop...HEAD`로 지정해 그 절차대로 관점별 서브에이전트 리뷰를 실행합니다. PR에서 제외한 미커밋 변경은 지적하지 않습니다.

- 리뷰 결과는 `/review`의 보고 형식 그대로 보여줍니다.
- 고칠 것에 Critical 항목이 있으면 PR 초안으로 넘어가기 전에 결과를 보여주고, 먼저 고칠지 그대로 올릴지 묻습니다. 고치기로 하면 수정분을 커밋했는지 확인하고, 최종 커밋으로 리뷰를 다시 실행합니다.
- Major 항목은 초안과 함께 보여주고, PR 본문의 "주의 사항"에 남길지 사용자가 정하게 합니다.

## 3. PR 초안 작성

**제목**: `[TYPE] 한국어 요약` 형식으로 씁니다. TYPE은 `FEAT`, `FIX`, `REFACTOR`, `PERF`, `TEST`, `DOCS`, `STYLE`, `CHORE` 중 커밋 내용에 맞는 것을 고릅니다.

**라벨**: 레포에 있는 라벨 중에서 TYPE에 맞는 것을 붙입니다.

| TYPE | 라벨 |
|------|------|
| `FEAT` | `✨ feat` |
| `FIX` | `🐛 fix` |
| `REFACTOR` | `♻️ refactor` |
| `PERF` | `⚡️ perf` |
| `TEST` | `✅ test` |
| `DOCS` | `📝 docs` |
| `STYLE` | `🎨 style` |
| `CHORE` | `🔧 chore` |

- 변경 성격이 둘 이상이면 라벨을 함께 붙입니다(예: 기능 추가와 문서 작성이 같은 비중이면 `✨ feat`, `📝 docs`). 주된 성격은 제목의 TYPE과 맞춥니다.
- 붙이기 전에 `gh label list`로 라벨이 실제로 있는지 확인합니다. 없으면 만들지 말고 초안에 표시해 사용자에게 묻습니다.

**담당자**: PR을 올리는 본인(`@me`)으로 지정합니다.

**본문**: `.github/pull_request_template.md`의 구조를 그대로 채웁니다.
- 실제로 확인하지 않은 체크리스트 항목은 체크하지 않습니다(예: 로컬에서 잡을 실행하지 않았으면 "수동 테스트(잡 실행)" 항목은 비워 둠).
- 관련 이슈를 모르면 지어내지 말고 사용자에게 묻거나 "없음"으로 둡니다.

**배포 절차**: 사전 리뷰에서 review-deploy-safety가 실행됐다면,
- 템플릿의 "DB 스키마 변경", "JobParameter 추가 또는 변경", "새로운 환경 변수", "기존 잡의 멱등성에 영향" 항목을 그 결과에 맞게 체크합니다.
- "⚠️ 주의 사항" 아래에 `### 배포 절차` 소제목으로 배포 전 DDL, 서버 cron·`.env` 변경, azit-server와 맞춰야 할 순서, 롤백 시 주의점을 넣습니다. DDL이 초안이면 그렇게 표시합니다.
- 배포를 여러 PR로 나눠야 한다는 지적이 있으면, 초안을 만들기 전에 이 PR에서 어디까지 할지 사용자에게 먼저 묻습니다.

**시각화**: 읽는 사람이 이해하기 쉬워지는 경우에만 Mermaid 다이어그램을 "배치 변경 요약" 앞에 넣습니다.
- Reader → Processor → Writer 흐름이나 Step 구성이 바뀌면 `flowchart`
- 외부 API(소셜 해제, S3, Discord) 호출 순서와 실패 처리가 중요하면 `sequenceDiagram`
- 회원 파기, 주문 만료처럼 상태 전이가 바뀌면 `stateDiagram-v2`
- 설정값 변경이나 몇 줄짜리 버그 수정처럼 단순한 PR에는 넣지 않습니다.

## 4. 검수 요청

아래를 한 번에 보여주고 승인을 기다립니다.

```
브랜치: <현재 브랜치> → develop
커밋: <개수>개
사전 리뷰: <결론 한 줄> · 고칠 것 n · 결정 필요 n

제목: [TYPE] ...
라벨: ✨ feat, ...
담당자: @me (<gh api user --jq .login 결과>)

본문:
<완성된 본문>
```

사용자가 수정을 요청하면 반영해서 다시 보여줍니다. 명확하게 승인할 때까지 다음 단계로 넘어가지 않습니다.

## 5. PR 생성

승인을 받으면:

1. 본문을 임시 파일에 저장합니다.
2. `git push -u origin <현재 브랜치>`
3. `gh pr create --base develop --title "<제목>" --body-file <임시 파일> --assignee @me --label "<라벨1>" --label "<라벨2>"` (인자에 `--draft`가 있으면 `--draft` 추가)
   - 라벨이나 담당자 지정만 실패하고 PR은 만들어졌으면, 다시 만들지 말고 `gh pr edit <번호> --add-label ... --add-assignee @me`로 한 번 더 시도한 뒤 결과를 알립니다.
4. 생성된 PR 링크를 알려주고, CodeRabbit 리뷰가 끝나면 `/coderabbit`로 이어서 처리할 수 있다고 안내합니다.
