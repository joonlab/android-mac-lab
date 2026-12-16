# android-mac-lab

10년 가까이 쓴 아이폰을 갤럭시 Z 폴드8로 바꾼 뒤, 맥북과 폰 사이의 연동을 직접 만들어 온 기록과 프로젝트 목록입니다.

> **English** — A hub for the small apps and tools I built in about a week (Sep 20–28, 2026) after switching from ten years of iPhone to a Galaxy Z Fold8.
> Each project rebuilds one piece of what the iPhone–Mac ecosystem used to give me (clipboard, file drop, mirroring, second display, camera and mic), or adds something the iPhone never had, all over Tailscale and wireless adb.
> Everything was built from the terminal with Claude Code, no Android Studio. The project list below is generated from `projects.json`.

동작 확인: Galaxy Z Fold8 (Android 17) · macOS 26

![책상 위의 맥북과 스탠드에 세운 갤럭시 Z 폴드8. 맥 터미널에서 폰으로 클립보드·파일·전사·마이크 명령을 보내고, 폴드8 홈 화면에는 이 랩의 앱 10개가 모여 있다](docs/images/scenes/desk.jpg)
제 책상에서는 이렇게 씁니다. 맥에서 명령 한 줄로 폰에 보내고, 폰에서 한 번 눌러 맥으로 받습니다.

![폴드8 펼친 화면에 이 랩의 앱들이 모여 있고, 옆의 맥 터미널에서 폰으로 명령을 보내는 모습](docs/images/hero.png)
책상 사진은 AI로 만든 배경이고, 화면은 설명용 목업입니다.

<!-- VIDEO:START -->
### 홍보 영상

