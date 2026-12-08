# design-director

> AI design directives that make an AI plan purpose, layout, layers and hierarchy before it makes a visual, then review its own result.
> Paste a file into any AI, keep it in a custom GPT or Gem, or install it as a Claude skill.

AI에게 썸네일, 포스터, 발표 자료, 웹 화면 같은 시각 작업을 맡길 때, 바로 만들지 않고 먼저 설계하고 만든 뒤 스스로 검토하게 하는 디자인 지침입니다. 개발을 몰라도 쓸 수 있습니다.

> **먼저 알아 두세요: 결과를 가장 크게 바꾸는 건 요청입니다.**
> 지침은 AI가 *어떻게* 디자인할지를 정하지만, *무엇을* 만들지는 요청이 정합니다. "앱 홍보 이미지 만들어 줘"처럼 짧게 요청하면 지침이 있어도 AI는 그 주제에서 가장 흔한 그림을 고릅니다. 요청할 때 아래 다섯 가지를 함께 적어 주세요. 모르는 건 빼도 됩니다.
>
> ```
> 만들 것: (예: 인스타그램 피드 이미지, 1:1)
> 보는 사람: (예: 할 일을 자꾸 미루는 20대 직장인)
> 핵심 메시지 한 줄: (예: 미루던 일이 오늘 끝난다)
> 원하는 느낌: (예: 가볍고 시원한, 군더더기 없는)
> 피하고 싶은 것: (예: 가운데 폰 화면, 떠다니는 아이콘)
> ```

## 목차

1. 만든 계기
2. 무엇이 들어 있나
3. 어떤 AI에 무엇을 쓰나
4. 사용법
   - 4.1 대화에 붙여넣기
   - 4.2 한 번 넣어 두고 계속 쓰기 (GPT · 프로젝트 · Gem)
   - 4.3 링크로 읽게 하기
   - 4.4 Claude 스킬로 설치 (claude.ai)
   - 4.5 Claude Code에 설치
5. 버전
6. 출처와 라이선스

## 1. 만든 계기

AI에게 "썸네일 만들어 줘"라고 하면 대개 비슷한 결과가 나옵니다. 가운데 큰 물체 하나, 주변에 떠다니는 아이콘, 이유 없는 그라데이션. AI가 만들기 편한 구성이기 때문입니다. 요소는 많은데 무엇이 먼저 눈에 들어와야 하는지, 무엇이 앞에 있고 무엇이 뒤에 있는지가 없습니다.

디자이너는 그 반대 순서로 일합니다. 무엇을 전할지 정하고, 구도를 잡고, 배경부터 전경까지 레이어를 쌓고, 위계를 정한 뒤에 만듭니다. 만든 다음에는 빼도 되는 것을 뺍니다. 이 순서를 AI에게 그대로 시키려고 지침을 썼습니다. 특히 면 분할이나 그리드 같은 **구조적 레이어**와 겹침, 가림, 원근 같은 **입체적 레이어**를 함께 쓰는 것을 중심에 두었습니다.

## 2. 무엇이 들어 있나

지침은 두 개입니다.

**Universal** (`design-director/universal.md`)은 모든 시각 작업에 쓰는 기본 지침입니다. 썸네일, 블로그 이미지, 인포그래픽, 발표 자료, 포스터, UI까지 종류를 가리지 않습니다. 만들기 전에 검토할 질문 6개, 레이어 6종과 쌓는 법, 색, 여백과 비율, 타이포그래피, 피해야 할 AI식 디자인 습관, 만든 뒤 검토할 9항목으로 되어 있습니다.

**Visual** (`visual.md`)은 이미지 생성 AI용 짧은 지침입니다. 8단계 작업 순서(컨셉 → 구도 → 레이어 → 위계 → 색 → 글자 → 제작 → 검토)와 기존 디자인을 고칠 때 지킬 것이 들어 있습니다. Universal을 참조하지 않아서 혼자 붙여넣어도 동작합니다.

```
design-director/              저장소
├── README.md
├── LICENSE
├── CHANGELOG.md
├── visual.md                 이미지 생성 AI용
└── design-director/          Claude 스킬 폴더
    ├── SKILL.md              Claude가 언제, 어떤 순서로 쓰는지
    └── universal.md          모든 시각 작업용 기본 지침
```

## 3. 어떤 AI에 무엇을 쓰나

| 만들 것 | 추천 AI | 쓸 지침 |
|---|---|---|
| 사진 같은 썸네일, 포스터, 일러스트 | ChatGPT, Gemini 같은 이미지 생성 AI | Visual |
| 발표 자료, 웹·앱 화면, 인포그래픽, 카드뉴스 | Claude | Universal (스킬) |

Claude는 이미지를 직접 그리지 않고 HTML과 도형으로 만듭니다. 그래서 사진 같은 표현은 약하지만, 레이아웃을 설계하고 나중에 고쳐 쓰기 좋은 결과물에 강합니다. 반대로 이미지 생성 AI는 그림 완성도가 높은 대신 구도를 한 번에 정해 버리는 경향이 있습니다.

## 4. 사용법

### 4.1 대화에 붙여넣기

가장 간단한 방법입니다. GitHub 계정이 없어도 됩니다.

1. 쓸 파일을 엽니다. 이미지 생성은 [visual.md](visual.md), 그 밖의 디자인 작업은 [universal.md](design-director/universal.md)입니다.
2. 파일 화면 오른쪽 위의 복사 버튼(Copy raw file)을 누릅니다.
3. 새 대화를 열고 맨 앞에 붙여넣은 뒤, 그 아래에 요청을 씁니다.

