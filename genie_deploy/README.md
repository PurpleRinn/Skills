# genie_deploy

변경 리포트, 개발 완료 후 검증, 프로젝트 배포와 배포 직후 확인에 쓰는 독립 스킬 여섯 개입니다. 각 폴더의 `SKILL.md`를 직접 지정하거나, 필요한 스킬 폴더를 개별 설치한 뒤 이름으로 호출합니다. 같은 이름의 스킬을 이미 설치했다면 이 폴더의 `SKILL.md` 경로를 지정하세요. 배포 후 카나리까지 이어서 실행하려면 이 패키지의 배포·카나리 스킬 두 폴더를 함께 사용합니다. 결과는 채팅에서 확인합니다.

| 스킬 | 사용 시점 | 호출 예시 |
| --- | --- | --- |
| [genie-change-report](genie-change-report/SKILL.md) | 커밋 전후 또는 PR 전후 | `$genie-change-report로 이번 커밋의 변경 배경과 영향받는 기능을 HTML로 정리해줘` |
| [genie-qa-only](genie-qa-only/SKILL.md) | 웹 개발 완료 후 또는 배포 전 | `$genie-qa-only로 로컬 미리보기에서 변경된 검색 흐름을 확인해줘` |
| [genie-project-deploy](genie-project-deploy/SKILL.md) | 배포 설정 또는 실제 배포 | `$genie-project-deploy로 현재 커밋을 production에 배포해줘` |
| [genie-canary](genie-canary/SKILL.md) | 배포 직후 | `$genie-canary로 production의 이번 배포를 확인해줘` |
| [genie-mobile-qa-only](genie-mobile-qa-only/SKILL.md) | 모바일 개발 완료 후 또는 출시 전 | `$genie-mobile-qa-only로 연결된 Android 실기기에서 알림 흐름을 확인해줘` |
| [genie-cross-surface-qa](genie-cross-surface-qa/SKILL.md) | 변경이 앱·웹·서버 중 둘 이상에 걸칠 때 | `$genie-cross-surface-qa로 스테이징에서 웹 어드민 변경이 앱에 반영되는지 확인해줘` |

## 변경 리포트와 PR 첨부

변경 리포트는 커밋 예정 범위, 완료된 커밋, 제출 전 변경 또는 기존 PR의 diff를 정리해 로컬 HTML로 제공합니다. 이 스킬과 함께 PR 생성이나 갱신을 요청하면 첨부 여부를 확인합니다. 승인한 경우에만 대상 프로젝트의 `pr_report/`에 HTML을 올리고 PR 본문에 링크합니다.

## 배포와 카나리 설정

대상 프로젝트 루트의 `.genie/deploy.json`을 환경별로 설정합니다. 아래 `production` 예시는 사전 검증, 운영 배포, 호스팅 전환 순서로 기존 스크립트를 실행합니다. 스크립트 위치와 대표 URL은 프로젝트의 실제 값으로 바꿉니다.

```json
{
  "environments": {
    "production": {
      "steps": [
        {"name": "사전 검증", "command": ["bash", "./scripts/check-release.sh"]},
        {"name": "운영 배포", "command": ["bash", "./scripts/deploy-production.sh", "{source_commit}"]},
        {"name": "호스팅 전환", "command": ["bash", "./scripts/switch-hosting.sh", "{deployment_revision}"]}
      ],
      "base_url": "https://app.example.com",
      "health_paths": ["/healthz"],
      "browser_paths": ["/", "/pricing"]
    }
  }
}
```

- `steps`는 실행 순서입니다. `command`의 첫 값은 실행 파일, 다음 값들은 개별 인수입니다. 스크립트 경로는 프로젝트 루트 기준입니다. 호스팅 전환이 필요한 환경에만 해당 단계를 추가합니다. 스크립트가 배포를 접수하는 즉시 종료한다면 완료를 확인하는 기존 명령도 필요한 위치에 추가합니다.
- `{source_commit}`은 배포할 Git 커밋이고, `{deployment_revision}`은 이번 배포에서 확인한 리비전입니다. 두 자리표시자는 각각 독립된 인수로 사용합니다. 배포 스크립트가 결과를 제공한다면 마지막 출력 줄을 `source_commit`과 `deployment_revision`을 담은 JSON으로 반환합니다. 기존 CI나 호스팅 조회로 같은 정보를 확인하는 방식도 사용할 수 있습니다.
- `base_url`은 호스팅 전환 후 사용자에게 노출되는 서비스의 오리진입니다. `health_paths`와 `browser_paths`에는 승인된 정확한 경로를 넣습니다. 두 목록 중 적어도 하나에 경로를 설정합니다. 기존 CI가 배포를 담당할 때는 `steps`를 생략하고 카나리만 직접 실행할 수 있습니다.

마지막 단계가 성공하면 호스팅 상태 조회 또는 설정된 읽기 전용 확인 단계로 `base_url`이 실제로 제공하는 커밋과 리비전을 확인합니다. 대상 배포와 일치하면 같은 환경·커밋·리비전으로 카나리를 실행합니다. 단계 실패나 서비스 리비전 미확인 시 후속 실행을 멈추고 현재 상태를 채팅에 보고합니다. 웹·모바일·교차 영역 QA는 요청한 대상과 프로젝트 도구를 사용합니다.
