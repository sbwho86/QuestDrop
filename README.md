# QuestDrop

같은 Wi-Fi에 연결된 Windows PC에서 Meta Quest로 파일을 전송합니다. Quest에서 받은 영상은 호환되는 미디어 플레이어로 열 수 있습니다.

**[그림 사용 설명서 보기](manual/)**

## 다운로드

[QuestDrop 1.2.8 릴리스](https://github.com/sbwho86/QuestDrop/releases/tag/v1.2.8)

| 파일 | 필요한 기기 |
| --- | --- |
| `QuestDrop-1.2.8-Windows-x64.exe` | Windows 10(2004 이상) 또는 Windows 11 x64 |
| `QuestDrop-1.2.8-Quest.apk` | Meta Quest |

무료 버전은 파일 하나당 최대 5GB까지 전송할 수 있습니다. Pro 키가 있으면 용량 제한이 없습니다. 첫 설치 후에는 Quest에서 다시 페어링하고 Movies 접근을 허용합니다. Windows 실행 파일은 Authenticode 서명이 없는 휴대용 버전입니다.

## 설치와 연결

1. Windows PC에서 QuestDrop을 실행합니다. Quest에는 개발자 모드와 USB 디버깅을 설정한 뒤 Quest용 APK를 설치합니다.
   ADB를 사용한다면 USB 디버깅을 허용한 후, APK가 있는 폴더에서 `adb devices`와 `adb -d install -r QuestDrop-1.2.8-Quest.apk`를 차례로 실행합니다.
2. 두 기기를 서로 통신할 수 있는 같은 로컬 네트워크에 연결합니다.
3. Quest 앱에서 **폴더 선택**을 눌러 내부 저장소의 **Movies** 폴더 접근을 허용합니다.
4. Windows 앱에서 Quest를 선택하고 헤드셋에 표시된 6자리 코드를 입력해 연결합니다.
5. Windows에서 전송 위치와 파일을 선택합니다. Quest의 수신 목록에서 완료 상태를 확인합니다.

[![QuestDrop 연결 안내 예시](manual/03-pair.png)](manual/)

## 문제 해결

- Quest가 나타나지 않으면 두 앱을 열어 두고 같은 네트워크인지 확인하세요. 게스트 Wi-Fi의 기기 격리 기능이나 방화벽이 기기 검색을 막을 수 있습니다.
- 전송 위치가 열리지 않으면 Quest에서 Movies 접근 권한과 저장 공간을 확인하세요.
- 전송이 끊기면 같은 Quest에 다시 연결하고, 원본 파일을 처음 위치에 둔 상태로 **이어받기**를 선택하세요.
- 영상이 열리지 않으면 Quest에서 선택한 플레이어가 설치되어 있는지, 해당 형식을 지원하는지 확인하세요.
