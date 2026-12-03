<p align="center">
  <img src="assets/icon.svg" width="120" alt="pr-dev-blog icon">
</p>

<h1 align="center">pr-dev-blog</h1>

<p align="center">PR 을 만들며 한 고민과 시행착오를 개발 블로그 초안으로 정리하는 에이전트 스킬</p>

---

PR 의 코드를 설명하는 글이 아니라, 그 PR 에 이르기까지 무엇을 시도했고 왜 바꿨는지를 글로 옮깁니다. 결과물은 사람이 검수해서 직접 올리는 초안입니다. 스킬은 로컬에서만 동작하고 초안을 어디에도 게시하지 않습니다.

## 설치

```bash
npx skills add KAEN7/pr-dev-blog
```

직접 복사해도 됩니다.

```bash
git clone https://github.com/KAEN7/pr-dev-blog.git
cp -R pr-dev-blog/skills/pr-dev-blog ~/.claude/skills/
```

### 함께 필요한 것

- [humanizer](https://github.com/blader/humanizer) 스킬: 초안의 AI 투를 걷어낼 때 씁니다. 없으면 스킬이 멈추고 설치를 안내합니다.
- [GitHub CLI](https://cli.github.com/) (`gh`): PR 설명과 diff 를 읽을 때 씁니다. 읽기만 합니다.

## 사용

PR 을 열거나 머지한 뒤 에이전트에게 요청합니다.

```
#123 PR 로 개발 블로그 초안 써 줘
```

에이전트는 다음 순서로 일합니다.

1. 재료를 모읍니다. 결정 기록(이슈·항목 코멘트), 대화에서 사람이 직접 한 말, PR 설명과 diff 의 요지만 씁니다.
2. 도입 → 문제점 → 1차 시도 → 한계 → 2차 시도 → 한계 → 최종 결정 → 전후 비교 표 → 마치며 순서로 초안을 씁니다.
3. humanizer 로 문장을 다듬습니다.
4. 비식별 점검표를 항목별로 확인하고 결과를 초안 맨 아래에 붙입니다.
5. `~/dev-blog-drafts/` 에 저장하고, 채워야 할 질문 목록과 함께 넘깁니다.

## 지키는 규칙

- 재료에 없는 시행착오, 감정, 결정 이유, 수치는 쓰지 않습니다. 빈 곳은 `[[직접 채우기: 질문]]` 으로 남깁니다.
- 재료에 시도가 하나뿐이면 단계를 지어내지 않고 줄입니다.
- 최종 결정 절에는 얻은 것, 잃은 것, 버린 것과 이유를 한 줄씩 적습니다.
- 회사·서비스 이름, URL, API 경로, DB 구조, 사업 수치, 고객 정보, 비밀값, 실제 코드, 로그, 동료 이름은 가리거나 가상 예시로 바꿉니다.
- 게시, 커밋, 푸시는 하지 않습니다.

## 결정 기록 남기기

초안의 질은 재료에서 정해집니다. 결정을 내릴 때마다 그 일의 이슈나 항목에 다섯 줄을 남겨 두면 초안에 빈 곳이 줄어듭니다.

```
문제:
후보:
선택:
이유:
버린 것과 대가:
```

## 구성

```
skills/pr-dev-blog/
├── SKILL.md                         스킬 본문
└── references/
    ├── example-post.md              가상 주제의 예시 글
    ├── decision-note.md             결정 기록 형식
    └── redaction-checklist.md       비식별 점검표
```

## 라이선스

MIT