[![홍보 영상 미리보기 — 누르면 전체 영상(가로 16:9, 120초)이 재생됩니다](docs/images/video-preview.webp)](https://pub-81d14e6ebfb841109968e9c0ee057d1b.r2.dev/android-mac-lab/videos/android-mac-lab/android-mac-lab_16x9.mp4)

▶ [가로 16:9 · 120초](https://pub-81d14e6ebfb841109968e9c0ee057d1b.r2.dev/android-mac-lab/videos/android-mac-lab/android-mac-lab_16x9.mp4) · ▶ [세로 9:16 · 90초](https://pub-81d14e6ebfb841109968e9c0ee057d1b.r2.dev/android-mac-lab/videos/android-mac-lab/android-mac-lab_9x16.mp4) — 영상 속 화면은 설명용 목업이고, 책상 사진은 AI로 만든 배경입니다.
<!-- VIDEO:END -->

이 저장소는 추커톤(AI & Beyond 추석 해커톤 2026) 출품작입니다.

## 왜 만들었나

저는 10년 가까이 아이폰을 썼고, 2026년 9월에 갤럭시 Z 폴드8로 바꿨습니다. 폰은 마음에 들었지만 맥북 옆에 두니 빈자리가 바로 보였습니다. 맥에서 복사한 걸 폰에 붙이는 일, 사진 한 장 넘기는 일, 폰을 맥의 보조 화면이나 카메라로 쓰는 일은 아이폰에서는 설정할 필요도 없었습니다.

기성 앱을 찾아 조합할 수도 있었지만, 먼저 확인하고 싶은 게 있었습니다. 「안드로이드는 앱을 직접 만들어 바로 깔 수 있다」는 말이 정말인지였습니다. 첫날 Android Studio 없이 JDK도 없던 맥에서 터미널만으로 앱을 빌드해 케이블 없이 폰에 설치하는 데 35분쯤 걸렸습니다. 그 뒤로는 아쉬운 게 생길 때마다 필요한 만큼만 만들었습니다.

그래서 이 랩의 목표는 하나입니다. **아이폰 생태계가 주던 것을 직접 만든다.** 만들다 보니 아이폰에는 없던 것(폰에서 맥 화면 조작, 폰에서 도는 에이전트, 맥의 Claude Code 세션 관제)도 생겼습니다.

- 전부 **무선**을 전제로 합니다. 폰과 맥은 Tailscale로 묶여 있고, 케이블은 처음 한 번 `adb tcpip` 할 때 말고는 쓰지 않습니다.
- 개발은 9월 20일부터 28일까지 약 일주일, Claude Code와 함께 했습니다. 방향과 판단은 제가 하고, 코드와 실기 검증은 대부분 Claude Code가 adb로 했습니다.
- 제 폰 한 대와 제 맥 두 대(노트북, 집에 둔 맥)에서 매일 쓰는 개인 도구입니다. 범용 제품이 아니고, 확인한 기기도 이 조합뿐입니다.

## 아이폰에서 쓰던 것 ↔ 이 랩에서

| 아이폰 + 맥에서 쓰던 것 | 이 랩에서 | 되는 정도 |
|---|---|---|
| 유니버설 클립보드 | [ClipBridge](https://github.com/joonlab/clipbridge) | 맥 → 폰은 복사만 하면 1~2초 안에 자동. 폰 → 맥은 빠른 설정 타일을 두 번 눌러야 합니다. 이미지도 PNG 로 주고받습니다(12월) |
| 에어드롭 | [ClipBridge](https://github.com/joonlab/clipbridge) 공유 시트 「맥으로 보내기」, `file2phone` | 양방향 파일. 여러 개 한 번에 됩니다. 끊기면 받은 자리부터 이어 받고 SHA-256 이 맞을 때만 저장합니다(12월) |
| iPhone 미러링 | [ClipBridge](https://github.com/joonlab/clipbridge) `phone` (scrcpy 래퍼) | 폰 화면을 끈 채 맥에서 조작, APK를 창에 끌어다 놓으면 설치 |
| Sidecar | [DeskPad Fold](https://github.com/joonlab/deskpad-fold) | 폰이 맥의 보조 모니터가 됩니다. 가로/세로·해상도 선택. 보기 전용입니다. 맥에 Tailscale 이 켜져 있으면 폰도 같은 tailnet 에 있어야 하고, 꺼져 있으면 같은 와이파이여야 합니다 |
| 연속성 카메라 (카메라) | [ClipBridge](https://github.com/joonlab/clipbridge) `phone-cam` + OBS 가상 카메라 | 폰 카메라가 맥 웹캠이 됩니다. 화상회의 실제 통화는 아직 확인하지 못했습니다 |
| 연속성 카메라 (마이크) | [foldmic](https://github.com/joonlab/foldmic) | 폰 마이크가 맥의 시스템 기본 입력이 됩니다. 멀리 떨어져 있어도 됩니다. 소리가 멈추면 스스로 다시 붙고, 다섯 번 실패하면 원래 입력으로 돌아갑니다 |
| 맥에서 문자·알림 보기 | [ClipBridge](https://github.com/joonlab/clipbridge) 알림 미러링, `phone-sms` | 알림은 맥 알림센터로. 맥에 alerter 가 있으면 답장·버튼·닫기를 폰에 그대로 하고, 폰에서 지운 알림은 맥에서도 사라집니다(12월). 문자는 읽기·검색까지, 발송은 확인 절차만 만들었습니다 |
| 맥에서 전화 받기 | [ClipBridge](https://github.com/joonlab/clipbridge) 통화 알림, `phone-call` | 전화가 오면 맥 알림의 **받기**·**거절**, 통화 중엔 **끊기**. 통화 소리는 폰에 남습니다. 걸기는 **전화 걸기** 권한이 있으면 바로, 없으면 폰 다이얼러에 번호만 채웁니다(12월, 삼성 다이얼러 실기 미확인) |
| Handoff (링크) | [ClipBridge](https://github.com/joonlab/clipbridge) 공유 시트 「맥에서 열기」, `link2phone` | 폰에서 공유한 링크를 맥 브라우저로(12월), 맥 링크를 폰으로 |
| 나의 찾기 「사운드 재생」 | [ClipBridge](https://github.com/joonlab/clipbridge) `phone-ring` | 맥에서 폰 알람을 최대 볼륨으로 울리고 손전등을 깜빡입니다. 같은 tailnet 에 있어야 합니다(12월) |
| 맥 배터리 위젯, 사진 가져오기 | [ClipBridge](https://github.com/joonlab/clipbridge) `phone-battery`, `phone-photos` | 폰 배터리를 터미널·메뉴바(SwiftBar)에서 보고, 폰 사진·동영상을 둘러보고 원본을 받습니다(12월) |
| 음성 메모 전사 | [galaxy-ondevice-stt](https://github.com/joonlab/galaxy-ondevice-stt) | 맥의 오디오를 폰의 Galaxy AI가 무료로 전사합니다. 삼성 기기 전용 |
| 단축어 「주차 위치」 | [핀백](https://github.com/joonlab/pinback) | 한 번 눌러 저장, 차 블루투스가 끊기면 자동 저장(실제 차에서는 아직 못 재 봤습니다) |
| 아이폰에는 없던 것 | [fold-cyberdeck](https://github.com/joonlab/fold-cyberdeck) · [폴드 에이전트](https://github.com/joonlab/fold-agent) · [cmux 모바일 관제실](https://github.com/joonlab/cmux-mobile-remote) · [Claude 기록](https://github.com/joonlab/fold-claude-history) · [android-cli-app-skill](https://github.com/joonlab/android-cli-app-skill) | 폰에서 맥 화면 조작, 폰 안의 에이전트, 맥 Claude Code 세션 관제·기록, 앱을 만드는 도구 |

"12월"이 붙은 기능은 2026년 12월에 넣은 것으로, 빌드와 자동 테스트까지만 확인했고 폰 실기 확인은 아직입니다. 폰에서 볼 항목은 ClipBridge 의 [docs/VERIFY.md](https://github.com/joonlab/clipbridge/blob/main/docs/VERIFY.md) 에 있습니다.

## 프로젝트

각 카드를 누르면 해당 저장소로 갑니다. 이 구간은 `projects.json` 에서 만들어집니다([새 프로젝트 추가하기](#새-프로젝트-추가하기)).

<!-- PROJECTS:START -->

<!-- scripts/build_readme.py 가 projects.json 으로 만든 구간입니다. 직접 고치지 마세요. -->

프로젝트 11개 · 분류 5개 · 카드 썸네일의 화면은 설명용 목업입니다. MacPilot 카드의 화면은 그 저장소 README 의 데모 영상 한 장면입니다.

### 연동 · Continuity

맥과 폰 사이에 데이터·소리를 잇는 것

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/joonlab/clipbridge"><img src="docs/images/projects/clipbridge.png" alt="ClipBridge" width="400"></a><br>
<b><a href="https://github.com/joonlab/clipbridge">ClipBridge</a></b> <sub>· 2026-09-20 시작</sub><br>
폰 앱 하나와 맥 서버 하나로 클립보드(글·이미지)·파일·링크·알림·문자를 잇습니다. QR 로 페어링하고, 맥에서 폰 알림에 답장하고, 전화 받기·폰 찾기·사진 받기도 맥에서 합니다.<br>
<sub>An Android app and a macOS server that bridge clipboard (text and images), resumable file transfer, links, notifications with replies, calls, photos and SMS over Tailscale, paired by QR code.</sub><br>
<sub>동작 확인: Galaxy Z Fold8 (Android 17) · macOS 26 · 12월 기능은 빌드·자동 테스트까지</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/joonlab/galaxy-ondevice-stt"><img src="docs/images/projects/galaxy-ondevice-stt.png" alt="galaxy-ondevice-stt" width="400"></a><br>
<b><a href="https://github.com/joonlab/galaxy-ondevice-stt">galaxy-ondevice-stt</a></b> <sub>· 2026-09-20 시작</sub><br>
맥에서 보낸 오디오를 삼성 음성녹음 앱의 Galaxy AI로 전사하고, 전문을 맥으로 돌려받는 무료 온디바이스 STT입니다.<br>
<sub>Free on-device speech-to-text for a Mac, driving Samsung Voice Recorder&#x27;s Galaxy AI transcription over adb.</sub><br>
<sub>동작 확인: Galaxy Z Fold8 (Android 17) · macOS 26</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/joonlab/foldmic"><img src="docs/images/projects/foldmic.png" alt="foldmic" width="400"></a><br>
<b><a href="https://github.com/joonlab/foldmic">foldmic</a></b> <sub>· 2026-09-26 시작</sub><br>
폰 마이크를 맥의 시스템 기본 입력으로 바꿉니다. 폰과 맥이 멀리 떨어져 있어도 Tailscale로 이어져 있으면 됩니다.<br>
<sub>Turns the phone&#x27;s microphone into the Mac&#x27;s system default input (scrcpy, ffmpeg, BlackHole), switchable from the phone.</sub><br>
<sub>동작 확인: Galaxy Z Fold8 (Android 17) · macOS 26</sub>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

### 디스플레이 · Display

화면을 서로 빌려 쓰는 것

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/joonlab/fold-cyberdeck"><img src="docs/images/projects/fold-cyberdeck.png" alt="fold-cyberdeck" width="400"></a><br>
<b><a href="https://github.com/joonlab/fold-cyberdeck">fold-cyberdeck</a></b> <sub>· 2026-09-21 시작</sub><br>
맥 본 화면을 폴드8에서 실시간으로 보고 키보드·트랙패드·음성으로 조작하는 사이버덱입니다.<br>
<sub>View the Mac&#x27;s real desktop on the Fold8 and drive it with keyboard, trackpad gestures and voice (ScreenCaptureKit → H.264 → UDP).</sub><br>
<sub>동작 확인: Galaxy Z Fold8 (Android 17) · macOS 26</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/joonlab/deskpad-fold"><img src="docs/images/projects/deskpad-fold.png" alt="DeskPad Fold" width="400"></a><br>
<b><a href="https://github.com/joonlab/deskpad-fold">DeskPad Fold</a></b> <sub>· 2026-09-28 시작</sub><br>
폴드8을 맥 보조모니터로 쓰는 DeskPad 포크입니다. 메뉴바에서 폰 연결·가로/세로·해상도를 고릅니다.<br>
<sub>A DeskPad fork that turns the Fold8 into a secondary Mac display, with connect, rotation and resolution in the menu bar.</sub><br>
<sub>동작 확인: Galaxy Z Fold8 (Android 17) · macOS 26 · Deskreen CE 3.2.16</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/joonlab/MacPilot"><img src="docs/images/projects/macpilot.png" alt="MacPilot" width="400"></a><br>
<b><a href="https://github.com/joonlab/MacPilot">MacPilot</a></b> <sub>· 2026-06-21 시작</sub><br>
폰 브라우저에서 주소 하나를 열어 맥을 트랙패드·키보드·단축키 패널로 조작합니다. 폰에 앱을 깔지 않고, 화면 미러링·음량·밝기도 됩니다.<br>
<sub>A Mac menu-bar helper that serves a web app, so any phone browser becomes a trackpad, keyboard and Stream-Deck-style shortcut deck, with screen mirroring and PIN pairing.</sub><br>
<sub>동작 확인: iPhone 브라우저 · macOS 26 · 12월 보안 보강은 자동 테스트까지</sub>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

### 에이전트 · Agents

폰에서 AI 에이전트를 부리거나 지켜보는 것

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/joonlab/fold-agent"><img src="docs/images/projects/fold-agent.png" alt="폴드 에이전트" width="400"></a><br>
<b><a href="https://github.com/joonlab/fold-agent">폴드 에이전트</a></b> <sub>· 2026-09-26 시작</sub><br>
말로 시키면 폰이 스스로 앱을 열고 누르고 답하는 안드로이드 에이전트입니다. 실행 전 확인 창·재계획·사람 개입이 붙어 있습니다.<br>
<sub>A Claude Code–style agent on the phone: accessibility, on-device speech and an LLM tool loop with confirm gates, re-planning and human takeover.</sub><br>
<sub>동작 확인: Galaxy Z Fold8 (Android 17) · macOS 26</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/joonlab/cmux-mobile-remote"><img src="docs/images/projects/cmux-mobile-remote.png" alt="cmux 모바일 관제실" width="400"></a><br>
<b><a href="https://github.com/joonlab/cmux-mobile-remote">cmux 모바일 관제실</a></b> <sub>· 2026-09-25 시작</sub><br>
폰에서 두 맥의 cmux(Claude Code 세션 수십 개)를 보고, 권한 요청·질문에 답하고, 메시지를 보냅니다.<br>
<sub>See every Claude Code session in cmux on two Macs from the phone, answer permission prompts and questions, and send input.</sub><br>
<sub>동작 확인: Galaxy Z Fold8 (Android 17) · macOS 26</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/joonlab/fold-claude-history"><img src="docs/images/projects/fold-claude-history.png" alt="Claude 기록" width="400"></a><br>
<b><a href="https://github.com/joonlab/fold-claude-history">Claude 기록</a></b> <sub>· 2026-09-25 시작</sub><br>
두 맥에 쌓인 Claude Code 대화 기록을 폴드8에서 찾고 읽고, 고른 세션을 맥에서 이어가게 합니다.<br>
<sub>A posture-aware Fold8 viewer for Claude Code history on two Macs that can resume a session on a Mac.</sub><br>
<sub>동작 확인: Galaxy Z Fold8 (Android 17) · macOS 26</sub>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

### 개발도구 · Dev tools

이 랩의 앱을 만드는 데 쓴 도구

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/joonlab/android-cli-app-skill"><img src="docs/images/projects/android-cli-app-skill.png" alt="android-cli-app-skill" width="400"></a><br>
<b><a href="https://github.com/joonlab/android-cli-app-skill">android-cli-app-skill</a></b> <sub>· 2026-09-22 시작</sub><br>
Android Studio 없이 터미널만으로 Kotlin/Compose 앱을 만들어 무선 adb로 폰에 설치하는 Claude Code 스킬입니다.<br>
<sub>A Claude Code skill that scaffolds, builds and wirelessly installs Kotlin/Compose Android apps from the CLI.</sub><br>
<sub>동작 확인: Galaxy Z Fold8 (Android 17) · macOS 26</sub>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

### 생활 · Everyday

맥과 상관없이 폰에서 쓰는 앱

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/joonlab/pinback"><img src="docs/images/projects/pinback.png" alt="핀백" width="400"></a><br>
<b><a href="https://github.com/joonlab/pinback">핀백</a></b> <sub>· 2026-09-24 시작</sub><br>
지금 있는 곳을 한 번에 저장하고, 차 블루투스가 끊기면 주차 위치를 자동으로 남겨 도보 길찾기로 돌아가게 합니다.<br>
<sub>Save your spot with one tap, auto-save parking when the car&#x27;s Bluetooth disconnects, and walk back via Naver or Google Maps.</sub><br>
<sub>동작 확인: Galaxy Z Fold8 (Android 17) · macOS 26</sub>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

<!-- PROJECTS:END -->

## 랩 원칙 세 가지

일주일 동안 같은 종류의 실수를 몇 번 하고 나서 정한 규칙입니다.

### 1. 상시 워크플로를 adb 위에 올리지 않는다

adb는 개발·설치·일회성 자동화에만 씁니다. 매일 켜 두고 쓰는 것(클립보드, 파일, 알림, 에이전트)은 폰 앱과 맥 서버가 Tailscale 위에서 HTTP로 직접 주고받게 만들었습니다. 무선 adb는 생각보다 자주 끊깁니다. 공용 와이파이의 기기 격리에서는 페어링이 안 됐고, 핫스팟에서는 무선 디버깅이 켜지지 않았고, 폰을 재부팅하면 `adb tcpip 5555` 가 풀립니다. 5555 포트를 늘 열어 두는 것 자체도 보안상 좋지 않습니다. 그래서 ClipBridge에는 adb가 안 될 때 폰 브라우저로 맥 서버에서 APK를 받는 설치 경로도 따로 두었습니다.

예외도 있습니다. galaxy-ondevice-stt와 foldmic은 삼성 앱 조작과 scrcpy 때문에 adb가 꼭 필요합니다. 두 저장소 README에 그 전제와 보안 주의를 적어 두었습니다.

### 2. 조용히 실패하는 API는 라운드트립으로 검증한다

안드로이드와 macOS에는 실패해도 예외를 던지지 않는 곳이 많았습니다. 백그라운드에서 링크를 열면 아무 오류 없이 무시되고(BAL 제한), 평문 HTTP는 설정이 없으면 조용히 막히고, MediaStore는 APK 파일 이름에 `.zip` 을 붙였습니다. 셸 쪽에서도 BSD grep이 `\s` 를 모르는데 `set -e` 와 겹치면 아무 메시지 없이 스크립트가 끝났습니다.

그래서 「보냈다」를 성공으로 치지 않고, 반대편에서 **도착한 것**을 다시 읽어 확인합니다. 클립보드는 폰 쪽에서 되읽고, adb로 탭한 뒤에는 1~3초 기다려 화면을 다시 덤프하고, 배경화면 편집기의 드래그는 캡처를 잘라 가장자리를 눈으로 봅니다. 사이버덱에서 탭이 우클릭으로 바뀌던 버그는 맥 쪽에 듣기 전용 이벤트 탭을 걸어 실제로 무엇이 도착했는지 보고 나서야 잡혔습니다.

### 3. 되는 정도는 방향마다 다르다

같은 기능도 방향에 따라 가능한 범위가 달랐습니다. 안드로이드는 앱이 포커스 없이 클립보드를 **읽는** 것은 막지만 **쓰는** 것은 막지 않습니다. 그래서 맥 → 폰 클립보드는 완전 자동인데 폰 → 맥은 두 번 눌러야 합니다. 링크는 맥 → 폰으로 보낼 때 「다른 앱 위에 표시」 권한이 있어야 바로 열리고, 문자는 읽기와 보내기의 위험이 달라서 보내기에만 확인 절차를 붙였습니다.

그래서 각 저장소 README의 기능 표는 「되는가」가 아니라 **방향별로 어디까지 되는가**를 적습니다. 막힌 방향은 막힌 이유와 우회 방법을 같이 씁니다.

## 공통 인프라

```mermaid
flowchart LR
  subgraph Phone["갤럭시 Z 폴드8"]
    A1["폰 앱들<br/>ClipBridge · foldmic · 사이버덱<br/>폴드 에이전트 · 관제실 · 기록"]
    A2["무선 디버깅 adb"]
    A3["Syncthing-Fork<br/>(녹음 폴더 보내기 전용)"]
  end
  subgraph Net["Tailscale tailnet"]
    T(("사설망<br/>토큰 인증"))
  end
  subgraph Mac["맥 (노트북 · 집에 둔 맥)"]
    M1["맥 서버·에이전트<br/>clipd · foldmicd · deckd · 관제 에이전트"]
    M2["CLI<br/>adb · scrcpy · phone-stt"]
    M3["Syncthing<br/>(받기 전용)"]
  end
  A1 <-- "HTTP / UDP" --> T
  T <-- "HTTP / UDP" --> M1
  M2 -- "개발·설치·일회성 자동화" --> A2
  A3 -- "새 녹음" --> M3
  M3 -. "새 파일 감지" .-> M2
```

- **Tailscale** — 폰과 맥 두 대를 한 사설망에 묶습니다. 맥 쪽 서버는 Tailscale 주소나 127.0.0.1(+ `tailscale serve`)에만 열고, 인증 방식은 저장소마다 다릅니다(아래 [보안 모델 한눈에](#보안-모델-한눈에)). MacPilot 만 예외로 LAN 에 엽니다. 같은 와이파이에 있지 않아도, 폰과 맥이 수백 km 떨어져 있어도 같은 주소로 닿습니다. 집 와이파이는 2.4GHz에서 5GHz로 옮겼더니 폰–맥 ping 평균이 17.6ms에서 11.9ms로 줄었습니다.
- **무선 adb** — 처음 한 번 USB로 `adb tcpip 5555` 를 하거나 무선 디버깅 페어링을 합니다. 접속 주소는 mDNS → 핫스팟 게이트웨이 → Tailscale 순서로 찾습니다(ClipBridge의 `lib-device.sh`). 원칙 1대로 개발·설치·일회성 자동화에만 씁니다.
- **Syncthing** — 폰의 Syncthing-Fork가 녹음 폴더를 보내기 전용으로, 맥이 받기 전용으로 동기화합니다. 첫 동기화에서 녹음 약 190개(3.88GB)가 넘어왔습니다. 새 녹음을 감지해 폰이 쉬는 동안 전사하는 대기열(galaxy-ondevice-stt의 `stt-queue`)도 만들었지만, 새 녹음이 실제로 자동 전사된 기록은 아직 확인하지 못했습니다.
- **Claude Code** — 모든 앱은 Android Studio 없이 터미널에서 Gradle로 빌드했습니다. 그 방법을 [android-cli-app-skill](https://github.com/joonlab/android-cli-app-skill)로 정리해 두었습니다.

## 보안 모델 한눈에

MacPilot 을 빼면 모두 "내 tailnet 안의 내 기기"를 전제로 합니다. MacPilot 은 같은 Wi-Fi 에서도 쓰도록 만들어 LAN 에 열고, 믿을 수 없는 망에서는 PIN 페어링을 켜는 방식입니다. 저장소마다 어디에 열고, 무엇으로 암호화하고, 누구를 받는지가 다릅니다. 각 칸은 해당 저장소 README 의 "보안 모델" 절을 요약한 것이고, 자세한 내용과 나머지 한계는 그 절에 있습니다(`feat/unison-followup` 브랜치 2차 보강 기준).

| 저장소 | 어디에 여나 | 암호화 | 인증 | 알려진 한계 |
|---|---|---|---|---|
| [ClipBridge](https://github.com/joonlab/clipbridge#보안-모델) | 맥 `clipd` 8787·폰 수신 서버 8788 을 Tailscale 주소(100.64.0.0/10) 하나에만 엽니다. 없으면 열지 않습니다 | 앱 계층은 평문 HTTP, 구간 암호화는 Tailscale(WireGuard) | `X-ClipBridge-Token` 헤더. 폰은 QR 페어링으로 받은 기기별 토큰을 Keystore 에 암호화해 둠(QR 에는 토큰이 없고, 코드가 맞으면 `POST /pair` 응답으로 받음). 맥 CLI 는 설정 파일 토큰을 파일 디스크립터로 넘겨 `ps` 에 안 보임. `?token=` 은 403. 토큰 없이 받는 곳은 `GET /health`(`{"ok":true}` 만)와 `POST /pair` | 앱 계층 TLS 없음. 맥 쪽 토큰은 평문 파일(권한 600). 토큰 시도 횟수 제한은 페어링 코드에만 있음. `CLIPBRIDGE_OPEN_SCHEMES` 에 넣은 앱 스킴은 토큰을 가진 쪽이 맥에서 열 수 있고, 폰에 **전화 걸기** 권한을 주면 아무 번호로 걸 수 있음. 무선 adb 5555 와 `screen2` 의 Deskreen 3131 은 Tailscale 밖에도 열림 |
| [foldmic](https://github.com/joonlab/foldmic#보안-모델) | foldmicd 는 127.0.0.1:7798, 바깥은 `tailscale serve` HTTPS 8798. 소리는 무선 adb 로 받음 | HTTPS(Tailscale 발급 인증서) + WireGuard | 기본은 없음(tailnet 신뢰). `FOLDMICD_TOKEN` 을 걸면 Bearer 토큰. 다시 켜기(watchdog)는 기본 꺼짐이고, 켜 두어도 마지막 요청이 on 일 때만 다시 켬 | 토큰이 APK 안에 들어감. 무선 디버깅(5555)을 켜 둬야 함. 켜 둔 동안 폰 마이크가 열려 있음 |
| [fold-cyberdeck](https://github.com/joonlab/fold-cyberdeck#보안-모델) | deckd UDP 8790 을 utun 인터페이스의 Tailscale 주소에 엽니다. 핫스팟 en0 에 붙은 같은 대역 주소는 쓰지 않고, 못 찾으면 127.0.0.1. 0.0.0.0 은 `--bind 0.0.0.0` 을 직접 줄 때만(경고 출력). 시험 모드는 127.x 에만 | UDP 평문, 구간 암호화는 WireGuard | 패킷마다 `SHA-256(토큰)` 앞 8바이트 태그, 마지막으로 HELLO 한 기기 하나만 세션 주인 | 태그가 고정이라 패킷을 엿볼 수 있는 쪽은 재사용 가능. 토큰을 아는 tailnet 기기는 맥 전체를 조작 |
| [DeskPad Fold](https://github.com/joonlab/deskpad-fold#보안-모델) | 새 포트를 열지 않습니다. DevTools 9333 은 127.0.0.1. 뷰어 서버는 Deskreen CE 가 맥의 LAN·tailnet 주소에 엶 | 링크는 `http://`. Tailscale 주소로 열면 그 구간만 WireGuard | 링크 속 방 ID + Deskreen 의 **허용**. 이 앱이 ⌘L 뒤 3분 동안 대신 누름 | 3분 동안 처음 들어온 기기가 내 폰인지 확인하지 않음. 같은 맥 안의 명령 채널은 인증 없음. 폰은 보기 전용 |
| [폴드 에이전트](https://github.com/joonlab/fold-agent#보안-모델) | 폰 앱이 포트를 열지 않습니다. LLM 엔드포인트와 홈 서버(`https://` 만)로 나가는 연결뿐 | 홈 서버는 HTTPS | LLM 키·홈 서버 토큰은 Android Keystore(AES-GCM)로 암호화해 앱 전용 저장소에 두고 백업에서 뺌(예전 평문은 처음 열 때 옮기고 지움). 되돌리기 어려운 동작은 확인 창(90초). 알림에서 시작하는 실행은 `IntentGuard` 서명 인텐트만 | 읽은 화면 내용이 LLM 으로 감. 루팅된 기기에서 앱 프로세스 안의 코드는 복호화된 값을 읽을 수 있음. 새 폰으로 옮기면 키를 다시 넣어야 함 |
| [cmux 모바일 관제실](https://github.com/joonlab/cmux-mobile-remote#보안-모델) | 에이전트 7797·미리보기 프록시 7795 는 127.0.0.1, 바깥은 `tailscale serve` HTTPS 8797 | HTTPS + WireGuard | 로그인 없음(tailnet 신뢰). 쓰기는 `CMR_SEND` 로 정하고 기본 `off`, `allowlist` 는 정한 탭에만. 작업 폴더 읽기는 `CMR_READ`(기본 `on`, `off` 면 403), 미리보기는 `CMR_PREVIEW_PORTS` 허용 목록 안 포트만. 비밀 파일은 이름만 보이고 내용·diff 는 보내지 않음 | `CMR_SEND=on` 이면 tailnet 기기 누구나 셸 명령을 보낼 수 있음. 미리보기 프록시는 인증이 없어 허용 목록 안 dev 서버는 tailnet 기기가 볼 수 있음 |
| [Claude 기록](https://github.com/joonlab/fold-claude-history#보안-모델) | 에이전트 7797 은 127.0.0.1, 바깥은 `tailscale serve` HTTPS 8797 | HTTPS + WireGuard | 로그인 없음(tailnet 신뢰). 이어가기는 `send` 가 `on` 일 때만 | tailnet 기기는 이 맥의 Claude Code 대화 기록 전부를 읽을 수 있음 |
| [MacPilot](https://github.com/joonlab/MacPilot#보안-모델) | 헬퍼 8765 를 맥의 모든 인터페이스에 엽니다. 같은 Wi-Fi·LAN 기기와, Tailscale 을 켰다면 tailnet 기기가 닿음 | 평문 HTTP·WebSocket. Tailscale 주소로 열면 그 구간만 WireGuard | 기본은 없음. **PIN 페어링**을 켜면 6자리 PIN(`POST /pair` 본문, 주소별 5번 틀리면 잠금, 전체 시간당 30번) 뒤 HMAC 쿠키. WebSocket 은 `Origin` 의 호스트가 `Host` 와 같을 때만 연결(늘 켜짐) | 페어링이 꺼져 있으면 닿는 기기 누구나 맥 입력·앱 열기를 할 수 있음. 같은 Wi-Fi 에서 쿠키를 엿들을 수 있음. PIN·쿠키용 비밀 키는 맥 설정에 평문. Windows 헬퍼에는 횟수 제한·Origin 검사가 아직 없음 |

나머지 세 저장소는 따로 여는 서버가 없습니다. galaxy-ondevice-stt 는 무선 adb 로만 폰을 다루고, 핀백은 맥과 통신하지 않으며, android-cli-app-skill 은 빌드·설치 도구입니다. 무선 adb(5555)를 열어 둔 동안에는 adb 의 RSA 키 승인만이 그 포트를 막습니다.

tailnet 을 다른 사람과 같이 쓴다면 Tailscale ACL 로 위 포트를 내 기기끼리만 열어 두세요.

보안 문제는 GitHub 저장소의 Security 탭 → Report a vulnerability(비공개 제보)로 알려 주세요.

## 타임라인

9월 20일부터 28일까지 날짜별로 무엇을 만들었는지 적었습니다. 마지막 줄은 12월에 Unison 과 비교한 뒤 보강한 내용입니다.

| 날짜 | 만든 것 |
|---|---|
| 9/20 (일) | 「안드로이드는 무선으로 앱을 만들어 바로 깔 수 있다」는 말을 확인하려고 시작했습니다. JDK도 없던 맥에서 CLI 툴체인으로 첫 앱을 빌드해 케이블 없이 설치(약 35분). 무선 adb 경로 문제를 Tailscale로 풀고 **ClipBridge** 첫 판(폰 → 맥 공유 시트, 빠른 설정 타일)을 만들었습니다. Syncthing으로 녹음 동기화, 표준 음성 인식 API가 막힌 것을 확인하고 삼성 음성녹음 앱을 조작하는 **phone-stt**, scrcpy 무선 미러링 런처까지. |
| 9/21 (월) | 폰을 맥 **보조 모니터**로(DeskPad + Deskreen). 클립보드 **쓰기**는 막히지 않는다는 걸 실측해 맥 → 폰 자동 클립보드 완성. 이어서 `file2phone` · `link2phone` · 알림 미러링 · 문자 읽기 · `phone-cam`(폰 카메라를 OBS 가상 카메라로) · 새 녹음 자동 전사 대기열. |
| 9/22 (화) | 전날 밤 시작한 **fold-cyberdeck** 설계를 「맥 터미널 조작기」에서 「맥 화면 픽셀 스트리밍」으로 바꾸고, 맥 서버 deckd(ScreenCaptureKit → H.264 → UDP → CGEvent)와 폰 앱을 새로 만들었습니다. 멀티터치는 계측 테스트로 검증. 반복 노하우를 Claude Code 스킬 두 개(폰 조작, **android-cli-app**)로 굳혔습니다. |
| 9/23 (수) | 사이버덱에 조각 재전송(NACK)을 넣어 키프레임 완주율을 64~92%에서 100%로. 온디바이스 받아쓰기가 먹통이 되는 원인을 찾아 2초 감지 후 망 인식으로 넘기게 했습니다. 루트 없이 adb로 손동작을 흉내 내 **홈 화면 폴더 정리**(커버 6페이지 → 2페이지, 펼침 3페이지 → 1페이지, 지운 앱 0개). |
| 9/24 (목) | 접힘·펼침(가로)·펼침(세로)마다 다른 배경과 충전 중 잠금화면 영상 루틴([팁 문서](docs/tips/oneui-wallpaper-routine.md)). 아이폰 단축어 「주차 위치」가 그리워 차 블루투스가 끊기면 위치를 저장하는 기능을 ClipBridge 안에 붙였습니다(나중의 **핀백**). 사이버덱은 폰이 끊기면 맥 화면 캡처를 멈추도록 고친 뒤 남은 과제를 보류했습니다. |
| 9/25 (금) | **cmux 모바일 관제실**: 폰에서 맥의 Claude Code 권한 요청·질문에 답하기(화면을 파싱하고 키 입력마다 다시 확인하는 폐루프). 같은 날 **Claude 기록** 앱을 설계부터 폴드 자세 대응(테이블톱·책 자세, 힌지 각도 센서)과 「맥에서 이어가기」까지. |
| 9/26 (토) | **foldmic**: 원격 폰 마이크로 받아쓰기를 시험하다가 폰 마이크를 맥 기본 입력으로 바꾸는 도구와 앱으로. **폴드 에이전트** 첫 판: 접근성 + 음성 인식 + LLM 도구 루프, 위험 동작 확인 게이트, 스크린샷·손전등·밝기·방해금지·삼성 노트 쓰기 같은 폰 도구. |
| 9/27 (일) | 7개 앱의 **아이콘 패밀리와 UI 가이드**를 만들고 ClipBridge와 foldmic 화면을 Compose로 다시 짰습니다([디자인 가이드](docs/design/)). 주차 기능을 **핀백**으로 분리(ClipBridge 권한 16개 → 11개). 폴드 에이전트에 막히면 다시 계획하기, 집에 둔 맥의 스킬 실행과 Claude Code 위임. |
| 9/28 (월) | **DeskPad Fold**: DeskPad에 세로 모드를 넣고 Deskreen CE를 대신 조종해 세로 화질을 바로잡았습니다. 폴드 에이전트에 사람 개입(에이전트가 멈추고 제가 직접 조작한 뒤 이어가기). 공개본 정리와 이 허브. |
| 12/9 (수) ~ 12/16 (수) | **Unison 비교 뒤 보강**. [Unison](#다른-도구와-비교-unison) 소스를 읽고 비교한 뒤, 각 저장소의 `feat/unison-followup` 브랜치에 두 차례 나눠 넣었습니다. ClipBridge 는 QR 페어링으로 기기별 토큰을 받고(QR 에는 토큰이 없음), 알림 답장·버튼·본문 누르기, 이어받는 파일 전송, 통화 받기·거절·걸기, 사진·동영상 둘러보기, 폰 찾기 벨, 맥에서 앱 주소 열기를 더했습니다. 맥(파이썬)과 폰(Kotlin) 테스트가 같은 프로토콜 표본을 읽고, `scripts/e2e.sh` 가 맥→폰·폰→맥을 모두 돌립니다. 폴드 에이전트는 LLM 키를 Android Keystore 로 암호화하고, 관제실은 읽기 스위치(`CMR_READ`)와 미리보기 포트 허용 목록을 넣었습니다. fold-cyberdeck 은 키프레임 크기를 반영한 송신 대기열 제한과 시험 모드 e2e 를, foldmic 은 다시 켜기(watchdog)를 기본으로 끄는 변경을, MacPilot 은 PIN 횟수 제한과 WebSocket Origin 검사를 넣었습니다. 빌드와 자동 테스트까지 확인했고 폰 실기 확인은 아직입니다. |

## 만든 방식

- 전부 Claude Code로 만들었습니다. 저는 무엇을 만들지, 어디까지 할지, 막혔을 때 어느 길로 갈지를 정했고, 폰을 펼치거나 지문으로 잠금을 푸는 것처럼 손이 필요한 일을 했습니다.
- 앱마다 「분석 → 구현 → 실기 확인 → 만든 쪽과 분리된 리뷰」 순서를 지켰습니다. 실기 확인은 adb로 폰을 직접 조작하고 화면을 덤프해 확인하는 방식입니다.
- 틀린 판단도 여러 번 했습니다. 삼성 음성녹음 앱이 밖에서 넣은 파일을 못 읽는다고 결론 냈다가, 화면의 탭을 잘못 본 것이어서 되돌렸습니다. 반대로 KDE Connect식 우회(로그 읽기 + 오버레이)면 폰 → 맥 클립보드도 자동이 될 거라 보고 시도했지만, Android 17 로그에서 막힌 게 확인돼 타일 방식으로 바꿨습니다. 각 저장소 README의 「알려진 한계」에는 이렇게 실제로 확인한 것만 적었습니다.

## 다른 도구와 비교: Unison

[Unison](https://github.com/Venu005/unison)(MIT)은 안드로이드 폰과 맥을 잇는 오픈소스 앱입니다. 안드로이드 앱 하나와 맥 메뉴바 앱 하나에 기능을 모아 두었습니다. 2026년 12월 9일에 두 쪽 소스를 읽고 비교했습니다. 아래 Unison 쪽 내용은 그날 저장소 기준입니다.

두 프로젝트는 전제가 다릅니다.

- **Unison** 은 같은 LAN 에 있는 폰 한 대와 맥 한 대를 짝짓는 완제품입니다. QR 로 페어링하고, 상호 TLS 1.3 과 인증서 지문 고정으로 연결을 보호합니다. 폰은 포트를 열지 않고, adb 와 scrcpy 를 쓰지 않고 일반 앱 API 만 씁니다. 앱 두 개를 깔고 QR 을 읽으면 바로 쓸 수 있고, Swift·Kotlin 단위 테스트와 양쪽이 같이 읽는 프로토콜 표본, 실제 서버와 클라이언트로 도는 E2E 테스트가 있습니다.
- **이 랩** 은 Tailscale tailnet 위에서 제 폰 한 대와 맥 두 대를 위해 만든 개인용 도구 묶음입니다. 기능마다 저장소가 따로 있고, 맥 쪽은 파이썬 서버·bash CLI·Swift 바이너리가 중심입니다. tailnet 안이면 다른 망에서도 같은 주소로 닿습니다. 폰 마이크·카메라·온디바이스 전사·문자·에이전트·Claude Code 관제처럼 Unison 이 다루지 않는 쪽도 있습니다. 대신 소스에서 직접 빌드해 설치해야 하고, Tailscale·JDK·Android SDK 같은 준비물이 필요합니다.

### 기능 대조 요약

12월 보강 뒤 기준입니다. 이 랩 쪽에서 12월에 넣은 기능은 빌드와 자동 테스트까지만 확인했고 폰 실기 확인은 아직입니다(표에 "12월"로 표시).

| 기능 | Unison | 이 랩 |
|---|---|---|
| 닿는 범위 | 같은 LAN | tailnet 안이면 다른 망·다른 나라도 |
| 페어링·암호화 | QR 페어링, 상호 TLS 1.3, 지문 고정 | ClipBridge 는 QR 페어링으로 기기별 토큰(12월). QR 에는 토큰이 없고, 코드가 맞으면 맥이 응답으로 건넴. 암호화는 Tailscale(WireGuard)에 맡기고 앱 계층 TLS 는 없음 |
| 클립보드 | 맥→폰 자동, 폰→맥 수동, 이미지 포함 | 같음. 이미지는 12월 |
| 파일 이어받기·SHA-256 확인 | 있음 | ClipBridge(12월). 보내는 중 원본이 바뀌면 캐시에 복사해 다시 보냄 |
| 알림 미러링·답장·버튼·삭제 동기화 | 있음 | ClipBridge. 답장·버튼·닫기·본문 누르기(폰에서 그 앱 열기)·삭제 동기화는 12월이고 맥에 alerter 가 필요 |
| 통화 받기·거절·끊기 | 있음, 발신도 앱에서 | ClipBridge(12월). 울리는 중 맥 알림을 닫으면 거절. 걸기는 **전화 걸기** 권한이 있으면 바로, 없으면 폰 다이얼러에 번호만 채움 |
| 사진 둘러보기·미디어 제어·폰 찾기 벨·배터리 | 있음 | ClipBridge(12월). 사진 둘러보기에 동영상 포함 |
| 폰 링크를 맥에서 열기 | 있음 | ClipBridge 공유 시트 "맥에서 열기"(12월). 웹 주소와, 맥 설정에 넣은 앱 주소(회의·메신저 앱 등) |
| 폰 화면을 맥에서 보고 조작 | MediaProjection·접근성 서비스 | ClipBridge `phone`(scrcpy, 무선 adb 필요) |
| 문자 | 없음 | ClipBridge 읽기·검색, 보내기는 확인 절차만 |
| 맥 화면을 폰에서, 폰을 맥 보조모니터로 | 없음 | fold-cyberdeck, MacPilot(폰 브라우저), DeskPad Fold |
| 폰 마이크·카메라를 맥에서, 온디바이스 전사 | 없음 | foldmic, ClipBridge `phone-cam`, galaxy-ondevice-stt |
| 폰 안의 에이전트, Claude Code 세션 관제 | 없음 | 폴드 에이전트, cmux 모바일 관제실, Claude 기록 |
| 양쪽 구현을 같은 표본으로 시험, E2E | 있음 | ClipBridge 프로토콜 표본과 양방향 `scripts/e2e.sh`, fold-cyberdeck `run.sh e2e`, MacPilot 서버 코드 검사(12월) |
| 설치 | 앱 두 개 설치 후 QR | 소스에서 빌드해 사이드로드 |

### Unison 을 참고해 넣은 것

비교한 뒤 2026년 12월에 각 저장소의 `feat/unison-followup` 브랜치에 두 차례(12/10, 12/16) 넣은 것입니다. Unison 코드의 구조를 따라 쓴 파일은 해당 저장소 NOTICE 에 Unison 의 MIT 라이선스와 함께 적었습니다.

**Unison 의 구조를 참고해 새로 쓴 것**

- ClipBridge: 페어링 QR 읽기(`QrScanner.kt`·`QrDecode.kt`), 맥에서 알림에 답장·버튼·닫기, 끊겨도 이어지는 파일 전송과 SHA-256 확인, 미디어 제어, 폰 찾기 벨, 사진 둘러보기, 통화 받기·거절·끊기.
- fold-cyberdeck: 송신 대기열 제한. 대기열이 300ms 넘게 밀리면 영상을 다음 키프레임까지 버리고 키프레임을 다시 요청합니다(`SendPolicy.swift`). 2차에서 기준을 키프레임 크기에 맞춰 늘려, 큰 키프레임 때문에 버리기와 재요청이 되풀이되던 경우를 막았습니다.

**비교에서 드러난 점을 이 랩 방식으로 고친 것**

- 보안 기본값
  - ClipBridge: Tailscale 주소를 못 찾으면 0.0.0.0 에 열던 폴백을 없앴습니다. `?token=` 을 403 으로 거절하고, 토큰 없는 `/health` 는 `{"ok":true}` 만 줍니다. 다른 앱이 폰 클립보드를 덮어쓸 수 있던 `ClipReceiver` 를 닫았습니다. 빌드 때 APK 에 넣던 공유 토큰 대신 QR 페어링으로 기기별 토큰을 받아 Android Keystore 로 암호화해 둡니다. 2차에서 QR 에서 토큰을 빼고 코드가 맞을 때 `POST /pair` 응답으로만 건네게 했고, 맥 CLI 가 토큰을 `curl` 인자에 싣지 않게 해 `ps` 에 보이지 않습니다. 맥에서 여는 앱 스킴은 설정에 넣은 것만 열고, `file`·`javascript` 처럼 파일을 열거나 코드를 돌리는 스킴은 늘 막습니다.
  - fold-cyberdeck: deckd 의 기본 바인딩을 0.0.0.0 에서 Tailscale 주소(없으면 127.0.0.1)로 바꿨습니다. 2차에서 Tailscale 주소는 utun 인터페이스에 붙은 것만 보게 해, 휴대폰 핫스팟의 같은 대역 주소에는 열지 않습니다.
  - 폴드 에이전트: 릴리스 빌드에서 adb 시험용 extra 를 지우고, 알림에서 시작하는 실행은 앱이 서명한 인텐트만 받습니다(`IntentGuard`). 2차에서 LLM 키와 홈 서버 토큰을 Android Keystore 로 암호화해 저장하고, 예전 평문은 처음 열 때 옮기고 지웁니다.
  - cmux 모바일 관제실: allowlist 모드에서 새 워크스페이스와 이어가기를 기본으로 막았고, 모르는 `CMR_SEND` 값은 off 로 봅니다. Claude 기록도 `send` 가 `on` 일 때만 이어가기를 엽니다. 2차에서 작업 폴더 읽기를 끄는 `CMR_READ`, 미리보기가 열 포트를 정하는 `CMR_PREVIEW_PORTS` 를 넣고, 비밀 파일 규칙을 데이터베이스·키 파일·`.git/config` 같은 경로까지 넓혔습니다. 폴더 경로로 diff 를 요청하면 그 아래 비밀 파일 변경이 걸러지지 않던 문제도 고쳤습니다.
  - foldmic: 다시 켜기(watchdog)를 기본으로 끄고, 터미널에서 끄거나 켜기에 실패한 경우에는 다시 켜지 않게 했습니다.
  - MacPilot: PIN 을 주소별 5번(틀릴수록 잠금이 길어짐)·전체 시간당 30번으로 제한하고, PIN 은 `POST` 본문으로만 받습니다. 쿠키는 맥에만 있는 비밀 키로 만든 HMAC 이라 PIN 후보로 미리 계산할 수 없습니다. WebSocket 은 `Origin` 의 호스트가 `Host` 와 같을 때만 엽니다.
  - iOS 앱이 있는 저장소(폴드 에이전트·cmux 모바일 관제실·Claude 기록·fold-cyberdeck): Apple 팀 ID 를 저장소에 두지 않고, gitignore 된 `ios/Local.xcconfig` 를 `#include?` 로 읽습니다. 파일이 없어도 빌드는 됩니다.
- 양쪽 구현을 같은 표본으로 시험하기
  - ClipBridge: `protocol/fixtures` 의 요청·응답 표본을 맥(파이썬)과 폰(Kotlin JVM) 테스트가 같이 읽습니다. 2차에서 표본을 `protocol/gen_fixtures.py` 로 만들고 `--check` 로 손으로 고친 표본을 잡게 했습니다. 폰 서버의 요청 처리를 Android 의존이 없는 `PhoneHttpCore` 로 떼어 내, `scripts/e2e.sh` 가 폰→맥(페어링부터 파일 이어받기까지)과 맥→폰(알림 답장·통화 명령·클립보드·파일 이어받기)을 모두 돌립니다.
  - fold-cyberdeck: deckd 시험 모드(127.0.0.1 만, 가짜 입력·가짜 음소거·합성 프레임)와 `run.sh e2e` 로 바인딩, 정상 송출, 대기열이 밀릴 때의 동작을 확인합니다.
  - MacPilot: 실제 서버 코드를 127.0.0.1 빈 포트에 띄워 PIN·잠금·Origin 검사를 확인하는 node 검사를 넣었습니다.
  - cmux 모바일 관제실과 Claude 기록: 두 저장소에 같이 들어 있는 공용 코드 35개 파일을 `scripts/check-shared.sh` 로 대조하고, 공용 표본으로 같은 결과를 내는지 시험합니다.
- 그 밖
  - ClipBridge: 맥 `clipd` 를 스레드 서버로 바꿔 큰 파일을 받는 동안에도 다른 요청이 기다리지 않게 했습니다. 2차에서 맥 알림 본문을 누르면 폰에서 그 앱 화면을 열고, 답장 뒤 10초 동안 그 알림을 통째로 막던 것을 내 답장이 되돌아온 갱신만 거르게 바꿨습니다. 폰 찾기 벨이 울리다 앱이 죽어도 다음 실행 때 알람 볼륨을 되돌립니다.
  - fold-cyberdeck: README 의 "net 6~9ms" 가 PING→PONG 왕복 시간이고, 화면이 바뀌어 보이기까지의 지연은 아직 재지 않았다고 고쳐 적었습니다. Unison 과는 별개로, 덮개를 닫은 맥에서 가상 화면을 만들어 보내는 `--headless-display` 를 개발본에서 옮겨 왔습니다.

### 같이 쓸 때

Unison 은 같은 LAN 에서 ClipBridge 에 없던 기능을 쓰는 데 의미가 있고, ClipBridge 는 tailnet·문자·CLI 처럼 Unison 이 다루지 않는 쪽을 맡습니다. 두 앱을 같이 깔면 알림 미러링과 맥→폰 클립보드 자동 전송이 겹치므로 둘 중 한쪽만 켭니다. Unison 을 폴드8 에서 직접 돌려 보지는 않았습니다.

## 문서

- [폴드 패밀리 디자인 가이드](docs/design/README.md) — 색 역할 10개 + 의미색 3개, 타이포, 간격, 컴포넌트, 폴드 자세 대응
- [One UI 배경·충전 루틴 팁](docs/tips/oneui-wallpaper-routine.md) — 접힘/펼침/회전마다 다른 배경, 충전 중 잠금화면 영상

![7개 앱 아이콘 패밀리](docs/design/icon-family.png)

## 새 프로젝트 추가하기

1. 새 저장소에 `docs/images/thumbnail.png`(1600 x 900 캔버스, 설명용 목업)를 둡니다.
2. `projects.json` 의 `projects` 배열에 한 항목을 넣습니다. 분류는 `연동` · `디스플레이` · `에이전트` · `개발도구` · `생활` 중 하나입니다.
   ```json
   { "name": "new-app", "title": "새 앱", "repo": "https://github.com/joonlab/new-app", "category": "생활",
     "ko": "한 줄 설명", "en": "One-line summary.", "status": "동작 확인: Galaxy Z Fold8 (Android 17) · macOS 26",
     "started": "2026-10-01", "thumb": "docs/images/projects/new-app.png" }
   ```
   썸네일이 목업이 아니면 `"thumb_note"` 에 한 문장을 적습니다. 카드 목록 첫 줄에 붙습니다. 저장소에 `docs/images/thumbnail.png` 가 없으면 썸네일을 이 저장소에서 만듭니다(MacPilot 은 `docs/mockups/projects/macpilot.html` 을 `mockup-kit/shot.mjs` 로 렌더해 800 x 450 으로 줄였습니다).
3. 썸네일을 받아 오고 README를 다시 만듭니다.
   ```bash
   python3 scripts/build_readme.py --sync-thumbs <저장소들이 있는 폴더>   # 썸네일 복사 + README 갱신
   python3 scripts/build_readme.py --check                              # 최신인지 확인만
   ```

## 관련 프로젝트

허브: https://github.com/joonlab/android-mac-lab (이 저장소)

## 라이선스

[MIT](LICENSE). 각 프로젝트의 라이선스는 해당 저장소를 따릅니다. 앱 목업에 쓴 Pretendard 글꼴은 SIL OFL 1.1입니다.
