# AI Usage Monitor

Codex, Claude Code, Google Antigravity의 사용량 한도를 한 창, 트레이, 미니 위젯에서 보여주는 Windows 앱입니다.
A Windows app that shows your Codex, Claude Code and Google Antigravity usage limits in one place. ([English](#english))

## 설치

**[AIUsageMonitor-Setup.exe 내려받기](https://github.com/tmtm136969-glitch/ai-usage-monitor-releases/releases/latest/download/AIUsageMonitor-Setup.exe)** · Windows 10/11 64비트

- 관리자 권한이 필요 없고, 새 버전은 자동으로 설치됩니다. 설정에서 끌 수 있습니다.
- 유료 코드 서명이 없어 "Windows의 PC 보호" 창이 뜰 수 있습니다. 이 페이지에서 받은 파일이라면 `추가 정보` → `실행`을 누르세요. 파일의 SHA-256은 각 [릴리스](https://github.com/tmtm136969-glitch/ai-usage-monitor-releases/releases)에 있습니다.
- 보고 싶은 AI의 프로그램(Codex, Claude Code, Antigravity CLI)이 설치되고 로그인되어 있어야 합니다. 처음 켤 때 찾지 못한 AI는 숨기며, 나중에 설정에서 켤 수 있습니다.

## 기능

- 5시간·주간 한도와 초기화 시각, 소진 시점 예측
- 한도 도달, 초기화, AI 작업 완료 알림
- 일별·모델별·프로젝트별 토큰 통계와 주간 리포트
- 프로젝트별 AI 작업 시간, 최근 8주로 본 요금제 적정성
- 공유 폴더(OneDrive 등)로 여러 PC의 토큰 통계 합치기

## 개인정보

- 이 PC에 로그인된 계정의 사용량만 보여줍니다. 로그인 토큰 파일은 읽지 않으며, 한도 조회는 각 회사의 공식 프로그램이 합니다.
- 통계를 위해 이 PC에 있는 AI 기록 파일을 읽지만 시각, 모델, 폴더 이름, 토큰 수, 작업에 걸린 시간만 저장합니다. 대화 내용은 저장하지 않습니다.
- 기록은 `사용자 폴더\.ai-usage-monitor`에만 저장합니다. 설정에서 백업 폴더를 고르면 그곳에도 하루에 한 번 복사하며, AI 원본 기록(대화 포함) 백업은 따로 켜야 합니다. 여러 PC의 통계를 합치려고 공유 폴더를 고르면 위의 통계와 PC 이름, 프로젝트 이름을 그 폴더에도 저장합니다. 앱이 직접 연결하는 곳은 업데이트를 확인하는 GitHub뿐입니다.

## 제거

Windows `설정` → `앱` → `설치된 앱` → `AI Usage Monitor` → `제거`

## English

**[Download AIUsageMonitor-Setup.exe](https://github.com/tmtm136969-glitch/ai-usage-monitor-releases/releases/latest/download/AIUsageMonitor-Setup.exe)** for Windows 10/11 (64-bit). No admin rights needed; updates install automatically.

The app is not code-signed, so SmartScreen may warn you: choose `More info` → `Run anyway` if you downloaded it from this page. SHA-256 hashes are listed in each release.

The CLI or desktop app of each AI you want to track must be installed and signed in. The app never reads login token files, keeps its data only in `.ai-usage-monitor` in your user folder (plus a backup folder and a shared folder for combining stats from several PCs, if you choose them), and itself connects only to GitHub to check for updates. Uninstall from Windows Settings → Apps.

---

OpenAI, Anthropic, Google과 관련이 없는 비공식 앱이며 보증 없이 제공됩니다. 각 회사의 조회 방식이 바뀌면 일부 기능이 멈출 수 있습니다.
Unofficial; not affiliated with OpenAI, Anthropic or Google. Provided without warranty. Third-party licenses are in the app's `licenses` folder.
