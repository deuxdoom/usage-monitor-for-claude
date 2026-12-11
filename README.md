<h1 align="center">AI 에이전트 사용량 모니터</h1>

<p align="center"><b>Claude와 Codex의 사용량 한도를 윈도우 트레이에서 바로 확인하세요.</b></p>

<p align="center">
  <a href="https://github.com/deuxdoom/usage-monitor-for-claude/releases/latest"><img src="https://img.shields.io/github/release/deuxdoom/usage-monitor-for-claude?style=flat&amp;logo=github&amp;logoColor=white&amp;label=RELEASE&amp;labelColor=2f353a&amp;color=0ea5e9" alt="최신 릴리스"></a>
  <a href="https://github.com/deuxdoom/usage-monitor-for-claude/releases"><img src="https://img.shields.io/github/downloads/deuxdoom/usage-monitor-for-claude/total?logo=github&amp;style=flat&amp;label=DOWNLOADS" alt="전체 다운로드 수"></a>
  <a href="https://github.com/deuxdoom/usage-monitor-for-claude"><img src="https://img.shields.io/badge/PLATFORM-WINDOWS%20X64-blue?style=flat&amp;logo=windows" alt="Windows x64"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/LICENSE-MIT-f43f5e?style=flat&amp;labelColor=2f353a" alt="MIT 라이선스"></a>
  <a href="https://claude.ai/"><img src="https://img.shields.io/badge/Works%20with-Claude-d97757?style=flat&amp;logo=anthropic&amp;logoColor=white" alt="Claude 지원"></a>
  <a href="https://openai.com/codex/"><img src="https://img.shields.io/badge/Works%20with-Codex-10a37f?style=flat&amp;logo=openai&amp;logoColor=white" alt="Codex 지원"></a>
</p>

<p align="center">
  <img src="assets/images/screenshot.png" width="680" alt="Claude와 Codex의 세션·주간 한도와 모델별 토큰 사용량을 나란히 보여 주는 상세 팝업">
</p>
<p align="center">
  <img src="assets/images/screenshot2.png" width="360" alt="날짜·시간 옆에 Claude와 Codex의 사용률을 나란히 보여 주는 바 모드">
</p>

<p align="center">
  <a href="https://github.com/deuxdoom/usage-monitor-for-claude/releases/latest/download/AIAgentsUsageMonitor.exe"><img src="https://img.shields.io/badge/DOWNLOAD-EXE-72d2af?style=for-the-badge&amp;logo=windows&amp;logoColor=white&amp;labelColor=101316" alt="최신 EXE 다운로드"></a>
  <a href="https://deuxdoom.github.io/usage-monitor-for-claude/"><img src="https://img.shields.io/badge/WEB-%EC%95%B1%20%EC%86%8C%EA%B0%9C%20%EB%B3%B4%EA%B8%B0-82d6b7?style=for-the-badge&amp;labelColor=101316" alt="앱 소개 페이지 보기"></a>
</p>

<p align="center">
  <a href="#-주요-기능"><img src="https://img.shields.io/badge/%EC%A3%BC%EC%9A%94%20%EA%B8%B0%EB%8A%A5-2f353a?style=for-the-badge" alt="주요 기능"></a>
  <a href="#-시작하기"><img src="https://img.shields.io/badge/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-2f353a?style=for-the-badge" alt="시작하기"></a>
  <a href="#-보안-및-투명성"><img src="https://img.shields.io/badge/%EB%B3%B4%EC%95%88-2f353a?style=for-the-badge" alt="보안"></a>
  <a href="#-문서"><img src="https://img.shields.io/badge/%EB%AC%B8%EC%84%9C-2f353a?style=for-the-badge" alt="문서"></a>
  <a href="#-자주-묻는-질문"><img src="https://img.shields.io/badge/FAQ-2f353a?style=for-the-badge" alt="FAQ"></a>
</p>

---

<a id="introduction"></a>

## 📌 소개

Claude와 Codex의 사용량 한도를 Windows 트레이에서 확인하는 오픈소스 앱입니다.

<a id="requirements"></a>

## 💻 시스템 요구 사항

- Windows 10/11 (64비트)
- Claude 사용량 조회: 로그인된 Claude Code
- Codex 사용량 조회: ChatGPT로 로그인한 Codex CLI 또는 IDE 확장

<a id="features"></a>

<a id="-주요-기능"></a>

## ✨ 주요 기능

