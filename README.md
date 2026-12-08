# design-director

> AI design directives that make an AI plan purpose, layout, layers and hierarchy before it makes a visual, then review its own result.
> Paste a single file into any AI, or install it as a Claude skill.

AI에게 썸네일, 포스터, 발표 자료, UI 같은 시각 작업을 맡길 때, 바로 만들지 말고 먼저 설계하고 만든 뒤 스스로 검토하게 하는 디자인 지침입니다. 개발을 몰라도 쓸 수 있게 만들었습니다.

## 목차

1. 이게 뭔가요
2. 가장 쉬운 방법: 다른 AI에 붙여넣기
3. Claude 스킬로 쓰기
4. 개발자용: Claude Code에 설치
5. 파일 설명
6. 버전
7. 출처와 라이선스

## 1. 이게 뭔가요

AI에게 "썸네일 만들어 줘"라고 하면 대개 비슷한 결과가 나옵니다. 가운데 큰 물체 하나, 주변에 아이콘 몇 개, 이유 없는 그라데이션. AI 입장에서 만들기 편한 구성이기 때문입니다.

이 지침은 AI가 디자이너처럼 순서를 밟게 합니다. 만들기 전에 목적과 핵심 메시지, 구도, 무엇을 앞에 두고 무엇을 뒤에 둘지(레이어), 무엇이 먼저 눈에 들어와야 하는지(위계)를 먼저 검토합니다. 만든 뒤에는 9개 항목으로 결과를 다시 봅니다. 문제가 있으면 장식을 더하는 대신 구조부터 고칩니다.

지침은 두 개입니다. **Universal**은 모든 시각 작업에 쓰는 기본 지침이고, **Visual**은 이미지 생성 AI(예: ChatGPT)가 레이어를 쌓아 이미지를 만들게 하는 지침입니다.

## 2. 가장 쉬운 방법: 다른 AI에 붙여넣기

GitHub 계정이 없어도 됩니다.

1. 쓰고 싶은 파일을 엽니다.
   - 모든 디자인 작업: [universal.md](design-director/universal.md)
   - 이미지 생성: [visual.md](visual.md)
2. 파일 화면 오른쪽 위의 복사 버튼(Copy raw file)을 누릅니다.
3. 쓰는 AI의 지침 칸에 붙여넣습니다.
   - 대화 한 번만 쓸 때: 채팅창에 붙여넣고, 이어서 원하는 작업을 요청합니다.
   - 계속 쓸 때: ChatGPT라면 GPT 만들기나 프로젝트의 지침 칸에 붙여넣습니다. 개인 맞춤 설정 칸은 글자 수 제한 때문에 다 안 들어갈 수 있습니다.

<!-- 스크린샷 자리: 복사 버튼 위치 -->

### 요청은 이렇게 하면 결과가 더 좋아집니다

지침은 AI가 어떻게 디자인할지를 정하지만, 무엇을 만들지는 요청이 정합니다. "앱 홍보 이미지 만들어 줘"처럼 짧게 요청하면 AI는 그 주제에서 가장 흔한 그림을 고릅니다. 아래 다섯 칸을 채워서 요청해 보세요. 모르는 칸은 비워 둬도 됩니다.

```
만들 것: (예: 인스타그램 피드 이미지, 1:1)
보는 사람: (예: 할 일을 자꾸 미루는 20대 직장인)
핵심 메시지 한 줄: (예: 미루던 일이 오늘 끝난다)
원하는 느낌: (예: 가볍고 시원한, 군더더기 없는)
피하고 싶은 것: (예: 가운데 폰 화면, 떠다니는 아이콘)
```

## 3. Claude 스킬로 쓰기

claude.ai에 스킬로 올려 두면, 디자인 요청을 할 때 Claude가 알아서 이 지침을 불러옵니다. 무료 플랜에서도 됩니다.

1. [design-director.zip 받기](https://github.com/pinn99k/design-director/releases/latest/download/design-director.zip)
2. claude.ai에서 **Settings > Capabilities**로 가서 **코드 실행·파일 생성**(Code execution and file creation)을 켭니다.
3. **Customize > Skills**로 가서 **+** > **Create skill** > **Upload a skill**을 누르고, 받은 ZIP을 그대로 올립니다. 압축은 풀지 않습니다.
4. 목록에 생긴 `design-director`가 켜져 있는지 확인합니다.

메뉴 이름은 claude.ai 화면이 바뀌면 달라질 수 있습니다. 최신 순서는 [Anthropic 공식 안내](https://support.claude.com/en/articles/12512180-use-skills-in-claude)에 있습니다.

<!-- 스크린샷 자리: Upload a skill 화면 -->

## 4. 개발자용: Claude Code에 설치

저장소를 받은 뒤 `design-director` 폴더를 스킬 폴더에 복사합니다.

```bash
git clone https://github.com/pinn99k/design-director.git
cp -r design-director/design-director ~/.claude/skills/
```

Windows PowerShell에서는 `Copy-Item design-director\design-director "$HOME\.claude\skills\" -Recurse`입니다. Claude Code의 스킬 목록에 `design-director`가 보이면 됩니다.

## 5. 파일 설명

```
design-director/              저장소
├── README.md
├── LICENSE
├── CHANGELOG.md
├── visual.md                 이미지 생성 AI용 (따로 붙여넣기)
└── design-director/          Claude 스킬 폴더 (ZIP에 들어가는 것)
    ├── SKILL.md              Claude가 언제, 어떤 순서로 쓰는지
    └── universal.md          모든 시각 작업용 기본 지침
```

**Universal**은 썸네일, 블로그 이미지, 인포그래픽, 발표 자료, 포스터, UI까지 종류를 가리지 않습니다. 설계 질문 6개, 레이어 구성, 색, 여백과 비율, 타이포그래피, 피해야 할 AI식 디자인 습관, 제작 후 검토 9항목으로 되어 있습니다.

**Visual**은 이미지 생성에 맞춘 짧은 지침입니다. 8단계 작업 순서와 기존 디자인을 고칠 때 지킬 것이 들어 있습니다. Universal을 참조하지 않아서 혼자 붙여넣어도 동작합니다. 스킬 ZIP에는 들어가지 않습니다.

## 6. 버전

`v1.0`은 처음 작성한 지침을 그대로 담은 기준점입니다. 이후 버전은 문체와 내용을 다듬습니다. 다듬은 버전의 결과가 마음에 들지 않으면 [Releases](https://github.com/pinn99k/design-director/releases)에서 `v1.0`을 받아 쓸 수 있습니다. 바뀐 내용은 [CHANGELOG.md](CHANGELOG.md)에 있습니다.

## 7. 출처와 라이선스

두 지침은 이 저장소 작성자가 AI와 대화하며 만든 것입니다. **Visual은 원문이 남아 있지 않아, 이전 대화 기록을 바탕으로 AI가 복원한 버전입니다.** 원래 쓰던 지침과 다른 부분이 있을 수 있습니다.

[MIT](LICENSE). 자유롭게 고쳐 쓰고 다시 배포해도 됩니다.
