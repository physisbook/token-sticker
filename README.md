# Token Sticker

**physisbook**이 만든 비공식 AI 구독 사용량 표시 도구입니다. 5시간 한도와 주간 한도에서 얼마나 썼는지, 다음 초기화까지 얼마나 남았는지 작은 창에서 볼 수 있습니다. 사용률과 잔여율은 단추로 바꿀 수 있습니다.

두 가지가 있습니다. 코덱스만 쓰시면 싱글을, Claude·Gemini 도 함께 쓰시면 멀티를 고르세요. 둘은 따로 설치되는 앱이라 한 맥에 같이 두어도 됩니다.

| | 싱글 · Token Sticker 0.2.1 | 멀티 · Token Sticker Multi 0.1.0 |
| --- | --- | --- |
| 보여 주는 것 | Codex | Claude · Codex · Gemini |
| 운영체제 | 맥 13 이상 · 윈도우 64비트 | 맥 13 이상 |
| 받는 곳 | 맥 [v0.2.1-beta.1](https://github.com/physisbook/token-sticker/releases/tag/v0.2.1-beta.1) · 윈도우 [v0.2.0-beta.1](https://github.com/physisbook/token-sticker/releases/tag/v0.2.0-beta.1) | [multi-v0.1.0-beta.1](https://github.com/physisbook/token-sticker/releases/tag/multi-v0.1.0-beta.1) |
| 맥 파일 | `Token-Sticker-0.2.1-Mac.zip` | `Token-Sticker-Multi-0.1.0-Mac.zip` |
| 윈도우 파일 | `Token-Sticker-0.2.0-Windows-x64.exe` | 아직 없음 |

받는 곳 페이지 아래쪽 **Assets**에서 파일을 고르세요. 저절로 붙는 소스 코드 압축 파일에는 설치 앱이 없습니다.

**공개 배포용 개발자 서명과 애플 공증을 받기 전인 시험판입니다.** 실행이 막히면 보안 기능을 끄지 말고 [설치 안내의 「처음 열 때 막히면」](INSTALL.md#처음-열-때-막히면)대로 그 앱만 허용하세요. 파일이 달라졌다고 의심되면 실행을 멈추고 릴리스의 `SHA256SUMS.txt`와 대조하세요.

## 싱글 — 코덱스만

코덱스 명령줄 프로그램에 로그인해 한 번 대화한 뒤 앱을 여세요. 앱은 5초마다 이 컴퓨터에 남은 최신 사용량을 확인합니다. **코덱스 터미널 열기**로 새 창을 열면 맥에서는 `tmux`가 있을 때 아래쪽 표시줄도 볼 수 있습니다. 윈도우에서는 윈도우 터미널과 `codex.cmd`가 필요합니다.

## 멀티 — Claude · Codex · Gemini

세 칸이 나란히 서고, 칸마다 값을 얻는 길이 다릅니다.

- **Codex**는 싱글과 똑같이 이 맥의 코덱스 기록에서 읽습니다.
- **Claude**는 Claude Code 상태줄에 작은 도우미를 한 번 걸어야 합니다. 앱의 **연결…** 단추를 누르면 도우미를 놓고 넣을 명령을 복사해 줍니다. 자세한 차례는 [설치 안내](INSTALL.md#claude-칸-연결)에 있습니다. 5시간 한도가 없는 구독이면 주간만 보여 줍니다.
- **Gemini**는 이 맥에 Google Antigravity 명령줄(`agy`)이 있으면 3분마다 `agy usage`로 읽습니다. 모델을 부르지 않는 명령이라 사용량이 줄지 않습니다. `agy`가 없으면 agy 의 `/usage`를 보고 **직접 넣기…** 로 적을 수 있습니다.

한 시간 넘게 새 값이 없으면 그 칸이 흐려지고 「○시간 전 자료」로 바뀝니다.

## 개인 정보와 제거

두 앱 모두 한도 수치와 때만 읽고, 대화 원문을 저장하거나 밖으로 보내지 않습니다. 멀티는 Claude 의 로그인 정보·키체인·인증 파일을 읽지 않습니다. 문제를 알려 주실 때 대화 기록과 인증 파일은 붙이지 마세요.

맥에서는 앱을 끈 뒤 설치 앱을 다시 열어 **제거**를 누르세요. 윈도우에서는 설정의 **설치된 앱**에서 **Token Sticker**를 지우세요. 멀티의 설정과 남긴 값은 `~/.token-sticker/`에 남으니 필요 없으면 손수 지우세요.