- **설치 없이 바로:** 단일 EXE를 쓰기 가능한 폴더에 두고 실행하면 끝입니다. 필요한 실행 파일은 EXE 옆의 작업 폴더에만 풀고 종료하면 지우므로, 시스템 임시 폴더 정리의 영향을 받지 않습니다. 지우려면 EXE와 설정 파일만 삭제하면 됩니다.
- **별도 설정 없음:** Claude Code와 Codex에 로그인되어 있다면 그대로 인증됩니다. API 키를 입력할 필요가 없습니다.
- **실시간 트레이 아이콘:** 남은 사용량을 막대나 퍼센트로 보여 주고, 마우스를 올리면 한도별 수치와 초기화 시점을 알려 줍니다. 시작하면 자동으로 조회하며, 첫 조회 전의 `...`와 실제 사용량이 0%인 `0`을 구분해 표시합니다.
- **Claude·Codex 상세 팝업:** 계정과 플랜, 세션·주간 한도, 초기화 시점을 한 화면에서 전환하며 봅니다. 트레이에 표시하도록 고른 에이전트의 탭부터 열립니다. 추가 사용량과 남은 크레딧(Claude 선불 크레딧, 클라우드 세션 크레딧, Codex 크레딧)도 함께 보여 줍니다.
- **모델별 토큰 상세:** 화살표가 있는 한도 카드를 누르면 로컬 세션 기록으로 계산한 토큰 사용량과 모델별 비율이 펼쳐집니다.
- **한 줄 바 모드:** 시계 옆에 두 에이전트의 기간별 사용률을 한 줄로 띄워 둡니다. 주간 한도만 있으면 한도 영역의 가운데에 표시합니다. 다시 열면 마지막 조회 값을 바로 표시하고, 바 모드를 쓰는 동안에는 앱 시작부터 두 에이전트를 함께 갱신합니다. 카드를 누르면 그 에이전트만 남은 비율로 바뀌고, `사용`/`남음` 표시로 지금 보이는 숫자가 어느 쪽인지 바로 알 수 있습니다.
- **설치 버전 확인:** CLI와 IDE 확장에 설치된 Claude Code·Codex 버전과 공식 변경 내역을 바로 확인합니다.
- **스마트 알림:** 임계값이나 추가 결제 금액을 넘으면 앱 로고가 표시되는 Windows 알림을 보내고 5분 후 만료되도록 합니다. 자리를 비운 동안의 알림은 돌아왔을 때 보여 주며, Windows 알림 전송에 실패하면 트레이 알림으로 대체합니다.
- **이벤트 명령:** 한도 초기화, 임계값 초과, 앱 시작, 아이콘 더블 클릭 때 원하는 명령을 창 없이 실행합니다.
- **시간 대비 사용률:** 경과 시간보다 빠르게 쓰고 있으면 붉게, 여유가 있으면 녹색으로 표시합니다.
- **알아서 도는 갱신:** 기본 1분마다 갱신하고, 팝업을 닫아 트레이에만 두면 10분 간격으로 늦춰 트레이 아이콘과 알림을 계속 최신으로 유지합니다. 할당량 초기화 직후에는 간격과 관계없이 바로 확인하며, 세션이 만료되면 토큰도 자동으로 갱신합니다. Codex는 한도 소진 시 불필요한 초기화 크레딧 상세 조회를 생략하고, 일시적인 조회 실패는 한 번 재시도합니다.
- **창 하나로 끝나는 자동 업데이트:** 새 버전이 나오면 변경 내역과 진행 단계를 보여 주고, 검증·교체 후 앱을 다시 실행합니다. 문제가 생기면 이전 버전으로 되돌립니다.
- **다국어와 다중 계정:** 한국어·영어·일본어·중국어(간체·번체)·독일어·스페인어·프랑스어·이탈리아어·포르투갈어(브라질)·우크라이나어·힌디어·인도네시아어를 시스템 언어에 맞춰 적용하고, `--config-dir`로 여러 Claude 계정을 함께 봅니다.
- **내 방식대로:** 트레이 표시 대상, 새로고침 주기(1·3·5분), 보기 모드, 팝업 질감을 기억하고, 색과 표시 항목은 설정 파일로 바꿀 수 있습니다. 질감은 선명한 매트(기본)와, Windows 11에서 팝업 뒤의 화면이 실시간으로 비치는 글래스(베타) 중에서 고릅니다.

