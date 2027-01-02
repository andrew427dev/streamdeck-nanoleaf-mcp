# Nanoleaf MCP for Stream Deck

Stream Deck에서 나노리프 PC 스크린 미러 라이트스트립을 바로 조작하려고 만든 비공식 플러그인입니다. 기획과 개발을 혼자 맡았습니다.

[English](../README.md) · [다운로드](https://github.com/andrew427dev/streamdeck-nanoleaf-mcp/releases)

![전원, 씬, 밝기, 화면 미러링 버튼과 밝기, 씬 다이얼 화면](buttons.png)

*플러그인의 화면 코드로 만든 그림이며 실제 기기 사진이 아닙니다. 씬 이름은 예시입니다.*

## 지원 조명

**USB로 연결하는 Nanoleaf PC Screen Mirror Lightstrip**(NL82K2)만 지원합니다. Wi-Fi/LAN 제품과 다른 USB 모델은 지원하지 않습니다.

Stream Deck → Nanoleaf Desktop(로컬 MCP 서버 `127.0.0.1:15765`) → USB → 조명

API 키, 조명의 IP 주소, Wi-Fi 연결은 필요 없지만 Nanoleaf Desktop이 실행 중이어야 합니다.

## 기능

| 동작 | 설명 |
| --- | --- |
| Power | 켜기, 끄기, 전환. 현재 상태를 버튼에 표시 |
| Scene | Nanoleaf Desktop에 저장된 씬 실행 |
| Brightness Up / Down | 밝기를 1~100%p 단위로 조절(기본 5%p) |
| Brightness Dial | 돌리면 한 칸에 1~100%p씩 밝기 조절(기본 2%p), 누르면 전원 전환, 터치하면 막대·원형·숫자 표시 전환 |
| Scene Browser | 누르거나 터치해 목록을 열고, 돌려서 고른 뒤, 누르거나 터치해 실행 |
| Screen Mirror(Mac 전용) | Nanoleaf Desktop에서 선택한 모든 조명의 화면 미러링 시작, 정지, 전환 |

- 다이얼 동작에는 Stream Deck +가 필요합니다.
- 버튼과 다이얼마다 Nanoleaf Desktop이 꺼져 있을 때 자동으로 열지 정할 수 있습니다. 기본값은 꺼짐입니다. 화면 미러링 정지는 앱을 자동으로 열지 않습니다.
- Stream Deck 제목에 맞춰 그림 크기가 바뀌고, 다이얼의 밝기 숫자는 세 가지 크기 중에서 고를 수 있습니다.
- 이미 조명에 전달됐을 수 있는 명령은 자동으로 다시 보내지 않습니다.

## 설치

| 필요 환경 | 최소 조건 |
| --- | --- |
| Mac | macOS 13, Apple Silicon |
| Windows(실험적) | Windows 11 x64 |
| Stream Deck 앱 | 7.1 |
| Nanoleaf Desktop | 로컬 MCP 서버가 있는 버전, 조명 설정 완료 |

플러그인에 선언한 최소 조건입니다. 실제로 시험한 환경은 [검증 기록](VALIDATION.md)에 있습니다.

1. [릴리스](https://github.com/andrew427dev/streamdeck-nanoleaf-mcp/releases)에서 운영체제에 맞는 `.streamDeckPlugin` 파일을 받습니다.
2. 파일을 두 번 클릭하고 Stream Deck의 안내를 따릅니다.
3. **Nanoleaf MCP** 분류의 동작을 버튼이나 다이얼에 끌어다 놓고 장치를 고릅니다. Scene은 저장된 씬도 고릅니다.
4. Nanoleaf Desktop이 꺼져 있을 때도 쓰려면 해당 버튼이나 다이얼에서 **앱이 꺼져 있으면 실행 후 제어**를 켭니다.

Screen Mirror를 쓰려면 먼저 Nanoleaf Desktop에서 화면, 대상 조명, 화면 기록 권한을 설정합니다.

## 알려진 한계

- 화면 미러링을 정지할 때 조명의 전원 상태가 바뀌거나 깜박일 수 있습니다.
- 화면 미러링이 ON으로 표시돼도 조명이 화면을 따르지 않을 수 있습니다. 기록된 한 번은 Nanoleaf Desktop을 다시 시작해 해결했으며 원인은 모릅니다.
- Nanoleaf Desktop이 밝기 0%에서 조명을 끄거나, 밝기를 올릴 때 켤 수 있습니다.
- 응답 시간이 초과되면 명령이 이미 적용됐을 수 있으니 조명을 확인한 뒤 다시 누르세요.
- Windows에서는 자동 실행, 다이얼, 터치를 실제 기기로 시험하지 않았습니다. [Windows 지원](WINDOWS.md)을 참고하세요.

## 개발

Node.js 24가 필요합니다. 시험은 가짜 장치를 사용하며 실제 조명을 제어하지 않습니다.

```sh
npm ci
npm test
npm run validate
npm run pack
```

[기여 안내](../CONTRIBUTING.md), [검증 기록](VALIDATION.md), [배포 순서](RELEASING.md), [변경 기록](../CHANGELOG.md)은 영어로 되어 있습니다.

## 라이선스

코드와 직접 만든 아이콘은 [MIT 라이선스](../LICENSE)를 따릅니다. 의존성에는 각자의 라이선스가 적용됩니다. [개인정보](../PRIVACY.md)와 [보안](../SECURITY.md) 안내도 참고하세요.

나노리프 로고는 Nanoleaf의 상표이며 MIT 라이선스에 포함되지 **않습니다**. 로고는 [나노리프 웹사이트](https://nanoleaf.me/cdn/shop/files/nanoleaf_core_logo.svg)에서 가져왔습니다. 이 플러그인은 Nanoleaf나 Elgato와 제휴하거나 승인받은 제품이 아닙니다.
