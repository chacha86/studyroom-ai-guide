# AI 활용 실습 — 따라하기

강의 영상과 강의자료(PDF)를 보면서 직접 따라 해 볼 수 있는 실습 자료입니다.

## 레포 세 개

| 레포 | 무엇 | 언제 |
|---|---|---|
| [studyroom-ai-guide](https://github.com/chacha86/studyroom-ai-guide) (이 레포) | 따라하기 문서, 복사해 붙일 프롬프트, 실습 1 자료(`실습1_자료/`), 나중에 넣을 자료 | 처음부터 |
| [studyroom-ai-practice1](https://github.com/chacha86/studyroom-ai-practice1) | 작은 스터디룸 예약 서비스 (기능 8개, F01~F08) · 팀의 코드와 git 이력(커밋 22개) | 실습 1·2를 터미널로, 실습 2 채팅 방식에서 파일 고르기 |
| [studyroom-ai-practice2](https://github.com/chacha86/studyroom-ai-practice2) | 같은 서비스가 커진 레포 (기능 18개, F01~F18) · `docs/` 에 기획서 · API 명세 · 테스트 결과 | 실습 2 터미널 방식 |

## 받는 법

**git을 쓴다면:** 같은 폴더에 세 개를 나란히 받습니다.

```
git clone https://github.com/chacha86/studyroom-ai-guide.git
git clone https://github.com/chacha86/studyroom-ai-practice1.git
git clone https://github.com/chacha86/studyroom-ai-practice2.git
```

**채팅으로만 한다면:** 이 레포 하나면 됩니다. 실습 1에 첨부할 파일은 모두 `실습1_자료/` 에 있습니다.

**git이 없다면:** 각 레포 화면에서 초록색 **Code → Download ZIP** 을 눌러 받고 압축을 풉니다.

**시작:** [실습1_따라하기.md](실습1_따라하기.md)

## 무엇으로 따라 하나

- **채팅 AI** (ChatGPT · Claude · Gemini 등 웹 화면): 파일을 첨부하고 프롬프트를 붙여 넣습니다. 실습 1, 2 모두 가능합니다.
- **터미널 AI 코딩 에이전트** (Claude Code · Codex CLI · Gemini CLI 등): 실습 레포 폴더에서 에이전트를 열고 프롬프트를 붙여 넣습니다. 실습 2는 이 방식이 기본입니다.

어느 쪽이든 **코드를 고치게 하지 마세요.** 읽고 판단하는 실습입니다. 에이전트가 파일을 고치겠다고 물으면 거절합니다.

## 알아 둘 것

- 팀, 팀원 이름, 이메일, 결제사 이름은 모두 실습을 위해 지어낸 것입니다.
- 코드를 실행하거나 빌드할 필요는 없습니다. 테스트 결과는 미리 돌려 둔 것을 `테스트결과.txt` 로 넣었습니다.
- AI는 같은 질문에도 조금씩 다른 답을 줍니다. 강사 결과와 다르게 나와도 이상한 것이 아닙니다. 따라하기 문서의 **확인** 단계를 해 보는 이유가 그것입니다.
- `나중에_넣을_자료/` 는 실습 2의 3단계 전까지 열지도, 실습 레포에 넣지도 마세요. 터미널 에이전트는 **실습 레포 폴더에서** 여세요. 이 따라하기 레포 폴더에서 열면 메모를 미리 읽습니다.

— 차태진