```
아래 지침을 따라 작업해.

(복사한 지침)

---
(요청)
```

### 4.2 한 번 넣어 두고 계속 쓰기 (GPT · 프로젝트 · Gem)

매번 붙여넣기 번거로우면 지침을 한 번 저장해 둡니다. 그다음부터는 그곳에서 대화를 열기만 하면 됩니다.

- **ChatGPT**: GPT 만들기(GPTs)로 디자인용 GPT를 하나 만들고 지침 칸에 붙여넣습니다. 또는 프로젝트를 만들어 프로젝트 지침에 붙여넣습니다.
- **Gemini**: Gem을 하나 만들고 지침 칸에 붙여넣습니다.
- **Claude**: 프로젝트 지침에 붙여넣어도 되지만, 4.4의 스킬 설치를 추천합니다.

개인 맞춤 설정(Custom Instructions) 칸은 글자 수 제한 때문에 다 들어가지 않을 수 있습니다. 메뉴 이름은 각 서비스 화면이 바뀌면 달라질 수 있습니다.

### 4.3 링크로 읽게 하기

웹 검색이 켜진 AI라면 파일을 복사하지 않고 링크만 줘도 됩니다. 저장소 첫 화면보다 파일 주소를 직접 주는 편이 확실합니다.

```
이 지침을 읽고 이번 작업에 적용해.
https://raw.githubusercontent.com/pinn99k/design-director/main/visual.md

(요청)
```

Universal은 주소 끝을 `design-director/universal.md`로 바꿉니다. 이 방법은 그 대화 한 번에만 적용되고, AI가 웹을 읽지 못하는 설정이면 동작하지 않습니다.

### 4.4 Claude 스킬로 설치 (claude.ai)

스킬로 올려 두면 디자인 요청을 할 때 Claude가 알아서 지침을 불러옵니다. 무료 플랜에서도 됩니다. claude.ai 채팅은 링크로 스킬을 설치할 수 없어서 ZIP 파일로 올립니다.

1. [design-director.zip 받기](https://github.com/pinn99k/design-director/releases/latest/download/design-director.zip)
2. claude.ai에서 **Settings > Capabilities**로 가서 **코드 실행·파일 생성**(Code execution and file creation)을 켭니다.
3. **Customize > Skills**에서 **+** > **Create skill** > **Upload a skill**을 누르고, 받은 ZIP을 압축을 풀지 않은 채 올립니다.
4. 목록에 생긴 `design-director`가 켜져 있는지 확인합니다.

이후에는 "발표 슬라이드 디자인해 줘"처럼 평소대로 요청하면 됩니다. 확실히 쓰게 하려면 요청에 "design-director로"를 붙입니다. Claude는 디자인 브리프(목적, 구도, 레이어, 위계, 색, 글자)를 먼저 보여 주고, 결과물과 검토 결과를 함께 냅니다.

최신 설치 순서는 [Anthropic 공식 안내](https://support.claude.com/en/articles/12512180-use-skills-in-claude)에 있습니다.

### 4.5 Claude Code에 설치

Claude Code에 "https://github.com/pinn99k/design-director 에서 design-director 스킬 설치해 줘"라고 하면 직접 받아서 설치합니다. 손으로 하려면 이렇게 합니다.

```bash
git clone https://github.com/pinn99k/design-director.git
cp -r design-director/design-director ~/.claude/skills/
```

Windows PowerShell에서는 `Copy-Item design-director\design-director "$HOME\.claude\skills\" -Recurse`입니다.

## 5. 버전

| 버전 | 내용 |
|---|---|
| v1.0 | 처음 쓴 지침 그대로인 기준점 |
| v1.1 | "~안 된다", "피한다" 같은 금지형 문장을 "~인지 검토한다"로 바꿈. 검토는 반드시 하되, 목적에 맞으면 예외를 둘 수 있게 함 |
| v1.2 · v1.3 | Visual에 "이미지 프롬프트로 옮기기", "컨셉 먼저 고르기" 절을 넣어 실험함 |
| v1.4 (현재) | Visual을 v1.1 내용으로 되돌리고, 사용자가 요청을 쓰는 법(맨 위 안내)을 README에 추가함 |

v1.2와 v1.3은 이미지 생성 AI에서 지침만으로 결과가 얼마나 바뀌는지 확인하려고 넣었던 실험입니다. 같은 요청으로 지침 유무를 비교해 보니, Claude는 지침을 적용했을 때 구도와 컨셉이 크게 달라졌지만 이미지 생성 AI는 지침을 고쳐도 기본 컨셉이 거의 그대로였습니다. 결과를 더 크게 바꾼 것은 요청을 얼마나 구체적으로 쓰느냐였습니다. 그래서 지침은 처음 내용으로 두고, 요청 쪽을 안내하는 쪽으로 정리했습니다. 비교는 과제마다 한 번씩만 해 본 것이라 AI 버전이나 요청에 따라 다를 수 있습니다.

이전 버전이 필요하면 [Releases](https://github.com/pinn99k/design-director/releases)에서 받을 수 있습니다. 자세한 변경 내역은 [CHANGELOG.md](CHANGELOG.md)에 있습니다.

## 6. 출처와 라이선스

두 지침은 이 저장소 작성자가 AI와 대화하며 만든 것입니다. **Visual은 원문이 남아 있지 않아, 이전 대화 기록을 바탕으로 AI가 복원한 버전입니다.** 원래 쓰던 지침과 다른 부분이 있을 수 있습니다.

[MIT](LICENSE). 자유롭게 고쳐 쓰고 다시 배포해도 됩니다.
