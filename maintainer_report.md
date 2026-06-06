{
  "issues": [
    {
      "number": 1,
      "title": "Bug: README 실행 명령어가 동작하지 않습니다",
      "body": "설치 후 README의 실행 명령어를 따라 했지만 파일 경로 오류가 발생합니다. 초보 사용자가 실행하기 어렵습니다."
    },
    {
      "number": 2,
      "title": "Feature: PR 변경사항 요약 기능을 추가하고 싶습니다",
      "body": "Pull Request의 변경 파일과 설명을 바탕으로 관리자가 빠르게 검토할 수 있는 요약 기능이 있으면 좋겠습니다."
    },
    {
      "number": 3,
      "title": "Docs: CONTRIBUTING 문서가 필요합니다",
      "body": "신규 기여자가 어떻게 이 프로젝트에 참여할 수 있는지 알 수 있도록 기여 가이드 문서가 필요합니다."
    },
    {
      "number": 4,
      "title": "Security: API 토큰이 출력 로그에 노출될 수 있습니다",
      "body": "향후 API 연동 시 GitHub token 또는 OpenAI API key가 로그에 노출되지 않도록 주의가 필요합니다."
    }
  ],
  "pull_requests": [
    {
      "number": 1,
      "title": "docs: README에 초기 사용 방법 추가",
      "body": "프로젝트 목표와 실행 방법을 README에 정리했습니다.",
      "files_changed": [
        "README.md"
      ]
    },
    {
      "number": 2,
      "title": "feat: issue analyzer prototype 추가",
      "body": "이슈 제목과 본문을 기준으로 라벨과 우선순위를 추천하는 초기 로직을 추가했습니다.",
      "files_changed": [
        "main.py",
        "examples/sample_repository_data.json"
      ]
    }
  ],
  "commits": [
    "docs: add project introduction",
    "feat: add issue triage prototype",
    "fix: handle missing issue body",
    "docs: add usage guide",
    "chore: create initial repository structure"
  ]
}