Claude 선불 잔액은 상세 팝업에서만 최대 2분 간격으로 조회합니다. 바 모드와 백그라운드에서는 이 추가 요청을 보내지 않으며, 사용량 한도의 기본 1분 조회는 그대로 유지합니다.

---

<a id="usage"></a>

<a id="-시작하기"></a>

## 🚀 다운로드 및 실행

1. [최신 릴리스](https://github.com/deuxdoom/usage-monitor-for-claude/releases/latest)에서 `AIAgentsUsageMonitor.exe`를 받아 쓰기 가능한 폴더에 둡니다.
2. 실행한 뒤 트레이 아이콘을 클릭해 팝업을 엽니다.

| 동작 | 결과 |
|---|---|
| 아이콘에 마우스 오버 | 사용량과 초기화 시점 툴팁 |
| 좌클릭 | 상세 팝업 열기 |
| 우클릭 | 트레이 표시 대상, 새로고침 주기, 팝업 질감, 자동 실행, 종료 |
| 팝업 상단 `Claude` / `Codex` | 보고 있는 에이전트 전환 |
| 팝업의 보기 전환 버튼 | 상세 보기와 바 모드 전환 |
| 사용량 카드 클릭 | 토큰 사용량과 모델별 비율 펼치기 |
| 바 모드 카드 클릭 | 그 에이전트만 사용한 비율 / 남은 비율 전환 |
| 계정 이름 클릭 | 가려 둔 이메일 보이기 / 숨기기 |

> **💡 트레이 아이콘이 보이지 않나요?** 작업 표시줄 설정의 '시스템 트레이 아이콘'에서 **AIAgentsUsageMonitor**를 켜 주세요.

---

<a id="privacy"></a>

<a id="-보안-및-투명성"></a>

## 🔒 보안 및 개인정보

이 앱은 Claude Code의 OAuth 토큰을 읽고 Codex에 한도 조회를 맡기므로, 무엇을 읽고 어디로 보내는지를 모두 공개합니다.

- **네트워크:** Claude 사용량은 `api.anthropic.com`에서 조회합니다. 새 버전 확인은 `api.github.com`의 공개 릴리스 정보만 읽고, EXE는 "지금 업데이트"를 누른 경우에만 GitHub에서 받습니다. 여기에 계정 정보나 토큰을 보내지 않습니다. Codex 계정과 한도는 설치된 Codex의 공식 App Server가 조회하며, 이 자식 프로세스의 분석 전송과 OpenTelemetry 내보내기는 끄고 모델 실행이나 프롬프트 전송은 하지 않습니다.
- **로컬 기록:** 모델별 토큰 상세는 로컬 세션 기록(Claude Code, 그리고 `CODEX_HOME` 또는 `~/.codex`)을 읽어 계산하며 외부로 보내지 않습니다. 다른 기기나 WSL 안의 기록은 집계되지 않습니다.
- **인증 정보:** Claude 토큰은 조회 헤더에만 쓰고 기록하거나 전송하지 않습니다. Codex 인증 파일은 직접 읽지 않습니다.
- **글래스 질감 (베타):** 화면을 읽지 않습니다. 팝업 뒤의 화면은 Windows 합성기가 GPU에서 직접 흐리게 그려 넣고, 앱은 그 픽셀을 받지도 저장하지도 않습니다. 이 층은 빌드할 때 저장소의 `glass_layer.cs`를 컴파일해 만듭니다. Windows 설정의 "투명 효과"를 끄면 매트로 표시합니다.
- **앱이 쓰는 파일:** 실행 중에는 EXE 옆에 `.AIAgentsUsageMonitor-runtime-*` 작업 폴더를 만들고 종료 시 지웁니다. 강제 종료로 남은 폴더는 다음 실행 때 소유 표시와 사용 여부를 확인해 정리합니다. 설정 파일(`config.json`)에는 트레이 표시 대상·새로고침 주기·보기 모드·팝업 질감 네 가지만 저장하고, 다른 키와 읽을 수 없는 파일은 건드리지 않습니다. 새 버전이 있으면 EXE 옆의 별도 폴더에 업데이트 창용 EXE를 복사하고 "나중에"를 누르면 바로 지웁니다. 업데이트 중에는 EXE 옆에 다운로드 파일과 이전 EXE 백업을 잠시 만들었다가 끝나면 지웁니다. 레지스트리에는 알림 등록과 자동 실행 항목만 남기며, 조회를 맡은 Codex는 평소처럼 자체 로그와 인증 정보를 기록할 수 있습니다.

자세한 내용은 [PRIVACY.md](PRIVACY.md)에 있습니다.

---

<a id="documentation"></a>

<a id="-문서"></a>

## 📚 문서

설정 파일을 직접 만들 필요는 없습니다. 더 세밀하게 바꾸고 싶다면 [docs/](docs/)를 참고하세요.

- [설정 항목](docs/configuration.md) - 설정 파일 위치와 저장 방식, 직접 바꿀 수 있는 값
- [이벤트 명령](docs/event-commands.md) - 한도 초기화나 임계값 초과 때 명령 실행하기
- [앱 자동 업데이트](docs/automatic-update-check.md) - 새 버전 확인, 업데이트 창, 검증·교체와 자동 재실행
- [실행 구조와 빌드](docs/runtime-and-build.md) - EXE 옆 작업 폴더와 종료 정리, 단일 EXE 빌드 방법
- [Claude API](docs/claude-api-reference.md) / [Codex API](docs/codex-api-reference.md) - 두 에이전트의 사용량을 어디에서 어떻게 읽는지

---

<a id="faq"></a>

<a id="-자주-묻는-질문"></a>

## ❓ 자주 묻는 질문

### "Claude Code CLI 토큰을 찾을 수 없습니다"라는 알림이 떠요

Claude 사용량은 Claude Code가 로그인할 때 저장하는 `%USERPROFILE%\.claude\.credentials.json` 파일의 토큰으로 조회합니다. 이 파일이 없거나 파일에 로그인 정보가 없으면 이 알림이 나타나며, 보통 아래 경우 중 하나에 해당합니다.

- **Codex만 사용하는 경우:** 시작 알림은 Claude Code의 로그인 상태만 확인합니다. Codex 한도는 이 토큰과 관계없이 조회하므로 알림을 무시해도 됩니다. 트레이 메뉴의 **트레이 표시 대상**을 Codex로 바꾸면 트레이 아이콘에도 Codex 한도가 표시됩니다.
- **Windows에서 Claude Code에 로그인하지 않은 경우:** claude.ai 웹이나 Claude 데스크톱 앱에 로그인하는 것만으로는 이 파일이 만들어지지 않습니다. PowerShell에서 `claude auth login`을 실행하거나, `claude`를 실행한 뒤 `/login`을 입력해 Pro·Max 같은 구독 계정으로 로그인하세요.
- **API 키로 Claude Code를 사용하는 경우:** API 키로 인증하면 로그인 토큰이 저장되지 않습니다. 이 앱은 구독 계정으로 로그인했을 때만 한도를 조회할 수 있습니다.
- **WSL에만 Claude Code를 설치한 경우:** WSL 안의 Claude Code는 로그인 정보를 WSL 내부(`/home/<사용자>/.claude/`)에 저장하므로, Windows에서 실행되는 이 앱은 그 정보를 읽을 수 없습니다. Windows에도 Claude Code를 설치해 한 번 로그인하세요.
- **`CLAUDE_CONFIG_DIR`로 설정 폴더를 옮긴 경우:** 이 환경 변수를 터미널 안에서만 지정했다면 앱은 여전히 기본 위치를 찾습니다. Windows의 사용자 환경 변수로 등록하거나, 앱을 `--config-dir="폴더 경로"`로 실행하세요.

로그인한 뒤에는 앱을 다시 실행하세요. 그래도 알림이 계속 나온다면 앱을 종료하고, 명령 프롬프트(cmd)에서 EXE가 있는 폴더로 이동해 `AIAgentsUsageMonitor.exe --verbose > log.txt`를 실행해 보세요. 앱을 다시 종료한 뒤 `log.txt`의 `Credentials` 항목을 보면, 앱이 어느 경로에서 파일을 찾았는지(`found`) 또는 찾지 못했는지(`NOT FOUND`) 확인할 수 있습니다. 이 기록에는 토큰 내용이 들어가지 않고 사용자 폴더 경로는 `~`로 가려지므로 문의할 때 첨부해도 됩니다. 반면 `.credentials.json` 파일은 로그인 정보 그 자체이므로 어디에도 올리지 마세요.

### Claude 인증 오류가 계속돼요

앱은 인증 오류가 나면 Windows에 설치된 Claude Code를 통해 토큰을 자동으로 갱신합니다. 3.9.0에서는 이 과정에서 명령 출력에 특수 문자가 있거나 일부 출력을 읽지 못해 갱신이 중단되던 문제를 고쳤습니다.

최신 버전에서도 인증 오류가 계속되면 Windows의 Claude Code에서 다시 로그인하세요. 앱은 새 로그인 토큰을 감지하면 다시 조회하며, 조회에 실패한 동안에는 마지막으로 받은 사용량을 유지하고 오류를 표시합니다. WSL 안에서만 다시 로그인하면 Windows의 로그인 정보는 바뀌지 않습니다.

### Codex 탭에 한도가 나오지 않아요

Codex 한도는 설치된 Codex에 조회를 맡기므로, 팝업에 표시되는 안내에 따라 해결 방법이 다릅니다.

- **"Codex 실행 파일이 없습니다":** Codex CLI를 설치하거나, VS Code·Cursor·Windsurf에 Codex 확장을 설치하세요.
- **"ChatGPT 계정으로 로그인하세요":** Codex CLI에서 `codex login`을 실행하거나, IDE 확장에서 ChatGPT 계정으로 로그인하세요.
- **"한도 그래프는 ChatGPT 로그인이 필요합니다":** API 키로 로그인한 Codex는 한도 정보를 제공하지 않습니다. ChatGPT 계정으로 다시 로그인하세요.
- **"Codex 한도 조회에 실패했습니다":** 대부분 일시적인 문제이며, 앱이 자동으로 다시 조회합니다. 계속 실패한다면 인터넷 연결과 Codex 로그인 상태를 확인하세요.

### 모델별 토큰 상세가 실제로 쓴 양보다 적어요

한도 막대에 표시되는 퍼센트와 초기화 시점은 Anthropic과 OpenAI 서버가 알려 주는 계정 전체의 값입니다. 반면 카드를 펼쳐서 보는 모델별 토큰 상세는 이 PC에 남은 Claude Code·Codex 세션 기록으로 계산하기 때문에, 웹이나 앱에서 쓴 양과 다른 PC 또는 WSL 안에서 쓴 양은 포함되지 않습니다. Codex 토큰 상세는 이 PC에서 사용한 여러 계정의 기록을 합산합니다. 펼친 카드에 "최근 Codex 토큰 기록이 없습니다"가 보인다면, 대개 이 Windows 계정에서 Codex를 사용한 기록이 아직 없다는 뜻입니다.

---

<a id="support"></a>

## 🤝 문의 및 지원

- **버그 제보 및 기능 제안:** [GitHub Issues](https://github.com/deuxdoom/usage-monitor-for-claude/issues)
- **버전별 변경 내용:** [변경 기록](CHANGELOG.md) · [전체 릴리스](https://github.com/deuxdoom/usage-monitor-for-claude/releases)

<a id="license"></a>

<a id="-라이선스"></a>

## 📜 라이선스 및 저작권

**Copyright © 2026 Jens Duttke.**

| 항목 | 내용 |
| --- | --- |
| 배포 형태 | 오픈소스 (MIT 라이선스) |
| 소스 코드 | 공개 |

- **허용:** 누구나 무료로 사용·복제·수정·배포할 수 있으며, 상업적으로 이용할 수도 있습니다.
- **조건:** 소프트웨어의 사본이나 주요 부분을 배포할 때는 저작권 표시와 MIT 라이선스 전문을 함께 넣어야 합니다. 소프트웨어는 어떠한 보증 없이 있는 그대로 제공됩니다.
- **원작:** [Jens Duttke](https://github.com/jens-duttke)의 [usage-monitor-for-claude](https://github.com/jens-duttke/usage-monitor-for-claude)를 기반으로 한 포크이며, 원작자의 저작권 표시와 MIT 라이선스를 유지합니다.
- **전문:** [LICENSE](LICENSE)

### 제3자 구성 요소

함께 배포하는 제3자 구성 요소는 각자의 라이선스를 따르며, 위 조건은 그 라이선스가 부여하는 권리를 제한하지 않습니다. 글꼴과 아이콘의 고지는 [LICENSE](LICENSE)에 있습니다.

### 상표

Claude, Anthropic, Codex, OpenAI는 각 소유자의 상표입니다. AI Agents Usage Monitor는 독립적으로 만든 비공식 프로그램이며, 해당 기업과 제휴하거나 승인을 받지 않았습니다.
