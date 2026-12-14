---
description: PR의 CodeRabbit 리뷰를 가져와 적용/반려/보류로 분류하고, 사용자 검수 후 승인된 항목만 반영·댓글·resolve
argument-hint: "[PR 번호, 생략 시 현재 브랜치의 PR]"
---

CodeRabbit 리뷰를 처리합니다. **사용자 승인 없이 코드를 수정하거나, 커밋·push하거나, 댓글을 달지 마세요.**

PR 번호: $ARGUMENTS
(비어 있으면 `gh pr view --json number -q .number`로 현재 브랜치의 PR을 찾습니다.)

시작하기 전에 `gh pr view <번호> --json headRefName,headRefOid`로 PR의 브랜치와 최신 커밋을 구하고, 현재 브랜치 이름과 `git rev-parse HEAD`가 모두 일치하는지 확인합니다. 다르면 알리고 멈춥니다(로컬이 뒤처졌으면 pull, 앞서 있으면 push가 먼저 필요하다고 안내합니다).

`git status --porcelain`이 비어 있지 않으면(미커밋 변경이 있으면) 판단이 PR 커밋과 달라질 수 있으므로, 커밋하거나 치운 뒤 다시 실행하라고 안내하고 멈춥니다. 확인을 통과하면 이 시점의 PR 커밋 SHA를 **검토 기준 SHA**로 기록합니다.

## 1. CodeRabbit 리뷰 완료 확인

1. `gh pr view <번호> --json headRefOid -q .headRefOid`로 최신 커밋 SHA를 구합니다.
2. `gh api --paginate repos/{owner}/{repo}/pulls/<번호>/reviews`에서 작성자가 `coderabbitai[bot]`이고 `commit_id`가 최신 SHA와 같은 리뷰가 있는지 확인합니다.
3. 없으면 30초 간격으로 최대 10분까지 다시 확인합니다. 그래도 없으면 "CodeRabbit 리뷰가 아직 끝나지 않았다"고 알리고 멈춥니다.
   - 이전 커밋에 대한 리뷰만 있으면 그 사실을 알리고, 이전 리뷰 기준으로 진행할지 묻습니다.

## 2. 리뷰 항목 수집

- **인라인 스레드**: `gh api graphql`로 `reviewThreads`를 조회해서 `isResolved == false`이고 첫 코멘트 작성자가 `coderabbitai`인 스레드를 모읍니다. 스레드 id, `path`, `line`, `isOutdated`, 첫 코멘트의 `databaseId`와 본문을 저장합니다.
- **리뷰 본문 속 항목**: CodeRabbit은 일부 지적(Nitpick, 변경 범위 밖 코멘트)을 스레드가 아니라 리뷰 본문에 접어서 넣습니다. 모든 CodeRabbit 리뷰 본문에서 이 항목들도 함께 모으되, 이미 PR 댓글로 답한 항목과 중복은 제외합니다. 이 항목은 스레드가 없으므로 나중에 PR 댓글 하나로 답합니다.
- `isOutdated`인 스레드는 이미 코드가 바뀐 것이니 "이미 반영됐을 가능성"으로 표시합니다.

## 3. 항목별 판단

항목마다 **실제 코드를 Read로 읽고**, CodeRabbit의 지적이 맞는지 직접 확인합니다. 판단 기준은 저장소 루트의 `CLAUDE.md`입니다.

- **적용**: 지적이 맞고, 변경 범위가 이 PR에 맞음. 구체적인 수정안을 준비합니다.
- **반려**: 지적이 틀렸거나, CLAUDE.md 규칙과 충돌하거나(예: 외부 API 연동 잡의 통합 테스트는 수동 테스트로 대체 허용, Processor의 의도된 `null` 반환), 의도된 설계임. 근거가 담긴 답글 초안을 준비합니다.
- **보류**: 맞는 지적이지만 이 PR 범위를 벗어나거나, 판단에 사용자 결정이 필요함. 별도 이슈로 뺄지 제안합니다.

CodeRabbit이 붙인 등급(`Critical/Major/Minor`)과 수정 난이도(`Quick win/Heavy lift`)를 표에 그대로 옮기되, 등급이 과하거나 약하다고 판단되면 이유와 함께 표시합니다. 표는 등급 순으로 정렬합니다.

CodeRabbit의 말을 그대로 믿지 말고, 코드에 근거해서 판단하세요. 확신이 낮으면 그렇게 표시합니다.

## 4. 검수 요청

아래 형식으로 보여주고 승인을 기다립니다.

```
CodeRabbit 리뷰: 인라인 n개 / 본문 항목 n개 (outdated n개)

| # | 등급 | 위치 | 지적 요약 | 판단 | 이유 |
|---|------|------|----------|------|------|
| 1 | Major · Quick win | FooItemProcessor.kt:42 | ... | 적용 | ... |
| 2 | Minor · Quick win | BarJobConfig.kt:10 | ... | 반려 | CLAUDE.md 7절 수동 테스트 대체 허용 |
| 3 | Major · Heavy lift | ... | ... | 보류 | 범위 밖, 이슈로 분리 제안 |

[적용 항목 수정안]
#1: (변경 전/후 핵심 코드)

[반려 답글 초안]
#2: "..."
```

사용자는 "전부 진행", "2는 적용으로 변경", "3은 반려" 같은 식으로 지시합니다. 바뀐 판단을 반영해서 다시 보여주고, 명확하게 승인할 때까지 다음 단계로 넘어가지 않습니다.

## 5. 반영

승인을 받으면 순서대로 진행합니다. 적용 항목이 없으면 1~3을 건너뛰고 4로 갑니다.

1. **코드 수정**: 적용 항목만 수정합니다. 수정하면서 새로운 판단이 필요해지면 멈추고 묻습니다.
2. **검증**: `./gradlew compileKotlin compileTestKotlin ktlintCheck detekt`를 실행하고, 수정한 클래스와 관련된 테스트를 `./gradlew test --tests '<관련 테스트>'`로 돌립니다. 실패하면 결과를 보여주고 멈춥니다.
3. **커밋·push**: `fix: CodeRabbit 리뷰 반영` 형식으로 커밋하고(적용 항목이 여러 성격이면 본문에 항목별로 나열) 현재 브랜치에 push합니다. push가 실패하거나 PR의 `headRefOid`가 push한 커밋과 다르면, 답글과 resolve를 하지 않고 멈춥니다.
4. **답글 전 재확인**: `headRefOid`를 다시 구해서, 검토 기준 SHA(적용 항목이 있었다면 방금 push한 커밋)와 로컬 HEAD와 모두 같은지 확인합니다. 다르면 그사이 PR이 바뀐 것이므로 답글과 resolve 없이 멈추고 다시 실행하라고 안내합니다.
5. **답글**:
   - 인라인 적용 항목: `gh api -X POST repos/{owner}/{repo}/pulls/<번호>/comments/<databaseId>/replies -f body="<커밋 SHA>에서 반영했습니다. (한 줄 요약)"`
   - 인라인 반려 항목: 같은 API로 승인받은 반려 답글을 답니다.
   - 본문 항목: 적용/반려 결과를 모아 `gh pr comment <번호>`로 댓글 하나를 답니다.
6. **resolve**: 적용·반려한 인라인 스레드는 `gh api graphql`의 `resolveReviewThread` mutation으로 resolve합니다. 보류 항목은 열어 둡니다.

## 6. 결과 보고

적용 n개(커밋 SHA), 반려 n개, 보류 n개를 한 줄씩 정리하고, 보류 항목은 이슈로 만들지 묻습니다.
