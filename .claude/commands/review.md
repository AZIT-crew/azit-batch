---
description: 현재 브랜치 변경사항을 관점별(정확성·아키텍처·보안·테스트·배포 안전성) 서브에이전트로 병렬 리뷰하고 하나로 정리
argument-hint: "[범위: 파일/커밋/PR번호, 생략 시 develop 대비 현재 브랜치 + 미커밋 변경]"
---

현재 작업의 코드 리뷰를 진행합니다. 직접 리뷰하지 말고 아래 순서로 오케스트레이션하세요.

리뷰 범위: $ARGUMENTS
(비어 있으면 `develop` 대비 현재 브랜치의 커밋된 변경 + 아직 커밋하지 않은 변경)

1. 먼저 변경 규모를 확인합니다. 확인한 범위에 변경이 없으면 그렇게 알리고 끝냅니다.
   - 범위가 지정되면 그 범위만 확인합니다(PR 번호: `gh pr diff <번호> --name-only`, 커밋 범위: `git diff --stat <범위>`, 파일: 해당 경로).
   - 비어 있으면 `git diff --stat develop...HEAD`, `git diff --stat HEAD`, `git ls-files --others --exclude-standard`(추적하지 않은 파일)를 모두 확인합니다.
2. 변경 내용에 따라 필요한 서브에이전트만 **동시에(병렬로)** 호출합니다. 각 호출에 리뷰 범위를 그대로 전달하고, 추적하지 않은 파일이 있으면 경로 목록도 전달하세요.
   - review-correctness: 항상
   - review-architecture: 항상
   - review-security: `external/`(소셜 연동·토큰·키), `config/`, 설정 파일, 로그·알림(Discord)의 민감정보 처리, `deploy/`, `.github/workflows` 변경이 있을 때만
   - review-test: 프로덕션 코드(`src/main/kotlin`)나 테스트 코드(`src/test`) 변경이 있을 때만
   - review-deploy-safety: `domain/`(엔티티·enum), `repository/`, `*JobConfig.kt`, Reader 쿼리, `writer/`, JobParameter, `application*.yml`, `build.gradle.kts`, `deploy/`, `Dockerfile`, `.github/workflows/` 변경이 있을 때만
   - 예외: 문서만 바뀌었으면 서브에이전트를 부르지 말고 그렇게 알리고 끝냅니다. 설정만 바뀌었으면 보안 관련 설정(자격 증명, CORS, 인증, 워크플로우 등)일 때 review-security를, 배포 관련 설정(`application*.yml`, `build.gradle.kts`의 Spring Boot·Batch 버전, `deploy/`, `Dockerfile`, 워크플로우)일 때 review-deploy-safety를 부르고, 둘 다 아니면 그렇게 알리고 끝냅니다.
3. 결과를 취합합니다.
   - 같은 파일·라인·원인에 대한 중복 지적은 하나로 합치고, 어느 관점에서 나왔는지 함께 표기합니다.
   - 서로 모순되는 의견은 둘 다 남기고 "의견 충돌"로 표시합니다.
4. 아래 형식으로 보고합니다.

등급과 표기는 CodeRabbit과 같은 형식(`심각도 · 분야 · 수정 난이도`)을 씁니다.

```
## 리뷰 요약
(변경 요약 1~2줄, 실행한 관점 / 건너뛴 관점과 이유)
Critical n · Major n · Minor n

## Critical
- **Critical** · 분야 · Quick win|Heavy lift — 파일:라인 — 문제
  근거 / 제안

## Major
- ...

## Minor
- 파일:라인 — 한 줄 요약 (상세 생략)

## 배포 절차
(review-deploy-safety를 실행했을 때만. 에이전트가 반환한 절차를 그대로 옮김)

## 결론
머지 가능 | 수정 후 머지 | 재설계 필요
```

코드는 수정하지 마세요. 보고 후 어떤 항목부터 고칠지는 사용자가 정합니다.
